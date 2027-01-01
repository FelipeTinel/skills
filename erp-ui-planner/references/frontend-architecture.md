# Arquitetura de Frontend para ERPs Verticais (React + TypeScript)

Use este guia na **Etapa 2 (Entrevista Arquitetural)** e na geração do documento
`frontend-architecture.md` para conectar o design da UI diretamente ao código real.

---

## 1. Roteiro de Levantamento Arquitetural (Perguntas Obrigatórias)

1. **Multi-ERP / Reutilização:** Vai manter vários ERPs verticais num **monorepo**
   (ex.: `pnpm workspaces` + Turborepo) compartilhando pacotes de UI/Core, ou em
   repositórios separados via registry privado?
2. **Base de Componentes:** Headless (`Radix UI` + `shadcn/ui` + Tailwind + CSS tokens)
   para controle total de teclado/fiscal, ou biblioteca pronta (`Ant Design` / `IBM Carbon`)?
3. **Contratos de API:** REST/JSON, GraphQL ou tRPC? Como o backend padroniza
   paginação (`page/limit` vs `cursor`), filtros, `sort`, `fields/select`, erros de
   validação por campo e concorrência (`version`/`etag`)?
4. **Roteamento & URL State:** Qual roteador (TanStack Router, React Router, Next.js App Router)?
   Empresa ativa vai na URL (`/org/:orgId/...`) ou em header/contexto?
5. **Jobs Assíncronos e Tempo Real:** Como o frontend acompanha lotes (NF-e, importação
   Excel, relatórios pesados) — *polling* inteligente, SSE ou WebSocket?
6. **Impressão e PDF:** Documentos (DANFE, boletos, apólices, etiquetas térmicas)
   são gerados no backend (PDF/ZPL) ou renderizados no client?
7. **Time e Testes:** Há designer dedicado ou o time dev implementa direto? Qual a
   cobertura mínima esperada (unitário, integração de grid/teclado, E2E)?

---

## 2. Topologia (*Right-Sizing*) e Arquitetura Multi-ERP

Escolha a topologia proporcional ao porte definido na Etapa 1 — mantendo **em ambos os casos** a mesma fronteira de abstração:

| Porte | Topologia Recomendada | Quando Evoluir |
| :--- | :--- | :--- |
| **Vertical Enxuto / ERP Comercial v1 (1 vertical)** | Repositório único modular com `src/erp-core/` (`ui-core`, `data-grid`, `forms`, `fiscal-ui`, `migration-ui`) isolado de `src/modules/*`. | Quando nascer o 2º ERP vertical ou um time separado de plataforma. |
| **Plataforma Multi-ERP (2+ verticais)** | Monorepo (`pnpm workspaces` + Turborepo) com pacotes `@erp/*` compartilhados entre `apps/*`. | Desde o início quando o compartilhamento já é requisito confirmado. |

### Estrutura de Referência para Plataforma Multi-ERP (Monorepo)

```text
erp-platform/
├── packages/
│   ├── design-tokens/          # Cores semânticas, densidade, tipografia (tabular-nums), motion
│   ├── erp-ui-core/            # Primitivos + AppShell, Floorplans, CommandPalette, RecordDrawer
│   ├── erp-data-grid/          # <ErpDataGrid /> (TanStack Table v8 + Virtual v3 + teclado + bulk)
│   ├── erp-forms/              # Engine RHF + Zod + StickyErrorSummary + Draft/IndexedDB + DiffModal
│   ├── erp-fiscal-ui/          # Máquina de estados NF-e/NFS-e, painel de tributos, tradutor SEFAZ
│   └── erp-migration-ui/       # Wizard CSV/XLSX 5 etapas (mapeamento, dry-run, relatório, rollback)
└── apps/
    ├── erp-seguros/            # Módulos verticais: apólices, endossos, sinistros, comissões
    └── erp-hospitalar/         # Módulos verticais: lotes/FEFO, ANVISA, consignação, pedidos/NF-e
```

### Regra de Fronteira de Abstração (Obrigatória)
- **Telas de módulo (`apps/*/src/modules/*`) NUNCA importam diretamente**
  `useReactTable`, `@tanstack/react-virtual` ou primitivos brutos de tabela/modal.
- Elas consomem **apenas os contratos internos**: `<OverviewPageLayout />`,
  `<ListReportLayout />`, `<WorklistLayout />`, `<ObjectPageLayout />`,
  `<ErpDataGrid />`, `<RecordDrawer />` e `<ErpForm />`.
- **Benefício:** evoluir de 5 mil para 5 milhões de linhas, trocar cursor/offset ou
  ajustar acessibilidade acontece num único pacote sem reescrever dezenas de telas.

---

## 3. Separação das 4 Camadas de Estado

