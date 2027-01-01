---
name: erp-ui-planner
description: >-
  Manual-only workflow invoked explicitly via /erp-ui-planner (do not auto-activate).
  Guides the complete UI/UX and frontend architectural planning of vertical ERP
  applications (desktop-first, high data density, keyboard-first, multi-company
  SMB, Brazil fiscal workflows, and Excel/legacy migration).
argument-hint: "Vertical/nicho do ERP ou módulo a planejar"
disable-model-invocation: true
---

# ERP UI/UX & Frontend Architecture Planner (`/erp-ui-planner`)

Procedimento estruturado para planejar interfaces e arquitetura de frontend de
**ERPs verticais** de alta produtividade (uso desktop intensivo de 8h+/dia),
evitando designs que fujam dos padrões consolidados de performance, estrutura e
usabilidade corporativa.

## Princípios Operacionais

1. **Inspeção antes de perguntar (*Passo 0*):** antes de entrevistar, inspecione o
   workspace atual (`package.json`, estrutura de pastas, componentes existentes e
   eventual `docs/plan/` gerado por `/plan-mvp`). Pule qualquer pergunta já
   respondida pelo repositório ou pelos argumentos da chamada.
2. **Proporcionalidade (*Right-Sizing*):** classifique o porte do projeto na Etapa 1
   (**Vertical Enxuto / MVP Solo**, **ERP Comercial v1** ou **Plataforma Multi-ERP**)
   e pode agressivamente pacotes, abstrações e seções que não se aplicam (ex.: não
   forçar monorepo com 6 pacotes `@erp/*` para um MVP enxuto de 1 vertical).
3. **Trava de descoberta:** não gere os entregáveis finais antes de concluir as
   Etapas 1 e 2. Use perguntas estruturadas com opções concretas e recomendação
   padrão.

## Princípio de Progressive Disclosure

Carregue os arquivos de `references/` **apenas quando relevantes** para o ERP em
questão:
- **Sempre ler:** [floorplans-grid-and-motion.md](./references/floorplans-grid-and-motion.md) e [frontend-architecture.md](./references/frontend-architecture.md)
- **Se houver tributação/documentos fiscais no Brasil:** [brazil-fiscal-ux.md](./references/brazil-fiscal-ux.md)
- **Se houver multi-empresa PME, migração de Excel/legado ou verticais específicas (Seguros, Materiais Hospitalares, etc.):** [migration-multi-company-and-verticals.md](./references/migration-multi-company-and-verticals.md)
- **Ao gerar os entregáveis finais:** [erp-plan-templates.md](./resources/erp-plan-templates.md)

---

## Fluxo Obrigatório (Passo 0 + 6 Etapas)

### Passo 0 — Inspeção Rápida do Workspace (*Greenfield* vs. *Brownfield*)
Antes de fazer perguntas, verifique o diretório atual do projeto:
- **Se for *brownfield* (já existe código ou `docs/plan/`):** resuma em 3–5 linhas
  o que já foi definido (stack, design system, contratos de API, RBAC, requisitos
  `RF-XX`/`ADR-XX`), alinhe os IDs existentes para evitar duplicação e pule
  perguntas já respondidas.
- **Se for *greenfield*:** siga direto para a Etapa 1.

### Etapa 1 — Entrevista de Domínio e Operação (Grill Me de Produto)
Antes de desenhar qualquer tela, faça uma entrevista objetiva (agrupada em 1–2
rodadas curtas) para eliminar pontos cegos. Só pule perguntas que o usuário já
respondeu (inclusive nos argumentos passados ao `/erp-ui-planner`):

1. **Vertical, Porte e Escopo do MVP:** Qual é o nicho vertical exato, o porte
   (`Vertical Enxuto` | `ERP Comercial v1` | `Plataforma Multi-ERP`) e quais são
   os 3 módulos centrais + o fluxo de maior frequência diária?
2. **Perfis de Usuário (RBAC) e Dispositivos:** Quem passa 8h/dia operando vs.
   quem só aprova ou consulta? Qual a resolução típica de escritório (padrão PME:
   `1366×768` / `1280×720`) e haverá uso em tablet/galpão/leitor de código de barras?
3. **Multi-Empresa / Filial:** Haverá múltiplos CNPJs/filiais? O gestor precisa
   de visão consolidada (somente leitura) entre empresas?
4. **Exigências Fiscais e Regulatórias:** Emite NF-e/NFS-e/NFC-e/SPED? Há regras
   regulatórias do nicho (ex.: ANVISA/lote/validade, SUSEP/vigência/sinistro, LGPD)?
5. **Migração e Legado:** Os usuários vêm de Excel, sistema legado ou do zero?
   Existem códigos antigos decorados (`legacy_code`) ou planilhas recorrentes?
