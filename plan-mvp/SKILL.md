---
name: plan-mvp
description: >-
  Manual-only workflow invoked explicitly via /plan-mvp (do not auto-activate).
  Guides any coding agent through an architecture-agnostic MVP implementation
  planning workflow: workspace inspection, adaptive discovery interview, live
  fact-checking, modular plan package generation (docs/plan/), and traceability
  audit optimized for phased execution by coding agents.
disable-model-invocation: true
---

# Plano de Implementação de MVP (`/plan-mvp`)

Workflow universal e agnóstico de stack para conceber, validar e documentar um plano de implementação completo, modular e executável para aplicações web (e multiplataforma) reais.

## Princípios Inegociáveis

1. **Zero suposições silenciosas:** nunca assuma stack, estilo arquitetural, modelo de autenticação, orçamento ou regras de negócio. Não gere o pacote final antes de concluir a descoberta (Fase 1) e a verificação de fatos (Fase 2).
2. **Proporcionalidade (*Right-Sizing*):** classifique o porte do MVP na Rodada 1 (**Enxuto / Solo**, **Produto Comercial v1** ou **Multiplataforma / Regulado**) e **pode agressivamente** perguntas, seções e módulos que não se aplicam. Nunca inclua seções "N/A" só para preencher template.
3. **Fonte Única de Verdade (SSOT):** cada decisão, schema, regra de segurança ou tarefa vive em **um único arquivo** do pacote gerado; os demais arquivos referenciam por ID (`ADR-XX`, `RF-XX`, `RNF-XX`, `T1.1`).
4. **Otimizado para execução por agentes:** o plano não serve apenas para leitura humana — ele precisa fixar convenções de engenharia, quebrar o roadmap em fatias verticais (*Vertical Slices*) com tarefas atômicas e definir *Verification Gates* executáveis para evitar *context drift* entre sessões.

---

## Passo 0: Inspeção Rápida do Workspace (*Greenfield* vs. *Brownfield*)

