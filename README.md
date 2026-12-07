# 📊 Projeto 2: Análise de Performance SuperStore – Python & Agentes de IA

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini%20Gems-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

> Projeto concluído na etapa analítica e documental — desenvolvido na **Rota B** (**Laboratória — Ativa sua Carreira / `ATI003`**), combinando Python no Google Colab, visualizações em `figures/` e validação crítica com Agente Gem (*human-in-the-loop*).

---

## 🎯 Contexto e Objetivo

Este projeto simula a atuação como Analista de Dados da **SuperStore**, um hipermercado global com resultados operacionais variados entre regiões, países, segmentos e categorias de produtos.

O objetivo foi estruturar o problema de negócio, realizar a limpeza, auditoria e junção das bases (`order` e `shipping`) em **Python (Google Colab)** — chegando a **`19.944` registros únicos** (`18` colunas após o `merge` `1:1` pela chave composta `order_id` + `product_id`) — e utilizar um **Agente de IA (Gem)** como parceiro analítico com pensamento crítico (*human-in-the-loop*), avaliando:
- O impacto real dos descontos (`discount`) sobre vendas e lucro (`profit`) por faixa de desconto e segmento;
- Como custos e modos de envio (`shipping_cost`, `ship_mode`) afetam a margem e a incidência de prejuízo por categoria (especialmente em itens pesados ou volumosos como `furniture`);
- Como localização (países e cidades), combinações operacionais e sazonalidade orientam decisões de estoque, precificação e expansão.

---

## 🔍 Principais Achados (Resumo)

- **Descontos (`P1`):** Descontos acima de `20%` corroem fortemente a margem — de **`21% a 40%`** o lucro acumulado fica negativo em **`-$ 76.540,83`** (`76,50%` dos itens com prejuízo) e **acima de `40%`** chega a **`-$ 247.897,38`** (`98,67%` com prejuízo), enquanto itens sem desconto (`0%`) somam **`$ 692.754,78`** (`24,82%` de margem).
- **Logística e Categorias (`P2`):** `standard class` lidera o lucro total (**`$ 342.365,92`**), `same day` concentra o maior frete médio (**`$ 43,88`**) e o maior lucro médio por item (**`$ 33,05`**), e `furniture` apresenta pressão logística em envios rápidos (`same day` com frete médio de `$ 82,96` e `first class` com `$ 72,34`, além de `33,57%` de itens deficitários em `first class`).
- **Geografia, Combinações e Sazonalidade (`P3`):** `united states` (**`$ 111.133,21`**), `china` (**`$ 59.415,16`**), `india` (**`$ 47.367,30`**) e `united kingdom` (**`$ 47.320,84`**) lideram o lucro por país, enquanto `turkey` (**`-$ 40.870,88`**; `60%` de desconto médio) e `nigeria` (**`-$ 32.509,84`**; `70%` de desconto médio) acumulam os maiores prejuízos. Na série mensal (`2023-01` a `2024-12`), há picos no segundo semestre (até `~ $ 336 mil` em dezembro) e vales em fevereiro e julho.

---

## 📊 Visualizações Geradas (`figures/`)

Os gráficos da análise são exportados automaticamente para a pasta `figures/`:
- `tendencia_mensal_vendas_lucro.png` — Evolução mensal de vendas e lucro (`2023-01` a `2024-12`).
- `lucro_e_frete_por_categoria.png` — Comparação de lucro total e frete médio por categoria.
- `lucro_medio_por_item_segmento.png` — Comparação de lucro médio por item entre segmentos.
- `p1_descontos_e_segmentos.png` — Impacto das faixas de desconto e segmentos (`P1`).
- `p2_logistica_categoria_shipmode.png` — Custos logísticos, modos de envio e categorias (`P2`).
- `p3_geografia_e_combinacoes.png` — Ranking geográfico (Top 10 países lucrativos e deficitários) e combinações críticas (`P3`).

---

## 🧭 Fluxo de Trabalho (Rota B — Colab + Gem)

    Entendimento do Negócio & Perguntas (Meta 0)
     ↓
    Importação, Limpeza & Merge 1:1 em Python / Colab (Metas 1 a 6)
     ↓
    Exploração & Validação Crítica com Agente Gem (Metas 7 e 8)
     ↓
    Visualização & Exportação para figures/ (Meta 9)
     ↓
    Ficha Técnica, Insights & Entrega (Metas 10 e 11)

---

## 📁 Estrutura do Repositório

    📦 superstore-performance-ai
    ├── 📄 README.md                               # Apresentação e visão geral do projeto
    ├── 📄 ficha-tecnica.md                        # Documentação técnica, P1-P3, limpeza, Gem e síntese
    ├── 📄 plano-execucao.md                       # Roteiro e plano de ação alinhado ao calendário ATI003
    ├── 📓 superstore_performance_analysis.ipynb   # Notebook de limpeza, merge, análise e gráficos (Colab)
    ├── 📂 figures/                                # Gráficos exportados (.png) das análises e P1-P3
    └── 📂 data/                                   # Bases de dados (quando versionadas no repositório)

---

## 📌 Status do Projeto

- [x] **Etapa 0 — Entendimento do Negócio:** Leitura da reunião de diretoria, mapeamento de stakeholders (Sofia Martins, Diego Ramírez e Ana Ferreira) e definição das perguntas `P1`, `P2` e `P3`.
- [x] **Etapa 1 — Limpeza e Preparação (Colab):** Importação (`order` e `shipping`), tratamento de nulos e duplicatas, auditoria de `profit < 0` e junção `1:1` (`pd.merge` por `order_id` + `product_id` -> `19.944` linhas × `18` colunas).
- [x] **Etapa 2 — Exploração e Análise com Agente Gem:** Configuração do Gem consultor, validação crítica (*human-in-the-loop*) e consolidação dos resultados de `P1`, `P2` e `P3`.
- [x] **Etapa 3 — Visualização e Entrega:** Geração e exportação dos gráficos para `figures/`, atualização da `ficha-tecnica.md` e finalização dos entregáveis.

---

## 📎 Documentação e Reprodução

- **Ficha Técnica:** [`ficha-tecnica.md`](./ficha-tecnica.md)
- **Plano de Execução:** [`plano-execucao.md`](./plano-execucao.md)
- **Notebook:** [`superstore_performance_analysis.ipynb`](./superstore_performance_analysis.ipynb) (executado em Python no Google Colab com `pandas`, `numpy`, `matplotlib` e `seaborn` a partir de `superstore_order.csv` e `superstore_shipping.csv`).

---

<div align="center">
  👩‍💻 Desenvolvido por <a href="https://github.com/carolinaruas-star"><strong>Carolina Ruas</strong></a> durante o programa <strong>Ativa sua Carreira — Laboratória Brasil</strong> 🚀<br>

  <br>
  ⭐ Este repositório faz parte da minha trajetória de aprofundamento e prática em análise de dados, limpeza e manipulação em Python no Google Colab, uso crítico de Agentes de IA (Gems), visualização de dados e resolução de problemas de negócio orientados por dados.
</div>