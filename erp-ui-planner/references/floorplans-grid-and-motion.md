# Floorplans, Data Grids, Formulários, Performance e Política de Motion

Referência operacional baseada em SAP Fiori, Oracle Redwood, Nielsen Norman Group
(NN/g), IBM Carbon, Ant Design, Microsoft Fluent 2 / Dynamics 365, Odoo e ERPNext.

---

## 1. Os 4 Floorplans Padrão

| Floorplan | Quando Usar | Anatomia Obrigatória |
| :--- | :--- | :--- |
| **Overview Page** | Início por papel; gestão por exceção | Filtros globais no topo + grade de cards acionáveis (KPIs, "Top N críticos", tendências). Todo card navega para `List Report`, `Worklist` ou `Object Page`. |
| **List Report** | Grandes volumes de cadastro/movimentação | Filter Bar com visões salvas (*variants*) + Toolbar de ações + `<ErpDataGrid />` com paginação, exportação e *bulk actions*. |
| **Worklist** | Filas finitas de trabalho e aprovação | Contadores de pendência + abas simples (*A fazer / Em andamento / Concluídas*) + ações diretas na linha/lote com atualização imediata da fila. |
| **Object Page** | Ver, criar e editar 1 registro completo | Header com 3–4 fatos-chave + status/BPF + barra de âncoras/abas + seções lógicas + *Chatter*/Audit Log + **Draft Handling**. |

- **`Side Drawer` (Master-Detail):** usar ao clicar em linhas de `List Report`,
  `Worklist` ou busca global para inspecionar/editar rapidamente sem perder
  filtros nem posição do scroll.

---

## 2. Regras Obrigatórias de Data Grid (`<ErpDataGrid />`)

Baseadas nas 4 tarefas de tabela do NN/g (encontrar, comparar, ver/editar, agir):

### Tipografia, Cor e Alinhamento
- **Números tabulares obrigatórios:** `font-variant-numeric: tabular-nums;` em
  todos os valores numéricos, moedas, quantidades, datas e códigos.
- **Alinhamento semântico:**
  - Texto e descrições → **esquerda**
  - Números, valores monetários, percentuais e quantidades → **direita**
  - Unidades de medida → no **cabeçalho** (`Valor (R$)`, `Qtd (un)`), nunca repetidas em cada célula
  - Status/badges → **esquerda**, sempre com **ícone/rótulo + cor** (nunca só cor)
  - Ações contextuais → **extrema direita**
- **Contraste para 8h+/dia:** evitar `#000000` sobre `#FFFFFF` puro. Preferir
  cinza-chumbo (`#111827`) para texto principal, cinzas médios para metadados e
  divisores sutis (`#E5E7EB`).
- **Densidade configurável (persistida por usuário):**
  - *Compacto* (32–40px por linha) — foco backoffice denso
  - *Normal* (44px)
  - *Confortável* (48–56px)
- **Elementos fixos (*sticky/frozen*):** cabeçalho fixo no scroll vertical;
  checkbox + identificador principal (SKU/ID/Nome) fixos à esquerda; status/total/ações
  fixos à direita no scroll horizontal.
- **Resolução alvo de PME (`1280×720` / `1366×768`):** projetar para operar
  confortavelmente já em notebooks de escritório (inclusive com escala de 125% no
  Windows), usando sidebar colapsável, colunas *sticky* e densidade *Compacto*
  como padrão de backoffice.
- **Truncamento:** `...` com *tooltip* contendo o valor completo.

### Paginação, Teclado, Atalhos Anti-Colisão e Bulk Actions
- **Paginação explícita** (preferível a scroll infinito para auditoria e
  referência de página) + contagem total (ou modo cursor para milhões de linhas).
- **Virtualização de linhas e colunas** (ex.: TanStack Virtual) para manter **60 FPS**.
- **Debounce de 200–300ms** em busca e filtros.
- **Modelo de foco estilo planilha:** `Tab` entra no grid; setas navegam entre
  células; `Enter` edita/abre; `Esc` cancela edição ou limpa seleção; `Space`
  seleciona linha; `Shift + setas` seleciona intervalo; `Ctrl/Cmd + A` seleciona página.
- **Política de atalhos na web (anti-colisão):** nunca sequestrar atalhos vitais
  do browser (`Ctrl+W`, `Ctrl+T`, `Ctrl+N`, `Ctrl+P`, `Ctrl+R`). Padronizar
  `Ctrl+K` (Command Palette), `Alt+...`, teclas de função (`F2` editar, `F8`
  salvar/confirmar quando fizer sentido para migrantes de legado) ou sequências
  (`G` depois `P`), sempre acompanhados de um **modal de *Cheat Sheet* (`Shift+?`)**.
