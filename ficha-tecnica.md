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
* **Sofia Martins (Diretora de Operações):** Entender por que os resultados operacionais variam entre regiões/países e categorias (preço, desconto ou logística), evitar desconto em quem compraria sem ele e embasar decisões de **estoque e expansão** em dados em vez de *"achismo"*.
* **Diego Ramírez (Gerente Regional de Vendas):** Verificar se descontos — inclusive os aplicados perto do fechamento do mês para bater metas — aumentam o lucro ou apenas *"inflam"* o volume de pedidos; avaliar se pedir **entrega expressa** para fechar venda compensa financeiramente; comparar comportamento e reação a descontos entre **consumidor final**, **empresas** e **Home Office**; e analisar variações por **país ou cidade** com base em números.
* **Ana Ferreira (Head de Logística):** Identificar onde o **custo de envio** e modalidades mais rápidas corroem a margem — especialmente em categorias potencialmente **pesadas ou volumosas** — e cruzar custos médios de envio por modalidade com a base de pedidos (incluindo combinações de categoria + modo de envio + região + segmento).

### 1.3. Diretrizes de Atuação da Analista
* Responder antes do código: *"qual é o problema real que estou tentando resolver, e para quem?"*
* Conduzir o processamento em **Python (Google Colab)** e usar um **Agente de IA (Gem)** como consultor com pensamento crítico e *human-in-the-loop*, validando cada afirmação contra a ata e contra os dados reais.
* Trabalhar de forma iterativa: avançar nas etapas e retornar para refinar a limpeza ou o cruzamento sempre que a exploração exigir.

---

## 2. Perguntas de Negócio (Bússola da Análise — Meta 0)

> *Nota: Perguntas formuladas a partir do problema central e das prioridades dos stakeholders, a serem revisitadas e refinadas na Meta 8 após a exploração no Colab.*

1. **[P1 — Descontos, Lucro Real e Segmentos (Diego & Sofia)]:** Os descontos (`discount`) — especialmente em cenários de maior volume ou fechamento de período — aumentam o lucro (`profit`) ou apenas *"inflam"* o volume de pedidos (`quantity`/`sales`), e como a reação a descontos difere entre **consumidor final**, **empresas** e **Home Office**?
2. **[P2 — Custo Logístico, Modos de Envio e Categorias (Ana & Diego)]:** Como o custo de envio (`shipping_cost`) e os modos de envio (`ship_mode`, incluindo entregas rápidas/expressas) impactam a margem por categoria (incluindo categorias possivelmente mais pesadas ou volumosas), e quando o envio rápido deixa de compensar financeiramente?
3. **[P3 — Geografia, Combinações Críticas e Estoque/Expansão (Sofia, Diego & Ana)]:** Como vendas, descontos, custos logísticos e lucro variam entre países/cidades e em combinações específicas (ex.: categoria + modo de envio + região + segmento) para orientar decisões de estoque, operação e expansão?

---

## 3. Arquitetura de Dados e Dicionário

### 3.1. Tabelas da Base (Arquivos CSV)
* **Tabela `Order` (`df_order` — Obrigatória):** Dados de pedidos, clientes, localidades, produtos, datas e indicadores comerciais/financeiros. Granularidade de item de pedido/produto (`order_id` pode se repetir quando há múltiplos itens no mesmo pedido).
* **Tabela `Shipping` (`df_shipping` — Opcional / Integrada):** Dados complementares de envio e logística (`ship_date`, `ship_mode`, `shipping_cost`) associados aos itens/pedidos.

### 3.2. Chave Composta e Estratégia de Integração (`pd.merge`)
* **Chave Composta de Junção:** `['order_id', 'product_id']` (necessária porque `order_id` não é exclusivo quando um pedido contém múltiplos itens).
* **Estratégia de Junção:** Definir explicitamente `how` (ex.: `left` a partir de `Order` caso `Shipping` seja integrada), `on=['order_id', 'product_id']` e `validate`, conferindo contagem de linhas, integridade das chaves e ausência de duplicação indevida antes e depois do `merge`.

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

## 4. Processo Técnico de Saneamento e Preparação (Google Colab)

> *Critério de Qualidade: Cada transformação é documentada no notebook e nesta ficha explicando **o como** e **o porquê** frente ao contexto da SuperStore, evitando o "buraco do coelho" e permitindo retornos iterativos caso a análise exploratória revele novos ajustes necessários.*

