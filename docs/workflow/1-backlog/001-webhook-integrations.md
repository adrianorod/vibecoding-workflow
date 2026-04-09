# Plan-001 — Webhook Integrations for External Services

**Status:** Planejamento
**Versão:** v0.1
**Data:** 2026-04-09
**Branch:** feature/webhook-integrations

---

## Contexto e Problema

Atualmente, serviços externos (Slack, sistemas de CRM, ferramentas de CI/CD) não conseguem ser notificados automaticamente quando eventos relevantes ocorrem na plataforma. Usuários precisam fazer polling manual ou usar integrações frágeis via scraping, o que gera atraso nas notificações e overhead desnecessário no servidor.

## Objetivo

Permitir que usuários configurem endpoints externos para receber notificações em tempo real (webhooks) sempre que eventos definidos ocorrerem na plataforma. O sistema deve ser confiável, com reenvio automático em caso de falha, e auditável via log de entregas.

## Requisitos Funcionais

1. Usuários autenticados podem criar, editar e excluir webhooks.
2. Cada webhook possui: URL de destino, lista de eventos inscritos, segredo HMAC para verificação, status ativo/inativo.
3. O sistema suporta ao menos os eventos: `task.created`, `task.completed`, `task.deleted`, `user.invited`, `project.updated`.
4. Quando um evento ocorre, o sistema envia um HTTP POST para a URL configurada com o payload do evento assinado via HMAC-SHA256.
5. Em caso de falha (timeout ou resposta HTTP >= 400), o sistema realiza até 5 tentativas com backoff exponencial.
6. Cada tentativa de entrega é registrada (status, timestamp, código de resposta) e consultável pelo usuário.
7. O usuário pode disparar um evento de teste para validar a configuração antes de ativar o webhook.

## Requisitos Não-Funcionais

- Entregas devem ser processadas de forma assíncrona (fila de jobs), sem bloquear a operação principal.
- O timeout por requisição ao endpoint externo deve ser de no máximo 10 segundos.
- Logs de entrega devem ser retidos por 30 dias.
- A criação/edição de webhooks deve ser restrita ao role `admin` ou `owner` do projeto.

## Abordagem Técnica

Utilizar uma fila de jobs (ex: BullMQ, Inngest, ou equivalente já usado no projeto) para processar entregas de forma assíncrona. O worker de entrega assina o payload com HMAC-SHA256 usando o segredo do webhook antes do envio. Logs de entrega são persistidos no banco de dados principal.

Alternativa considerada e descartada: processamento síncrono inline — rejeitado por criar acoplamento e degradar a latência das operações originais.

## Estrutura de Arquivos

### Novos arquivos
| Arquivo | Propósito |
|---------|-----------|
| `src/webhooks/webhook.model.ts` | Modelo de dados do webhook |
| `src/webhooks/webhook.service.ts` | Lógica de negócio (CRUD, disparo) |
| `src/webhooks/webhook.controller.ts` | Endpoints REST da API |
| `src/webhooks/webhook.worker.ts` | Worker da fila de entregas |
| `src/webhooks/webhook.types.ts` | Tipos e interfaces |
| `src/webhooks/__tests__/webhook.service.test.ts` | Testes unitários do service |
| `src/webhooks/__tests__/webhook.worker.test.ts` | Testes do worker (retries, HMAC) |

### Arquivos modificados
| Arquivo | O que muda |
|---------|-----------|
| `src/events/event-emitter.ts` | Adicionar chamada ao webhook dispatcher após cada evento |
| `src/api/routes/index.ts` | Registrar rotas de webhooks |
| `src/database/schema.ts` | Adicionar tabelas `webhooks` e `webhook_deliveries` |

### Arquivos removidos / código legado substituído
| Arquivo / trecho | Motivo da remoção |
|------------------|-------------------|
| — | Nenhum código legado a remover neste momento |

## Especificação Técnica Detalhada

### Webhook

```typescript
interface Webhook {
  id: string;
  projectId: string;
  url: string;
  events: WebhookEvent[];
  secret: string; // armazenado com hash, nunca exposto via API
  active: boolean;
  createdAt: Date;
  updatedAt: Date;
}

type WebhookEvent =
  | 'task.created'
  | 'task.completed'
  | 'task.deleted'
  | 'user.invited'
  | 'project.updated';
```

