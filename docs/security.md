# Security

Diretrizes de segurança que todo o código do projeto deve seguir. Agentes que implementam features devem ler este documento antes de tocar em qualquer código.

---

## Princípios fundamentais

- **Confie zero.** Valide toda entrada externa, independente da origem: usuário, webhook, serviço interno, variável de ambiente.
- **Mínimo privilégio.** Cada componente, usuário e serviço acessa apenas o que precisa para funcionar.
- **Defesa em profundidade.** Não dependa de uma única camada de proteção. Autenticação, autorização e validação de input são três controles independentes.
- **Segredo é segredo.** Nenhuma informação sensível em logs, respostas de API, frontend ou repositório.

---

## Autenticação

- Todo route handler que acessa dados de usuário deve começar com `await requireAuth()`.
- Tokens JWT expiram em 24 horas. Refresh tokens expiram em 30 dias.
- Após troca de senha, todas as sessões ativas do usuário devem ser invalidadas — exceto a sessão corrente.
- Tentativas de login com credenciais inválidas retornam sempre a mesma mensagem genérica ("email ou senha incorretos") — nunca revelar qual dos dois estava errado.
- Rate limit em endpoints de autenticação: máximo 10 tentativas por IP por minuto.

---

## Autorização

- Autenticação (quem é você) e autorização (o que você pode fazer) são verificações separadas.
- **Nunca confiar no ID enviado pelo cliente para acessar recursos.** Sempre derivar o `userId` do token da sessão, nunca de um parâmetro de query ou body.
- Verificar ownership antes de qualquer leitura ou escrita de recurso:

```typescript
// Ruim
const task = await db.task.findUnique({ where: { id: params.id } });

// Bom
const task = await db.task.findUnique({
  where: { id: params.id, project: { members: { some: { userId: session.userId } } } }
});
if (!task) return notFound(); // não revelar se o recurso existe para quem não tem acesso
```

- Roles: `user` acessa seus próprios recursos, `admin` acessa recursos do seu projeto, `owner` acessa tudo do projeto.

---

## Validação de input

- **Toda entrada externa é validada com schema Zod antes de qualquer uso.**
- "Entrada externa" inclui: body de requisição, query params, path params, headers, payloads de webhook, respostas de APIs externas.
- Nunca usar `req.body as SomeType` sem parse — TypeScript não valida em runtime.
- Strings recebem sanitização antes de qualquer uso em queries ou templates:
  - Tamanho máximo explícito
  - Sem caracteres de controle
  - Encoding correto (UTF-8)

```typescript
const CreateTaskSchema = z.object({
  title: z.string().min(1).max(200).trim(),
  description: z.string().max(10000).optional(),
  dueDate: z.string().datetime().optional(),
});
```

---

## Dados sensíveis

**O que nunca deve aparecer em logs, respostas de API ou no frontend:**
- Senhas ou hashes de senha
- Tokens de sessão ou API keys completos
- Dados de cartão de crédito (PAN, CVV, data de validade)
- Tokens de reset de senha
- Secrets de webhook
- Variáveis de ambiente com credentials

**Armazenamento:**
- Senhas: bcrypt com fator de custo mínimo 12.
- Secrets de webhook e API keys: hash bcrypt para verificação. Exibir o valor original apenas uma vez, na criação.
- Dados pessoais sensíveis: avaliar criptografia em repouso caso a regulação do projeto exija.

**Em logs:**
- Logar IDs de recursos, operações e erros — nunca o conteúdo sensível.
- Em caso de erro de autenticação, logar o IP e o timestamp — nunca a senha tentada.

---

## Cookies e sessões

Quando criar ou modificar cookies:

```typescript
cookies().set('session', token, {
  httpOnly: true,    // inacessível via JavaScript
  secure: true,      // somente HTTPS
  sameSite: 'strict', // proteção CSRF
  maxAge: 60 * 60 * 24, // 24 horas
  path: '/',
});
```

- Nunca armazenar dados sensíveis no cookie — apenas o token de sessão.
- CSRF não é um risco para APIs JSON com `Content-Type: application/json` + verificação de `Origin`, mas cookies de sessão precisam do atributo `SameSite`.

---

## APIs e endpoints

- **Todo endpoint que modifica estado requer autenticação**, mesmo que os dados pareçam não sensíveis.
- **Rate limiting** em operações custosas: uploads, emails, geração de relatórios, webhooks de teste.
- **CORS** configurado explicitamente — nunca `origin: '*'` em produção.
- **Respostas de erro** não revelam detalhes internos (stack trace, nome de tabela, query SQL):

```typescript
// Ruim
return NextResponse.json({ error: error.message }, { status: 500 });

// Bom
console.error('[tasks/create]', { userId, error });
return NextResponse.json({ error: 'Erro interno. Tente novamente.' }, { status: 500 });
```

---

## Uploads de arquivos

- Validar MIME type pelo conteúdo do arquivo (magic bytes), não pela extensão ou `Content-Type` do cliente.
- Tamanho máximo configurado no servidor (não confiar no cliente).
- Arquivos nunca são servidos diretamente pelo servidor da aplicação — usar URLs assinadas do storage (S3/R2).
- URLs assinadas têm expiração curta (máximo 24h para downloads, 15min para uploads).
- Nomes de arquivo originais não são usados no storage — gerar UUID como nome do objeto.

---

## SSRF (Server-Side Request Forgery)

Ao aceitar URLs fornecidas por usuários (ex: webhooks, integrações, imports):

- Bloquear IPs privados, loopback e link-local antes de fazer a requisição:
  - `127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
  - `169.254.0.0/16` (link-local)
  - `::1` (IPv6 loopback)
- Aceitar somente `https://` — nunca `http://`, `file://`, `ftp://` etc.
- Usar um HTTP client com timeout explícito (máximo 10s).

---

## Dependências

- Rodar `npm audit` (ou equivalente) nas dependências regularmente.
- Não instalar pacotes desnecessários — cada dependência é uma superfície de ataque.
- Fixar versões de dependências críticas (auth, criptografia, ORM) — evitar ranges amplos como `*` ou `^`.
- Variáveis de ambiente de terceiros (API keys, webhooks secrets) armazenadas apenas no `.env.local` (nunca commitadas) e no painel de variáveis do ambiente de deploy.

---

## Checklist de revisão de segurança

Antes de submeter qualquer PR que toque em autenticação, autorização, input de usuário ou dados sensíveis, verificar:

- [ ] Todos os novos endpoints verificam autenticação antes de qualquer lógica?
- [ ] Verificação de ownership/autorização está presente para todos os recursos acessados?
- [ ] Todos os inputs externos são validados com schema Zod?
- [ ] Nenhum dado sensível é logado ou retornado em respostas de erro?
- [ ] Novos cookies têm `httpOnly`, `secure` e `sameSite` configurados?
- [ ] URLs fornecidas por usuários passam pela verificação anti-SSRF?
- [ ] Uploads de arquivo validam MIME type pelo conteúdo?
- [ ] Secrets e API keys não estão hardcoded ou no repositório?
