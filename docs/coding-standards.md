# Coding Standards

Convenções que todo o código do projeto deve seguir. O objetivo é manter o código consistente, legível e fácil de revisar — independente de quem ou o quê o escreveu.

---

## Princípios gerais

- **Legibilidade antes de esperteza.** Código é lido muito mais do que escrito. Prefira o óbvio ao inteligente.
- **Sem abstrações prematuras.** Crie helpers e utilitários apenas quando o padrão aparecer ao menos três vezes. Uma função usada uma vez não precisa ser extraída.
- **Sem código morto.** Se algo não é mais usado, remova. Não comente — delete.
- **Sem TODO/FIXME no código merged.** Se algo precisa ser feito, crie um plan. Não deixe lembretes no código.
- **Mínima superfície de efeitos colaterais.** Funções puras sempre que possível. Efeitos colaterais (IO, mutações de estado) devem ser explícitos e localizados.

---

## TypeScript

- **Strict mode sempre ativado.** Sem `any` implícito. Se precisar de `any`, use `unknown` e narrowing.
- **Tipos explícitos em funções públicas.** Parâmetros e retornos sempre tipados.
- **Prefira `interface` para objetos, `type` para unions e aliases.**
- **Sem non-null assertions (`!`) sem comentário justificando.** Se você tem certeza de que não é null, explique por quê.
- **Enums substituídos por `as const`.** Enums TypeScript geram código runtime desnecessário.

```typescript
// Ruim
enum Status { Active, Inactive }

// Bom
const STATUS = { ACTIVE: 'active', INACTIVE: 'inactive' } as const;
type Status = typeof STATUS[keyof typeof STATUS];
```

---

## Nomenclatura

| Contexto | Convenção | Exemplo |
|----------|-----------|---------|
| Variáveis e funções | camelCase | `getUserById`, `isLoading` |
| Classes e tipos | PascalCase | `UserService`, `TaskStatus` |
| Constantes globais | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE` |
| Arquivos | kebab-case | `user-service.ts`, `task-card.tsx` |
| Pastas | kebab-case | `api/tasks/`, `components/ui/` |
| Variáveis de ambiente | UPPER_SNAKE_CASE | `DATABASE_URL`, `NEXTAUTH_SECRET` |

- Nomes devem ser descritivos o suficiente para que o contexto seja claro sem precisar ler o corpo da função.
- Evite abreviações não óbvias: `usr` → `user`, `cfg` → `config`, `mgr` → `manager`.
- Funções booleanas devem começar com `is`, `has`, `can`, `should`: `isAdmin()`, `hasPermission()`.

---

## Funções e arquivos

- **Uma responsabilidade por função.** Se a função tem mais de um `e` na descrição ("busca e valida e salva"), divida.
- **Tamanho máximo orientativo:** funções com mais de 30 linhas são candidatas à extração. Arquivos com mais de 300 linhas precisam ser avaliados.
- **Sem parâmetros booleanos em funções públicas.** Booleanos como parâmetro são sinais de função fazendo mais de uma coisa.

```typescript
// Ruim
function getUser(id: string, includeDeleted: boolean) { ... }

// Bom
function getUser(id: string) { ... }
function getDeletedUser(id: string) { ... }
```

- **Prefira objetos de parâmetro quando a função tem mais de 2 argumentos:**

```typescript
// Ruim
function createTask(title: string, projectId: string, assigneeId: string, dueDate: Date) { ... }

// Bom
function createTask(params: { title: string; projectId: string; assigneeId: string; dueDate: Date }) { ... }
```

---

## Componentes React

- **Server Components por padrão.** Adicionar `'use client'` apenas quando necessário.
- **Um componente por arquivo.** Componentes auxiliares menores podem estar no mesmo arquivo, mas o componente principal deve ser o export default.
- **Props tipadas explicitamente com interface:**

```typescript
interface TaskCardProps {
  task: Task;
  onComplete?: (id: string) => void;
}

export function TaskCard({ task, onComplete }: TaskCardProps) { ... }
```

- **Sem lógica de negócio em componentes.** Componentes renderizam e disparam ações — a lógica fica em services e hooks.
- **Evite prop drilling além de 2 níveis.** Se um dado precisa descer mais de 2 camadas, use contexto ou passe o dado de mais alto nível.

---

## API e validação

- **Validar toda entrada externa com Zod.** Sem acesso a `req.body` sem parse com schema.
- **Schemas de validação ficam junto ao route handler ou em `src/lib/schemas/`.**
- **Sempre retornar status HTTP correto:**
  - `200` para leitura com sucesso
  - `201` para criação com sucesso
  - `400` para input inválido
  - `401` para não autenticado
  - `403` para não autorizado
  - `404` para recurso não encontrado
  - `409` para conflito (ex: email já cadastrado)
  - `500` para erro interno inesperado

---

## Banco de dados

- **Nunca expor IDs internos do banco em URLs ou respostas de API sem necessidade.** Avaliar se UUIDs podem substituir IDs sequenciais em contextos públicos.
- **Sem queries dentro de loops.** Buscar IDs em batch, depois mapear em memória.
- **Transações para operações que modificam mais de uma tabela.**
- **Migrations são irreversíveis em produção.** Nunca remover colunas ou tabelas sem um plano de migração com período de convivência.

---

## Tratamento de erros

- **Erros esperados são tipos, não exceções.** Use `Result<T, E>` ou retorne `null` para "não encontrado". Reserve `throw` para erros verdadeiramente inesperados.
- **Nunca silenciar erros com `catch () {}`.**  Se capturar, logar e relançar ou tratar de forma explícita.
- **Mensagens de erro para o usuário são descritivas e acionáveis.** "Erro ao salvar" é ruim. "O nome não pode ter mais de 60 caracteres." é bom.
- **Logs de erro incluem contexto suficiente para debugging:** userId, resourceId, operação, mensagem original.

---

## Testes

- **Todo bug corrigido ganha um teste que reproduz o cenário antes da correção.**
- **Testes ficam próximos ao código:** `src/lib/utils/date.ts` → `src/lib/utils/__tests__/date.test.ts`.
- **Nomes de teste descrevem o comportamento esperado, não a implementação:**

```typescript
// Ruim
it('calls formatDate with timezone', ...)

// Bom
it('exibe a data no fuso horário do usuário quando timezone está configurado', ...)
```

- **Sem mocks desnecessários.** Mockar apenas dependências externas reais (banco, APIs externas, email). Funções puras são testadas diretamente.
- **Arrange / Act / Assert:** cada teste tem as três fases claramente separadas.

---

## Git

- **Mensagens de commit seguem Conventional Commits:**
  - `feat(scope): descrição` — nova funcionalidade
  - `fix(scope): descrição` — correção de bug
  - `refactor(scope): descrição` — refatoração sem mudança de comportamento
  - `docs(scope): descrição` — documentação
  - `test(scope): descrição` — adição ou correção de testes
  - `chore(scope): descrição` — tarefas de manutenção (deps, config)

- **Um commit por unidade lógica de mudança.** Não misturar feature com refactor no mesmo commit.
- **Nunca commitar diretamente em `main`.** Todo código passa por branch + pull request.
- **Pull requests têm descrição:** o que muda, por que, e como testar.
