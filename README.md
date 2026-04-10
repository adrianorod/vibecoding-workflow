# Vibecoding Workflow

![example](example.gif)

Um sistema de workflow para desenvolvimento de software com agentes de IA, focado em organização, qualidade e rastreabilidade.

Cada etapa do processo é executada por um par de agentes especializados: um que executa e outro que revisa. Todo o histórico fica documentado em arquivos `.md` que podem ser consultados e auditados por pessoas e por outros agentes.

---

## Como usar?

1. Copie os arquivos da pasta .claude para dentro de seu projeto. Isso fará com que os comandos comecem a aparecer no seu Claude Code.

Obs.: se não usar Claude, dá pra renomear a pasta .claude -> .agents. Funciona com qualquer outro CLI (Copilot, Codex, Gemini, Opencode, etc.)

2. Modifique as instruções das skills de acordo com suas necessidades. Esses arquivos daqui são apenas exemplos genéricos de uso, não se aplicam a todos os projetos. Entenda quais são as suas necessidades, use os arquivos de inspiração e personalize com suas instruções.

## Comandos disponíveis

| Comando | Descrição |
|---------|-----------|
| `/plan <requisitos>` | Cria um plano detalhado para uma nova feature |
| `/implement <caminho-do-plan>` | Implementa uma feature a partir do plano |
| `/fix [caminho-do-plan] <bugs>` | Corrige bugs encontrados durante os testes |
| `/conclude <caminho-do-plan>` | Conclui o ciclo de uma feature testada e aprovada |

---

## O Workflow

### 1. Planejamento — `/plan`

Inicie sempre pelo planejamento. Descreva o que você quer construir e dois agentes criarão um plano detalhado em `docs/workflow/1-backlog/`.

**Agente 1 — Autor:** pesquisa o código existente e escreve o plan com contexto, requisitos, abordagem técnica, especificação de arquivos, modelo de dados, segurança, edge cases e critérios de aceitação.

**Agente 2 — Revisor:** lê o plan e a codebase em busca de simplificações possíveis, edge cases não cobertos, call sites que precisam ser atualizados, código legado que pode ser removido e gaps de segurança. Atualiza o plan com os achados.

```
/plan adicionar sistema de notificações por webhook para integrações externas
```

---

### 2. Implementação — `/implement`

Com o plan aprovado, execute a implementação. Informe o caminho do arquivo de plan.

**Agente 1 — Implementador:** lê o plan e implementa todas as mudanças especificadas — sem placeholders, sem TODOs. Segue a estrutura de arquivos planejada, reutiliza código existente, aplica as regras de segurança e documenta qualquer configuração de infraestrutura necessária.

**Agente 2 — Revisor:** revisa a implementação verificando testes, segurança, edge cases e performance. Executa os quality gates do projeto (lint, type-check, testes automatizados). Gera o checklist de testes manuais e move o plan para `docs/workflow/2-testing/`.

```
/implement docs/workflow/1-backlog/001-webhook-integrations.md
```

---

### 3. Testes

Com a implementação concluída, execute o checklist de testes manuais gerado no plan (seção **Checklist de Testes Manuais**).

- Se tudo passar: use `/conclude`.
- Se encontrar bugs: use `/fix`.

---

### 4. Correção de Bugs — `/fix`

Encontrou bugs durante os testes? Liste-os separados por `|`.

**Agente 1 — Corretor:** move o plan para `docs/workflow/3-fixing/`, escreve um teste que reproduz cada bug *antes* de corrigi-lo (test-first), corrige o bug e confirma que o teste passa.

**Agente 2 — Revisor:** executa os quality gates completos, documenta cada bug no plan (causa raiz, correção aplicada, teste criado) e atualiza o checklist de testes manuais.

```
/fix docs/workflow/2-testing/001-webhook-integrations.md O payload não é enviado quando a URL tem query params | A assinatura HMAC falha com caracteres UTF-8 no body
```

Após corrigir, volte para a etapa de testes. Repita o ciclo fix → testes até não haver mais bugs.

---

### 5. Conclusão — `/conclude`

Quando todos os testes passarem, conclua o ciclo.

O agente faz o bump de versão, move o plan para `docs/workflow/4-concluded/`, cria o commit com mensagem convencional e cria a tag de release.

```
/conclude docs/workflow/2-testing/001-webhook-integrations.md
```

---

## Estrutura de pastas

