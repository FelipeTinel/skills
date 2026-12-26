# Blueprint do Pacote Modular de Plano (`docs/plan/`)

Ao gerar o plano na Fase 3, crie os **5 arquivos abaixo** dentro de `docs/plan/` (ou diretório solicitado pelo usuário).

## Regras de Preenchimento (Obrigatórias)
1. **Zero placeholders ou `TBD`:** toda decisão deve ser concreta e justificada.
2. **SSOT (Fonte Única de Verdade):** não copie tabelas, DDL ou requisitos entre arquivos. Cada detalhe vive em seu arquivo dono e é referenciado por ID (`ADR-01`, `RF-03`, `RNF-02`, `T1.2`).
3. **Poda ativa:** omita sub-blocos condicionais que não se aplicam ao projeto (ex.: se não houver upload, não crie seção de Object Storage; se for Nível 1 Web, não crie bloco de App Store/Keychain).
4. **Diagramas reais:** todo diagrama Mermaid (`flowchart`, `sequenceDiagram`, `erDiagram`) deve refletir a topologia e o domínio exatos deste produto.

---

## Arquivo 1: `docs/plan/00-index.md`

```markdown
# Plano de Implementação — <Nome do Produto>

> **Resumo Executivo:** <2–4 linhas: problema resolvido na v1, público-alvo, restrição de orçamento/prazo e como o design permite evolução sem reescrever o core.>

## Classificação do MVP
- **Porte:** `<Enxuto / Solo | Produto Comercial v1 | Multiplataforma / Regulado>`
- **Plataforma:** `<Nível 1: Web Multi-dispositivo (SEO: Sim/Não) | Nível 2: Web + Mobile/Desktop>`
- **Faixa de Orçamento:** `<$0 / Free-Tier | Low-cost ($5–$50/mês) | Cloud / Escala>`
- **Modo de Projeto:** `<Greenfield | Brownfield (repositório existente)>`

## Mapa de Leitura (Carregamento Seletivo para Agentes e Devs)

| Arquivo | Fonte Única de Verdade para... | Quando ler |
|---|---|---|
| [01-requirements-and-ux.md](./01-requirements-and-ux.md) | `RF-XX`, `RNF-XX`, *Non-Goals*, fluxos, telas/rotas, multiplataforma/UX | Antes de criar telas, fluxos ou validar critérios de aceitação |
| [02-architecture-and-security.md](./02-architecture-and-security.md) | `ADR-XX`, topologia, convenções de engenharia, auth, autorização e segurança | Antes de criar módulos, rotas protegidas, middleware ou setup |
| [03-data-contracts-and-integrations.md](./03-data-contracts-and-integrations.md) | Schema/ER, invariantes de dados, contratos de API/RPC/Webhooks e integrações | Antes de criar migrations, endpoints, clientes HTTP ou integrações |
| [04-execution-roadmap.md](./04-execution-roadmap.md) | Tarefas `Tx.y`, *Verification Gates*, deploy/custos, testes, operação e rastreabilidade | Em toda sessão de execução para escolher, validar e concluir a próxima tarefa |

## Protocolo de Execução para Agentes (Anti-Drift)
1. Leia este índice + a tarefa atual `Tx.y` em `04-execution-roadmap.md` + **apenas** os arquivos referenciados por ela.
2. Siga rigorosamente as **Convenções de Engenharia** em `02-architecture-and-security.md` (pastas, erros, validação, env vars).
3. Não implemente escopo listado em *Non-Goals* nem adiante tarefas de sprints futuras sem aprovação.
4. Só marque `[x]` na tarefa `Tx.y` após rodar e aprovar o **Verification Gate** especificado.
5. Qualquer mudança inevitável de contrato, schema ou ADR descoberta durante a implementação deve ser atualizada no arquivo dono e anotada no **Registro de Mudanças** abaixo.

## Registro de Mudanças (Change Log)
| Data | Referência | Mudança | Motivo |
|---|---|---|---|
| `<YYYY-MM-DD>` | `v1.0` | Plano inicial aprovado | Baseline do MVP |
```

---

## Arquivo 2: `docs/plan/01-requirements-and-ux.md`