- **Bulk Actions:**
  - Barra contextual flutuante ao selecionar 1+ linhas mostrando contagem exata e escape (`Limpar`).
  - **Dilema entre páginas:** ao selecionar a página inteira, exibir banner explícito:
    *"50 itens desta página selecionados. Selecionar todos os N itens desta consulta"*.
  - Ações destrutivas exigem confirmação explícita (quantidade afetada / termo de confirmação).
  - Operações grandes rodam **assincronamente** com *toast* de progresso/Undo e
    **relatório de falhas parciais** baixável.

---

## 3. Formulários Complexos, RBAC e Auditoria

- **Labels sempre no topo** (melhor varredura e i18n).
- **Distinção simples vs. complexo (IBM Carbon):** destaque o essencial e use
  *progressive disclosure* para campos opcionais/avançados.
- **Validação em 3 camadas:** inline de formato → assíncrona/cruzada → **Sticky
  Error Summary** em formulários longos com salto direto ao campo.
- **Hard errors vs. Soft warnings:** diferenciar bloqueio real de alerta que
  permite prosseguir mediante confirmação registrada.
- **Draft & Autosave local-first:** indicador discreto (*"Salvo"*, *"Salvando..."*)
  + persistência em `IndexedDB` contra queda de aba/rede.
- **Concorrência otimista:** exibir **modal de conflito/diff** lado a lado ao
  salvar se outro usuário alterou o registro.
- **RBAC elegante:** campos só-leitura aparecem desabilitados com cadeado e motivo;
  ações destrutivas/sensíveis sem permissão são **ocultadas** (inclusive no `Ctrl+K`).