6. **Documentos e Impressão:** Quais documentos físicos/PDF o sistema precisa
   gerar (DANFE, boletos, apólices, etiquetas térmicas, relatórios)?

### Etapa 2 — Entrevista Arquitetural de Frontend (Grill Me Técnico)
Levante as decisões técnicas que moldam o código real da UI usando
[frontend-architecture.md](./references/frontend-architecture.md):

1. **Topologia (alinhada ao porte):** Repo único modular (`src/erp-core/` mantendo
   fronteira de abstração) para 1 vertical, ou monorepo compartilhado
   (`@erp/ui-core`, `@erp/grid`, `@erp/fiscal-ui`) para múltiplos ERPs?
2. **Stack e Base de UI:** Confirmar framework (padrão recomendado: React +
   TypeScript + TanStack Table/Virtual/Query + React Hook Form + Zod + Radix/shadcn
   ou Ant Design/Carbon).
3. **Contratos Backend ↔ Frontend:** Paginação (`offset` vs `cursor`), filtros,
   ordenação, `fields/select`, formato de erros por campo/SEFAZ e controle de
   concorrência otimista (`version`/`updated_at`).
4. **Estado e Sessão:** Estratégia de URL State (filtros/empresa ativa na URL),
   autosave local (`IndexedDB`) e renovação de sessão sem perder rascunho aberto.
5. **Volume e Operações Pesadas:** Escala esperada (atual e futura), jobs
   assíncronos (importações, lotes fiscais, relatórios) e canal de atualização
   (polling, SSE ou WebSocket).
6. **Design Visual e Referências:** O usuário tem prints/referências visuais
   (ex.: Linear, Stripe, Mercury, Odoo, Fiori) ou tokens de marca existentes?

### Etapa 3 — Arquitetura do App Shell e Navegação
Defina o esqueleto persistente antes das telas de módulo:
- Sidebar colapsável + Breadcrumbs + Topbar enxuta, operando confortavelmente já
  a partir de **`1280×720` / `1366×768`** (padrão real de escritório PME).
- Seletor multi-empresa PME persistente com nome curto, CNPJ mascarado e cor/sigla
  sutil (e trava de confirmação ao trocar com rascunho aberto).
- **Command Palette (`Ctrl+K`)** e Busca Global filtradas por RBAC em tempo real,
  com suporte a busca por `legacy_code`.
- **Mapa de atalhos globais anti-colisão** com o browser (sem sequestrar
  `Ctrl+W`/`Ctrl+T`/`Ctrl+N`/`Ctrl+P`) + modal de *Cheat Sheet* (`Shift+?`).
- Centro de notificações / fila de jobs assíncronos + status de conexão/salvamento.

### Etapa 4 — Classificação de Todas as Telas nos 4 Floorplans
Mapeie **100% das telas do MVP** em um dos 4 *floorplans* padrão (SAP Fiori) —
nunca invente um layout ad-hoc sem justificativa explícita:
1. **`Overview Page`:** dashboard por papel orientado a *gestão por exceção*.
2. **`List Report`:** exploração, busca, filtros salvos (*variants*), Data Grid e *bulk actions*.
3. **`Worklist`:** fila finita orientada a *throughput* (aprovações, rejeições SEFAZ, vencimentos, pendências).
4. **`Object Page`:** visualização/edição profunda de 1 registro (com *Business Process Flow*, rascunho/autosave, *Chatter*/Audit Log) + **`Side Drawer`** para prévia/edição rápida sem perder o contexto da lista.

### Etapa 5 — Especificação de Grids, Formulários, Domínio e Motion
Para cada módulo planejado, especifique de forma implementável:
- **Data Grids:** colunas, alinhamento semântico, `tabular-nums`, unidades no
  cabeçalho, colunas *sticky*, densidade (*Compact/Normal*), paginação/virtualização
  *server-side*, atalhos de teclado estilo planilha e *bulk actions* seguras.
- **Formulários e Inputs Críticos:** labels no topo, validação em 3 níveis (inline,
  assíncrona/cruzada, *Sticky Error Summary*), *soft warnings* vs *hard errors*,
  *draft*, resolução de conflito concorrente, inputs BR (CNPJ numérico/alfanumérico,
  CPF, CEP, moeda com colagem `1.234,56`, datas `YYYY-MM-DD` sem bug de timezone)
  e modo galpão/leitor HID quando aplicável.