* **Importação e Inspeção (Meta 1):** Carregamento dos arquivos CSV (`order` e `shipping`) no Google Colab com `pandas` (`pd.read_csv()`), verificação com `.head()` e `.info()`, e conversão precoce de datas com `pd.to_datetime()` (`order_date`, `ship_date`) para evitar problemas futuros de tipagem e prazos.
* **Tratamento de Valores Nulos:** Auditoria com `isna().sum()` e `isna().mean()`. Avaliar se há falha de sistema ou ausência real de informação e se a remoção enviesaria a análise antes de excluir registros. `[Registrar achados e decisões]`.
* **Tratamento de Duplicados:** Checagem de duplicatas completas e pela chave composta `['order_id', 'product_id']` (considerando que `order_id` isolado pode repetir legitimamente em pedidos com vários itens). `[Registrar critério aplicado]`.
* **Atípicos em Variáveis Categóricas:** Inspeção com `value_counts(dropna=False)` e padronização de texto (espaços, capitalização, grafia) em colunas como `category`, `segment`, `country`, `city`, `order_priority` e `ship_mode`. `[Registrar ajustes realizados]`.
* **Atípicos em Variáveis Numéricas:** Análise descritiva (`describe()`, percentis e distribuição) em `sales`, `quantity`, `discount`, `profit` e `shipping_cost`, separando erros de registro de extremos legítimos de negócio (ex.: prejuízo em vendas com descontos elevados ou custos de envio altos). `[Registrar decisões]`.
* **União das Tabelas (`MERGE`):** Cruzamento via `pd.merge()` pela chave composta `['order_id', 'product_id']` com verificação de volume de linhas e integridade das chaves.

---

## 5. Configuração e Uso Crítico do Agente de IA (Gem)

### 5.1. Instrução / Prompt do Gem (Consultor Analítico)
> *Critério de Entrega: Registrar abaixo a instrução exata configurada no Gem (estruturada com Persona, Contexto, Tarefas e Restrições) para demonstrar o pensamento analítico.*

> `[Colar aqui o texto final de instrução configurado no seu Gem da SuperStore — definido como consultor/parceiro de raciocínio, nunca como decisor autônomo]`

### 5.2. Governança, Validação e Fundamentos Aplicados
* **Papéis Complementares de IA no Projeto:**
  * **Gemini no Google Colab:** Assistente técnico operacional para escrever, depurar e executar blocos de código Python no notebook.
  * **Agente Gem (Gemini):** Consultor estratégico personalizado no ambiente de chat com instruções próprias para interpretar resultados, sugerir perguntas de negócio e formular recomendações baseadas no contexto da SuperStore.
* **Checagem na Meta 0 (Leitura da Ata vs. IA):** Confrontar a interpretação prévia com a resposta da IA frase por frase na ata — observando convergências, divergências e qualquer dado/número/fato inventado (alucinação) que não conste na transcrição. `[Registrar aqui o resumo comparativo da sua atividade da Meta 0]`.
* **Papel da IA e *Human-in-the-Loop*:** O Gem atua como **consultor / parceiro de raciocínio** (e apoio na exploração/documentação), nunca em decisão automatizada sem revisão. Toda conclusão ou recomendação passa por validação humana antes de ir para a entrega.
* **Mitigação de Bloqueios Comuns no Uso Crítico de IA:**
  * **Evitar IA como "Caixa Preta":** Questionar sempre *"Por que você sugere essa abordagem?"* e validar com regra e conhecimento de negócio da SuperStore.
  * **Evitar Falta de Contexto:** Explicar sempre o objetivo da análise, o recorte e os resultados já apurados no Colab em vez de enviar prompts genéricos.
  * **Evitar Dependência Excessiva:** Estruturar a lógica/código inicial em Python/SQL e usar o Agente para revisar, debater alternativas ou otimizar.
  * **Combater Viés de Confirmação:** Solicitar ao Agente que atue como **"advogado do diabo"** para apontar falhas lógicas, pontos cegos ou vieses nas hipóteses e conclusões.
* **Prompt, Contexto e Iteração:** Contexto fixo na instrução do Gem; prompts ancorados em resumos e agregações calculadas no Colab; refinamento iterativo focado nas decisões da SuperStore.
* **Checklist de Validação Aplicada nas Respostas do Gem:**
  1. **Está correto?** Bate com os dados e o código Python?
  2. **Está completo?** Responde a tudo o que foi pedido?
  3. **Tem evidência?** A afirmação pode ser verificada no DataFrame?
  4. **Faz sentido para o contexto?** Aplica-se à realidade da SuperStore?
  5. **Eu assumiria a autoria disso?** A analista assinaria embaixo da conclusão?
* **Vocabulário Conceitual em Prática:** Diferenciação entre **LLM**, **IA generativa** vs. **IA preditiva** e **human-in-the-loop**.

---

## 6. Principais Resultados, Insights e Recomendações (A Completar após Análise)

* **Achados de Rentabilidade e Descontos:** `[Preencher com métricas validadas no Colab]`
* **Achados de Eficiência e Custo Logístico:** `[Preencher com métricas validadas no Colab]`
* **Sinais Precoces de Risco e Oportunidade:** `[Preencher com métricas validadas no Colab]`
* **Recomendações Estratégicas para a SuperStore:**
  1. `[Recomendação 1 apoiada nos dados]`
  2. `[Recomendação 2 apoiada nos dados]`
  3. `[Recomendação 3 apoiada nos dados]`

---

## 7. Stack Tecnológica e Links de Entrega

* **Processamento e Análise:** Google Colab (Python — `pandas`, `numpy`, `matplotlib`, `seaborn`)
* **Consultoria Analítica e Documentação:** Agente Gem (Gemini) + Gemini no Colab para apoio operacional de código
* **Visualização:** `[Python / Looker Studio / Google Sheets]`
* **Link do Notebook (Google Colab):** `[Inserir link compartilhável]`
* **Link/Arquivo da Ficha Técnica:** `[Inserir link do repositório / documento]`