- **Audit Log humano:** timeline em linguagem natural (*"Quem mudou X de A para B
  quando"*), com histórico rápido por campo crítico e exportação filtrada.

### Inputs Críticos no Brasil & Hardware de Operação
- **CPF / CNPJ:** aceitar colagem com ou sem pontuação e prever **CNPJ alfanumérico**
  (não assumir máscara ou validação restrita a `\d{14}` em sistemas novos).
- **Moeda e números BR:** aceitar vírgula decimal e colagem de `1.234,56` sem
  corromper o valor; trafegar sempre em centavos inteiros ou string decimal canônica.
- **Datas sem bug de timezone:** datas puras (vencimento, validade de lote, emissão)
  trafegam como `YYYY-MM-DD` sem conversão UTC; timestamps exibem fuso local.
- **Tablet, Galpão e Leitor de Código de Barras (quando aplicável):** em telas de
  separação/conferência, usar alvos de toque ≥ 44px, foco contínuo no campo de
  leitura para scanners HID (USB/Bluetooth que enviam `Enter` ao final) e feedback
  visual/sonoro imediato de leitura válida vs. divergente.

### Linguagem de Negócio (Sem Dados Técnicos / API) e Placeholders
A interface é feita para o funcionário que opera o ERP 8h/dia, não para quem
programou o sistema:
- **Proibido expor na UI principal:**
  - Rotas, URLs ou nomes de endpoints (`/api/orders`, `POST`, `PATCH`).
  - Códigos HTTP crus ou termos de protocolo (`401`, `403`, `409 Conflict`, `500`, `timeout`, `etag`, `cursor`, `payload`, `idempotency_key`, `version`).
  - Nomes crus de tabelas/colunas/enums do banco ou API (`snake_case`, `order_status_id`, `legacy_code`, `null`, `undefined`, UUIDs/hashes técnicos sem uso operacional).
  - Stack traces, JSON bruto ou mensagens técnicas de validação de biblioteca.
- **Como escrever:** traduza sempre para o efeito prático na rotina do funcionário
  (*"Não foi possível salvar porque outra pessoa alterou este pedido. Compare as
  mudanças para decidir o que manter."*, *"Sem permissão para cancelar pedidos.
  Peça ao supervisor."*). Se houver necessidade real de suporte técnico (ex.:
  erro inesperado ou rejeição fiscal), mantenha **um bloco recolhido por padrão**
  (*"Detalhes técnicos para suporte"* / *"Copiar código para suporte"*).
- **Placeholders de caixas de texto e inputs:**
  - **Nunca** usar termos como `"exemplo"`, `"Exemplo:"`, `"Ex.:"`, `"ex.:"` ou
    `"por exemplo"` no texto de placeholder.
  - Use **valores plausíveis diretos**, **máscaras de formato** ou **instruções
    objetivas** (lembrando que placeholder nunca substitui o *label* no topo):

| Evitar | Usar |
| :--- | :--- |
| `Ex.: Dipirona 500mg` | `Dipirona 500mg` ou `Nome do produto` |
| `Exemplo: 12.345.678/0001-90` | `00.000.000/0000-00` |
| `Ex.: Buscar por nome ou CPF` | `Buscar por nome ou CPF` |
| `Ex.: Rua das Flores, 123` | `Rua das Flores, 123` ou `Logradouro e número` |
| `Exemplo: joao@empresa.com.br` | `nome@empresa.com.br` |

---

## 4. Estados de UI Obrigatórios (Fora do Caminho Feliz)

Todo módulo deve especificar explicitamente os 4 estados abaixo (evita improvisos
na implementação):
- **Loading:** *skeleton* preservando a geometria da tabela/header (evitar
  *layout shift* e spinner bloqueante de tela cheia).
- **Empty State inicial vs. Zero-Filter State:** diferenciar *"ainda não há
  cadastros"* (CTA de criação/importação) de *"nenhum item com os filtros ativos"*
  (CTA direto *"Limpar filtros"*).
- **Error State recuperável:** mensagem clara em linguagem de negócio (sem
  detalhes de API, endpoints ou códigos HTTP crus) + botão *"Tentar novamente"*
  sem limpar filtros nem destruir rascunhos abertos.
- **Read-Only / Sem permissão:** indicar de forma clara qual permissão ou papel
  impede a edição/ação.

---

## 5. Política Estrita de Motion e Uso Cirúrgico de React Bits

Em ERPs de uso contínuo (8h/dia), **velocidade percebida e conforto visual sempre
vencem efeitos artísticos**. Movimento só existe para comunicar **estado e
causalidade** — nunca para atrasar cliques ou competir com os dados.

### Onde micro-interações sutis (ex.: React Bits / Motion) SÃO bem-vindas
Usar com moderação extrema e duração curta (**100–180ms**, curvas suaves sem bounce):
1. **Tela de Login e Recuperação de Acesso:** fundo/detalhe sutil de identidade visual.
2. **Tela de Seleção de Empresa / Workspace:** transição limpa ao escolher o contexto.
3. **Onboarding e *Empty States*:** destaque discreto enquanto não há dados operacionais.
4. **Transições funcionais curtas de layout:** abertura/fechamento de `Side Drawer`,
   `Command Palette (Ctrl+K)`, barra flutuante de *Bulk Actions* e `Toast`.
5. **Feedback momentâneo de estado:** highlight breve (fade de ~600ms) na linha
   recém-criada/atualizada ou no campo focado por um erro.
6. **KPIs na `Overview Page`:** transição sutil apenas no carregamento inicial (opcional).
7. **Landing page comercial / vitrine do produto:** uso livre fora da app operacional.

### Onde animações decorativas são PROIBIDAS
- **Nunca** em Data Grids, células, linhas, ordenação, paginação ou scroll virtualizado.
- **Nunca** em inputs, selects, autocomplete, troca de abas ou entrada de itens de pedido/NF.
- **Nunca** usar shaders/partículas de fundo em telas de trabalho, *3D tilt* em cards
  operacionais, cursores customizados ou textos animados letra por letra (*split/blur/shiny text*)
  em cabeçalhos e títulos de módulo.
- **Regra obrigatória de acessibilidade:** respeitar sempre `@media (prefers-reduced-motion: reduce)`
  e oferecer preferência no perfil do usuário para *"Reduzir animações (modo instantâneo)"*.

---

## 6. Referências Visuais Reais (Calibração de Design)

Ao definir estética, densidade e espaçamentos, priorizar software real em produção
(evitar conceitos estáticos de Dribbble):
- **Linear:** sobriedade visual, tipografia, poucas bordas/sombras, velocidade e `Ctrl+K`.
- **Stripe Dashboard:** padrão-ouro em tabelas financeiras, filtros na URL, badges e ações de linha.
- **Mercury:** neutros confortáveis, calma visual e confiança para dados financeiros.
- **AG Grid Live Demos:** referência de fluidez e alta densidade tabular.
- **Odoo / ERPNext:** referências reais de ERP PME (*multi-view*, *Chatter*, *Awesome Bar*).
- **SAP Fiori Guidelines / IBM Carbon Storybook:** anatomia visual de floorplans e acessibilidade.
- **Catálogos de produção:** Mobbin, SaaS Frame, SaaS Interface e NicelyDone.
