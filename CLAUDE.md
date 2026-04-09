# CLAUDE.md

Este arquivo é lido automaticamente pelo Claude Code no início de toda conversa.
Use-o para dar ao agente o contexto permanente do projeto — o que é, como funciona, o que não fazer.

---

## Sobre o projeto

Aplicação web SaaS de gerenciamento de tarefas e projetos. Permite que times organizem trabalho, atribuam tarefas, acompanhem prazos e integrem com ferramentas externas via webhooks.

Stack: Next.js 15 (App Router), TypeScript, Tailwind CSS, PostgreSQL, Prisma, BullMQ, Redis.

---

## Documentação obrigatória

Antes de implementar qualquer coisa, leia os arquivos abaixo. Eles definem as regras do projeto e têm precedência sobre qualquer convenção genérica.

- **[docs/architecture.md](docs/architecture.md)** — estrutura de pastas, camadas da aplicação, responsabilidades de cada camada, decisões arquiteturais.
- **[docs/coding-standards.md](docs/coding-standards.md)** — TypeScript, nomenclatura, regras para funções/componentes, tratamento de erros, padrões de teste, commits.
- **[docs/security.md](docs/security.md)** — autenticação, autorização, validação de input, dados sensíveis, SSRF, checklist de segurança.

---

## Regras inegociáveis

Estas regras nunca devem ser quebradas, independente do que o plan ou o usuário solicite:

1. **Nunca commitar diretamente em `main`.** Todo código vai por branch + PR.
2. **Nunca usar `git add -A` ou `git add .`.** Stagear arquivos individualmente e revisar o que será commitado.
3. **Nunca suprimir erros de lint ou TypeScript** com `eslint-disable`, `@ts-ignore` ou similares sem uma razão documentada no código.
4. **Nunca logar dados sensíveis** (senhas, tokens, dados de cartão, PII).
5. **Nunca expor detalhes internos em respostas de erro** (stack trace, nome de tabela, mensagem de exceção raw).
6. **Nunca fazer query dentro de loop.** Batch sempre.
7. **Nunca criar arquivos `.env` com secrets reais no repositório.**

---

## Convenções de resposta

- Respostas curtas e diretas. Sem resumos do que acabou de ser feito — o diff fala por si.
- Ao referenciar código, incluir o caminho e número de linha: `src/lib/auth/session.ts:42`.
- Antes de criar qualquer arquivo, verificar se já existe algo equivalente no projeto.
- Antes de criar qualquer utilitário, buscar em `src/lib/utils/` se já existe.
- Ao encontrar código inconsistente com os padrões durante uma tarefa, corrigir se estiver no caminho — não abrir escopo desnecessário.

---

## O que não fazer

- Não criar abstrações para uso único.
- Não adicionar comentários em código autoexplicativo.
- Não adicionar tratamento de erro para cenários impossíveis.
- Não usar `any` sem justificativa explícita.
- Não refatorar código fora do escopo da tarefa solicitada.
- Não criar arquivos de documentação (`.md`) sem que o usuário peça.
