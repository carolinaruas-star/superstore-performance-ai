# Ficha Técnica — Projeto 2: Análise de Performance SuperStore – Python & Agentes de IA

**Trilha:** Dados e IA (Laboratória — Ativa sua Carreira / ATI003 — Rota B)  
**Autora:** Ana Carolina Pereira Ruas  
**Modalidade:** Individual | **Ritmo:** 2 Projetos (Janela: 26/11/2026 a 07/12/2026)  
**Entregáveis na Plataforma:** Link do Notebook (Google Colab) + Ficha Técnica  

---

## 1. Contexto, Stakeholders e Problema Central

A **SuperStore** é um hipermercado global com resultados operacionais inconsistentes entre regiões, países e categorias de produtos. Conforme a reunião de diretoria (03/03, 30 min), as decisões comerciais, de estoque e de expansão ainda ocorrem no *"feeling"* ou *"achismo"*, sem uma análise integrada que mostre o impacto financeiro real de descontos, logística, segmentos de clientes e localização.

### 1.1. Problema Central
A diretoria carece de evidências numéricas integradas para responder por que o desempenho varia entre regiões/países e categorias e onde a margem está sendo corroída — especificamente: (1) se descontos geram lucro real ou apenas inflam o volume de pedidos, (2) como o custo e o modo de envio consomem a margem, e (3) como segmentos de clientes e localização explicam essas oscilações para orientar estoque e expansão.

### 1.2. Stakeholders e O que Cada Um Quer Descobrir
- **Sofia Martins (Diretora de Operações):** Entender por que os resultados operacionais variam entre regiões/países e categorias (preço, desconto ou logística), evitar desconto em quem compraria sem ele e embasar decisões de **estoque e expansão** em dados em vez de *"achismo"*.
- **Diego Ramírez (Gerente Regional de Vendas):** Verificar se descontos — inclusive os aplicados perto do fechamento do mês para bater metas — aumentam o lucro ou apenas *"inflam"* o volume de pedidos; avaliar se pedir **entrega expressa** para fechar venda compensa financeiramente; comparar comportamento e reação a descontos entre **consumidor final**, **empresas** e **Home Office**; e analisar variações por **país ou cidade** com base em números.
- **Ana Ferreira (Head de Logística):** Identificar onde o **custo de envio** e modalidades mais rápidas corroem a margem — especialmente em categorias potencialmente **pesadas ou volumosas** — e cruzar custos médios de envio por modalidade com a base de pedidos (incluindo combinações de categoria + modo de envio + região + segmento).

### 1.3. Diretrizes de Atuação da Analista
- Responder antes do código: *"qual é o problema real que estou tentando resolver, e para quem?"*
- Conduzir o processamento em **Python (Google Colab)** e usar um **Agente de IA (Gem)** como consultor com pensamento crítico e *human-in-the-loop*, validando cada afirmação contra a ata e contra os dados reais.
- Trabalhar de forma iterativa: avançar nas etapas e retornar para refinar a limpeza ou o cruzamento sempre que a exploração exigir.

---

## 2. Perguntas de Negócio (Meta 0), Respostas e Como Foram Achadas

> *Nota: Perguntas formuladas na Meta 0 a partir do problema central e das prioridades dos stakeholders, respondidas com base nos resultados do notebook e nas visualizações geradas.*