### WebhookDelivery

```typescript
interface WebhookDelivery {
  id: string;
  webhookId: string;
  event: WebhookEvent;
  payload: Record<string, unknown>;
  status: 'pending' | 'success' | 'failed';
  attempts: number;
  lastAttemptAt: Date | null;
  responseCode: number | null;
  responseBody: string | null;
}
```

### Assinatura do payload

```typescript
function signPayload(payload: string, secret: string): string {
  return 'sha256=' + createHmac('sha256', secret).update(payload).digest('hex');
}
```

O header `X-Webhook-Signature` deve conter o resultado acima.

## Alterações de API / Endpoints

| Método | Path | Auth | Mudança |
|--------|------|------|---------|
| GET | `/api/projects/:id/webhooks` | admin/owner | Lista webhooks do projeto |
| POST | `/api/projects/:id/webhooks` | admin/owner | Cria novo webhook |
| PATCH | `/api/projects/:id/webhooks/:wid` | admin/owner | Atualiza webhook |
| DELETE | `/api/projects/:id/webhooks/:wid` | admin/owner | Remove webhook |
| GET | `/api/projects/:id/webhooks/:wid/deliveries` | admin/owner | Lista entregas |
| POST | `/api/projects/:id/webhooks/:wid/test` | admin/owner | Dispara evento de teste |

## Modelo de Dados

```sql
-- Tabela de webhooks
CREATE TABLE webhooks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  events TEXT[] NOT NULL,
  secret_hash TEXT NOT NULL,
  active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Tabela de log de entregas
CREATE TABLE webhook_deliveries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  webhook_id UUID NOT NULL REFERENCES webhooks(id) ON DELETE CASCADE,
  event TEXT NOT NULL,
  payload JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending',
  attempts INTEGER NOT NULL DEFAULT 0,
  last_attempt_at TIMESTAMPTZ,
  response_code INTEGER,
  response_body TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Segurança

- O segredo do webhook nunca é retornado via API após a criação. Exibir apenas uma vez na criação.
- Armazenar o segredo com hash (bcrypt ou similar) no banco de dados.
- Validar que a URL de destino começa com `https://`.
- Sanitizar e validar o payload antes do envio.
- Rate limit nos endpoints de criação: máximo 10 webhooks por projeto.
- Verificar ownership do projeto em todos os endpoints.

## Edge Cases

1. A URL de destino retorna redirect (3xx) — seguir até 3 redirects, depois considerar falha.
2. O endpoint de destino demora mais de 10s para responder — timeout, marcar como falha e agendar retry.
3. Usuário tenta criar webhook com URL apontando para serviço interno (SSRF) — bloquear IPs privados/localhost na validação da URL.
4. Webhook desativado recebe evento — ignorar silenciosamente, não enfileirar.
5. Projeto excluído — cascade delete nos webhooks e deliveries via FK.
6. Todas as 5 tentativas falham — marcar status como `failed` e notificar o usuário via email/in-app.

## Cobertura de Testes

| Cenário | Tipo | Arquivo sugerido |
|---------|------|-----------------|
| CRUD de webhooks | unit | `webhook.service.test.ts` |
| Assinatura HMAC correta | unit | `webhook.worker.test.ts` |
| Retry com backoff exponencial | unit | `webhook.worker.test.ts` |
| Bloqueio de SSRF | unit | `webhook.service.test.ts` |
| Fluxo completo de entrega | integration | `webhook.integration.test.ts` |

## Critérios de Aceitação

- [ ] Usuário admin consegue criar, editar e excluir webhooks via UI e API.
- [ ] Webhook assina o payload com HMAC-SHA256 e inclui o header `X-Webhook-Signature`.
- [ ] Entregas com falha são reprocessadas automaticamente até 5 vezes.
- [ ] Log de entregas é visível na UI com status, timestamp e código HTTP.
- [ ] URL com IP privado/localhost é rejeitada com mensagem de erro clara.
- [ ] Evento de teste é entregue ao endpoint configurado.
- [ ] Segredo não é exibido em nenhuma listagem ou resposta de API após a criação.

---

## Notas de Revisão

_A ser preenchido pelo Agente 2 (Revisor) após a criação deste plan._
