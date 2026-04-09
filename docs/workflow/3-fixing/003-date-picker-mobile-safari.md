# Plan-003 — Bug Fix: Date Picker Broken on Mobile Safari

**Status:** Em correção
**Data:** 2026-04-08
**Versão:** v1.3.1

---

## Contexto

Bugs identificados durante testes manuais da Plan-002 (User Profile Settings) e reportados
adicionalmente por usuários em produção via canal de suporte.

## Bugs Reportados

1. **Date picker não abre no Safari mobile (iOS 16+):** Ao clicar no campo de data de prazo em qualquer tarefa no iPhone, o seletor de data não abre. O campo fica com foco, mas nada acontece. Em outros navegadores (Chrome, Firefox, Safari desktop) funciona normalmente.

2. **Fuso horário não aplicado nas datas exibidas:** Após o usuário configurar um fuso horário diferente de UTC nas configurações de perfil (Plan-002), as datas de criação e prazo das tarefas continuam sendo exibidas no fuso UTC, ignorando a preferência do usuário.

---

## Bugs Encontrados

### Bug 1 — Date picker não abre no Mobile Safari (iOS 16+)

**Descrição:** Ao tocar no campo de data em dispositivos iOS, o seletor nativo não é acionado.

**Causa raiz:** O componente `DatePicker` usa `e.preventDefault()` no handler de `onFocus`, o que bloqueia o comportamento nativo do Safari iOS. O Safari mobile exige que o input nativo seja acionado pelo evento de touch sem preventDefault para abrir o teclado/seletor nativo.

**Correção aplicada:** Removido o `e.preventDefault()` do handler de `onFocus` em `src/components/ui/date-picker.tsx`. Adicionada lógica de detecção de iOS para usar `<input type="date">` nativo como fallback quando `window.navigator.userAgent` indica Safari mobile, ao invés do componente customizado baseado em `div`.

**Teste criado:** `src/components/ui/__tests__/date-picker.test.tsx`

---

### Bug 2 — Fuso horário do usuário ignorado na exibição de datas

**Descrição:** Datas de criação e prazo das tarefas são sempre exibidas em UTC, independentemente do fuso configurado no perfil do usuário.

**Causa raiz:** A função utilitária `formatDate()` em `src/lib/utils/date.ts` usava `new Date().toLocaleString()` sem passar o timezone como opção. A preferência de fuso horário do usuário estava sendo salva no banco mas não era passada para a função de formatação. O contexto de usuário (`UserContext`) não expunha o campo `timezone`.

**Correção aplicada:**
- `src/lib/utils/date.ts`: `formatDate(date, timezone?)` agora aceita timezone como segundo argumento e o passa para `Intl.DateTimeFormat`.
- `src/context/user-context.tsx`: Adicionado `timezone` ao objeto de contexto.
- `src/components/tasks/task-card.tsx` e `src/components/tasks/task-detail.tsx`: Atualizados para ler `timezone` do contexto e passar para `formatDate`.

**Teste criado:** `src/lib/utils/__tests__/date.test.ts`

---

## Checklist de Testes Manuais

**Pré-condição:** Ter acesso a um iPhone com iOS 16 ou superior e ao Safari mobile.

### Bug 1 — Date picker no Safari iOS

1. Abra a aplicação no Safari do iPhone. Acesse qualquer tarefa e toque no campo de **Data de Prazo**.
2. O seletor de data nativo do iOS deve abrir imediatamente ao toque.
3. Selecione uma data — a data deve aparecer corretamente no campo após confirmar.
4. Repita os passos acima no Chrome para iPhone e no Safari do desktop — deve funcionar igualmente.

### Bug 2 — Fuso horário nas datas

**Pré-condição:** Nas configurações de perfil, altere o fuso horário para **America/New_York (UTC-5)** e salve.

5. Acesse a lista de tarefas. As datas de criação e prazo das tarefas devem estar no fuso **America/New_York**, não em UTC.
6. Crie uma nova tarefa com prazo para amanhã às 09:00. Verifique que a data exibida na lista e no detalhe da tarefa corresponde ao horário em New York.
7. Troque o fuso horário para **Asia/Tokyo (UTC+9)** nas configurações. Volte para a lista de tarefas — as mesmas datas devem agora ser exibidas no fuso de Tóquio.
8. Troque de volta para **UTC** — as datas devem retornar ao horário UTC.
