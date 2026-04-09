# Plan-002 — User Profile Settings Page

**Status:** Disponível para testes
**Versão:** v1.3.0
**Data:** 2026-04-07
**Branch:** feature/user-profile-settings

---

## Contexto e Problema

Usuários não tinham como atualizar seus dados pessoais (nome, foto de avatar, fuso horário, preferências de notificação) sem entrar em contato com o suporte. Isso gerava chamados desnecessários e frustração, especialmente quando usuários mudavam de empresa ou atualizavam seu email.

## Objetivo

Entregar uma página de configurações de perfil onde o usuário possa atualizar seus dados pessoais, trocar de senha, configurar preferências de notificação e excluir sua conta, de forma autônoma e segura.

## Requisitos Funcionais

1. Usuário pode atualizar nome de exibição, bio e fuso horário.
2. Usuário pode fazer upload de avatar (imagens JPEG/PNG, até 2MB).
3. Usuário pode trocar de senha informando a senha atual para confirmação.
4. Usuário pode configurar quais notificações receber por email (tarefas atribuídas, menções, resumo semanal).
5. Usuário pode solicitar exclusão de conta (soft delete com período de carência de 30 dias).
6. Alterações são salvas individualmente por seção (não um único botão "Salvar tudo").

## Requisitos Não-Funcionais

- Upload de avatar deve ser comprimido no cliente antes do envio (máx. 800x800px).
- Troca de senha deve redirecionar todas as sessões ativas para re-autenticação.
- Página deve ser acessível (WCAG 2.1 AA): labels em todos os campos, foco gerenciado.

## Abordagem Técnica

Página dividida em seções com formulários independentes. Avatar é comprimido no browser via `canvas` API antes do upload para o storage. Troca de senha invalida todos os tokens de sessão do usuário exceto o atual, forçando re-login nos outros dispositivos.

## Estrutura de Arquivos

### Novos arquivos
| Arquivo | Propósito |
|---------|-----------|
| `src/app/settings/profile/page.tsx` | Página principal de configurações |
| `src/app/settings/profile/avatar-upload.tsx` | Componente de upload e preview de avatar |
| `src/app/settings/profile/notification-prefs.tsx` | Seção de preferências de notificação |
| `src/api/user/profile.ts` | Endpoints de atualização de perfil |
| `src/api/user/change-password.ts` | Endpoint de troca de senha |
| `src/api/user/delete-account.ts` | Endpoint de solicitação de exclusão |

### Arquivos modificados
| Arquivo | O que muda |
|---------|-----------|
| `src/app/settings/layout.tsx` | Adicionar link "Perfil" no menu lateral de settings |
| `src/lib/auth/session.ts` | Adicionar função `invalidateOtherSessions(userId)` |
| `src/database/schema.ts` | Adicionar campos `bio`, `timezone`, `notification_prefs` em `users` |

### Arquivos removidos / código legado substituído
| Arquivo / trecho | Motivo da remoção |
|------------------|-------------------|
| `src/app/settings/account.tsx` | Conteúdo migrado para a nova página de perfil, mais granular |

## Especificação Técnica Detalhada

### PATCH /api/user/profile

```typescript
interface UpdateProfileRequest {
  displayName?: string;  // 2-60 chars
  bio?: string;          // max 300 chars
  timezone?: string;     // IANA timezone string
}

interface UpdateProfileResponse {
  user: Pick<User, 'id' | 'displayName' | 'bio' | 'timezone' | 'avatarUrl'>;
}
```

### POST /api/user/change-password

```typescript
interface ChangePasswordRequest {
  currentPassword: string;
  newPassword: string;      // min 8 chars, 1 uppercase, 1 number
  confirmNewPassword: string;
}
```

**Behavior:**
- Verificar `currentPassword` contra o hash armazenado.
- Rejeitar com 400 se `newPassword !== confirmNewPassword`.
- Rejeitar com 400 se a nova senha for igual à atual.
- Após sucesso, chamar `invalidateOtherSessions(userId)`.

## Alterações de API / Endpoints

| Método | Path | Auth | Mudança |
|--------|------|------|---------|
| PATCH | `/api/user/profile` | usuário autenticado | Novo endpoint |
| POST | `/api/user/avatar` | usuário autenticado | Novo endpoint (multipart) |
| POST | `/api/user/change-password` | usuário autenticado | Novo endpoint |
| PATCH | `/api/user/notification-prefs` | usuário autenticado | Novo endpoint |
| POST | `/api/user/delete-account` | usuário autenticado | Novo endpoint |

## Modelo de Dados

