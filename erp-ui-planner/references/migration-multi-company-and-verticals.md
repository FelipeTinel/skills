# Multi-Empresa PME, Migração (Excel + Legado) e Perfis Verticais

Carregue esta referência para ERPs multi-empresa voltados a PMEs e projetos cujos
usuários estão migrando de planilhas Excel ou sistemas legados.

---

## 1. Multi-Empresa para PMEs (Simples Agora, Seguro Sempre)

Objetivo: evitar o erro clássico de lançar documento, pedido ou sinistro no CNPJ errado.
- **Seletor persistente na Topbar:** exibe nome curto + CNPJ mascarado + **cor ou sigla
  identificadora sutil** para distinguir empresas parecidas num relance.
- **Isolamento de contexto:** trocar a empresa recarrega listagens e KPIs daquela empresa;
  se houver `Object Page` com rascunho não salvo, **bloquear a troca com modal de
  confirmação** (*Salvar rascunho / Descartar / Cancelar*).
- **Modo "Todas as empresas" (somente leitura):** disponível apenas para perfis de gestão
  em `Overview Pages` e consultas financeiras, exibindo coluna `Empresa` fixa e aviso claro
  de que criar/editar exige selecionar uma empresa específica.
- **Escopo explícito na URL:** impede vazamento de contexto quando o usuário abre duas
  empresas em abas diferentes do navegador.

---

## 2. Migração de Excel e Sistema Legado

Usuários resistem à troca quando perdem **velocidade**, **memória muscular** ou
**confiança nos números**. O planejamento deve incluir obrigatoriamente:

### Wizard de Importação Assistida (CSV / XLSX) em 5 Etapas
1. **Upload & Modelo:** download de planilha modelo + upload com tolerância a `;` e `,`,
   UTF-8/Latin-1, datas `dd/mm/aaaa` e números BR (`1.234,56`).
2. **Mapeamento Visual de Colunas:** ligar colunas da planilha aos campos do ERP com
   *auto-match* inteligente e opção de **salvar preset de mapeamento** para reuso.
3. **Pré-validação (*Dry Run*) sem gravar:** contadores (`X válidas · Y avisos · Z erros`),
   filtro *"mostrar só erros"* e mensagem legível por linha/coluna (ex.: `"Linha 48:
   validade '31/02/2026' inválida"`).
4. **Deduplicação:** regra explícita para registros existentes (*Ignorar / Atualizar /
   Criar novo*) por chave única (CNPJ/CPF, SKU, `legacy_code`).
5. **Execução Assíncrona, Rejeitadas & Rollback:** progresso não-bloqueante, download de
   planilha contendo **apenas as linhas com erro** (prontas para corrigir e reimportar) e
   **rollback do lote** enquanto os registros não tiverem movimentação vinculada.

### Paridade com Excel e Legado no Dia a Dia
- **`legacy_code` cidadão de primeira classe:** campo indexado, visível opcionalmente no
  grid e pesquisável na busca global e `Ctrl+K` (respeita códigos que a equipe decorou).
- **Visões Salvas (*Variants*):** substituem as "abas próprias" que cada funcionário tinha no Excel.
- **Colagem em lote (quando aplicável):** permitir colar blocos simples (`Código + Qtd`)
  direto do Excel em grades de itens/cotações.
- **Exportação limpa:** respeita filtros, ordenação e colunas ativas, preservando tipos
  numéricos/data reais no `.xlsx`.
- **Reconciliação pós-migração:** resumo de conferência (*Total de registros e soma de
  saldos importados*) para o usuário validar contra a planilha original.

---

## 3. Perfis Verticais de Referência

### Vertical A — Seguradora / Corretora
- **`Object Pages` centrais:** Apólice, Endosso, Sinistro, Cotação/Proposta, Segurado/Estipulante, Comissão/Repasse.
- **BPF crítico:** `Cotação` → `Proposta` → `Emitida/Vigente` → `Endosso / Sinistro` → `Renovação / Encerrada`.
- **`Overview` e `Worklist` (exceções):** apólices vencendo em 30/15/7 dias, parcelas em atraso, sinistros próximos do SLA, pendências documentais/vistorias.
- **Atenção especial na UI:** vigência, prêmio/IOF/franquia, coberturas, histórico de anexos/laudos/fotos no *Chatter*, busca rápida por nº de apólice antiga, CPF/CNPJ e placa/bem segurado.

### Vertical B — Venda de Materiais Hospitalares
- **`Object Pages` centrais:** Produto Médico, Lote, Cotação/Licitação, Pedido de Compra/Venda, Consignação/Kit Cirúrgico, NF-e.
- **BPF crítico:** `Cotação` → `Pedido` → `Separação por Lote/Validade (FEFO)` → `Faturamento NF-e` → `Entrega / Conferência / Devolução`.
- **`Overview` e `Worklist` (exceções):** lotes próximos do vencimento (FEFO), estoque mínimo, divergências de recebimento, notas rejeitadas na SEFAZ, consignações pendentes de acerto.
- **Atenção especial na UI:** **lote, validade, registro ANVISA e rastreabilidade** sempre destacados; fator de conversão de unidade (`cx ↔ un`) explícito para evitar erro de quantidade; tributação específica de saúde (isenções/ICMS-ST); impressão rápida de etiqueta de lote e DANFE.

### Template para Novas Verticais
Ao iniciar qualquer novo nicho, preencher sempre estes 5 itens antes de desenhar telas:
1. Objetos centrais (`Object Page`)
2. Ciclo de vida principal (`BPF`)
3. Top 5 exceções críticas (`Overview` / `Worklist`)
4. Campos regulatórios ou de alto risco de erro humano
5. Chaves de migração e documentos impressos/PDF obrigatórios