```markdown
# 01 — Requisitos, Experiência e Multiplataforma

## 1. Requisitos Funcionais (`RF-01` a `RF-NN`)

Agrupe por domínio real do produto (ex.: Acesso/Contas, Fluxo Core, Gestão/Admin, Cobrança/Compartilhamento).

### A. <Domínio A>
| ID | Requisito Funcional | Critério de Aceitação Objetivo (Testável) |
|---|---|---|
| **RF-01** | **<Título>** | <Condição verificável de pronto> |

### B. <Domínio B>
| ID | Requisito Funcional | Critério de Aceitação Objetivo (Testável) |
|---|---|---|
| **RF-02** | **<Título>** | <Condição verificável de pronto> |

---

## 2. Requisitos Não-Funcionais (`RNF-01` a `RNF-NN`)

| ID | Categoria | Meta Mensurável na v1 | Como Validar |
|---|---|---|---|
| **RNF-01** | **Escala / Carga v1** | <ex.: até N usuários ativos / M req/min> | <Teste/monitoramento> |
| **RNF-02** | **Desempenho / CWV** | <ex.: p95 API < 300ms; LCP < 2.5s em 4G> | <Lighthouse / métrica> |
| **RNF-03** | **Multiplataforma / Responsividade** | <ex.: fluxos core operáveis em 360px–1440px, Chrome/Safari/Firefox> | <Teste viewport / device> |
| **RNF-04** | **Privacidade / Compliance** | <ex.: minimização PII, exclusão de conta, logs sanitizados> | <Checklist / teste> |
| **RNF-05** | **SEO / Acessibilidade** *(se aplicável)* | <ex.: páginas públicas SSR com meta tags; navegação por teclado/contraste AA> | <Audit / build> |

---

## 3. Fora do Escopo da v1 (*Non-Goals* Explícitos)
* <Item cortado 1 — motivo / fase futura prevista>
* <Item cortado 2>

---

## 4. Mapa de Telas, Rotas e Estados de UX

| Rota / View | Acesso | Propósito & Componentes Principais | `RF-XX` Cobertos |
|---|---|---|---|
| `<rota>` | `<Público / Autenticado / Papel>` | <O que faz e estados críticos (empty, loading, error)> | `RF-XX` |

---

## 5. Estratégia de Multiplataforma, Responsividade e Resiliência de UX

- **Layout e Navegação Adaptativa:** <breakpoints, padrão desktop vs. mobile, tabelas/formulários em tela pequena>.
- **Compatibilidade & Performance no Cliente:** <estratégia de bundle/imagens, Safari/iOS quirks, *optimistic UI*, tratamento de falhas de rede / *cold start* se aplicável>.
- *(Incluir apenas se Nível 2 Multiplataforma)* **Compartilhamento entre Plataformas:** <o que vive em `packages/shared`, estratégia mobile/desktop, offline/cache local e política de versionamento retrocompatível>.
```

---

## Arquivo 3: `docs/plan/02-architecture-and-security.md`

```markdown
# 02 — Arquitetura, Convenções de Engenharia e Segurança

## 1. Decisões Arquiteturais (ADRs)

| ID | Decisão | Alternativas Descartadas | Justificativa, Trade-offs e Impacto |
|---|---|---|---|
| **ADR-01** | **<Estilo arquitetural & rendering>** | <Alternativas> | <Justificativa objetiva ligada a SEO, equipe, multiplataforma> |
| **ADR-02** | **<Stack principal (front/back/runtime)>** | <Alternativas> | <Justificativa> |
| **ADR-03** | **<Persistência, busca e estado>** | <Alternativas> | <Justificativa> |
| **ADR-04** | **<Modelo de autenticação e sessão>** | <Alternativas> | <Justificativa + compatibilidade multiplataforma> |
| **ADR-05** | **<Autorização e tenancy>** | <Alternativas> | <Justificativa> |
| **ADR-06** | **<Integrações / Infra / Decisão específica do domínio>** | <Alternativas> | <Justificativa> |

---

## 2. Topologia do Sistema e Fluxos Críticos

### Topologia de Alto Nível
```mermaid
flowchart LR
    %% Desenhe SOMENTE os componentes reais deste projeto (ex.: Browser/Mobile, App Full-Stack ou SPA+API, DB, provedores externos usados).
```

### Fluxo Crítico Principal (<Nome do Fluxo Core do Produto>)
```mermaid
sequenceDiagram
    %% Desenhe o 1 ou 2 fluxos de maior risco/valor do produto (ex.: checkout + webhook, criação multi-tenant, pipeline assíncrono, auth).
