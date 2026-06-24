# cinematic-profitability-dataset

Este repositório contém o conjunto de dados consolidado e enriquecido desenvolvido para o estudo *"Perfis de Rentabilidade no Ecossistema Cinematográfico"*. O dataset integra métricas financeiras, avaliações críticas e índices de engajamento, fornecendo uma visão granular sobre a performance de obras cinematográficas.

## 📝 Descrição
O objetivo deste dataset é mitigar a assimetria histórica na disponibilidade de dados cinematográficos. Através de técnicas de engenharia de dados e integração de múltiplas fontes (Kaggle, Wikipedia e TMDb), este conjunto de dados mapeia a rentabilidade e o impacto cultural de produções cinematográficas, servindo de base para análises preditivas e clusterização.

## 🛠 Metodologia
O dataset foi construído através de um pipeline de ETL (*Extract, Transform, Load*) estruturado em três fases principais:

1. **Coleta:** Extração primária a partir de datasets abertos (Kaggle), complementada por técnicas de *Web Scraping* na Wikipedia para preenchimento de lacunas de orçamento e bilheteria.
2. **Integração:** Cruzamento de fontes via chave composta (**título + ano**) para garantir a precisão e evitar ambiguidade entre *remakes* ou produções homônimas.
3. **Engenharia de Atributos:** Criação de métricas proprietárias, incluindo cálculo de ROI, Lucro Líquido (ajustado por premissas de mercado) e classificação de impacto (Hype/Sucesso).

> **Nota Metodológica:** Para o cálculo do Lucro Líquido (*Net Profit*), aplicou-se uma penalização conservadora de 50% sobre a bilheteria bruta, fundamentada em dados de mercado que indicam a retenção média de 52% da receita pelos exibidores cinematográficos (Fonte: G1, 2020).

## 📊 Dicionário de Dados

| Coluna | Descrição |
| :--- | :--- |
| `id` | Identificador único do filme. |
| `title` | Título da obra cinematográfica. |
| `year` | Ano de lançamento. |
| `gender_key` | Chave dos dois gêneros principais da obra. |
| `budget` | Orçamento total de produção (USD). |
| `gross_world_wide` | Receita bruta mundial (USD). |
| `ROI` | Retorno sobre o Investimento (calculado). |
| `net` | Lucro Líquido estimado após penalização (USD). |
| `classification` | Perfil de sucesso: *Flop, Breakeven, Profitable, Blockbuster*. |
| `hype_classification` | Categoria de impacto: *Low, Moderate, High Hype*. |
| `sucess_index` | Índice de sucesso baseado na performance financeira. |
| `engagement_index` | Índice de engajamento (votos vs. nota). |

## 🚀 Como usar
O arquivo principal encontra-se em `final_dataset.csv`. Este dataset está pronto para análise exploratória ou para a aplicação de modelos de Machine Learning (como clusterização K-Means ou DBSCAN).

## 📄 Citação
Se utilizar este dataset em sua pesquisa, por favor, cite o trabalho original:

> CARAM, M. C.; SEUFITELLI, D. B.; DALIP, D. H. **Perfis de Rentabilidade no Ecossistema Cinematográfico: Construção e Normalização de um Dataset Com Dados Abertos da Web**. CEFET-MG, 2026.
