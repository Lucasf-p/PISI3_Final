# PISI3_Final
Projeto individual para a cadeira de PISI3 da UFRPE.

O projeto realiza o processo completo de análise de dados sobre inadimplência em cartões de crédito: limpeza, análise exploratória guiada por clusterização após redução de dimensionalidade, classificação com dois algoritmos, explicabilidade com SHAP e avaliação de justiça.

## Dataset

Default of Credit Card Clients (Taiwan, 2005), disponível no UCI Machine Learning Repository e no Kaggle.

30.000 clientes com dados demográficos (sexo, escolaridade, estado civil e idade), limite de crédito e o histórico de seis meses (abril a setembro de 2005) de status de pagamento, valor da fatura e valor pago. A variável-alvo indica se o cliente ficou inadimplente no mês seguinte (cerca de 22% dos clientes).

## Estrutura

```
dados/
  original/default_of_credit_card_clients.xls   arquivo original
  processados/credit_card_clients_clean.csv     saída do notebook 01
  processados/clientes_clusterizados.csv        saída do notebook 02
notebooks/
  01_limpeza_dados.ipynb
  02_eda_clusterizacao.ipynb
  03_classificacao.ipynb
requirements.txt
```

## Como executar

```
pip install -r requirements.txt
jupyter notebook
```

Os notebooks devem ser executados em ordem (01, 02 e 03), porque cada um usa o arquivo gerado pelo anterior. O notebook 03 leva alguns minutos por causa da busca de hiperparâmetros da Random Forest.

## Etapas

### 01 — Limpeza de dados

Renomeação de colunas (alvo para DEFAULT e PAY_0 para PAY_1), agrupamento de códigos não documentados de escolaridade e estado civil na categoria "outros" e verificação de valores ausentes, faturas negativas, outliers e clientes sem movimentação. Nenhum registro foi removido.

### 02 — EDA e clusterização

Análise da inadimplência por sexo, escolaridade, estado civil, faixa etária e status de pagamento. As 20 variáveis de comportamento financeiro passaram por transformação logarítmica com sinal e padronização, e o PCA reduziu essas variáveis para 10 componentes (90% da variância). O KMeans com k = 3 foi aplicado sobre os componentes.

| Cluster           | Clientes     | Inadimplência | Perfil                                                                 |
|-------------------|--------------|---------------|------------------------------------------------------------------------|
| Ativo em dia      | cerca de 63% | cerca de 13%  | maiores faturas e pagamentos regulares                                 |
| Pouco uso         | cerca de 21% | cerca de 22%  | faturas baixas, limite alto, inclui todos os clientes sem movimentação |
| Atraso recorrente | cerca de 16% | cerca de 55%  | limite menor e atrasos em todos os meses                               |

A diferença de inadimplência entre homens e mulheres (3,4 pontos percentuais na base toda) diminui dentro de cada cluster, indicando que parte dela é explicada pelo comportamento de pagamento.

### 03 — Classificação, SHAP e justiça

Regressão Logística e Random Forest, com divisão estratificada 80/20, validação cruzada de 5 partes, busca de hiperparâmetros por ROC-AUC e class_weight="balanced". O sexo não é usado como entrada dos modelos, apenas na avaliação de justiça.

## Resultados

### Desempenho no conjunto de teste

| Modelo              | ROC-AUC | PR-AUC | F1    | Recall | Precisão | Acurácia |
|---------------------|---------|--------|-------|--------|----------|----------|
| Regressão Logística | 0,738   | 0,493  | 0,498 | 0,611  | 0,420    | 0,727    |
| Random Forest       | 0,775   | 0,551  | 0,537 | 0,605  | 0,483    | 0,770    |

Os dois modelos identificam quase todos os clientes do cluster de atraso recorrente, mas apenas 25% a 29% dos inadimplentes do cluster ativo em dia. O ajuste do limiar de decisão pelo F1 resultou em limiares próximos de 0,5 (0,53 e 0,51), com ganhos pequenos.

Também foram testados HistGradientBoosting, LightGBM e XGBoost. Nenhum superou a Random Forest além da variação normal da validação cruzada (cerca de 0,005 de ROC-AUC), por isso não foram incluídos no notebook.

### SHAP

O status de pagamento mais recente (PAY_1) é a variável mais importante nos dois modelos. A Random Forest concentra a importância nos status de pagamento e no limite de crédito. A Regressão Logística distribui mais peso entre os valores pagos e apresenta efeitos contraditórios causados pela forte correlação entre as variáveis mensais.

### Justiça

| Atributo     | Modelo              | Razão de paridade demográfica | Diferença de equalized odds |
|--------------|---------------------|-------------------------------|-----------------------------|
| Sexo         | Regressão Logística | 0,886                         | 0,039                       |
| Sexo         | Random Forest       | 0,870                         | 0,036                       |
| Faixa etária | Regressão Logística | 0,668                         | 0,139                       |
| Faixa etária | Random Forest       | 0,799                         | 0,142                       |

Em relação ao sexo, as disparidades são pequenas e parecidas nos dois modelos. Em relação à faixa etária, a Regressão Logística fica abaixo do limite usual de 0,8 de paridade, prevendo mais inadimplência para clientes acima de 50 anos.

A mitigação com ThresholdOptimizer (fairlearn) elevou a razão de paridade por idade para 0,879 na Regressão Logística e 0,917 na Random Forest, mas sem melhorar o equalized odds e com perda de precisão na Random Forest. A técnica também exige usar a idade diretamente na decisão.

## Conclusão

Considerando desempenho, explicabilidade e justiça, a Random Forest sem mitigação é o modelo mais adequado entre os avaliados. As principais limitações são o recall baixo entre clientes com bom histórico de pagamento e a taxa de falsos positivos maior para homens.

