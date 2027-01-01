# Templates de Saída do `erp-ui-planner`

Gere estes 3 arquivos em **`docs/ui-plan/`** (ou no diretório escolhido pelo
usuário) para entregar um planejamento completo, padronizado e pronto para ser
executado por agentes de código em qualquer ERP vertical. Se já existir
`docs/plan/` (ex.: gerado via `/plan-mvp`), referencie os mesmos IDs (`RF-XX`,
`ADR-XX`) sem duplicar especificações.

---

## Entregável 1: `docs/ui-plan/ui-ux-spec.md`

```markdown
# Especificação de UI/UX — [Nome do ERP / Vertical]

## 1. Contexto, Porte, Perfis (RBAC) e Regras de Negócio
- Vertical, porte (`Vertical Enxuto` | `ERP Comercial v1` | `Plataforma Multi-ERP`) e escopo do MVP:
- Perfis de usuário (8h/dia vs. esporádico) e matriz resumida de permissões:
- Resolução mínima alvo (`1280×720` / `1366×768`) e uso em tablet/galpão/scanner (se houver):
- Contexto multi-empresa PME:
- Origem de migração (Excel / legado / `legacy_code`):
- Documentos fiscais e impressos obrigatórios:

## 2. App Shell, Navegação e Atalhos
- Estrutura da Sidebar (módulos → itens) e comportamento colapsado em `1366×768`:
- Comportamento do Seletor de Empresa na Topbar:
- Escopos da Busca Global e comandos do `Ctrl+K` (filtrados por RBAC):
- Mapa de atalhos globais anti-colisão com o browser + *Cheat Sheet* (`Shift+?`):
- Política de Motion (confirmando restrição a login/empresa/onboarding/empty states + reduced motion):

## 3. Mapa de Telas por Floorplan
| Tela / Módulo | Floorplan | Entrada Principal | Ação Primária | Side Drawer? |
| :--- | :--- | :--- | :--- | :--- |
| ... | Overview / List Report / Worklist / Object Page | ... | ... | Sim/Não |

## 4. Especificação por Módulo (repetir para cada módulo do MVP)
### Módulo: [Nome]
- **List Report / Worklist:** colunas (tipo, alinhamento, `tabular-nums`, sticky), filtros padrão, visões salvas iniciais, ordenação default, bulk actions permitidas e atalhos de teclado.
- **Object Page:** fatos-chave do Header, etapas do BPF, seções/abas, regras de validação (hard vs. soft warnings), campos com *progressive disclosure*, draft/autosave e *Chatter*/Audit Log.
- **Estados de UI:** *Loading/Skeleton*, *Empty State* inicial, *Zero-filter* (com CTA *"Limpar filtros"*), *Error State* com *retry* (em linguagem de negócio, sem dados de API/HTTP crus) e modo *Read-only* sem permissão.
- **Linguagem da Interface e Placeholders:** confirmar que rótulos, mensagens, alertas e erros não exibem dados de API/técnicos (detalhes só recolhidos para suporte) e que placeholders de inputs/buscas não usam `"exemplo"` / `"Ex.:"` (usam valores plausíveis, máscaras ou instruções curtas).
- **Inputs Críticos & Hardware:** CPF/CNPJ (incluindo alfanumérico), moeda BR, datas `YYYY-MM-DD` e fluxo de scanner HID/tablet (quando aplicável).
- **Regras Fiscais / Regulatórias do Módulo:** *(omitir se não aplicável)*
- **Fluxo de Importação/Migração do Módulo:** colunas obrigatórias, chave de deduplicação e `legacy_code`. *(omitir se não aplicável)*
```

---

## Entregável 2: `docs/ui-plan/frontend-architecture.md`