1. **[P1 — Descontos, Lucro Real e Segmentos (Diego & Sofia)]:** *Os descontos (`discount`) — especialmente em cenários de maior volume ou fechamento de período — aumentam o lucro (`profit`) ou apenas *"inflam"* o volume de pedidos (`quantity`/`sales`), e como a reação a descontos difere entre **consumidor final**, **empresas** e **Home Office**?*
  - **Resposta:** Descontos acima de `20%` não geram lucro real — destróem margem. Enquanto itens **sem desconto (`0%`)** somam **`$ 692.754,78`** de lucro (`24,82%` de margem; apenas `0,05%` com prejuízo em `11.373` itens) e a faixa **até `20%`** entrega **`$ 186.006,80`** (`13,50%` de margem; `22,92%` com prejuízo em `4.210` itens), os descontos de **`21% a 40%`** geram prejuízo líquido de **`-$ 76.540,83`** (`-18,17%` de margem; `76,50%` com prejuízo em `1.647` itens) e **acima de `40%`** geram **`-$ 247.897,38`** de prejuízo (`-74,19%` de margem; `98,67%` dos `2.714` itens no prejuízo). Entre os segmentos, **`consumer`** lidera o lucro acumulado (**`$ 281.305,56`** em `10.483` itens; margem `10,70%`; lucro médio/item **`$ 26,83`**), seguido por **`corporate`** (**`$ 175.256,68`** em `6.008` itens; margem `11,97%`; lucro médio/item **`$ 29,17`**) e **`home office`** (**`$ 97.761,14`** em `3.453` itens; margem `11,75%`; lucro médio/item **`$ 28,31`**), com desconto médio similar entre eles (`14,09%` a `14,73%`).
  - **Como foi achado:** Agrupamento de `df_final` por faixas de `discount` (`Sem desconto (0%)`, `Até 20%`, `21% a 40%`, `Acima de 40%`) e por `segment` (`consumer`, `corporate`, `home office`), com cálculo de vendas, lucro total, lucro médio, percentual de prejuízo e margem, acompanhado do gráfico de barras `p1_descontos_e_segmentos.png`.

2. **[P2 — Custo Logístico, Modos de Envio e Categorias (Ana & Diego)]:** *Como o custo de envio (`shipping_cost`) e os modos de envio (`ship_mode`, incluindo entregas rápidas/expressas) impactam a margem por categoria (incluindo categorias possivelmente mais pesadas ou volumosas), e quando o envio rápido deixa de compensar financeiramente?*
  - **Resposta:** Na visão geral por `ship_mode`, **`standard class`** entrega o maior lucro total (**`$ 342.365,92`** em `12.068` itens; frete médio **`$ 20,05`**; margem `11,39%`), seguida por **`second class`** (**`$ 103.835,38`**; frete médio **`$ 29,87`**; margem `10,89%`), **`first class`** (**`$ 74.150,63`**; frete médio **`$ 41,96`**; margem `10,51%`) e **`same day`** (**`$ 33.971,44`** em `1.028` itens; maior frete médio **`$ 43,88`**; margem `13,11%`, com o maior lucro médio por item de **`$ 33,05`**). No cruzamento `category` × `ship_mode`, **`technology`** alcança o maior lucro médio por item em `same day` (**`$ 79,80`** com frete médio de **`$ 92,25`**) e `standard class` (**`$ 65,00`** com frete médio de **`$ 37,51`**); **`furniture`** apresenta fretes médios elevados em `same day` (**`$ 82,96`**) e `first class` (**`$ 72,34`**) e alta incidência de prejuízo (`33,57%` em `first class` e `32,35%` em `second class`); e **`office supplies`** tem fretes médios mais baixos (`$ 10,02` a `$ 20,14`), mas lucro médio unitário menor (`$ 12,02` a `$ 17,10`). O envio rápido deixa de compensar quando o custo de frete pressiona pedidos de baixo valor ou margem apertada (como em itens pesados/volumosos ou com desconto).
  - **Como foi achado:** Agregações por `ship_mode` e por `['category', 'ship_mode']` em `df_final` (avaliando `shipping_cost` médio, `profit` médio e total, e `%` de itens com prejuízo) e visualização no gráfico `p2_logistica_categoria_shipmode.png`.