```

---

## 3. Convenções de Engenharia (Contrato para Evitar *Drift*)

- **Estrutura de Diretórios:**
  ```text
  <árvore exata e enxuta do repositório ou monorepo>
  ```
- **Stack & Bibliotecas Pinadas:** <framework, ORM/query builder, validador de schema, lib de UI, test runner>.
- **Formato Padrão de Erro da API / Actions:**
  ```json
  { "error": { "code": "VALIDATION_ERROR", "message": "Mensagem legível", "details": [] } }
  ```
- **Migrations, Seeds & Variáveis de Ambiente:** <como criar/rodar migrations, convenção de nomes e lista exata de variáveis obrigatórias para `.env.example` (sem valores reais)>.

---

## 4. Identidade, Autorização e Tenancy

### 4.1 Modelo de Autenticação & Ciclo de Conta
- **Mecanismo escolhido (`ADR-04`):** <detalhes concretos: provedor/lib, transporte de sessão, TTLs, fluxo de login/logout/refresh/revogação — adaptado exatamente ao modelo escolhido>.
- **Onboarding & Recuperação:** <cadastro aberto/convite, verificação de e-mail, reset de senha ou fluxo OAuth/IdP compatível com o orçamento>.

### 4.2 Matriz de Autorização / Papéis
| Recurso / Ação | `<Anônimo>` | `<Usuário / Member>` | `<Admin / Owner>` | Regra de Isolamento / Ownership |
|---|---|---|---|---|
| `<Recurso X — Ler>` | Não | Sim (mesmo tenant/dono) | Sim | `WHERE tenant_id = ctx.tenantId` |

---

## 5. Matriz de Segurança do MVP (Núcleo + Módulos Aplicáveis)

Inclua todos os controles do Núcleo Obrigatório e apenas os módulos condicionais aplicáveis ao produto.

| Vetor / Controle | Mitigação Concreta na v1 | Onde é Aplicado / Validado |
|---|---|---|
| **Transporte, Headers & CORS** | <HSTS, CSP, `X-Content-Type-Options`, origens CORS exatas> | <Middleware / Config de borda> |
| **Validação, Injection & *Mass Assignment*** | <Validador de schema + allowlist + ORM parametrizado> | <Camada de entrada / DTOs> |
| **Autorização Server-Side (IDOR/BOLA/Tenant)** | <Guards obrigatórios + filtro de dono/tenant em toda query> | <Middleware + testes P0> |
| **XSS & CSRF** | <Proteções aderentes ao modelo de sessão escolhido> | <Cliente + Servidor> |
| **Rate Limiting & Anti-Abuso** | <Limites por rota sensível e mecanismo compatível com infra> | <Borda / Middleware> |
| **Segredos, Logs & Privacidade (LGPD)** | <Validação de env, redaction de logs, fluxo de exclusão> | <Logger / Startup / Conta> |
| **<Módulo Condicional 1 — ex.: Senhas / JWT / OAuth / Upload / Webhooks / SSRF / Pagamentos / IA>** | <Mitigação concreta> | <Componente / Teste> |
```

---

## Arquivo 4: `docs/plan/03-data-contracts-and-integrations.md`

```markdown
# 03 — Modelo de Dados, Contratos e Integrações

## 1. Modelo de Dados e Invariantes

```mermaid
erDiagram
    %% Entidades estritamente ligadas aos RF-XX (sem gordura)
```

### Definição das Entidades / Tabelas
Para cada tabela/coleção: listar campos, tipos, PK, FK, `UNIQUE`, `CHECK`, `NOT NULL` e índices críticos (incluindo índices compostos com `tenant_id` quando multi-tenant).

1. **`<entidade_1>`**
   - `<campos, tipos e constraints>`

### Invariantes Críticas & Concorrência
- <ex.: chaves de idempotência, transações atômicas, prevenção de *double-spend*/*race conditions*, regras de *soft-delete* vs. *hard-delete*>.

---

## 2. Contratos de Interface (API / RPC / Server Actions / Webhooks)

Defina prefixo/versão (ex.: `/api/v1` ou Server Actions), convenção de paginação/filtros e status codes (`400`, `401`, `403`, `404`, `409`, `422`, `429`).

### A. <Módulo / Domínio A>
- `<METHOD /rota ou Action>` *(guard: `<papel/regra>`)* — Input: `<schema resumido>` $\rightarrow$ Output: `<status + schema>` | Erros: `<codes>`

### B. <Módulo / Domínio B>
- `<METHOD /rota ou Action>` *(guard: `<papel/regra>`)* — Input: `<schema>` $\rightarrow$ Output: `<status + schema>`

---

## 3. Módulos Condicionais Ativos *(incluir SOMENTE os usados pelo MVP)*

- **Integrações Externas / E-mail / Pagamentos / IA:** provedor, payloads/webhooks recebidos, verificação de assinatura, idempotência, timeouts e *fallback*.
- **Armazenamento de Arquivos & Mídia:** provedor, fluxo de upload, limites de tamanho/MIME, estratégia de entrega e limpeza.
- **Processamento Assíncrono / Jobs / Tempo Real:** filas/cron, política de retries, *dead-letter* e reconexão SSE/WS.
```

---

## Arquivo 5: `docs/plan/04-execution-roadmap.md`

