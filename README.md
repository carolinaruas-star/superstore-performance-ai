# 📊 Projeto 2: Análise de Performance SuperStore – Python & Agentes de IA

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini%20Gems-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

> Repositório em construção — atualizado iterativamente ao longo do desenvolvimento do projeto (Rota B — Laboratória / Ativa sua Carreira — `ATI003`).

---

## 🎯 Contexto e Objetivo

Este projeto simula a atuação como Analista de Dados da **SuperStore**, um grande hipermercado global com resultados operacionais inconsistentes entre regiões, países e categorias de produtos.

O objetivo é estruturar o problema de negócio, realizar a limpeza e preparação das bases (`order` e `shipping`) em **Python (Google Colab)** e utilizar um **Agente de IA (Gem)** como parceiro analítico com pensamento crítico (*human-in-the-loop*), avaliando:
* O impacto real dos descontos (`discount`) sobre vendas e lucro (`profit`) por segmento e período;
* Como custos e modos de envio (`shipping_cost`, `ship_mode`) afetam a margem — especialmente em categorias possivelmente mais pesadas ou volumosas;
* Como localização (países/cidades), segmentos de clientes e combinações operacionais orientam decisões de estoque, operação e expansão.

---

## 🧭 Fluxo de Trabalho (Rota B — Colab + Gem)

```text
Entendimento do Negócio & Perguntas (Meta 0)
 ↓
Importação & Limpeza em Python / Colab (Metas 1 a 6)
 ↓
Exploração & Validação com Agente Gem (Metas 7 e 8)
 ↓
Visualização & Interpretação de Gráficos (Meta 9)
 ↓
Ficha Técnica, Insights & Apresentação (Metas 10 e 11)
```

---

## 📁 Estrutura do Repositório

```text
📦 superstore-performance-ai
├── 📄 README.md                          # Apresentação e controle de evolução do repositório
├── 📄 ficha-tecnica.md                   # Documentação técnica, stakeholders, regras e validações
├── 📄 plano-execucao.md                  # Roteiro de execução alinhado ao calendário ATI003
├── 📓 superstore_performance_analysis.ipynb # Notebook de limpeza, merge, análise e gráficos (Colab)
└── 📂 data/                              # Bases brutas/tratadas (quando aplicável)
```

---

## 📌 Status do Projeto

* [x] **Etapa 0 — Entendimento do Negócio:** Leitura da reunião de diretoria, mapeamento de stakeholders e definição das perguntas norteadoras.
* [ ] **Etapa 1 — Limpeza e Preparação (Colab):** Importação (`order` e `shipping`), tratamento de nulos, duplicatas, atípicos categóricos/numéricos e junção (`pd.merge` pela chave composta `order_id` + `product_id`).
* [ ] **Etapa 2 — Exploração e Análise com Agente Gem:** Configuração do Gem, validação crítica das respostas e consolidação das métricas.
* [ ] **Etapa 3 — Visualização e Entrega:** Gráficos/painel, atualização dos resultados na `ficha-tecnica.md` e submissão na plataforma.

---

<div align="center">
  👩‍💻 Desenvolvido por <a href="[https://github.com/carolinaruas-star](https://github.com/carolinaruas-star)"><strong>Carolina Ruas</strong></a> durante o programa <strong>Ativa sua Carreira — Laboratória Brasil</strong> 🚀<br>

  <br>
  ⭐ Este repositório faz parte da minha trajetória de aprofundamento e prática em análise de dados, limpeza e manipulação em Python no Google Colab, uso crítico de Agentes de IA (Gems), visualização de dados e resolução de problemas de negócio orientados por dados.
  </div>