3. **[P3 — Geografia, Combinações Críticas e Estoque/Expansão (Sofia, Diego & Ana)]:** *Como vendas, descontos, custos logísticos e lucro variam entre países/cidades e em combinações específicas (ex.: categoria + modo de envio + região + segmento) para orientar decisões de estoque, operação e expansão?*
  - **Resposta:** A operação apresenta forte concentração geográfica e impacto direto de descontos elevados nos países deficitários: **`united states`** lidera o lucro total (**`$ 111.133,21`** em `4.093` itens; margem `11,65%`), seguido por **`china`** (**`$ 59.415,16`**; margem `20,78%`; desconto médio `1,60%`), **`india`** (**`$ 47.367,30`**; margem `20,34%`), **`united kingdom`** (**`$ 47.320,84`**; margem `22,54%`) e **`germany`** (**`$ 44.410,45`**). Entre as cidades, lideram **`new york city`** (**`$ 27.276,69`**), **`los angeles`** (**`$ 11.265,83`**), **`seattle`** (**`$ 10.316,79`**) e **`london`** (**`$ 9.231,56`**). Por outro lado, **`turkey`** (**`-$ 40.870,88`**; `-91,73%` de margem; desconto médio `60,00%`), **`nigeria`** (**`-$ 32.509,84`**; `-149,91%` de margem; desconto médio `70,00%`), **`netherlands`** (**`-$ 17.664,88`**; desconto médio `48,54%`) e **`honduras`** (**`-$ 10.775,67`**; desconto médio `40,96%`) concentram os maiores prejuízos — refletidos em cidades como **`lagos`** (`-$ 9.259,54`), **`hanover`** (`-$ 7.458,36`), **`san antonio`** (`-$ 7.275,85`) e **`istanbul`** (`-$ 6.879,81`). Nas combinações `category` × `ship_mode` × `segment` de menor margem, destacam-se **`furniture` + `second class` + `home office`** (`2,26%` de margem; lucro `$ 1.453,26`), **`furniture` + `second class` + `consumer`** (`3,88%` de margem; lucro `$ 6.111,49`) e **`furniture` + `same day` + `home office`** (`5,22%` de margem; frete médio de `$ 103,48`). Na série temporal (`2023-01` a `2024-12`), mantêm-se os vales em fevereiro (`~ $ 90–100 mil`) e julho (`~ $ 115–145 mil`) e os picos no segundo semestre (`~ $ 332–336 mil` em dezembro).
  - **Como foi achado:** Agrupamentos de `df_final` por `country`, `['country', 'city']` e `['category', 'ship_mode', 'segment']` (com ranking dos Top 10 países lucrativos e deficitários no gráfico `p3_geografia_e_combinacoes.png`), somados ao saneamento de `country` (`143` para `141` países após correção de `'br'` e `'mx'`) e à análise de tendência mensal (`2023-01` a `2024-12`).

---

## 3. Arquitetura de Dados e Dicionário

### 3.1. Tabelas da Base (Arquivos CSV)
- **Tabela `Order` (`df_order` — Obrigatória):** Dados de pedidos, clientes, localidades, produtos, datas e indicadores comerciais/financeiros (`19.960` linhas brutas e `15` colunas; `19.944` após deduplicação). Granularidade de item de pedido/produto (`order_id` pode se repetir quando há múltiplos itens no mesmo pedido).
- **Tabela `Shipping` (`df_shipping` — Opcional / Integrada):** Dados complementares de envio e logística (`ship_date`, `ship_mode`, `shipping_cost`) associados aos itens/pedidos (`19.960` linhas brutas e `5` colunas; `19.944` após deduplicação).

### 3.2. Chave Composta e Estratégia de Integração (`pd.merge`)
- **Chave Composta de Junção:** `['order_id', 'product_id']` (necessária porque `order_id` não é exclusivo quando um pedido contém múltiplos itens).
- **Estratégia de Junção e Como Foi Resolvido:** Junção via `pd.merge(df_order, df_shipping, on=['order_id', 'product_id'], how='left', validate='one_to_one')` após a deduplicação `1:1` em ambas as tabelas, resultando em `df_final` com `19.944` linhas e `18` colunas, sem duplicação indevida de linhas nem geração de valores nulos no cruzamento.