```
docs/workflow/
├── .counter          # controle sequencial de numeração dos plans
├── 1-backlog/        # plans aguardando implementação
├── 2-testing/        # plans implementados, aguardando testes
├── 3-fixing/         # plans com bugs em correção
└── 4-concluded/      # plans concluídos e entregues
```

Exemplos de planos foram criados nas pastas para que você possa ver como funcionaria num cenário real.

---

## CLAUDE.md e documentação do projeto

O workflow de agentes só funciona bem quando os agentes entendem o projeto em que estão trabalhando. Sem contexto, um agente vai tomar decisões genéricas — escolher um padrão diferente do que o projeto usa, recriar utilitários que já existem, ignorar regras de segurança específicas do domínio.

É aí que entram o `CLAUDE.md` e os arquivos de documentação em `docs/`.

### CLAUDE.md

O `CLAUDE.md` é lido automaticamente pelo Claude Code no início de toda conversa. É o lugar onde você define:

- **O que é o projeto** — contexto suficiente para o agente tomar decisões alinhadas.
- **Regras inegociáveis** — o que nunca pode acontecer, independente da tarefa.
- **Onde está a documentação** — ponteiros para os arquivos que o agente deve ler antes de implementar.
- **Convenções de resposta** — como você quer que o agente se comunique.

Um bom `CLAUDE.md` elimina a necessidade de repetir as mesmas instruções em toda conversa. O agente já chega sabendo as regras.

### docs/architecture.md, coding-standards.md, security.md

Esses arquivos são a memória técnica do projeto. Os agentes os leem antes de planejar e implementar qualquer coisa — é o que garante que o código novo seja consistente com o que já existe.

- **`docs/architecture.md`** — estrutura de pastas, responsabilidades de cada camada, decisões técnicas e seus motivos. Evita que o agente crie uma nova camada de abstração onde já existe uma.
- **`docs/coding-standards.md`** — convenções de nomenclatura, regras de TypeScript, padrões de teste, formato de commits. Garante consistência mesmo com múltiplos agentes trabalhando no mesmo projeto.
- **`docs/security.md`** — checklist de autenticação, autorização, validação de input, dados sensíveis. Um agente que lê este arquivo antes de criar um endpoint vai implementar as verificações corretas sem precisar ser lembrado.

### Por que isso importa

Quando você contrata um novo dev pro seu time, você joga ele pra codar sem dar contexto?

Semelhantemente ao que fazemos com as pessoas, onde fazemos um processo de onboarding explicando como os processos funcionam dentro do nosso projeto, assim fazemos também com os agentes de IA.

Agentes de IA não têm memória entre conversas. Sem documentação, cada sessão começa do zero — e o agente precisa inferir as regras a partir do código existente, o que é impreciso e inconsistente.

Com `CLAUDE.md` e documentação bem mantida, o contexto é explícito e durável. O agente que implementa a feature 50 toma as mesmas decisões que tomaria na feature 1 — e as mesmas que um humano novo no projeto tomaria depois de ler os docs.

**Documentação não é burocracia. É o que transforma agentes genéricos em colaboradores do seu projeto.**

---

## Por que esse workflow funciona?

**Agentes especializados.** Um arquiteto que planeja pensa diferente de um engenheiro que implementa, que pensa diferente de um revisor de qualidade. Dar a cada agente instruções voltadas à sua função gera resultados mais assertivos do que um agente genérico tentando fazer tudo.

**Sempre dois olhares.** Cada etapa tem um agente que executa e outro que revisa de forma independente. Isso captura erros, edge cases e oportunidades de melhoria que um único agente — ou uma única pessoa — tenderia a deixar passar.

**Rastreabilidade total.** Todo o histórico fica nos arquivos `.md`: o que foi planejado, como foi implementado, quais bugs foram encontrados, como foram corrigidos. Esses arquivos podem ser consultados e auditados por pessoas e por outros agentes em conversas futuras.

**Qualidade por padrão.** A implementação só é considerada concluída após passar pelos quality gates do projeto (testes automatizados, lint, type-check) e por revisão de segurança e edge cases. O checklist de testes manuais garante que o QA seja sistemático e reproduzível, não improvisado.

**Documentação como subproduto.** O plan não é burocracia — é o artefato central do processo. Ele nasce como especificação, evolui durante a implementação, acumula os bugs encontrados e termina como registro completo do que foi entregue e por quê.

## Melhorias e adaptações pra sua necessidade

O processo pode ser melhorado e personalizado de acordo com suas necessidades.

Os testes manuais, por exemplo, poderiam ser substituídos por testes E2E (playwright, Chrome Devl Tools MCP, etc.).