| Camada | Ferramenta Padrão | O que Vive Aqui | Regra Crítica |
| :--- | :--- | :--- | :--- |
| **Server State** | `TanStack Query` | Listagens, objetos, KPIs, permissões, lotes | Cache por `[orgId, resource, queryParams]`; trocar de empresa invalida/isola o cache. |
| **URL State** | Router params / `nuqs` | Filtros, busca, ordenação, página, aba ativa, `drawerId`, `orgId` | F5, botão Voltar e compartilhamento de link preservam exatamente a visão. |
| **Form State** | `React Hook Form + Zod` | Campos em edição, arrays de itens (ex.: 200 itens na NF-e) | Usar inputs não-controlados / isolamento por linha (`useWatch` localizado) para não re-renderizar o formulário inteiro a cada tecla. |
| **Local / Draft State** | `IndexedDB` + Preferences | Rascunhos não salvos, densidade escolhida, largura/ordem de colunas, `prefers-reduced-motion` | Nunca perder digitação por queda de rede, crash de aba ou expiração de token. |

---

## 4. Contratos Padrão Backend ↔ Frontend

### Listagem Server-Side
```ts
type ListQuery = {
  orgId: string;
  page?: number;
  cursor?: string;
  limit: number;              // ex.: 25 | 50 | 100
  sort?: `${string}:${'asc' | 'desc'}`[];
  search?: string;
  filters?: Record<string, unknown>;
  fields?: string[];          // query shaping: só colunas visíveis
};

type ListResponse<T> = {
  items: T[];
  totalCount?: number;        // exato em PME; opcional/estimado em tabelas gigantes
  nextCursor?: string | null;
  facets?: Record<string, { value: string; count: number }[]>;
};
```

### Erros Estruturados & Concorrência Otimista
- **Validação e Regras Fiscais:** retornar `{ code, severity: 'error' | 'warning', fieldPath?, itemIndex?, userMessage, technicalDetail? }` para alimentar o *Sticky Error Summary* e focar o campo/item exato. Na interface, exibir apenas `userMessage` ao funcionário; `code` e `technicalDetail` ficam ocultos ou recolhidos apenas para suporte.
- **Concorrência (`409 Conflict`):** enviar `version` (ou `If-Match` / `updatedAt`) no `PUT/PATCH`. Em conflito, o backend retorna o estado atual para o frontend abrir o **Modal de Diff/Conflito**.
- **Idempotência:** enviar `Idempotency-Key` em ações irreversíveis ou financeiras/fiscais (emitir NF-e, aprovar pagamento, importar lote).

---

## 5. Sessão, RBAC, Jobs Assíncronos e Impressão

- **Sessão expirada sem perda de trabalho:** interceptador HTTP `401` tenta refresh;
  se exigir novo login, abre **modal de reautenticação sobre a tela atual** mantendo
  o formulário e rascunho intactos (nunca dar `window.location = '/login'` destruindo estado).
- **RBAC no client (UX, nunca única barreira de segurança):** hook `usePermission('invoice.cancel')`
  controla menu, rotas, `Ctrl+K`, botões e modo `readOnly` com motivo explicativo.
- **Central de Jobs Assíncronos:** widget discreto na Topbar listando jobs ativos/recentes
  (importações, lotes SEFAZ, exportações grandes) com progresso, cancelamento, retry e
  download de relatório de erros parciais.
- **Impressão e PDF:** preview em modal ou nova aba controlada; para etiquetas térmicas
  (ex.: lote hospitalar), prever ação direta de 1 clique (*Imprimir etiqueta*) e
  integração limpa com PDF/ZPL sem poluir o fluxo principal.

---

## 6. Orçamento de Performance e Estratégia de Testes

- **Budgets:**
  - Scroll do `<ErpDataGrid />` estável a **60 FPS** com 50.000+ linhas simuladas e 30+ colunas.
  - Digitação em linha de item de pedido/NF-e com latência visual **< 16ms** (sem travar com 200 itens).
  - *Code splitting* por módulo vertical (carregar módulo Financeiro não baixa bundle de Sinistros).
- **Pirâmide de testes da UI:**
  1. Unitários (Vitest): schemas Zod, cálculos de preview fiscal, formatação/parsing BR (`R$`, `dd/mm/aaaa`, CNPJ/CPF).
  2. Integração (Testing Library): `<ErpDataGrid />` (teclado, seleção entre páginas, filtros), `<ErpForm />` (*soft warning* vs *hard error*, draft).
  3. E2E (Playwright): fluxo completo do *Vertical Slice* **100% teclado**, RBAC restrito, erro parcial em lote, conflito concorrente e auditoria automatizada de acessibilidade (`axe-core`, WCAG 2.1/2.2 AA).