```sql
ALTER TABLE users
  ADD COLUMN bio TEXT,
  ADD COLUMN timezone TEXT NOT NULL DEFAULT 'UTC',
  ADD COLUMN notification_prefs JSONB NOT NULL DEFAULT '{"taskAssigned": true, "mentions": true, "weeklySummary": false}',
  ADD COLUMN delete_requested_at TIMESTAMPTZ;
```

## Segurança

- Todos os endpoints verificam autenticação antes de qualquer lógica.
- Usuário só pode modificar os próprios dados (verificar `userId` do token === `userId` do recurso).
- Upload de avatar: validar MIME type no servidor (não confiar no Content-Type do cliente), verificar dimensões máximas, escanear com antivírus se disponível no ambiente.
- Logs de troca de senha incluem IP e timestamp, mas nunca a senha em si.

## Edge Cases

1. Upload de avatar com arquivo que tem extensão `.jpg` mas é na verdade um executável — validar pelo magic bytes no servidor.
2. Timezone inválida enviada — validar contra a lista IANA e rejeitar com 400.
3. Usuário tenta trocar senha mas está autenticado via OAuth (sem senha local) — retornar 400 com mensagem explicativa.
4. Usuário solicita exclusão e tenta logar novamente antes dos 30 dias — permitir login, mostrar banner de conta em processo de exclusão com opção de cancelar.
5. Dois requests simultâneos de atualização de perfil — última escrita vence (comportamento padrão do DB, aceitável para dados pessoais).

## Cobertura de Testes

| Cenário | Tipo | Arquivo sugerido |
|---------|------|-----------------|
| Atualização de nome e bio | unit | `profile.service.test.ts` |
| Troca de senha com senha incorreta | unit | `change-password.test.ts` |
| Invalidar sessões após troca de senha | unit | `session.test.ts` |
| Validação de MIME type no avatar | unit | `avatar-upload.test.ts` |
| Fluxo completo de atualização de perfil | integration | `profile.integration.test.ts` |

## Critérios de Aceitação

- [ ] Usuário consegue atualizar nome, bio e fuso horário.
- [ ] Upload de avatar funciona com JPEG e PNG, rejeita outros formatos.
- [ ] Troca de senha exige a senha atual correta.
- [ ] Após troca de senha, sessões em outros dispositivos são invalidadas.
- [ ] Preferências de notificação são salvas e persistidas entre sessões.
- [ ] Solicitação de exclusão de conta exibe confirmação antes de processar.

---

## Checklist de Testes Manuais

**Pré-condição:** Estar logado com uma conta de usuário padrão. Acessar **Configurações > Perfil**.

### Dados pessoais

1. Altere o nome de exibição para um novo nome e clique em **Salvar**. Recarregue a página — o novo nome deve aparecer.
2. Preencha o campo **Bio** com um texto de até 300 caracteres e salve. Verifique que o texto persiste após recarregar.
3. Tente salvar uma bio com mais de 300 caracteres — deve aparecer um erro indicando o limite.
4. Altere o fuso horário para um diferente do atual e salve. Verifique que datas na plataforma passam a refletir o novo fuso.

### Avatar

5. Clique em **Alterar foto** e selecione uma imagem JPEG. O preview deve aparecer antes de confirmar.
6. Confirme o upload — a nova foto deve aparecer no header da página e no menu do usuário.
7. Tente enviar um arquivo `.pdf` — deve aparecer mensagem de erro informando que apenas JPEG e PNG são aceitos.
8. Tente enviar uma imagem com mais de 2MB — deve aparecer mensagem de erro sobre o tamanho máximo.

### Troca de senha

9. Acesse a seção **Segurança**. Preencha a senha atual corretamente, defina uma nova senha e confirme. Clique em **Alterar senha** — deve aparecer mensagem de sucesso.
10. Abra uma aba anônima e tente logar com a senha antiga — o login deve falhar. Tente com a nova senha — deve funcionar.
11. Tente alterar a senha informando a senha atual incorreta — deve aparecer erro "Senha atual incorreta".
12. Tente definir uma nova senha igual à senha atual — deve aparecer erro pedindo uma senha diferente.

### Preferências de notificação

13. Desative a opção **Tarefas atribuídas a mim** e salve. Peça para outro usuário te atribuir uma tarefa — você não deve receber o email.
14. Reative a opção e verifique que o email volta a ser enviado.

### Exclusão de conta

15. Clique em **Excluir minha conta**. Deve aparecer um diálogo pedindo confirmação — confirme. Deve aparecer mensagem informando o período de carência de 30 dias.
16. Tente logar novamente — o login deve funcionar e um banner informando sobre a exclusão pendente deve aparecer, com a opção de cancelar.
17. Clique em **Cancelar exclusão** no banner — o banner deve desaparecer e a conta deve voltar ao estado normal.
