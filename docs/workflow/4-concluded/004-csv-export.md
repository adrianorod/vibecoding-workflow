# Plan-004 — CSV Export for Task Reports

**Status:** Concluído
**Versão:** v1.2.0
**Data:** 2026-03-28
**Data de Conclusão:** 2026-04-02
**Branch:** feature/csv-export

---

## Contexto e Problema

Gestores de projetos precisavam exportar listas de tarefas para análise em ferramentas externas (Excel, Google Sheets, sistemas de BI). A única forma disponível era copiar dados manualmente da tela, o que era impraticável para projetos com centenas de tarefas.

## Objetivo

Permitir que usuários exportem listas de tarefas filtradas como arquivo CSV, com todos os campos relevantes, diretamente da interface de listagem de tarefas.

## Requisitos Funcionais

1. Botão "Exportar CSV" disponível na página de listagem de tarefas.
2. A exportação respeita os filtros ativos (status, assignee, data, tag).
3. O CSV inclui os campos: ID, título, status, responsável, data de criação, prazo, tags, projeto.
4. Exportações com mais de 1.000 tarefas são processadas em background e o usuário recebe um link por email quando o arquivo estiver pronto.
5. O arquivo é gerado com encoding UTF-8 e inclui BOM para compatibilidade com Excel.

## Requisitos Não-Funcionais

- Exportações síncronas (até 1.000 tarefas) devem completar em menos de 3 segundos.
- Exportações assíncronas devem completar em menos de 2 minutos.
- O link de download deve expirar após 24 horas.

## Abordagem Técnica

Exportações síncronas geram o CSV no servidor e retornam como streaming response com `Content-Disposition: attachment`. Exportações assíncronas usam a fila de jobs existente: o worker gera o CSV, salva no storage e envia email com link temporário assinado.

## Estrutura de Arquivos

### Novos arquivos
| Arquivo | Propósito |
|---------|-----------|
| `src/lib/csv/generate-csv.ts` | Geração de CSV a partir de array de tarefas |
| `src/api/tasks/export.ts` | Endpoint de exportação |
| `src/workers/csv-export.worker.ts` | Worker para exportações assíncronas |
| `src/components/tasks/export-button.tsx` | Botão de exportação com feedback de loading |

### Arquivos modificados
| Arquivo | O que muda |
|---------|-----------|
| `src/app/tasks/page.tsx` | Adicionar `<ExportButton />` na toolbar |
| `src/api/tasks/list.ts` | Reutilizar lógica de filtros no endpoint de exportação |

### Arquivos removidos / código legado substituído
| Arquivo / trecho | Motivo da remoção |
|------------------|-------------------|
| — | Nenhum |

## Alterações de API / Endpoints

| Método | Path | Auth | Mudança |
|--------|------|------|---------|
| GET | `/api/tasks/export` | usuário autenticado | Novo endpoint (streaming ou job) |

## Segurança

- Endpoint verifica autenticação e limita a exportação aos projetos que o usuário tem acesso.
- Links de download temporários são assinados com HMAC e expiram em 24h.
- Dados exportados refletem as mesmas permissões da visualização na tela (sem dados extras).

## Edge Cases

1. Filtro aplicado resulta em zero tarefas — retornar CSV vazio com apenas o header, sem erro.
2. Usuário clica em exportar múltiplas vezes rapidamente — debounce no botão, única requisição enviada.
3. Job assíncrono falha — notificar usuário por email com mensagem de erro e opção de tentar novamente.

## Cobertura de Testes

| Cenário | Tipo | Arquivo sugerido |
|---------|------|-----------------|
| Geração de CSV com dados válidos | unit | `generate-csv.test.ts` |
| BOM e encoding UTF-8 | unit | `generate-csv.test.ts` |
| Exportação respeitando filtros | integration | `export.integration.test.ts` |
| Exportação com zero resultados | unit | `generate-csv.test.ts` |

## Critérios de Aceitação

- [x] Botão "Exportar CSV" visível na listagem de tarefas.
- [x] CSV exportado contém todos os campos especificados.
- [x] Filtros ativos são respeitados na exportação.
- [x] Arquivo abre corretamente no Excel com acentos preservados.
- [x] Exportações grandes são processadas em background com notificação por email.
- [x] Link de download expira após 24 horas.

---

## Checklist de Testes Manuais

**Pré-condição:** Ter um projeto com ao menos 10 tarefas de diferentes status e responsáveis.

### Exportação básica

1. Acesse a lista de tarefas de um projeto. Clique no botão **Exportar CSV** na barra superior.
2. Um arquivo `.csv` deve ser baixado automaticamente.
3. Abra o arquivo no Excel ou Google Sheets — todos os textos com acentos devem aparecer corretamente (sem caracteres estranhos).
4. Verifique que as colunas presentes são: ID, Título, Status, Responsável, Data de Criação, Prazo, Tags, Projeto.

### Exportação com filtros

5. Aplique o filtro **Status: Concluído** na listagem. Clique em **Exportar CSV**.
6. Abra o arquivo — apenas tarefas com status "Concluído" devem estar presentes.
7. Aplique o filtro de um responsável específico e exporte novamente — apenas as tarefas daquele responsável devem aparecer no CSV.

### Exportação sem resultados

8. Aplique filtros que resultem em zero tarefas (ex: status inexistente via URL). Clique em **Exportar CSV** — o arquivo deve ser baixado sem erro, contendo apenas a linha de cabeçalho.

### Exportação assíncrona (somente em ambiente com mais de 1.000 tarefas)

9. Em um projeto grande, clique em **Exportar CSV**. Deve aparecer uma mensagem informando que o arquivo está sendo gerado e será enviado por email.
10. Verifique o email — uma mensagem com o link de download deve chegar em até 2 minutos.
11. Clique no link — o arquivo deve baixar normalmente.
12. Aguarde 25 horas e tente o mesmo link — deve retornar erro informando que o link expirou.

---

## Notas de Revisão

**Revisão do Agente 2 (2026-03-26):**
- Adicionado edge case de exportação com zero resultados (item 3 da lista de edge cases) — o agente original não havia previsto esse cenário.
- Adicionado BOM UTF-8 na especificação após verificar que Excel em Windows corromperia acentos sem ele.
- Identificado que `src/api/tasks/list.ts` já continha a lógica de filtros e podia ser reutilizada, evitando duplicação. Ajustada a estrutura de arquivos para refletir essa reutilização.