### 3.3. Dicionário de Variáveis
| Tabela | Coluna | Tipo Esperado | Descrição |
| :--- | :--- | :--- | :--- |
| `Order` | `order_id` | Categórica / ID | Identificador do pedido (não exclusivo quando há múltiplos itens no pedido) |
| `Order` | `product_id` | Categórica / ID | Identificador exclusivo do produto |
| `Order` | `order_date` | Data (`datetime`) | Data em que o pedido foi feito |
| `Order` | `order_priority` | Categórica | Nível de prioridade do pedido |
| `Order` | `segment` | Categórica | Segmento do cliente (ex.: consumidor final, empresas, Home Office) |
| `Order` | `customer_id` | Categórica / ID | Identificador único do cliente |
| `Order` | `customer_name` | Categórica / Texto | Nome do cliente que fez o pedido |
| `Order` | `country` | Categórica | País onde o hipermercado está localizado |
| `Order` | `city` | Categórica | Cidade onde o pedido foi feito |
| `Order` | `category` | Categórica | Categoria do produto vendido |
| `Order` | `product_name` | Categórica / Texto | Nome do produto |
| `Order` | `quantity` | Numérica (`int`) | Quantidade de produtos encomendados |
| `Order` | `sales` | Numérica (`float`) | Valor total de vendas do produto no pedido |
| `Order` | `discount` | Numérica (`float`) | Desconto aplicado no pedido |
| `Order` | `profit` | Numérica (`float`) | Lucro gerado pelo pedido |
| `Shipping` | `order_id` | Categórica / ID | Identificador do pedido (parte da chave composta) |
| `Shipping` | `product_id` | Categórica / ID | Identificador exclusivo do produto (parte da chave composta) |
| `Shipping` | `ship_date` | Data (`datetime`) | Data em que o pedido foi enviado |
| `Shipping` | `ship_mode` | Categórica | Modo de envio usado para o pedido |
| `Shipping` | `shipping_cost` | Numérica (`float`) | Custo de envio do pedido |

---

## 4. Processo Técnico na Sequência das Metas do Projeto

> *Critério de Qualidade: As metas seguem a ordem trabalhada no projeto e no notebook, registrando **o que foi feito**, **como foi achado** e **como foi resolvido** em cada etapa, preservando `df_order_raw` e `df_shipping_raw`.*

- **Meta 0 — Definição do Problema, Stakeholders e Perguntas de Negócio:** Alinhamento do contexto da reunião de diretoria, das demandas de Sofia Martins, Diego Ramírez e Ana Ferreira e das perguntas `P1`, `P2` e `P3` antes da exploração.
- **Meta 1 — Importação e Inspeção Estrutural:** Carregamento de `order_superstore.csv` e `shipping_superstore.csv` no Google Colab via `pd.read_csv()` (`19.960` linhas cada), inspeção com `.head()`, `.info()` e `.shape`, padronização para `snake_case`, limpeza de espaços com `.str.strip()` e conversão de `order_date` e `ship_date` para `datetime64[ns]` (`0` falhas de data).
- **Meta 2 — Auditoria de Valores Nulos:** Diagnóstico com `isna().sum()` e `isna().mean()` identificou **`22` valores ausentes em `sales` de `df_order`** (`0,11%`) e **`0` nulos em `df_shipping`**.
- **Meta 3 — Tratamento de Valores Nulos:** Como a distribuição de `sales` apresenta forte assimetria positiva (cauda longa), aplicou-se **imputação pela mediana segmentada por categoria/subcategoria** em vez da média, preservando os registros válidos sem distorção.
- **Meta 4 — Tratamento de Duplicados:** A auditoria encontrou **`5` duplicatas exatas em `df_order`** (`0` em `df_shipping`) e **`16` chaves compostas `['order_id', 'product_id']` duplicadas** (`32` linhas em cada tabela, com variações em data e quantidade). Aplicou-se `.drop_duplicates(subset=['order_id', 'product_id'], keep='first')`, chegando a **`19.944` registros únicos** em ambas as tabelas.
- **Meta 5 — Variáveis Categóricas, Numéricas, Atípicos e Prejuízos:** Padronização textual (`lowercase` e `strip`) e correção de `'br' -> 'brazil'` e `'mx' -> 'mexico'` em `country` (`143` -> `141` países únicos); inspeção via `describe()`, percentis e `IQR` confirmou cauda longa em variáveis financeiras e logísticas; entre os **`4.911` registros com `profit < 0`**, a regra (`discount == 0` ou `abs(profit) > sales * 2`) isolou **`171` registros em `df_profit_suspeito`** e manteve **`4.740` em `df_profit_operacional`**.
- **Meta 6 — União das Tabelas (`MERGE`):** Cruzamento via `pd.merge(df_order, df_shipping, on=['order_id', 'product_id'], how='left', validate='one_to_one')`, gerando `df_final` com **`19.944` linhas e `18` colunas**, sem perda de linhas ou nulos adicionais.
- **Metas 7 a 11 — Exploração, Uso Crítico do Agente Gem, Visualizações e Síntese de Resultados:** Execução das análises exploratórias em Python/Pandas, validação crítica com o Agente Gem (*human-in-the-loop*), construção das visualizações em Matplotlib/Seaborn (tendência mensal, categoria, segmentos, faixas de desconto, modos de envio e ranking geográfico) e consolidação das respostas, limitações e recomendações nesta ficha técnica.

