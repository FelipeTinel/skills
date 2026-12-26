# Catálogo de Decisões Arquiteturais (Referência Anti-Engessamento)

Use este catálogo durante a Fase 1 (Entrevista) e na elaboração dos ADRs em `02-architecture-and-security.md` para apresentar opções reais, equilibradas e proporcionais ao porte do MVP.

---

## 1. Porte do MVP (*Right-Sizing*)

| Perfil | Quando aplicar | Disciplina de Escopo |
|---|---|---|
| **Enxuto / Solo** | Validação rápida, ferramenta interna, protótipo funcional, equipe de 1–2 pessoas | Prefira monolito full-stack ou BaaS, menos serviços gerenciados, auth pronta ou sessão simples, zero infraestrutura extra (sem filas/cache se não forem estritamente necessários). |
| **Produto Comercial v1** | SaaS B2B/B2C, marketplace, app com cobrança ou usuários externos reais | Separação limpa de domínio, multi-tenancy bem isolado (se B2B), observabilidade e backup desde o dia 1, webhooks idempotentes, testes P0 de segurança/negócio. |
| **Multiplataforma / Regulado** | Web + Mobile/Desktop (agora ou v2 próxima) ou dados sensíveis/compliance | API versionada desde a v1, auth compatível com clientes nativos, pacotes compartilhados de contratos/tipos, auditoria rigorosa de privacidade e segurança. |

---

## 2. Estilo Arquitetural e Rendering

| Abordagem | Quando escolher | Trade-offs Principais |
|---|---|---|
| **Monolito Full-Stack com SSR / Server Actions** *(Next.js, Nuxt, SvelteKit, Remix, Rails, Django, Laravel)* | Maioria dos MVPs Web; exige SEO/páginas públicas; velocidade máxima de entrega com 1 repo e 1 deploy | Menor latência inicial e menos boilerplate de CORS/proxy; exige cuidado para não misturar lógica de negócio pesada dentro de componentes de UI (manter camada de serviços/casos de uso). |
| **SPA + API Separada** *(Vite/React/Vue + REST / tRPC / GraphQL)* | App altamente interativo (editor, dashboard complexo, canvas), equipe separada front/back, ou API já planejada para múltiplos clientes | Desacoplamento limpo e API reutilizável; exige definir estratégia de CORS/cookies/proxy e não resolve SEO nativamente sem camada extra. |
| **BFF (*Backend for Frontend*) / Edge** | Múltiplas fontes/serviços externos ou mistura de Web + Mobile com payloads distintos | Protege segredos e adapta payloads por cliente; adiciona uma camada extra de deploy/manutenção. |
| **API-First / Headless** | Produto é uma API, CLI ou backend para integrações/parceiros | Contratos estáveis (OpenAPI/JSON Schema), versionamento explícito e documentação interativa viram prioridade máxima. |

---

## 3. Multiplataforma e Otimização Cross-Device

### Nível 1 — Web Multi-dispositivo (Padrão para todo MVP Web)
- **Responsividade estrutural:** definir explicitamente breakpoints, navegação adaptativa (ex.: sidebar no desktop → bottom bar/drawer no mobile), alvos de toque (mín. 44×44px) e comportamento de tabelas/formulários densos em telas estreitas.
- **Cross-browser & Mobile Web:** tratar particularidades do Safari/iOS (`100dvh` em vez de `100vh`, `safe-area-inset-*`, ITP/restrições de cookies *third-party*, comportamento de teclado virtual em inputs).
- **Performance percebida & real:** metas de Core Web Vitals (LCP, INP, CLS), *code splitting* por rota, imagens otimizadas (`webp`/`avif`, `srcset`, dimensões explícitas), carregamento de fontes sem *layout shift*, estados *skeleton* e *optimistic UI* onde seguro.
- **PWA (opcional):** ativar *manifest* + estratégia conservadora de *service worker* apenas se instalação na tela inicial ou leitura offline parcial agregar valor real.

### Nível 2 — Multiplataforma Real (Web + Mobile Nativo/Híbrido + Desktop)
- **Estratégia de cliente:**
  - *PWA / Web Wrapper (Capacitor / Tauri):* máximo reuso de UI quando recursos nativos são leves.
  - *Cross-platform nativo (React Native / Expo, Flutter):* melhor UX mobile, gestos, offline robusto e acesso a APIs nativas.
