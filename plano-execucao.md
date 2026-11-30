# Plano de Execução — Projeto 2: Análise de Performance SuperStore (Rota B)

**Trilha:** Dados e IA (Laboratória — Ativa sua Carreira / ATI003)  
**Modalidade:** Individual | **Ambiente de Dados:** Google Colab (Python) + Agente de IA (Gem)  
**Janela de Execução (Ritmo 2 Projetos):** 26/11/2026 (início) a 07/12/2026 (entrega e encerramento)

---

## Visão Geral do Fluxo de Trabalho

* **Google Colab (Python):** Fonte única da verdade para ingestão, auditoria de qualidade, limpeza, junções (`pd.merge`), cálculos de métricas, validações de hipóteses e geração de gráficos base.
* **Agente de IA (Gem):** Parceiro analítico e de documentação para estruturar problema/perguntas de negócio, sugerir cortes de exploração, apoiar interpretação de gráficos e refinar a narrativa executiva — sempre validado por código e evidências nos dados.

---

## Etapa 1: Entendimento do Negócio e Definição de Perguntas (Meta 0)
*Janela de referência: a partir de 26/11/2026*

1. **Contextualizar o cenário da SuperStore:** Mapear o papel de analista do hipermercado global, entendendo as frentes de vendas, rentabilidade e logística/operação.
2. **Mapear tabelas e chaves:** Identificar quais arquivos/tabelas compõem a base, o que cada tabela representa, colunas-chave para junção e a granularidade de cada linha.
3. **Co-criar problema e perguntas com o Gem:** Usar o Gem para desdobrar o objetivo de negócio em perguntas estratégicas claras (ex.: receita vs. lucro/margem, impacto de descontos, desempenho por categoria/subcategoria/região/segmento e gargalos logísticos/modos de envio).
4. **Definir critérios de validação:** Estabelecer que nenhuma resposta numérica ou conclusão será aceita sem cálculo e conferência no Google Colab.

---

## Etapa 2: Ingestão, Limpeza e Preparação no Google Colab (Metas 1 a 6)
*Janela de referência: 30/11/2026 (Limpeza da base de dados)*

1. **Meta 1 — Importar as tabelas no Google Colab:**
   * Carregar os datasets com `pandas` (`read_csv` / `read_excel`).
   * Inspecionar `shape`, `info()`, `head()`, nomes de colunas e conversão adequada de datas (`pd.to_datetime`) e valores numéricos.
2. **Meta 2 — Identificar e tratar valores nulos:**
   * Auditar quantidades e percentuais de nulos (`isna().sum()`, `isna().mean()`).
   * Decidir e documentar o tratamento de cada coluna (excluir, preencher ou manter com critério de negócio).
3. **Meta 3 — Identificar e tratar valores duplicados:**
   * Verificar linhas duplicadas completas e duplicidade por chaves de negócio/identificadores de linha/pedido.
   * Remover ou consolidar duplicatas com regra explícita para evitar dupla contagem de métricas.
4. **Meta 4 — Tratar valores atípicos em variáveis categóricas:**
   * Listar valores únicos e frequências (`value_counts(dropna=False)`) em colunas categóricas (categoria, subcategoria, segmento, região, modo de envio, localidade etc.).
   * Padronizar caixa, espaços, acentos/grafia e agrupar inconsistências ou categorias residuais quando fizer sentido.
5. **Meta 5 — Tratar valores atípicos em variáveis numéricas:**
   * Analisar estatísticas descritivas (`describe()`), percentis e distribuição de variáveis numéricas (vendas, lucro, desconto, quantidade, prazos etc.).
   * Diferenciar **erros reais** de **extremos legítimos de negócio** (por exemplo, lucro negativo em operações com desconto ou custos altos) antes de qualquer ajuste ou exclusão.
6. **Meta 6 — Unir tabelas com `MERGE`:**
   * Realizar `pd.merge()` definindo explicitamente o tipo de junção (`how`), chaves de ligação e `validate`.
   * Conferir contagem de linhas, integridade das chaves e ausência de explosão/duplicação indevida após o `merge`.
7. **Salvar base tratada:** Exportar/manter a base limpa e consolidada no ambiente para as próximas etapas.

---

## Etapa 3: Exploração, Análise de Perguntas e Visualização com IA (Metas 7 a 9)
*Janela de referência: 03/12/2026 (Exploração dos dados e visualização dos resultados)*

1. **Meta 7 — Criar um Agente no Gem para explorar os dados:**
   * Configurar o Gem com papel de analista de dados/parceiro estratégico, contexto da SuperStore, dicionário de variáveis e regra estrita de não inventar dados ou colunas inexistentes.
   * Enviar resumos estruturados gerados no Colab (esquema, estatísticas, tabelas agregadas e decisões de limpeza) em vez de despejar bases brutas sem critério.
2. **Meta 8 — Responder às perguntas de negócio junto com o Gem:**
   * Cruzar hipóteses e cortes sugeridos pelo Gem com cálculos exatos em Python no Colab.
   * Registrar pontos de atenção ou vieses identificados durante a revisão crítica das respostas da IA.
3. **Meta 9 — Visualizar e interpretar dados com apoio de agentes e ferramentas:**
   * Construir gráficos no Colab (`matplotlib`/`seaborn`) e/ou visualização em Google Sheets / Looker Studio.
   * Validar junto ao Gem a clareza visual, títulos, leitura dos gráficos e conexão direta de cada visual com uma pergunta de negócio.

---

## Etapa 4: Consolidação, Apresentação e Entrega Final (Meta 10)
*Janela de referência: 07/12/2026 (Entrega na plataforma e sessão de reflexão — Projeto 2)*

1. **Meta 10 — Estruturar e apresentar os resultados:**
   * **Contexto e perguntas de negócio:** Qual problema a SuperStore queria resolver.
   * **Preparação e qualidade dos dados:** Principais achados de nulos, duplicatas, outliers categóricos/numéricos e `merge` no Colab.
   * **Insights e recomendações:** O que os dados mostram e quais ações práticas o negócio pode tomar.
   * **Uso crítico da IA (Gem):** Como o agente acelerou exploração e documentação, e onde a validação humana foi decisiva.
2. **Revisão e entrega:** Conferir notebook organizado, documentação no repositório e envio na plataforma dentro do prazo.