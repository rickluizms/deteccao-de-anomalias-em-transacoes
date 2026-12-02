# Detecção de Anomalias em Transações

Projeto do lab **Detecção de Anomalias em Transações em Python**, do bootcamp Santander — Dados com Python e IA. O notebook executável e seus resultados salvos estão em [`notebook_deteccao_fraudes.ipynb`](notebook_deteccao_fraudes.ipynb).

## Problema

A base possui 284.807 transações e apenas 492 fraudes (0,1727%). Nesse desbalanceamento, acurácia isolada esconde falsos negativos. A avaliação prioriza precisão, recall, F1 e Average Precision para a classe de fraude.

## Execução

Requer Python 3.12+ e `uv`. Na pasta do projeto:

```powershell
uv sync
uv run jupyter lab
```

Abra `notebook_deteccao_fraudes.ipynb` e execute as células em ordem. O notebook carrega o CSV da URL pública do desafio. O arquivo local `recursos/creditcard.csv` é apenas uma cópia de apoio, está ignorado pelo Git e não deve ser publicado (tem mais de 100 MB).

## Método

A exploração encontrou 1.081 linhas duplicadas e nenhum valor ausente. `Amount` foi transformado com `log1p`; treino e teste usam divisão estratificada 80/20. A padronização da regressão logística está dentro do pipeline e é ajustada apenas no treino. Foram comparados Regressão Logística balanceada, Random Forest balanceado e XGBoost com `scale_pos_weight`. A busca de hiperparâmetros usa validação cruzada estratificada somente no treino. O teste contém 56.962 transações, incluindo 98 fraudes.

## Resultados

No limiar 0,5, o Random Forest teve a maior Average Precision (0,8670): precisão 92,77%, recall 78,57% e F1 0,8508. O XGBoost teve recall de 86,73%, precisão de 48,30% e F1 0,6204. A regressão logística teve recall de 91,84%, mas precisão de 6,03% e F1 0,1131.

A configuração escolhida para a demonstração é Random Forest com limiar 0,3: precisão 84,00%, recall 85,71% e F1 0,8485. Ela encontra 84 das 98 fraudes no teste, com cerca de 16 alertas falsos; no limiar 0,5, encontra 77 fraudes com cerca de 6 alertas falsos. O limiar menor troca parte da precisão por maior cobertura.

A busca da regressão logística encontrou recall médio de 0,8984 na validação cruzada, mas os três valores de `C` testados empataram. Seu recall alto vem acompanhado de muitos falsos alertas, então não foi o modelo selecionado.

## Explicabilidade e limites

O gráfico SHAP do XGBoost destaca V14, V4, V12, V10 e V8 como variáveis de maior impacto global. A direção das associações é visível no resumo SHAP do notebook; essas associações não provam causalidade. Os resultados descrevem uma divisão aleatória dessa base histórica e não garantem desempenho temporal ou operacional. A escolha do limiar é didática; uso real requer custos de erro definidos e validação em dados separados e posteriores no tempo.

## Diferenças em relação à demonstração das aulas

O notebook compara três modelos e reporta Average Precision além das métricas da classe rara; mantém a padronização dentro do pipeline para evitar vazamento; compara explicitamente os limiares 0,5 e 0,3; e registra uma decisão de limiar baseada nos resultados observados. As explicações SHAP são apresentadas como associações do modelo, sem interpretação causal.

## Conteúdo entregue

- Notebook com saídas salvas, tabelas, relatórios, curvas ROC e precisão-recall, matrizes de confusão e gráfico SHAP.
- Este README com método, resultados, decisão de limiar e limitações.
- Código carrega os dados pela URL. Nenhum CSV grande precisa ser enviado ao repositório.