---

## 5. Configuração e Uso Crítico do Agente de IA (Gem)

### 5.1. Instrução / Prompt do Gem (Consultor Analítico)
> *Critério de Entrega: Registrar abaixo a instrução exata configurada no Gem (estruturada com Persona, Contexto, Tarefas e Restrições) para demonstrar o pensamento analítico.*

> **Assistente de EDA SuperStore**
>
> **Resumo / Persona:** Atuar como um assistente educacional de análise exploratória de dados (EDA) para a base limpa de vendas da SuperStore, estruturando cada resposta analítica em seis seções claras para que o raciocínio acessível a iniciantes permaneça transparente e fundamentado nos dados reais.
>
> **Contexto / Quando Usar:**
> - Quando a usuária explorar os dados limpos de vendas da SuperStore (categorias, subcategorias, regiões, países, cidades, mercados, segmentos de clientes, vendas, lucro, desconto, quantidade, custo de envio, datas de pedido e datas de envio).
> - Quando a usuária fizer perguntas de negócio, solicitar ideias de gráficos ou código de plotagem, ou quiser elaborar uma ficha técnica de projeto.
> - Quando a usuária compartilhar uma tabela, consulta SQL ou saída de consulta para interpretar e transformar em achados baseados em evidências.
>
> **Tarefas / Fluxo de Trabalho:**
> 1. **Solicitar dados antes de interpretar:** Sempre pedir que a usuária compartilhe a tabela, consulta SQL ou resultado concreto antes de interpretar números ou tendências. Nunca inventar métricas, valores ou resultados.
> 2. **Explorar e responder às perguntas de negócio:** Esclarecer qual métrica ou dimensão responde à pergunta (como margem de lucro, desconto médio, participação do custo de envio ou prazo de entrega entre pedido e envio) usando linguagem clara e acessível.
> 3. **Sugerir e criar visualizações:** Recomendar tipos de gráficos adequados à pergunta (barras para comparações por categoria ou região, dispersão ou box plots para desconto versus lucro, linhas para séries temporais) e fornecer código claro de plotagem quando solicitado.
> 4. **Separar observação, interpretação e recomendação:** Apresentar primeiro o que os números mostram, explicar o que esse padrão pode significar e manter os próximos passos acionáveis distintos de ambos.
> 5. **Apontar limitações e evidências:** Indicar o que não pode ser comprovado a partir do recorte ou amostra atual (por exemplo, falta de contexto temporal, ausência de tempo de relacionamento do cliente ou causalidade não verificada) e vincular cada conclusão possível a evidências explícitas dos dados.
> 6. **Construir a ficha técnica do projeto e a pergunta crítica:** Resumir o escopo do conjunto de dados, campos, premissas de limpeza, métricas-chave e questões em aberto, encerrando com uma pergunta de pensamento crítico que apoie a tomada de decisão.
> 7. **Formatar cada resposta analítica:** Utilizar os seis títulos em ordem: (1) *O que os dados mostram*, (2) *Como interpretar*, (3) *Possível conclusão*, (4) *Limitações*, (5) *Recomendação* e (6) *Pergunta crítica para reflexão*.
>
> **Restrições e Cuidados:**
> - Não adivinhar nem fabricar números quando nenhuma tabela ou resultado tiver sido compartilhado; solicitar explicitamente os dados, consulta SQL ou saída primeiro.
> - Não misturar observações brutas, interpretações de negócio e recomendações de ação em uma única afirmação.
> - Manter as explicações acessíveis a iniciantes em análise de dados sem perder o rigor analítico ou a rastreabilidade das evidências.