- **Compartilhamento de código:** monorepo com pacote `packages/shared` (schemas de validação Zod/TypeBox, tipos de domínio, contratos de API, utilitários puros) evitando duplicar regras entre plataformas.
- **Impacto obrigatório em Auth & API:**
  - Cookies `HttpOnly` *same-origin* atendem bem Web, mas clientes nativos/desktop precisam de **Bearer tokens em Keychain/Keystore + Refresh rotativo** ou **OAuth2 PKCE com Deep Links**. Se Mobile estiver previsto para v2, desenhe a camada de auth/API para suportar ambos os transportes sem quebrar o core.
  - **Versionamento de API (`/v1`) e compatibilidade retroativa:** clientes mobile demoram semanas para atualizar — nunca remova campos ou mude contratos sem depreciação.
  - Definir estratégia de **cache local / sincronização offline** e **push notifications** apenas se exigidos pelos `RF-XX`.

---

## 4. Autenticação e Sessão (5 Caminhos Reais)

| Modelo | Melhor para | Prós | Pontos de Atenção |
|---|---|---|---|
| **1. Auth Gerenciada / IdP** *(Clerk, Supabase Auth, Auth0, Cognito, Firebase Auth)* | Maioria dos MVPs comerciais que precisam de velocidade e segurança madura (OAuth, MFA, reset, convites) | Elimina meses de risco em auth, e-mail de verificação e MFA prontos | Limites de MAU no free-tier, custo em escala, *vendor lock-in* e sincronização de usuário com o banco local (via webhook/lazy sync). |
| **2. Sessão Server-Side Opaca em Cookie `HttpOnly`** *(DB/Redis; Better Auth, Lucia, Django/Rails/Laravel sessions)* | Monolitos Full-Stack SSR e apps Web *same-origin* | Simples, revogação instantânea, sem dor de cabeça com JWT/rotação no cliente | Exige lookup por request (leve em Postgres/Redis) e proteção CSRF explícita (`SameSite=Lax` + checagem de `Origin`/token). |
| **3. Access JWT Curto + Refresh Opaco Rotativo (`HttpOnly` ou Secure Storage)** | SPA + API desacoplada, múltiplos clientes (Web + Mobile + Desktop), arquitetura distribuída | Permite clientes nativos e verificação *stateless* do Access Token | Mais complexo: exige rotação com *Reuse Detection*, *single-flight refresh* no cliente e cuidados com armazenamento (memória na Web, Keychain no Mobile). |
| **4. Passwordless (OAuth2 / Social Login / Magic Link / Passkeys)** | Apps B2C ou B2B modernos que querem evitar gestão de senhas | Zero armazenamento/vazamento de senhas, menor atrito no cadastro | Depende de provedor de e-mail confiável (Magic Link) ou provedores OAuth; exige plano de vinculação/recuperação de contas. |
| **5. API Keys / Service Tokens** | Produtos API-first, webhooks, automações B2B | Simples para integração máquina-a-máquina | Prefixos identificáveis, armazenamento apenas em hash (SHA-256), escopos mínimos e rotação sem downtime. |

---

## 5. Autorização e Tenancy

- **Single-user / Ownership:** cada registro pertence a `user_id`; toda query filtra explicitamente por dono.
- **RBAC simples:** papéis bem definidos (`admin`, `editor`, `viewer`) verificados em *guards* no servidor.
- **Multi-tenant B2B (`organizations` / `workspaces` + `memberships`):**
  - Isolamento lógico obrigatório por `tenant_id` em toda entidade de negócio (preferencialmente reforçado por RLS no banco ou camada de repositório com contexto obrigatório de tenant).
  - Papéis por tenant (um usuário pode ser `owner` na Org A e `viewer` na Org B).
- **ABAC / Regras contextuais:** permissões baseadas em estado do recurso (ex.: "só edita rascunho", "só aprova abaixo de R$ X").
- **Acesso público / compartilhado:** tokens de alta entropia, escopo estritamente *read-only*, expiração opcional e projeção explícita de campos (nunca expor PII interna).

---

## 6. Persistência, Busca e Cache

