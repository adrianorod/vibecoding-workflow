# Architecture

Visão geral da arquitetura do projeto: como as partes se encaixam, onde cada tipo de código vive e quais decisões técnicas foram tomadas.

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Frontend | Next.js 15 (App Router) |
| Linguagem | TypeScript (strict) |
| Estilização | Tailwind CSS |
| Banco de dados | PostgreSQL via Prisma ORM |
| Autenticação | NextAuth.js (JWT + sessions) |
| Fila de jobs | BullMQ + Redis |
| Storage de arquivos | S3-compatible (AWS S3 / Cloudflare R2) |
| Email | Resend |
| Deploy | Vercel (frontend) + Railway (workers/Redis) |
| Package manager | pnpm |

---

## Estrutura de pastas

```
src/
├── app/                    # Next.js App Router — páginas e layouts
│   ├── (auth)/             # Grupo de rotas: páginas públicas (login, cadastro)
│   ├── (dashboard)/        # Grupo de rotas: área autenticada
│   │   ├── projects/
│   │   ├── tasks/
│   │   └── settings/
│   └── api/                # Route handlers (API REST)
│       ├── auth/
│       ├── projects/
│       ├── tasks/
│       └── webhooks/
├── components/             # Componentes React reutilizáveis
│   ├── ui/                 # Componentes de design system (Button, Input, Modal...)
│   └── [feature]/          # Componentes específicos de uma feature
├── lib/                    # Lógica de negócio e utilitários
│   ├── auth/               # Helpers de autenticação e autorização
│   ├── db/                 # Cliente Prisma e queries reutilizáveis
│   ├── email/              # Templates e envio de email
│   ├── queue/              # Definição e disparo de jobs
│   ├── storage/            # Upload e geração de URLs assinadas
│   └── utils/              # Funções utilitárias genéricas (date, string, etc.)
├── workers/                # Workers de jobs assíncronos (BullMQ)
├── types/                  # Tipos TypeScript compartilhados
└── middleware.ts            # Middleware Next.js (auth guard, redirects)

prisma/
├── schema.prisma           # Schema do banco de dados
└── migrations/             # Migrações geradas pelo Prisma

docs/
├── architecture.md         # Este arquivo
├── coding-standards.md
├── security.md
└── workflow/               # Plans do processo de desenvolvimento
```

---

## Camadas e responsabilidades

### Route Handlers (`src/app/api/`)

- Ponto de entrada de todas as requisições externas.
- Responsabilidade única: validar input, checar autenticação/autorização, chamar um service, retornar a resposta.
- **Não contêm lógica de negócio.** Se um handler tem mais de ~40 linhas, a lógica deve ir para um service.
- Sempre retornam `NextResponse.json()` com status HTTP explícito.

```typescript
// Exemplo de handler bem estruturado
export async function POST(req: Request, { params }: { params: { id: string } }) {
  const session = await requireAuth(); // lança 401 se não autenticado
  const body = await parseBody(req, CreateTaskSchema); // valida e lança 400 se inválido
  const task = await taskService.create(session.userId, params.id, body);
  return NextResponse.json(task, { status: 201 });
}
```

### Services (`src/lib/`)

- Contêm toda a lógica de negócio.
- Recebem dados já validados e retornam objetos de domínio.
- Não têm conhecimento de HTTP (sem `Request`, `Response`, status codes).
- Podem chamar o banco, a fila, o storage, o email — mas não outros services diretamente (para evitar acoplamento circular).

### Componentes React (`src/components/`)

- **Server Components por padrão.** Adicionar `'use client'` apenas quando estritamente necessário (interatividade, hooks de estado/efeito, APIs do browser).
- Componentes de `src/components/ui/` não fazem fetch de dados — recebem tudo via props.
- Componentes de feature podem fazer fetch usando Server Components ou `use()` do React.
- Nunca importar código de server (Prisma, secrets) dentro de componentes com `'use client'`.

### Workers (`src/workers/`)

- Processos separados que consomem jobs da fila BullMQ.
- Cada worker é responsável por um tipo de job (ex: `email-worker.ts`, `csv-export-worker.ts`).
- Workers devem ser idempotentes: rodar o mesmo job duas vezes não deve causar efeitos colaterais duplicados.
- Erros são relançados para que o BullMQ gerencie as retentativas com backoff.

---

## Fluxo de dados

```
Browser → Next.js Middleware (auth guard)
        → Route Handler (validação + autorização)
        → Service (lógica de negócio)
        → Prisma (banco de dados)
        → [opcional] Queue (jobs assíncronos) → Worker → Storage/Email/Webhook
```

---

## Banco de dados

- **ORM:** Prisma com PostgreSQL.
- Todas as queries passam pelo Prisma — sem SQL raw exceto em casos justificados e documentados.
- Migrações são geradas com `prisma migrate dev` e versionadas no repositório.
- Nunca rodar `prisma migrate reset` em produção.
- Índices devem ser adicionados explicitamente no schema para campos usados em filtros frequentes.

---

## Autenticação e sessões

- Autenticação via NextAuth.js com estratégia JWT.
- O token JWT contém: `userId`, `email`, `role`.
- A função `requireAuth()` em `src/lib/auth/session.ts` é o ponto único de verificação — usar em todos os route handlers protegidos.
- Roles disponíveis: `user`, `admin`, `owner`. Verificar com `requireRole('admin')` quando necessário.

---

## Jobs assíncronos

- Usar a fila para qualquer operação que: (a) pode demorar mais de 1s, (b) precisa de retentativa automática, ou (c) não precisa de resultado imediato para o usuário.
- Definir jobs em `src/lib/queue/jobs.ts` com tipagem explícita do payload.
- Workers registram seu progresso e erros via `job.log()` para auditoria.

---

## Decisões arquiteturais

### Por que App Router e não Pages Router?
App Router permite Server Components, que eliminam waterfalls de fetch e reduzem o JavaScript enviado ao cliente. É o futuro do Next.js.

### Por que BullMQ e não cron jobs inline?
Operações assíncronas com cron inline perdem estado se o processo reinicia. BullMQ persiste jobs no Redis, tem retentativas nativas e painel de monitoramento.

### Por que Prisma e não Drizzle/Kysely?
Prisma oferece melhor experiência de desenvolvimento (typesafety automática a partir do schema, migrations geradas). Para este projeto, a performance do Prisma é mais que suficiente.
