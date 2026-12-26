# Baseline Universal de Segurança Web para MVPs

Use esta referência na Rodada 4 (Entrevista) e na Seção de Segurança de `02-architecture-and-security.md`.
**Regra:** inclua sempre o **Núcleo Obrigatório** (adaptado à stack escolhida) e adicione **apenas os Módulos Condicionais** correspondentes aos recursos presentes no MVP.

---

## 1. Núcleo Obrigatório (Todo MVP Web Real)

| Vetor / Controle | Padrão Mínimo de Produção na v1 |
|---|---|
| **Transporte & Headers HTTP** | HTTPS obrigatório (HSTS em produção), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options` / `frame-ancestors`, **CSP** (Content Security Policy) adequada à stack e **CORS restrito** às origens exatas (nunca `*` com credenciais). |
| **Validação de Entrada & *Mass Assignment*** | Toda entrada externa (body, query, params, headers, webhooks) validada na borda por schema estrito (Zod, Pydantic, Valibot, etc.). Projeção/allowlist explícita na escrita ao banco — nunca repassar payload bruto para `update`/`create`. |
| **Injection (SQL / NoSQL / Command / Template)** | Queries parametrizadas/ORM sem concatenação de strings; evitar `eval`/shell com entrada do usuário; sanitizar conteúdo HTML rico com allowlist (ex.: DOMPurify) se o app aceitar Markdown/HTML. |
| **Autorização Server-Side (BOLA/IDOR & BFLA)** | Política *default-deny*: toda rota/action protegida exige autenticação + verificação explícita de **ownership, papel (RBAC) ou `tenant_id`** no servidor antes de ler, modificar ou gerar URLs/recursos. Nunca confiar em `user_id`/`tenant_id`/`role` enviados pelo cliente. |
| **Isolamento Multi-Tenant** *(se B2B/Org)* | Todo recurso escopado por `tenant_id` derivado da sessão/membership validada; preferência por RLS no banco ou repositório que exija contexto de tenant; testes P0 tentando acesso *cross-tenant*. |
| **XSS (Cross-Site Scripting)** | Escape padrão do framework (evitar `dangerouslySetInnerHTML`/`v-html` sem sanitização); tokens de longa duração fora de `localStorage`/`sessionStorage`; CSP reduzindo impacto de scripts injetados. |
| **CSRF (Cross-Site Request Forgery)** | **Adaptado ao modelo de sessão:** se usar cookies para autenticar mutações, exigir `SameSite=Lax` (ou `Strict`), checagem de `Origin`/`Referer` e/ou token CSRF (ou `Authorization: Bearer` em rotas de API sem cookie). |
| **Anti-Abuso & Rate Limiting** | Limite de taxa em endpoints sensíveis (login, cadastro, recuperação de conta, envio de e-mail, chamadas caras de IA/API), proporcional à infra (em memória/DB, borda/WAF ou Redis). |
| **Segredos & Supply Chain** | Zero segredos em código ou histórico Git; variáveis validadas no startup da aplicação; `.env.example` documentado; lockfile commitado e auditoria periódica de dependências críticas. |
| **Logs Sanitizados & Privacidade (LGPD)** | Logs estruturados (request ID, rota, status, latência, `user_id`), **nunca** registrando senhas, tokens, cookies, chaves de API, URLs assinadas ou PII sensível. Coletar apenas dados mínimos necessários e prever exclusão/anonimização de conta quando aplicável. |

---

## 2. Módulos Condicionais (Incluir Apenas se o MVP Tiver o Recurso)

### A. Gestão Própria de Senhas *(apenas se NÃO delegar a IdP/OAuth)*
- **Hashing:** Argon2id (preferencial) ou scrypt/bcrypt com custo adequado; normalização consistente de e-mail (*trim + lowercase*).
- **Política de senha (NIST):** mínimo de 10–12 caracteres, sem regras arbitrárias que reduzam entropia; bloquear senhas triviais/vazadas se viável.
- **Brute-force & Enumeração:** *backoff*/lockout progressivo por conta + rate limit por IP; mensagens de erro genéricas no login/reset e comparação em tempo constante (incluindo hash *dummy* quando o usuário não existe).
- **Reset de senha:** token aleatório de alta entropia (≥128–256 bits) armazenado apenas em hash (SHA-256), TTL curto (15–60 min), uso único e **revogação imediata de todas as sessões ativas** ao trocar a senha.

### B. Sessão com Access JWT + Refresh Token
- **Validação de JWT:** algoritmo explícito (`EdDSA`, `RS256` ou `HS256` com segredo forte — nunca aceitar `alg: none`), validação obrigatória de `exp`, `iss` e `aud`; Access Token com TTL curto (5–15 min).
- **Refresh Token:** token opaco aleatório armazenado apenas em hash no banco, com **rotação a cada uso** e ***Reuse Detection*** (revogar toda a família de sessão em caso de reapresentação de token já usado).
- **Armazenamento seguro:** na Web, Refresh em Cookie `HttpOnly; Secure; SameSite=Lax; Path=/...` e Access em memória (ou BFF); em Mobile/Desktop, Keychain/Keystore nativo.

### C. OAuth2 / OIDC / Auth Gerenciada (IdP)
- Usar **Authorization Code Flow com PKCE** + validação estrita de `state` e `nonce` (OIDC).
- Validar assinatura de tokens via **JWKS** oficial do provedor (com cache/rotação de chaves) e nunca aceitar `sub`/`email` sem validar `email_verified` antes de vincular contas existentes (*account takeover* por pré-cadastro).
- Se sincronizar usuários via webhook do IdP, exigir verificação criptográfica da assinatura do webhook.

### D. Multiplataforma / Clientes Nativos (Mobile / Desktop)
- Nunca embutir segredos privilegiados (chaves privadas de API/admin) no bundle do app — tudo que exige segredo passa pelo backend/BFF.
- Validar **Deep Links / Redirect URIs** contra allowlist exata (Universal Links / App Links) para impedir interceptação de código OAuth.
- Armazenar tokens apenas em cofres do SO (*iOS Keychain*, *Android Keystore / EncryptedSharedPreferences*, *OS Keyring*).

### E. Upload de Arquivos e Armazenamento Binário
- Allowlist de tipos MIME **e** verificação de *magic bytes* / cabeçalho real do arquivo (nunca confiar apenas na extensão).
- Limite rígido de tamanho tanto na borda/upload quanto na validação do servidor (ex.: `Content-Length` assinado ou verificação `HEAD` no Object Storage).
- **Prevenção de Stored XSS:** servir arquivos enviados por usuários a partir de **domínio isolado** ou com `Content-Disposition: attachment` e `X-Content-Type-Options: nosniff` (especialmente SVG, HTML, PDF).
- Bucket privado por padrão para conteúdo não público (acesso via URL assinada de curta duração) e política de limpeza de uploads órfãos/pendentes.

### F. Webhooks e Integrações Externas
- **Webhooks recebidos:** validar assinatura criptográfica (HMAC com comparação *constant-time*), checar janela de timestamp (*anti-replay*) e garantir **idempotência** por `event_id` único persistido no banco.
- **Proteção contra SSRF** *(sempre que o app fizer requisições HTTP para URLs fornecidas por usuários, ex.: preview de links, webhooks de saída, importadores):* bloquear IPs privados/loopback/link-local/metadata (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, `::1`, etc.) após resolução DNS, restringir protocolos a `https://` e aplicar timeout + limite de tamanho de resposta.

### G. Pagamentos e Dados Financeiros
- Nunca coletar, trafegar ou armazenar dados brutos de cartão (delegar via Checkout hospedado ou elementos tokenizados do provedor para minimizar escopo PCI-DSS).
- Preços, descontos, impostos e elegibilidade de planos são **sempre calculados no servidor** a partir do catálogo interno — nunca aceitar valor/plano vindo do cliente.
- Reconciliação de estado financeiro baseada em webhooks assinados + chaves de idempotência + registro de auditoria imutável.

### H. Recursos com IA / LLMs
- Tratar toda saída de LLM como **entrada não confiável** (validar JSON/schema e sanitizar antes de renderizar ou executar qualquer ação).
- Isolar prompts de sistema de dados do usuário/documentos externos (*prompt injection*): nunca permitir que texto recuperado acione ferramentas privilegiadas sem confirmação ou checagem de permissão do usuário autenticado.
- Aplicar **quotas / *spend caps*** por usuário/tenant, timeouts e proteção contra abuso de tokens.