```markdown
# 04 — Roadmap Executável, Infraestrutura, Operação e Rastreabilidade

## 1. Fase 0 — Bootstrap e Spikes Técnicos

- [ ] **T0.1 — Setup do Repositório, DX Local e CI Básico**
  - **Escopo:** estrutura de pastas (`02`), `.env.example`, banco local, lint/typecheck/test runner.
  - **Verification Gate:** `<comando exato de build + test passando localmente>`.
- [ ] **T0.2 — Spike Técnico: `<Risco Alto a Validar>`** *(incluir apenas se houver risco real identificado na Rodada 5)*
  - **Objetivo:** provar viabilidade antes de construir o core.
  - **Verification Gate:** `<critério objetivo de Go / No-Go>`.

---

## 2. Sprints em Fatias Verticais (*Vertical Slices*)

Cada tarefa `Tx.y` deve caber em **1 sessão/PR**, listar arquivos esperados, `RF-XX` vinculados e 1 **Verification Gate** executável.

### Sprint 1 — <Foco da Fatia 1 (ex.: Fundações, Auth e 1º Fluxo Ponta-a-Ponta)>
- [ ] **T1.1 — `<Título objetivo>`** *(Depende de: `T0.1` | Cobre: `RF-XX`)*
  - **Arquivos/Módulos:** `<caminhos previstos>`
  - **Entregável:** `<o que deve funcionar>`
  - **Verification Gate:** `<comando de teste / smoke test objetivo>`
- [ ] **T1.2 — `<Título objetivo>`** *(Depende de: `T1.1` | Cobre: `RF-XX`)*
  - **Arquivos/Módulos:** `<caminhos previstos>`
  - **Entregável:** `<o que deve funcionar>`
  - **Verification Gate:** `<comando / verificação>`

### Sprint 2 — <Foco da Fatia 2>
- [ ] **T2.1 — `<Título objetivo>`** *(Depende de: `T1.x` | Cobre: `RF-XX`)*
  - **Arquivos/Módulos:** `<caminhos previstos>`
  - **Entregável:** `<o que deve funcionar>`
  - **Verification Gate:** `<comando / verificação>`

### Sprint N — <Hardening, Multiplataforma, Deploy e Operação>
- [ ] **TN.1 — `<Título objetivo>`** *(Cobre: `RNF-XX`, deploy, backup testado)*
  - **Verification Gate:** `<smoke test em produção + restore testado>`

---

## 3. Infraestrutura, Custos e Topologia de Deploy

| Camada | Serviço / Provedor | Plano & Limites Verificados (Cartão?) | Riscos & Mitigações |
|---|---|---|---|
| **App / Frontend / API** | `<Serviço>` | `<Cota verificada ou [Verificar antes do deploy]>` | `<Limites, cold start, env vars>` |
| **Banco de Dados** | `<Serviço>` | `<Cota verificada>` | `<Pooling, SSL, disco, backups>` |
| **<Serviços extras ativos>** | `<Serviço>` | `<Cota verificada>` | `<Egress, webhooks, quotas>` |

---

## 4. DX Local, Testes Críticos, Observabilidade e Backup

- **DX Local:** comandos exatos para subir banco, migrations, seeds e app localmente.
- **Matriz de Testes Automatizados:**

| Prioridade | Invariante / Fluxo | Tipo de Teste | Comando / Alvo |
|---|---|---|---|
| **P0** | Auth, Autorização (IDOR / *cross-tenant*) e Regras de Negócio Críticas | Integração / API | `<comando>` |
| **P0** | Fluxos transacionais / webhooks / idempotência *(se aplicável)* | Integração | `<comando>` |
| **P1** | Jornadas críticas de UI e responsividade (desktop + mobile) | E2E / Componente | `<comando>` |

- **Observabilidade:** `GET /healthz` (validando DB), logs estruturados sanitizados, rastreamento de erros.
- **Backup & Recuperação:** frequência, retenção e teste prático de restauração antes do lançamento.

---

## 5. Caminho de Evolução Futura (Sem Reescrever o Core)
1. **<Evolução 1>:** como acopla nos contratos/ADRs atuais.
2. **<Evolução 2>:** próximo passo natural pós-MVP.

---

## 6. Matriz de Rastreabilidade (Auditoria Obrigatória)

### Cobertura de Requisitos Funcionais (`RF-XX`)
> Todo `RF-XX` de `01-requirements-and-ux.md` deve aparecer abaixo sem células vazias.

| RF | Entidade / Campo (`03`) | Contrato (`03`) | Tela / Fluxo (`01`) | Tarefa (`04`) |
|---|---|---|---|---|
| **RF-01** | `<tabela.campo>` | `<rota / action>` | `<rota / view>` | `T1.1` |

### Cobertura de Requisitos Não-Funcionais (`RNF-XX`)
| RNF | ADR / Controle (`02`) | Tarefa / Validação (`04`) |
|---|---|---|
| **RNF-01** | `ADR-XX` / `<controle>` | `TN.1` / `<métrica>` |
```
