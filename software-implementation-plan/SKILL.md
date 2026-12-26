---
name: software-implementation-plan
description: >-
  Guides the agent through a complete, zero-loose-ends software implementation
  planning workflow (interview, live fact-checking, structured plan generation,
  and traceability audit). Use this skill when the user wants to design,
  architect, or write a complete implementation plan for a software product,
  MVP, API, or web/desktop/mobile platform from scratch without leaving gaps.
  Ative também quando o usuário pedir em português um plano de implementação
  completo, arquitetura de MVP/sistema ou especificação técnica sem pontas
  soltas.
---

# Plano de Implementação de Software (Sem Pontas Soltas)

Workflow estruturado para conceber e documentar um plano de implementação técnico e de produto completo, previsível e auditável, evitando suposições silenciosas e lacunas entre requisitos, modelo de dados, segurança, contratos, UI e roadmap.

**Regra de ouro:** nunca assuma arquitetura, stack, limites de *free-tier* ou regras de negócio. Não redija o plano final antes de concluir o alinhamento (Fase 1) e a verificação de fatos (Fase 2).

---

## Fase 1: Entrevista em Árvore de Decisão (Rodadas Interativas)

Conduza a descoberta em **rodadas curtas de fronteira** usando `ask_question` (se a ferramenta não estiver disponível no ambiente, faça perguntas diretas e numeradas). Em cada rodada, pergunte apenas o necessário para destravar o próximo ramo da árvore, oferecendo opções objetivas com *trade-offs* e uma recomendação padrão quando fizer sentido.

Pule ou compacte perguntas que o usuário já respondeu claramente no prompt inicial.

### Rodada 1 — Contexto do Produto, Plataforma e Restrições
- Problema central, público-alvo inicial e critério de sucesso da v1.
- Plataforma cliente (**Web-first**, Desktop, Mobile, CLI, API-only).
- **Orçamento e *free-tier*:** teto de custo mensal (ex.: `$0` estrito), se aceita serviços que exigem **cartão de crédito** para verificação e se há domínio próprio.
- Preferências de stack ou ecossistema da equipe.
- **Formatos reais de dados/arquivos** e volume esperado (ex.: tamanhos máximos, formatos proprietários, mídia pesada).

### Rodada 2 — Hierarquia de Domínio, Requisitos (`RF-XX`) e *Non-Goals*
- Hierarquia principal de entidades (ex.: Projeto $\rightarrow$ Coleção $\rightarrow$ Item $\rightarrow$ Versão).
- Capacidades centrais da v1 traduzidas em **Requisitos Funcionais numerados (`RF-01`..`RF-NN`)** com critérios objetivos de aceitação.
- ***Non-Goals* explícitos:** o que será intencionalmente cortado da v1 para manter prazo e escopo previsíveis.

### Rodada 3 — Dados, Armazenamento Binário e Permissões
- Separação entre **banco de metadados** (SQL/NoSQL) e **Object Storage** de binários (upload direto via *Presigned URLs* vs. proxy pelo backend).
- Estratégia de integridade e espaço: **hashing/deduplicação (CAS)**, cotas máximas por arquivo/projeto e política de **retenção/limpeza (*pruning* / GC de órfãos)**.
- Modelo de papéis/permissões (ex.: `admin`, `owner`, `member`, `viewer`) e regras de **partilha** (links públicos somente-leitura, expiração, o que nunca deve ser exposto).

### Rodada 4 — Autenticação e Segurança do Utilizador
- Modelo de sessão e tokens (ex.: Access JWT curto em memória + Refresh Token opaco em Cookie `HttpOnly` com rotação e *Reuse Detection*).
- Topologia de cookies: ***first-party* (mesmo domínio via proxy)** vs. *cross-domain*.
- Hashing de senhas (ex.: Argon2id) e política mínima.
- Fluxos de **bootstrap do 1º admin, convite/registo e reset de senha** compatíveis com o orçamento (ex.: sem SMTP/email pago na v1).
- Defesas explícitas contra: **XSS**, **CSRF**, **Brute-Force sem infra paga** (lockout em DB + rate limit + borda), **IDOR**, e **enumeração de contas / *timing attacks***.

### Rodada 5 — Prontidão Operacional e Experiência
- **DX local:** como rodar frontend/backend/DB localmente e espelhar o proxy de produção.
- **Resiliência de UX:** uploads grandes/lotes, *cold starts* de planos gratuitos, *fallbacks* para formatos sem suporte nativo ou corrompidos, e responsividade (desktop vs. mobile).
- **Testes automatizados críticos:** quais invariantes (auth, permissões, upload/dedup, transações, limpeza) exigem testes desde a Sprint 1.
- **Observabilidade e backups:** *healthcheck*, logs estruturados, rastreamento de erros e estratégia de backup/restauração.
- **Mapa de telas/rotas:** principais views autenticadas, públicas e de erro.

---

## Fase 2: Verificação de Fatos (Fact-Checking Obrigatório)

Antes de fechar ADRs, cotas ou escolhas de biblioteca, **verifique informações vivas** com as ferramentas de busca/documentação disponíveis (não dependa de memória):

- Limites atuais de planos gratuitos (armazenamento, *egress*, *requests*, *cold start*, *scale-to-zero* e **exigência de cartão de crédito**).
- Suporte real de bibliotecas críticas e restrições de execução (ex.: browser/Web Worker vs. servidor).
- Limitações conhecidas de **formatos proprietários** ou APIs de terceiros (ex.: previews embutidos ausentes, modos de cor não suportados, quotas de API).
- Incompatibilidades de segurança ou proxy em plataformas de hospedagem (ex.: headers `Set-Cookie`, CORS em Object Storage, `SameSite`).

Registre no plano qualquer limitação encontrada junto da sua mitigação ou *fallback*.

---

## Fase 3: Geração do Plano e Auditoria de Rastreabilidade

1. Leia integralmente [plan-template.md](./resources/plan-template.md) antes de escrever o documento.
2. Gere o plano seguindo **todas as 11 seções** do template, preenchendo com decisões concretas (sem placeholders vagos nem `TBD`). Adapte diagramas Mermaid (`flowchart`, `sequenceDiagram`, `erDiagram`) e schemas ao domínio real.
3. Antes de entregar, execute uma **Auditoria de Rastreabilidade e Coerência**:
   - **Cobertura completa:** todo `RF-XX` deve mapear para pelo menos **1 Entidade/Campo**, **1 Contrato de API/Sistema**, **1 Tela/Módulo/Rota** e **1 Sprint** na Matriz de Rastreabilidade (Seção 11).
   - **Zero contradições:** valide consistência entre ADRs, Requisitos, Diagrama ER, Seção de Segurança e Contratos da API (TTLs de tokens, nomes de tabelas/campos, algoritmos de hash, papéis de autorização, limites de tamanho e coerência entre *Non-Goals* e `RF-XX`).
   - **Viabilidade econômica e operacional:** confirme que cada serviço na tabela de Deploy respeita a restrição de orçamento definida na Rodada 1 e possui mitigação de cota/*cold start*.
4. Caso o usuário peça para salvar o plano em arquivo, grave no local solicitado (ou artifact, conforme o contexto) e entregue um resumo objetivo destacando apenas riscos residuais ou decisões que ainda dependam de aprovação.