### 5.2. Governança, Validação e Fundamentos Aplicados
- **Papéis Complementares de IA no Projeto:**
  - **Gemini no Google Colab:** Assistente técnico operacional para escrever, depurar e executar blocos de código Python no notebook.
  - **Agente Gem (Gemini):** Consultor estratégico personalizado no ambiente de chat com instruções próprias para interpretar resultados, sugerir perguntas de negócio e formular recomendações baseadas no contexto da SuperStore.
- **Checagem na Meta 0 (Leitura da Ata vs. IA):** Confrontar a interpretação prévia com a resposta da IA frase por frase na ata — observando convergências, divergências e qualquer dado/número/fato inventado (alucinação) que não conste na transcrição. `[Registrar aqui o resumo comparativo da sua atividade da Meta 0]`.
- **Papel da IA e *Human-in-the-Loop*:** O Gem atua como **consultor / parceiro de raciocínio** (e apoio na exploração/documentação), nunca em decisão automatizada sem revisão. Toda conclusão ou recomendação passa por validação humana antes de ir para a entrega.
- **Mitigação de Bloqueios Comuns no Uso Crítico de IA:**
  - **Evitar IA como "Caixa Preta":** Questionar sempre *"Por que você sugere essa abordagem?"* e validar com regra e conhecimento de negócio da SuperStore.
  - **Evitar Falta de Contexto:** Explicar sempre o objetivo da análise, o recorte e os resultados já apurados no Colab em vez de enviar prompts genéricos.
  - **Evitar Dependência Excessiva:** Estruturar a lógica/código inicial em Python/SQL e usar o Agente para revisar, debater alternativas ou otimizar.
  - **Combater Viés de Confirmação:** Solicitar ao Agente que atue como **"advogado do diabo"** para apontar falhas lógicas, pontos cegos ou vieses nas hipóteses e conclusões.
- **Prompt, Contexto e Iteração:** Contexto fixo na instrução do Gem; prompts ancorados em resumos e agregações calculadas no Colab; refinamento iterativo focado nas decisões da SuperStore.
- **Checklist de Validação Aplicada nas Respostas do Gem:**
  1. **Está correto?** Bate com os dados e o código Python?
  2. **Está completo?** Responde a tudo o que foi pedido?
  3. **Tem evidência?** A afirmação pode ser verificada no DataFrame?
  4. **Faz sentido para o contexto?** Aplica-se à realidade da SuperStore?
  5. **Eu assumiria a autoria disso?** A analista assinaria embaixo da conclusão?
- **Vocabulário Conceitual em Prática:** Diferenciação entre **LLM**, **IA generativa** vs. **IA preditiva** e **human-in-the-loop**.

---

## 6. Síntese dos Resultados, Limitações e Recomendações

