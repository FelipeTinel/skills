# Plano de Implementação — <Nome do Produto / Projeto>

> **Resumo executivo:** descreva em 2–4 linhas o objetivo da v1, o público-alvo, a restrição de custo/prazo e como o design permite evolução futura sem reescrever o core.

---

## 1. Decisões Arquiteturais (ADRs)

| ID | Decisão | Alternativas Descartadas | Justificativa, Trade-offs e Impacto |
|---|---|---|---|
| **ADR-01** | **<Decisão de arquitetura/core>** | <Alternativas> | <Por que foi escolhida, limites e impacto no resto do sistema> |
| **ADR-02** | **<Plataforma cliente>** | <Alternativas> | <Justificativa> |
| **ADR-03** | **<Estratégia de processamento/compute>** | <Alternativas> | <Justificativa> |
| **ADR-04** | **<Estratégia de dados e binários>** | <Alternativas> | <Justificativa> |
| **ADR-05** | **<Stack de backend e banco>** | <Alternativas> | <Justificativa> |
| **ADR-06** | **<Modelo de auth, cookies e proxy>** | <Alternativas> | <Justificativa> |

---

## 2. Requisitos Funcionais (RF-01 a RF-NN) e *Non-Goals*

### A. <Domínio / Módulo A — ex.: Acesso, Contas e Projetos>

| ID | Requisito Funcional | Critério de Aceitação Objetivo |
|---|---|---|
| **RF-01** | **<Título>** | <Condição verificável de pronto> |
| **RF-02** | **<Título>** | <Condição verificável de pronto> |

### B. <Domínio / Módulo B — ex.: Fluxo Principal>

| ID | Requisito Funcional | Critério de Aceitação Objetivo |
|---|---|---|
| **RF-03** | **<Título>** | <Condição verificável de pronto> |

### C. <Domínio / Módulo C — ex.: Armazenamento / Colaboração / Partilha>

| ID | Requisito Funcional | Critério de Aceitação Objetivo |
|---|---|---|
| **RF-04** | **<Título>** | <Condição verificável de pronto> |

### Fora do Escopo da v1 (*Non-Goals* Explícitos)

Para manter a entrega previsível, a v1 **não inclui**:
* <Item cortado 1 e fase futura prevista>
* <Item cortado 2>
* <Formato/integração não suportado na v1>

---

## 3. Arquitetura de Alto Nível e Fluxos Críticos

### Topologia do Sistema

```mermaid
flowchart LR
    subgraph Client["Cliente (Web / Desktop / Mobile)"]
        UI["UI / Estado\n(Access Token em memória)"]
        Worker["Processamento Local\n(Hash / Validação / Pré-processamento)"]
    end

    subgraph Edge["Borda / Proxy Same-Origin"]
        Proxy["Proxy /api/* -> Backend\n(Cookies First-Party)"]
    end

    subgraph Backend["Backend / API"]
        API["REST API + Auth + Autorização"]
        Signer["Serviços Auxiliares\n(ex.: Presigned URLs / Filas)"]
    end

    subgraph Storage["Persistência e Armazenamento"]
        DB[("Banco de Metadados\n(SQL/NoSQL)")]
        Obj[("Object Storage\n(Binários imutáveis)")]
    end

    UI --> Worker
    UI -->|"JSON + Cookie HttpOnly"| Proxy
    Proxy --> API
    API <--> DB
    API --> Signer
    UI -->|"PUT/GET direto (se aplicável)"| Obj
    API -.->|"Validação (HEAD/checksum)"| Obj
```

### Fluxo Crítico Principal (ex.: Publicação / Transação / Upload Deduplicado)

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as Backend API
    participant D as Banco de Dados
    participant S as Object Storage / Externo

    C->>C: Pré-processa entrada e calcula hash/identificador
    C->>A: POST /recurso/preparar
    A->>D: Valida permissões, cotas e existência prévia
    alt Já existe (Deduplicação / Idempotência)
        A-->>C: 200 { already_exists: true }
    else Novo recurso
        A->>D: Regista estado 'pending'
        A-->>C: 200 { already_exists: false, upload_url/token }
        C->>S: Envia payload direto com checksum/headers
        S-->>C: 200 OK
    end
    C->>A: POST /recurso/confirmar
    A->>S: Confirma chegada e tamanho real
    A->>D: Transação atômica (marca 'active' e atualiza ponteiros)
    A-->>C: 201 Created
