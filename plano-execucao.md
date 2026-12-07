# Plano de Execução — Projeto 2: Análise de Performance SuperStore (Rota B)

**Trilha:** Dados e IA (Laboratória — Ativa sua Carreira / ATI003)  
**Modalidade:** Individual | **Ambiente de Dados:** Python (Jupyter / Google Colab) + Agente de IA (Gem)  
**Janela de Execução (Ritmo 2 Projetos):** 26/11/2026 (início) a 07/12/2026 (entrega e encerramento)

---

## Visão Geral do Fluxo de Trabalho

- **Python (Jupyter / Google Colab):** Fonte única da verdade para ingestão, auditoria de qualidade, limpeza, junções (`pd.merge`), cálculos de métricas, validações de hipóteses e geração de gráficos base.
- **Agente de IA (Gem):** Parceiro analítico e de documentação para estruturar problema/perguntas de negócio, auditar qualidade da preparação, sugerir cortes de exploração, apoiar interpretação de gráficos e refinar a narrativa executiva — sempre validado por código e evidências nos dados.

---

## Etapa 1: Entendimento do Negócio e Definição de Perguntas (Meta 0) — ✅ Concluída
*Janela de referência: 26/11/2026*

1. **Contextualizar o cenário da SuperStore:** Mapeado o papel de analista do hipermercado global e as demandas específicas de Sofia Martins (Operações), Diego Ramírez (Vendas) e Ana Ferreira (Logística).
2. **Mapear tabelas e chaves:** Identificadas as bases `superstore_order.csv` (`19.960 x 15`) e `superstore_shipping.csv` (`19.960 x 5`), com granularidade por item-pedido na chave composta `['order_id', 'product_id']`.
3. **Co-criar problema e perguntas com o Gem:** Estruturadas as três perguntas norteadoras (`P1` Descontos/Segmentos, `P2` Logística/Modos de Envio/Categorias e `P3` Geografia/Estoque/Expansão).
4. **Definir critérios de validação:** Estabelecida a regra de *human-in-the-loop* com validação obrigatória em Python antes de aceitar qualquer número ou conclusão.

---

## Etapa 2: Ingestão, Limpeza e Preparação em Python (Metas 1 a 6) — ✅ Concluída
*Janela de referência: 30/11/2026 a 06/12/2026*

1. **Meta 1 — Importar e padronizar colunas:**
   - Bases carregadas com `pandas` e cabeçalhos padronizados para `snake_case` minúsculo (`Sales` → `sales`, `customer_ID` → `customer_id`).
2. **Meta 2 — Identificar e tratar valores nulos:**
   - Mapeados `22` nulos exclusivamente em `sales` (`df_order`) e `0` nulos em `df_shipping`. Registros mantidos com `NaN` para preservar a integridade das métricas de `profit`, `quantity` e `shipping_cost`.
3. **Meta 3 — Identificar e tratar valores duplicados:**
   - Removidas `5` duplicatas exatas em `df_order` (`0` em `df_shipping`) e `16` duplicatas na chave composta `['order_id', 'product_id']` em cada tabela (`keep='first'`), reduzindo ambas para `19.944` registros únicos e eliminando a inflação de `+32` linhas no cruzamento.
4. **Meta 4 — Tratar valores atípicos em variáveis categóricas:**
   - Padronizados espaços e caixa baixa em todas as variáveis de texto e unificadas as siglas `'br'` → `'brazil'` e `'mx'` → `'mexico'` em `country` (141 países únicos).
5. **Meta 5 — Tratar valores atípicos em variáveis numéricas:**
   - Auditadas distribuições e limites IQR (`profit` com Q1 `0,00`, Q3 `36,72` e IQR `36,72`). Preservados os `4.905` registros de prejuízo operacional associados a descontos e isolados `6` casos com `discount == 0` para rastreabilidade.
6. **Meta 6 — Unir tabelas com `MERGE`:**
   - Executado `pd.merge(df_order, df_shipping, on=['order_id', 'product_id'], how='left')`, gerando `df_final` com `19.944` linhas, `18` colunas e `0` linhas sem `shipping_cost`.

---

## Etapa 3: Exploração, Análise de Perguntas e Visualização com IA (Metas 7 a 9) — 🔄 Em Execução
*Janela de referência: 03/12/2026 a 06/12/2026*

1. **Meta 7 — Configurar e validar com o Agente Gem:** ✅ Concluída
   - Gem configurado e utilizado para auditar o notebook da Parte 1, validando os impactos da deduplicação, padronização de colunas e unificação de países.
2. **Meta 8 — Responder às perguntas de negócio junto com o Gem:** 🔄 Próximo passo
   - Criar métricas derivadas (`margem_lucro`, `peso_frete`, `dias_envio`) em `df_final` e calcular as tabelas agregadas para responder `P1`, `P2` e `P3`.
   - Submeter os resumos numéricos ao Gem para explorar padrões, riscos e contrapontos antes de fechar as conclusões.
3. **Meta 9 — Visualizar e interpretar dados:** ⏳ Pendente
   - Construir gráficos em `matplotlib` / `seaborn` (desconto vs. lucro, custo/modo de envio por categoria, desempenho por segmento e top/bottom países) e validar a leitura visual com o Gem.

---

## Etapa 4: Consolidação, Apresentação e Entrega Final (Meta 10) — ⏳ Pendente
*Janela de referência: 07/12/2026 (Entrega na plataforma e encerramento)*

1. **Meta 10 — Estruturar e apresentar os resultados:**
   - Preencher a Seção 6 da `ficha-tecnica.md` e a Seção 2.4 do notebook com os achados numéricos validados, limitações e recomendações acionáveis para a diretoria.
2. **Revisão e entrega:**
   - Conferir execução limpa de todas as células do notebook, atualizar repositório e submeter o link do notebook e a ficha técnica na plataforma até **07/12/2026**.