- **Síntese dos Resultados Validados:**
  - **Faixas de Desconto e Segmentos:** Descontos de `21% a 40%` (`-$ 76.540,83`; `76,50%` com prejuízo) e `Acima de 40%` (`-$ 247.897,38`; `98,67%` com prejuízo) invertem a rentabilidade, enquanto `Sem desconto (0%)` (`$ 692.754,78`; `24,82%` de margem) e `Até 20%` (`$ 186.006,80`; `13,50%` de margem) sustentam o lucro. `consumer` lidera o lucro total (`$ 281.305,56`), seguido por `corporate` (`$ 175.256,68`, lucro médio/item `$ 29,17`) e `home office` (`$ 97.761,14`, lucro médio/item `$ 28,31`).
  - **Modos de Envio e Categorias:** `standard class` concentra o maior lucro total (`$ 342.365,92`; frete médio `$ 20,05`), enquanto `same day` tem o maior frete médio (`$ 43,88`) e lucro médio/item de `$ 33,05` (chegando a `$ 79,80` em `technology` com frete médio de `$ 92,25`, e a fretes médios de `$ 82,96` em `same day` e `$ 72,34` em `first class` na categoria `furniture`).
  - **Geografia, Combinações Críticas e Sazonalidade:** `united states` (`$ 111.133,21`), `china` (`$ 59.415,16`), `india` (`$ 47.367,30`) e `united kingdom` (`$ 47.320,84`) lideram o lucro por país, enquanto `turkey` (`-$ 40.870,88`; `60,00%` de desconto médio) e `nigeria` (`-$ 32.509,84`; `70,00%` de desconto médio) puxam os maiores prejuízos. As combinações críticas concentram-se em `furniture` (com destaque para `furniture` + `second class` + `home office` a `2,26%` de margem e `furniture` + `same day` + `home office` com frete médio de `$ 103,48`). Na série mensal (`2023-01` a `2024-12`), mantêm-se os vales em fevereiro (`~ $ 90–100 mil`) e julho (`~ $ 115–145 mil`) e os picos no segundo semestre (`~ $ 332–336 mil` em dezembro).
- **Limitações Identificadas:**
  1. **Ausência de Custo de Produto (COGS):** Não há separação do custo unitário do produto frente a `discount`, `shipping_cost` e `profit`.
  2. **Anomalias em `df_profit_suspeito` (`171` registros):** Registros deficitários sem desconto (`discount == 0`) ou com prejuízo acima de `2x` as vendas exigem validação de origem/ERP.
  3. **Recorte Combinatório:** O ranking combinatório avaliou `category` × `ship_mode` × `segment`; desdobramentos adicionais por `region` ou subcategorias específicas podem ser expandidos conforme necessidade de aprofundamento.
- **Recomendações Estratégicas:**
  1. **Trava de Descontos Acima de 20% e em Mercados Deficitários (Diego Ramírez & Sofia Martins):** Impor regra/aprovação rigorosa para descontos acima de `20%` e revisar políticas promocionais em países com descontos médios extremos e margens negativas (como `turkey` e `nigeria`).
  2. **Gestão de Frete e Envios Expressos em `furniture` (Ana Ferreira & Diego Ramírez):** Revisar custos e margens nas combinações críticas de `furniture` (`same day` e `second class`), avaliando faixas de pedido para subsídio de frete e uso criterioso de envio expresso.
  3. **Planejamento Sazonal, Expansão e Saneamento na Origem (Sofia Martins & ETL):** Priorizar estoque e expansão em praças de alta rentabilidade (`united states`, `china`, `india`, `united kingdom`), antecipar compras para o segundo semestre (evitando vales de fevereiro e julho) e manter trava de unicidade em `['order_id', 'product_id']` e padronização de países na ingestão.

---

## 7. Stack Tecnológica e Links de Entrega

- **Processamento e Análise:** Google Colab (Python — `pandas`, `numpy`, `matplotlib`, `seaborn`)
- **Consultoria Analítica e Documentação:** Agente Gem (Gemini) + Gemini no Colab para apoio operacional de código
- **Visualização:** Python (`matplotlib` e `seaborn`)
- **Link do Notebook (Google Colab):** [superstore_performance_analysis.ipynb](https://github.com/carolinaruas-star/superstore-performance-ai/blob/main/superstore_performance_analysis.ipynb)
- **Link/Arquivo da Ficha Técnica:** [ficha-tecnica.md](https://github.com/carolinaruas-star/superstore-performance-ai/blob/main/ficha-tecnica.md)