```markdown
# Arquitetura de Frontend — [Nome do ERP / Vertical]

## 1. Organização do Código e Reutilização
- Topologia alinhada ao porte (repo único modular `src/erp-core/` vs. monorepo `@erp/*`) e árvore de pastas/pacotes:
- Fronteira de abstração (quais componentes mestres as telas consomem):

## 2. Stack e Design System
- Core, Data Grid, Formulários, Cache, URL State, Command Palette:
- Tokens (cores semânticas, contraste suave, tipografia `tabular-nums`, densidades, motion):

## 3. Camadas de Estado e Contratos de API
- Server State (chaves de cache com `orgId` e política de invalidação):
- URL State (parâmetros padronizados):
- Form State e Draft/Autosave (`IndexedDB`):
- Contrato de listagem server-side, erros estruturados (campo/SEFAZ), concorrência otimista (`409`) e idempotência:

## 4. Segurança, Sessão, Jobs e Impressão
- Implementação de RBAC na UI e reautenticação em modal sem perda de rascunho:
- Arquitetura de fila de jobs assíncronos (importação, lotes fiscais, exportação) e canal de atualização:
- Estratégia de PDF / impressão térmica:

## 5. Orçamento de Performance e Qualidade
- Metas (60 FPS no grid, latência de digitação, code splitting por módulo):
- Estratégia de testes (unitário, integração de grid/teclado, E2E + WCAG AA + massa sintética):
```

---

## Entregável 3: `docs/ui-plan/implementation-roadmap.md`

```markdown
# Roadmap de Implementação — [Nome do ERP / Vertical]

Cada marco deve listar **tarefas atômicas (`UI-x.y`)** com escopo claro de
arquivos (cabendo em 1 sessão/PR) e um **Verification Gate** objetivo.

## Marco 1 — Fundação Visual, Tokens e App Shell
- `UI-1.1`: Tokens semânticos, `tabular-nums`, densidades e `prefers-reduced-motion` (`...`)
- `UI-1.2`: App Shell responsivo a partir de `1280×720`/`1366×768`, Seletor de Empresa, `Ctrl+K` e `Shift+?` (`...`)
- **Verification Gate:** `typecheck` + `build` + checagem visual em `1366×768` + abertura/navegação do `Ctrl+K` por teclado.

## Marco 2 — Componentes Mestres (`<ErpDataGrid />`, `<ErpForm />`, Floorplans, `<RecordDrawer />`)
- `UI-2.1`: `<ErpDataGrid />` com virtualização, sticky columns, URL state, teclado estilo planilha e seleção entre páginas (`...`)
- `UI-2.2`: `<ErpForm />` com RHF+Zod, *Sticky Error Summary*, inputs BR, draft em `IndexedDB` e modal de conflito `409` (`...`)
- `UI-2.3`: Layouts dos 4 Floorplans + `<RecordDrawer />` + estados padrão (*skeleton/empty/zero-filter/error/read-only*) (`...`)
- **Verification Gate:** testes de integração de grid/teclado e formulário + stress test de scroll a 60 FPS com 50k linhas simuladas.

## Marco 3 — Infraestrutura Transversal (Multi-empresa, RBAC, Fiscal/Migração base)
- `UI-3.1`: Isolamento de cache por `orgId`, trava de troca com rascunho aberto e modal de reautenticação `401` (`...`)
- `UI-3.2`: RBAC na UI (`usePermission`) + Central de Jobs Assíncronos (`...`)
- `UI-3.3`: Componentes base de Fiscal BR / Wizard de Importação 5 etapas *(apenas se aplicável)* (`...`)
- **Verification Gate:** testes E2E de isolamento de empresa, bloqueio de permissão no `Ctrl+K` e expiração de sessão preservando rascunho.

## Marco 4 — 1º Vertical Slice End-to-End
- `UI-4.1`: 1 cadastro mestre (`List Report` + `Object Page` + `Side Drawer`) (`...`)
- `UI-4.2`: 1 fluxo operacional principal completo (`Worklist` / `Object Page` com BPF) (`...`)
- **Verification Gate:** teste E2E do fluxo completo **100% pelo teclado** + validação de todos os estados fora do caminho feliz.

## Marco 5 — Testes de Carga, Acessibilidade, Usabilidade e Cenários Extremos
- `UI-5.1`: Massa sintética grande (50k+ linhas, 200 itens em formulário), erro parcial em lote e conflito concorrente `409` (`...`)
- `UI-5.2`: Auditoria automatizada `axe-core` (WCAG 2.1/2.2 AA) e checagem de `prefers-reduced-motion` (`...`)
- **Verification Gate:** 0 violações críticas/sérias no `axe-core`, < 16ms de digitação em item de grade e todos os cenários extremos verdes.

## Marco 6 — Replicação Modular e Dashboards por Exceção
- `UI-6.1`..`UI-6.N`: Ordem dos demais módulos verticais + `Overview Page` orientada a exceções (`...`)
- **Verification Gate:** suite completa (`unit` + `integration` + `e2e`) + bundle splitting por módulo validado no build.
```