Antes de fazer perguntas, inspecione o diretório atual do projeto (manifests como `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, estrutura de pastas, migrations/schemas ou docs existentes):
- **Se for *brownfield* (já existe código):** resuma em 3–5 linhas o que já existe (stack, banco, auth, convenções) e **pule** perguntas já respondidas pelo repositório.
- **Se for *greenfield* (projeto novo):** siga diretamente para a Fase 1.

---

## Fase 1: Entrevista Adaptativa em Rodadas Curtas

Conduza a descoberta em **3 a 5 rodadas curtas** (3–4 perguntas objetivas por rodada). Use a ferramenta estruturada de perguntas do ambiente se disponível; caso contrário, faça perguntas diretas e numeradas com opções concretas, *trade-offs* e uma recomendação padrão.

Consulte [architecture-decision-catalog.md](./resources/architecture-decision-catalog.md) e [security-mvp-baseline.md](./resources/security-mvp-baseline.md) para oferecer opções equilibradas sem viés para uma única arquitetura ou modelo de autenticação. Pule tudo o que o usuário já deixou claro.

### Rodada 1 — Produto, Porte, Plataforma e Restrições
- Problema central, público-alvo e critério objetivo de sucesso do MVP.
- **Porte do MVP:** `Enxuto / Solo` | `Produto Comercial v1` | `Multiplataforma / Regulado`.
- **Plataforma e alcance:**
  - *Nível 1 (Web Multi-dispositivo):* desktop + mobile web/PWA, necessidade de **SEO / páginas públicas indexáveis**.
  - *Nível 2 (Multiplataforma real):* Web + Mobile nativo/híbrido ou Desktop (agora ou previsto para v2 — impacta diretamente Auth e API).
- **Orçamento e infra:** `$0 / Free-Tier` (com ou sem cartão), `Low-cost ($5–$50/mês)` ou `Cloud / Escala`. Domínio próprio?
- Preferências ou restrições de stack/ecossistema e prazo desejado.

### Rodada 2 — Domínio, `RF-XX`, `RNF-XX` e *Non-Goals*
- Entidades centrais do domínio e relacionamentos principais (sem forçar hierarquias pré-moldadas).
- **Requisitos Funcionais (`RF-01`..`RF-NN`)** com critérios objetivos de aceitação.
- **Requisitos Não-Funcionais (`RNF-01`..`RNF-NN`)** mensuráveis: volume/concorrência esperada na v1, metas de latência/Core Web Vitals, responsividade/acessibilidade e privacidade/compliance (ex.: LGPD, dados sensíveis).
- ***Non-Goals* explícitos:** o que fica fora da v1 para proteger prazo e simplicidade.

### Rodada 3 — Arquitetura, Dados e Módulos Condicionais
- **Estilo arquitetural & rendering:** Monolito Full-Stack (SSR/Server Actions), SPA + API separada (REST/tRPC/GraphQL), BFF ou API-first — escolhido pelos *trade-offs* reais (SEO, equipe, multiplataforma).
- **Persistência e busca:** banco principal (SQL relacional, NoSQL, BaaS), estratégia de busca/paginação e se há justificativa real para cache/KV na v1.
- **Módulos condicionais — aprofunde APENAS os que o produto realmente usa:**
  - *Arquivos e mídia:* tamanhos, tipos, estratégia (upload via backend vs. Presigned URLs vs. CDN/transformação; deduplicação/CAS apenas se versionamento ou cota justificar).
  - *Processamento assíncrono:* tarefas longas, cron jobs, filas/workers.
  - *Tempo real:* Request/Response vs. Polling vs. SSE vs. WebSockets.
  - *Integrações externas:* pagamentos/billing (webhooks), e-mail transacional, IA/LLMs, APIs de terceiros.

### Rodada 4 — Identidade, Autorização e Segurança
- **Perfil de acesso:** público, autenticado individual ou B2B *multi-tenant* (organizações/workspaces).
- **Modelo de autenticação:** escolher explicitamente entre *Auth Gerenciada/IdP*, *Sessão Server-Side Opaca (`HttpOnly`)*, *Access JWT + Refresh Opaco Rotativo*, *Passwordless/OAuth2/Passkeys* ou *API Keys* — garantindo compatibilidade com o nível de multiplataforma definido na Rodada 1.
- **Autorização:** ownership simples, RBAC, isolamento estrito de tenant (`tenant_id` / RLS), ABAC ou compartilhamento público temporário.
- **Ciclo de conta compatível com orçamento:** cadastro aberto vs. convite, recuperação de conta/e-mail transacional e fluxos de admin.
- **Ameaças prioritárias:** validar o núcleo OWASP + módulos condicionais aplicáveis em [security-mvp-baseline.md](./resources/security-mvp-baseline.md).

### Rodada 5 — Experiência, Riscos Técnicos e Operação *(compacte com a Rodada 4 em MVPs Enxutos)*
- **Multiplataforma & UX:** estratégia de layout desktop/mobile, *cross-browser* (Safari/iOS), estados vazios/erro/carregamento e (se Nível 2) compartilhamento de código e versionamento de API.
- **Riscos técnicos que exigem *Spike* (Fase 0):** integrações desconhecidas, formatos complexos ou limites críticos que devem ser provados antes de codar o resto.
- **DX, Testes e Operação:** setup local, invariantes críticas para testes P0, observabilidade mínima e estratégia de backup/restore.

---

## Fase 2: Verificação de Fatos (Fact-Checking Obrigatório)

Antes de fechar ADRs, cotas, provedores ou bibliotecas críticas, **verifique informações atuais** com as ferramentas de busca/documentação disponíveis (não confie apenas em memória):

- Limites vigentes de planos e preços (armazenamento, *egress*, *requests*, *cold start*, exigência de cartão, limites de e-mail/auth gerenciada).
- Compatibilidade real de SDKs, runtimes e browsers (ex.: cookies/ITP no Safari/iOS, limitações de serverless/edge, versões atuais de frameworks).
- Restrições de APIs externas, webhooks, gateways de pagamento ou provedores de IA.

> Se o ambiente atual não tiver acesso web para verificar um dado em tempo real, **sinalize explicitamente** o item como `[Verificar antes do deploy]` na tabela de infraestrutura — nunca invente cotas ou preços.

---

## Fase 3: Geração do Pacote Modular e Auditoria

1. Leia integralmente [plan-package-template.md](./resources/plan-package-template.md) antes de escrever os arquivos.
2. Gere o pacote modular em `docs/plan/` (ou no diretório escolhido pelo usuário) composto por **5 arquivos focados**, preenchendo com decisões concretas (zero placeholders vagos ou `TBD`):
   - `docs/plan/00-index.md` — Resumo executivo, porte, mapa de leitura por tarefa, protocolo de execução para agentes e *Change Log*.
   - `docs/plan/01-requirements-and-ux.md` — `RF-XX`, `RNF-XX`, *Non-Goals*, jornadas críticas, mapa de telas/rotas e estratégia multiplataforma/performance/SEO.
   - `docs/plan/02-architecture-and-security.md` — ADRs, topologia e fluxos críticos (Mermaid), convenções de engenharia (pastas, erros, `.env.example`, stack), autenticação, autorização e matriz de segurança.
   - `docs/plan/03-data-contracts-and-integrations.md` — Modelo de dados e invariantes, contratos da API/RPC/Actions/Webhooks e módulos condicionais ativos.
   - `docs/plan/04-execution-roadmap.md` — Fase 0 (Setup + Spikes), Sprints em *Vertical Slices* com tarefas atômicas (`T1.1`..) e *Verification Gates*, Deploy/Custos, DX/Testes/Observabilidade/Backup, Evolução Futura e Matriz de Rastreabilidade.
3. Antes de concluir, execute a **Auditoria de Rastreabilidade, SSOT e Executabilidade**:
   - **Cobertura 100%:** todo `RF-XX` mapeia para Dados (`03`), Contrato (`03`), Interface/Fluxo (`01`) e Tarefa (`Tx.y` em `04`); todo `RNF-XX` mapeia para ADR/Controle verificável.
   - **SSOT & Zero Contradições:** nenhuma informação duplicada em conflito entre os 5 arquivos (nomes de tabelas, papéis, TTLs, formatos de erro, limites e orçamento consistentes em tudo).
   - **Executabilidade por Agentes:** toda tarefa `Tx.y` tem escopo claro de arquivos, cabe em 1 sessão/PR e possui pelo menos 1 *Verification Gate* objetivo (teste, build, typecheck ou smoke test).
4. Ao finalizar, entregue um resumo curto apontando os arquivos gerados, quaisquer itens marcados `[Verificar antes do deploy]` e decisões/riscos residuais que dependam de aprovação do usuário.
