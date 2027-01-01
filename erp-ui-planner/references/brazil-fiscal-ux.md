# Padrões de UX para Fiscal Brasileiro (NF-e, NFS-e, Tributos, SPED)

Carregue esta referência sempre que o ERP vertical emitir documentos fiscais ou
calcular impostos complexos no Brasil.

---

## 1. Máquina de Estados Explícita (Header + BPF)

Exibir o estágio do documento no topo da `Object Page` com badge (cor + ícone + texto):

`Rascunho` → `Validado` → `Transmitindo` → `Autorizado` | `Rejeitado` | `Cancelado` | `Inutilizado`

- **Eventos vinculados** (Carta de Correção / CC-e, Manifestação, Devolução, Estorno)
  aparecem na timeline do documento e em aba própria.
- **Proibição absoluta:** **nunca** exibir botão *"Excluir"* em documento fiscal já
  transmitido/autorizado. Expor apenas ações legalmente válidas (*Cancelar* dentro do
  prazo com justificativa mínima exigida, *Inutilizar numeração* ou *Emitir NF-e de
  Devolução/Estorno*).

---

## 2. Progressive Disclosure na Tributação por Item

Formulários fiscais ficam inusáveis quando mostram 25 colunas tributárias de uma vez:
- **Visão principal do grid de itens:** apenas Produto/SKU, Qtd, Un, Valor Unitário,
  Desconto, Total e CFOP (navegável 100% por teclado).
- **Detalhe tributário recolhível** (painel expansível na linha ou `Side Drawer` do item):
  NCM, CEST, Origem, CST/CSOSN, ICMS, ICMS-ST, IPI, PIS, COFINS e campos de transição
  tributária (IBS/CBS quando aplicável).
- **Indicador de origem da regra:** badge discreto por item/campo informando
  `Regra automática` vs. `Editado manualmente (override)` com botão *"Restaurar regra"*.

---

## 3. Painel Fixo de Totais & Pré-Validação

- **Sticky Summary:** manter sempre visível (lateral ou rodapé fixo) Base de Cálculo,
  Impostos destacados, Frete/Seguro/Outras despesas, Descontos e Valor Total da NF.
- **Pré-validação antes de transmitir:**
  - *Hard errors* bloqueiam envio (NCM inválido, CNPJ/IE incorreto, divergência de
    arredondamento, certificado A1 expirado).
  - *Soft warnings* pedem confirmação consciente (ex.: certificado vence em 10 dias,
    margem negativa, cliente próximo ao limite de crédito).

---

## 4. Tradução Acionável de Rejeições SEFAZ e Lotes

- Nunca mostrar apenas XML bruto, payload de API, código HTTP ou código seco (`Rejeição 528`).
- Padrão de cartão de rejeição:
  1. **Resumo humano:** *"ICMS do item #4 não confere com a base de cálculo."*
  2. **Ação direta:** botão *"Ir para Item #4 → Aba ICMS"* que abre e foca o campo culpado.
  3. **Detalhes técnicos (recolhido por padrão):** código SEFAZ, protocolo, XML de envio/retorno e
     botão *"Copiar diagnóstico para suporte"*.
- **Faturamento/Transmissão em lote:** fila assíncrona com status individual por nota
  (`Autorizada`, `Rejeitada`, `Em processamento`), botão de *retry* apenas nas
  rejeitadas e `Worklist` dedicada de *"Pendências Fiscais"*.