- **Linguagem da Interface (Copy & Placeholders):**
  - **Zero vazamento técnico/API:** nunca exibir no design (rótulos, subtítulos,
    badges, tooltips, modais, toasts ou mensagens de erro) informações de API ou
    termos técnicos que o funcionário não entende (endpoints, métodos/status
    HTTP crus como `409`/`500`, nomes de colunas em `snake_case`, UUIDs, JSON,
    stack traces, `version`, `cursor`, `etag`, `idempotency_key`). Traduza tudo
    para linguagem de negócio clara; diagnóstico técnico (quando indispensável
    para suporte, ex.: rejeição SEFAZ) fica **recolhido/oculto** em área
    separada (*"Detalhes para suporte"*).
  - **Placeholders sem "exemplo":** nunca usar `"exemplo"`, `"Exemplo:"`,
    `"Ex.:"`, `"ex.:"` ou `"por exemplo"` em placeholders de caixas de texto,
    inputs ou campos de busca. Use valores plausíveis diretos (ex.:
    `Dipirona 500mg`, `Maria Souza`), máscara de formato (`00.000.000/0000-00`,
    `00000-000`, `R$ 0,00`) ou instrução curta e objetiva (`Buscar por nome,
    SKU ou lote`).
- **Estados de UI Obrigatórios:** especificar *Loading/Skeleton*, *Empty State*
  inicial vs. *Zero-filter* (com botão *"Limpar filtros"*), *Error State* com
  *retry* preservando contexto e *Read-only* sem permissão.
- **Domínio:** aplicar [brazil-fiscal-ux.md](./references/brazil-fiscal-ux.md) e
  [migration-multi-company-and-verticals.md](./references/migration-multi-company-and-verticals.md).
- **Política estrita de Motion (React Bits / micro-interações):** seguir as regras
  de [floorplans-grid-and-motion.md](./references/floorplans-grid-and-motion.md) —
  efeitos visuais sutis **somente** em pontos cruciais de baixa repetição (login,
  seleção de empresa, onboarding, *empty states*); **zero** animação decorativa em
  tabelas, células, filtros ou digitação.

### Etapa 6 — Geração dos Entregáveis e Validação Obrigatória
Use os templates de [erp-plan-templates.md](./resources/erp-plan-templates.md)
para gerar os 3 documentos coordenados em **`docs/ui-plan/`** (ou no diretório
informado pelo usuário; se já existir `docs/plan/`, referencie os mesmos IDs sem
duplicar especificações):
1. `docs/ui-plan/ui-ux-spec.md` — mapa de navegação, atalhos, floorplans, grids,
   formulários, estados de UI, fiscal e migração.
2. `docs/ui-plan/frontend-architecture.md` — topologia/pastas, camadas de estado,
   contratos de API, fronteira de abstração, RBAC, jobs, impressão e budgets.
3. `docs/ui-plan/implementation-roadmap.md` — marcos com tarefas atômicas (`UI-x.y`)
   e *Verification Gates* executáveis por agentes (Fundação → Componentes Mestres
   → 1º Vertical Slice → Stress Test → Escala Modular).

#### Checklist de Validação Antes de Concluir
Verifique todos os itens abaixo antes de considerar o planejamento pronto:
- [ ] Toda tela do MVP está mapeada em um dos 4 floorplans (ou justificada).
- [ ] Layout e App Shell operam confortavelmente a partir de `1280×720` / `1366×768`.
- [ ] Nenhuma tela de módulo acopla diretamente a libs brutas de tabela/UI (usa abstrações internas).
- [ ] Toda listagem prevê paginação, ordenação e filtros *server-side* + URL state.
- [ ] Todo campo numérico/monetário usa `tabular-nums`, alinhamento à direita e unidade no cabeçalho.
- [ ] Fluxo principal de entrada de dados opera 100% pelo teclado sem colisão com atalhos do browser (com *Cheat Sheet* `Shift+?`).
- [ ] A interface não expõe informações de API, endpoints, códigos HTTP, nomes crus de banco ou jargões técnicos incompreensíveis para o funcionário (detalhes técnicos, quando necessários, ficam recolhidos apenas para suporte).
- [ ] Nenhum placeholder de caixa de texto/input/busca contém termos como `"exemplo"`, `"Exemplo:"`, `"Ex.:"`, `"ex.:"` ou `"por exemplo"` (usam valores plausíveis diretos, máscaras de formato ou instruções objetivas).
- [ ] Todo módulo especifica os estados *Loading/Skeleton*, *Empty* inicial, *Zero-filter*, *Erro com retry* e *Read-only*.
- [ ] *(Se houver módulo fiscal)* Nenhum documento fiscal emitido possui botão "Excluir" (apenas Cancelar/Inutilizar/Estornar).
- [ ] *(Se houver migração de Excel/legado)* Wizard prevê *dry-run*, erros por linha, `legacy_code` e rollback.
- [ ] Motion decorativo (tipo React Bits) está explicitamente restrito a login, seleção de empresa, onboarding e *empty states*, respeitando `prefers-reduced-motion`.
- [ ] O roadmap possui tarefas atômicas e *Verification Gates* objetivos (60 FPS no grid, massa sintética grande, teclado-only, WCAG AA, erro parcial em lote, conflito concorrente).