- **Banco Principal:**
  - *SQL Relacional (PostgreSQL, SQLite/LibSQL, MySQL):* padrão recomendado para a vasta maioria dos MVPs (transações ACID, integridade referencial, flexibilidade com JSONB).
  - *NoSQL / Document (Firestore, MongoDB, DynamoDB):* escolher quando o modelo for genuinamente hierárquico/esquema livre ou acoplado a ecossistema BaaS já decidido.
- **Busca e Paginação:**
  - Comece com **paginação por cursor** (listas infinitas/feeds) ou *offset* com teto seguro (tabelas administrativas) e busca nativa do banco (Postgres Full-Text Search / `pg_trgm`). Só introduza Meilisearch/Algolia/Elasticsearch quando houver requisito claro que o banco não atenda.
- **Cache / KV (Redis/Upstash):**
  - **Não adicione por padrão no MVP.** Justifique apenas se houver necessidade comprovada (sessões de alto tráfego, rate limiting distribuído em múltiplas instâncias, filas, ou leitura muito cara com alta repetição).

---

## 7. Módulos Condicionais (Ativar Apenas Quando o Produto Precisar)

| Módulo | Opções e Critério de Escolha |
|---|---|
| **Arquivos & Mídia** | *Pequenos/simples (<5MB, baixo volume):* upload validado via backend para Object Storage.<br>*Médios/grandes ou backend serverless:* **Presigned URLs** diretas do cliente para Object Storage + confirmação no backend.<br>*Versionamento/cota crítica:* adicionar hash/deduplicação (CAS) e GC de órfãos — **nunca** por padrão.<br>*Imagens públicas:* CDN + redimensionamento/conversão automática. |
| **Assincronismo & Jobs** | *Operações <2s:* manter síncrono.<br>*E-mails em lote, PDFs, IA, webhooks, limpeza:* fila/worker gerenciado (BullMQ/Redis, pg-boss/Postgres, QStash, SQS, Inngest/Trigger.dev) com retries exponenciais e *dead-letter*. |
| **Tempo Real** | *Atualizações esporádicas:* revalidação sob foco ou *polling* curto.<br>*Fluxo unidirecional servidor → cliente (notificações, streaming de IA, progresso):* **SSE** (mais simples, funciona bem sobre HTTP padrão).<br>*Colaboração bidirecional de baixa latência (chat intenso, cursores, jogos):* **WebSockets** (gerenciado ou dedicado). |
| **Pagamentos & Billing** | Prefira **Checkout hospedado / Customer Portal** (Stripe, Mercado Pago, Paddle, Lemon Squeezy) no MVP para evitar escopo PCI; reconcilie estado de assinatura/pedido via **webhooks idempotentes** (nunca confie apenas no redirect de sucesso do cliente). |
| **E-mail Transacional** | Provedores com API HTTP (Resend, Postmark, SES, Brevo) com SPF/DKIM/DMARC configurados. Só use fluxos sem e-mail (ex.: convite/reset manual) se houver restrição estrita de orçamento `$0` sem domínio. |
| **IA / LLMs** | Streaming (SSE) para UX responsiva, saída estruturada validada por schema, timeouts/fallbacks, registro de consumo de tokens e limites (*spend caps*) por usuário/tenant. |

---

## 8. Perfis de Orçamento e Topologia de Deploy

| Faixa | Estratégia Típica | Cuidados Obrigatórios |
|---|---|---|
| **`$0` / Free-Tier** | PaaS/Edge gratuito + DB serverless gratuito + Object Storage free-tier | Verificar exigência de cartão, limites de egress/storage/horas ativas, *cold starts* / *scale-to-zero* e ausência de processos em background contínuos. |
| **Low-cost (`$5–$50/mês`)** | VPS com Docker/Coolify/Kamal ou PaaS gerenciado (Fly.io, Railway, Render, Vercel/Cloudflare) + DB gerenciado + e-mail transacional | Melhor relação custo-benefício para MVP real: elimina *cold starts*, libera cron/workers e permite backups automáticos reais. |
| **Cloud / Escala / Corporativo** | AWS / GCP / Azure com IaC, VPC, secrets manager, observabilidade centralizada | Atenção para não replicar complexidade de microserviços num MVP; comece com monolito modular em container/PaaS gerenciado da própria cloud. |