```

---

## 4. Modelo Mínimo de Entidades

Descreva apenas as tabelas/coleções estritamente necessárias para os `RF-XX`, evitando gordura.

```mermaid
erDiagram
    users ||--o{ refresh_tokens : holds
    users ||--o{ password_reset_tokens : resets
    users ||--o{ projects : owns
    projects ||--o{ items : contains
    items ||--o{ item_versions : tracks
    storage_objects ||--o{ item_versions : references
```

### Definição das Tabelas, Campos e Constraints

1. **`users`**
   * `id` (`UUID`, PK), `email` (`TEXT`, unique, normalizado *lowercase/trim*), `display_name` (`TEXT`), `password_hash` (`TEXT`, Argon2id), `is_system_admin` (`BOOLEAN`, default `false`), `failed_login_attempts` (`INT`, default `0`), `locked_until` (`TIMESTAMPTZ`, nullable), `created_at` (`TIMESTAMPTZ`).
2. **`refresh_tokens`** *(sessões revogáveis com rotação e Reuse Detection)*
   * `id` (`UUID`, PK), `user_id` (`UUID`, FK `users.id`), `family_id` (`UUID`, index), `token_hash` (`VARCHAR(64)`, unique — SHA-256), `expires_at` (`TIMESTAMPTZ`), `revoked_at` (`TIMESTAMPTZ`, nullable), `replaced_by_id` (`UUID`, FK nullable `refresh_tokens.id`), `user_agent` (`TEXT`, nullable), `created_at` (`TIMESTAMPTZ`).
3. **`password_reset_tokens`** *(se aplicável)*
   * `id` (`UUID`, PK), `user_id` (`UUID`, FK `users.id`), `token_hash` (`VARCHAR(64)`, unique), `created_by` (`UUID`, FK `users.id`), `expires_at` (`TIMESTAMPTZ`), `used_at` (`TIMESTAMPTZ`, nullable), `created_at` (`TIMESTAMPTZ`).
4. **`<entidade_dominio>`**
   * Campos, tipos, PKs, FKs, `UNIQUE`, `CHECK` e índices críticos.
5. **`storage_objects`** *(se houver binários/CAS)*
   * `sha256` (`VARCHAR(64)`, PK), `object_key` (`TEXT`, unique), `size_bytes` (`BIGINT`), `mime_type` (`TEXT`), `status` (`'pending' | 'uploaded' | 'deleted'`), `created_at` (`TIMESTAMPTZ`).

> [!IMPORTANT]
> Registre aqui invariantes críticas do modelo de dados (ex.: normalização de coordenadas, chaves de idempotência, regras de `refcount` ou imutabilidade de snapshots).

---

## 5. Autenticação e Segurança do Utilizador

### 5.1 Modelo de Tokens / Sessão

| Característica | Access Token (JWT) | Refresh Token (Opaco) |
|---|---|---|
| **Formato / Algoritmo** | `<ex.: JWT HS256 / EdDSA>` | `<ex.: 256 bits aleatórios URL-safe>` |
| **Validade (TTL)** | `<ex.: 15 min>` | `<ex.: 14 dias com rotação>` |
| **Onde fica no cliente** | `<ex.: Apenas memória RAM>` | `<ex.: Cookie HttpOnly; Secure; SameSite=Lax; Path=/api/v1/auth>` |
| **Onde fica no servidor** | `<ex.: Stateless>` | `<ex.: Apenas SHA-256(token) na DB>` |
| **Como é enviado** | `<ex.: Authorization: Bearer>` | `<ex.: Cookie automático nas rotas /auth/*>` |

### 5.2 Fluxo de Login, Rotação e *Reuse Detection*

```mermaid
sequenceDiagram
    participant C as Cliente (Memória + Cookie)
    participant P as Proxy Same-Origin
    participant A as Backend API
    participant D as Banco de Dados

    C->>P: POST /api/v1/auth/login
    P->>A: Encaminha (Same-Origin)
    A->>D: Verifica lockout + hash da senha
    A->>D: Cria refresh_token (family_id=F1, hash=SHA256(RT1))
    A-->>C: 200 { access_token } + Set-Cookie: rt=RT1

    Note over C,A: Ao expirar o Access Token (401)
    C->>P: POST /api/v1/auth/refresh (Cookie: rt=RT1)
    P->>A: Encaminha Cookie
    A->>D: Busca SHA256(RT1)
    alt RT1 válido e ativo
        A->>D: Revoga RT1 (replaced_by=RT2), cria RT2 em F1
        A-->>C: 200 { novo access_token } + Set-Cookie: rt=RT2
    else RT1 já usado ou revogado
        A->>D: Revoga TODA a família F1
        A-->>C: 401 Session Compromised + Clear-Cookie
    end
```

### 5.3 Políticas de Conta e Ciclo de Vida
1. **Hashing de senhas:** algoritmo, parâmetros e política mínima (ex.: Argon2id, mínimo 10 caracteres, normalização de email).
2. **Bootstrap do 1º admin:** segredo de ambiente/CLI e desativação permanente após o primeiro registo (`404`).
3. **Registo / Convites:** aberto ou fechado por convite; expiração, limite de usos e transação atômica.
4. **Reset de senha (sob restrição de orçamento):** SMTP transacional ou link temporário de uso único gerado por admin; revogação de todas as sessões após redefinição.

### 5.4 Checklist de Defesas contra Ataques Comuns

| Vetor de Ataque | Mitigação Concreta na v1 |
|---|---|
| **XSS (Roubo de Sessão)** | <Mitigação — ex.: Access Token em memória, Refresh HttpOnly, `Content-Disposition: attachment` para arquivos untrusted, CSP> |
| **CSRF** | <Mitigação — ex.: `SameSite=Lax` + proxy first-party + `Path` restrito + checagem de `Origin` + Bearer nas rotas de negócio> |
| **Brute-Force (sem infra paga)** | <Mitigação em camadas — ex.: lockout persistente na DB + rate limit por IP em memória + regras de borda/WAF> |
| **Enumeração & *Timing Attacks*** | <Mitigação — ex.: erro genérico + hash *dummy* quando conta não existe> |
| **IDOR (Acesso Indevido)** | <Mitigação — ex.: guards/middlewares obrigatórios verificando membership/role antes de qualquer query ou URL assinada> |
| **Abuso de Upload / Storage** | <Mitigação — ex.: allowlist de MIME, limite de tamanho, checksum assinado e verificação `HEAD` antes de confirmar> |

---

## 6. Contratos Mínimos da API / Sistema

Prefixo base: `/api/v1` (via proxy *same-origin* quando aplicável). Especifique schemas tipados e status codes de erro relevantes (`400`, `401`, `403`, `404`, `409`, `413`, `429`).

### A. Autenticação e Sessão

```text
# Defina aqui os DTOs/schemas na linguagem do backend (Pydantic, Zod, Go structs, etc.)
```

* `POST /auth/bootstrap` *(segredo inicial; apenas sem usuários)* $\rightarrow$ `201` + `Set-Cookie`
* `POST /auth/register` $\rightarrow$ `201` + `Set-Cookie`
* `POST /auth/login` $\rightarrow$ `200` + `Set-Cookie`
* `POST /auth/refresh` *(single-flight no cliente)* $\rightarrow$ `200` + `Set-Cookie` rotacionado
* `POST /auth/logout` / `POST /auth/logout-all` $\rightarrow$ `204`
* `GET /auth/me` $\rightarrow$ `200`
* `POST /auth/reset-password` $\rightarrow$ `204`

### B. <Domínio Principal — CRUD, Fluxos e Permissões>

* `<METHOD> /<rota>` *(guard: `<role>`)* $\rightarrow$ `<payload>` $\Rightarrow$ `<response>`

### C. <Uploads / Binários / Operações Assíncronas / Partilha>

* `<METHOD> /<rota>` *(guard: `<role>`)* $\rightarrow$ `<payload>` $\Rightarrow$ `<response>`

---

## 7. Arquitetura de Frontend / Cliente e Mapa de Telas/Rotas

### Estrutura de Módulos

```text
client/
├── functions/ ou proxy/   # Proxy /api/* -> Backend (se aplicável)
└── src/
    ├── api/               # Cliente HTTP (token em memória + single-flight refresh)
    ├── workers/           # Processamento pesado fora da main thread (se aplicável)
    └── features/          # Módulos por domínio
```

### Mapa de Telas / Rotas

| Rota | Acesso | Propósito / Componentes | `RF-XX` Cobertos |
|---|---|---|---|
| `/login` | Público | Login e acesso a erro/lockout amigável | `RF-XX` |
| `/register` | Convite | Registo com token válido | `RF-XX` |
| `/reset-password` | Token | Redefinição de senha com link temporário | `RF-XX` |
| `/...` | Autenticado | <Tela principal / workspace> | `RF-XX` |
| `/s/:token` | Público (read-only) | <Partilha somente-leitura, se houver> | `RF-XX` |

### Detalhes Técnicos Críticos do Cliente
* *Single-flight refresh* para evitar falsos positivos de *Reuse Detection*.
* Estratégia de processamento de arquivos/dados pesados (ex.: leitura em *chunks*, *Web Worker*, *fallback* manual).
* Política de responsividade (ex.: Desktop-first para criação/upload + Mobile para leitura/revisão).

---

## 8. Armazenamento, Higiene de Dados e Topologia de Deploy

| Camada | Serviço / Provedor | Plano e Cota (Cartão exigido?) | Riscos / Mitigações |
|---|---|---|---|
| **Frontend + Proxy** | <Serviço> | <Limites verificados> | <CORS, proxy de cookies, redirects> |
| **Backend / API** | <Serviço> | <Limites verificados> | <Cold start, env vars, limites de RAM/CPU> |
| **Banco de Dados** | <Serviço> | <Limites verificados> | <SSL, pooling, *scale-to-zero*, teto de disco> |
| **Object Storage** | <Serviço> | <Limites verificados> | <Egress, CORS restrito, bucket privado> |

### Higiene de Dados e Controle de Cota
* **Deduplicação / compactação:** <como evita crescimento desnecessário>.
* **Limpeza de órfãos (*GC*):** <como e quando `pending` / não referenciados são apagados>.
* **Visibilidade de uso:** <barra de cota, alertas ou limites configuráveis>.

---

## 9. Operação, DX Local, Resiliência de UX, Testes Críticos e Observabilidade/Backup

### A. Experiência de Desenvolvimento Local (DX)
* Como subir backend, banco (ex.: Docker/SQLite/branch dev) e frontend com um comando ou poucos passos.
* **Dev proxy** (ex.: `vite.config.ts` `/api` $\rightarrow$ localhost backend) espelhando exatamente o comportamento *first-party* de produção.
* Variáveis de ambiente obrigatórias documentadas em `.env.example` (nunca commitando segredos reais).

### B. Resiliência de UX
* **Uploads grandes / em lote:** barra de progresso, retry seguro (idempotência/dedup), cancelamento limpo.
* ***Cold starts* / latência inicial:** *healthcheck* (`/healthz`) + estado de carregamento explicativo (*"A acordar servidor..."*).
* ***Fallbacks* de formatos/erros:** o que o usuário vê quando um arquivo, preview ou integração falha sem quebrar o restante da tela.

### C. Testes Automatizados Críticos
| Camada / Fluxo | O que validar | Prioridade |
|---|---|---|
| **Auth & Sessão** | Bootstrap único (`404` após uso), rotação, *Reuse Detection*, lockout e revogação no reset | P0 |
| **Autorização (IDOR)** | Usuário fora do projeto/sem papel recebe `403`/`404` em todas as rotas e downloads | P0 |
| **Fluxo Core / Transações** | Deduplicação, verificação `HEAD`, criação atômica, `refcount` e limpeza de órfãos | P0 |
| **Frontend / Worker** | *Single-flight refresh* em 401 concorrentes + parsing/fallback de formatos | P1 |

### D. Observabilidade e Backup
* **Endpoint de saúde:** `GET /healthz` (verificando conectividade com DB).
* **Logs estruturados:** request ID, rota, status, latência e `user_id` (sem nunca logar senhas, tokens, cookies ou URLs assinadas).
* **Erros e métricas mínimas:** alerta/monitoramento gratuito (ou captura em console/log drain).
* **Backup e recuperação:** periodicidade de `pg_dump`/snapshot do banco, imutabilidade/versionamento de binários e teste real de restauração antes do uso em produção.

---

## 10. Roadmap de Implementação Faseado

| Sprint | Foco | Entregas Principais | Critério de "Pronto" (Testável) |
|---|---|---|---|
| **Sprint 1** | **Fundações, Auth e Fluxo Base** | Migrations, Auth seguro, proxy local/edge, CRUD base e testes P0 de auth/IDOR | Cobre `RF-XX`..`RF-YY` verificados ponta a ponta |
| **Sprint 2** | **Core Operacional** | <Fluxos principais de negócio> | Cobre `RF-XX`..`RF-YY`; usável por usuários reais |
| **Sprint 3** | **Diferenciais e Polimento** | <Recursos de maior valor agregado> | Cobre `RF-XX`..`RF-YY` |
| **Sprint 4** | **Operação, Partilha, Cotas e Deploy** | Partilha, responsividade, higiene/cota, backup testado e deploy completo | Cobre `RF-XX`..`RF-YY` em produção |

---

## 11. Caminho de Evolução Futura e Matriz de Rastreabilidade

### A. Evolução Futura (Sem Reescrever o Core)
1. **<Evolução 1 — ex.: OAuth2 / Email transacional>:** como acopla nos contratos atuais.
2. **<Evolução 2 — ex.: Cliente Desktop/Mobile>:** reuso dos mesmos endpoints e tokens.
3. **<Evolução 3 — ex.: Escala / BYOS / Novos formatos>:** pontos de extensão previstos no modelo.

### B. Matriz de Rastreabilidade (Auditoria Obrigatória)

> Todo `RF-XX` da Seção 2 **deve** aparecer abaixo sem células vazias.

| RF | Entidade(s) / Campo(s) | Contrato(s) de API / Sistema | Tela / Rota / Módulo | Sprint |
|---|---|---|---|---|
| **RF-01** | `users.is_system_admin` | `POST /auth/bootstrap` | `/setup` ou CLI | Sprint 1 |
| **RF-02** | `<tabela.campo>` | `<METHOD /rota>` | `<rota / componente>` | Sprint N |
| **...** | `...` | `...` | `...` | `...` |
