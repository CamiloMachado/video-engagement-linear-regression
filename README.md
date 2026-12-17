# Previsão de Engajamento (Nº de Likes) com Regressão Linear

Projeto de análise exploratória de dados, integração de bases e modelagem estatística/preditiva em Python para estimar o número de *likes* de vídeos a partir de métricas de desempenho (`Videos.csv` e `Complementares.csv`).

## Contexto e Objetivo
Entender quais métricas mais influenciam o engajamento de um canal ajuda a orientar a criação de conteúdo. Este projeto cruza dados de vídeos com informações complementares, investiga a correlação entre variáveis e treina um modelo de **Regressão Linear** para prever o `Nº de Likes`.

## Estrutura do Repositório
* Notebook principal de análise e modelagem (`17-Analise_Completa.ipynb`)
* Bases de dados `Videos.csv` e `Complementares.csv`
* Arquivo de dependências `requirements.txt`

## Estrutura da Análise
1. **Integração e Exploração de Dados:** Carregamento das bases `Videos.csv` e `Complementares.csv`, inspeção inicial (`info()`, `describe()`), gráficos de dispersão/densidade (`scatterplot`, `relplot`, `displot`) e cruzamento das tabelas via `pd.merge` pela chave `Código Vídeo`.
2. **Correlação e Seleção de Variáveis:** Remoção de colunas identificadoras/categóricas (`Código Vídeo`, `Responsável`, `Categoria`), análise da matriz de correlação de Pearson com mapas de calor (`seaborn.heatmap`) e ajuste estatístico via **OLS (`statsmodels`)** para avaliar significância das variáveis.
3. **Modelagem Preditiva:** Seleção das variáveis `Nº de Views`, `Nº de Dislikes`, `Nº Inscrições`, `Duração (min)` e `Tag_Webscrapping`, divisão treino/teste (`80/20`, `random_state=42`) e treinamento com `LinearRegression` (`scikit-learn`).
4. **Avaliação:** Cálculo de métricas de regressão (`MAE`, `MSE` e $R^2$) e comparação visual entre valores reais e previstos no conjunto de teste.

## Resultados (Conjunto de Teste)
* **MAE (Erro Médio Absoluto):** `34.84` likes
* **MSE (Erro Quadrático Médio):** `1555.43` ($\text{RMSE} \approx 39.44$ likes)
* **$R^2$ Score:** `0.894` (89,4% da variância explicada)

### Análise dos Resultados
O modelo obteve um $R^2$ elevado (`0.894`), capturando bem a tendência geral do número de *likes* no conjunto de teste. A proximidade entre o MAE (`34.84`) e o RMSE (`39.44`) sugere erros relativamente consistentes, sem grandes desvios extremos concentrados em poucas amostras.

## Observações de Aula / Alternativas de Modelagem
* Em cenários de regressão com distribuição assimétrica ou presença de *outliers*, a aula destacou o uso de modelos de *gradient boosting* (`LightGBM`, `XGBoost` e `CatBoost`) como alternativa para capturar comportamentos não lineares e valores extremos.

## Tecnologias Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** `pandas`, `numpy`
* **Visualização:** `matplotlib`, `seaborn`
* **Estatística e Modelagem:** `statsmodels` (OLS), `scikit-learn` (`LinearRegression`, `train_test_split`, `mean_absolute_error`, `mean_squared_error`, `r2_score`)

## Próximos Passos
* Testar modelos baseados em árvores e *gradient boosting* (`LightGBM`, `XGBoost`, `CatBoost`) para comparar desempenho com a regressão linear.
* Criar modelos alternativos prevendo outras métricas de interesse (como `Nº de Inscrições` e `Nº de Views`).
