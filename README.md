# Classificação da gravidade clínica de pacientes de UTI com o escore SOFA

Projeto da disciplina **Ciência de Dados e Aplicações Biomédicas** (Prof. Gilderlanio Santana de Araújo). O objetivo é classificar a gravidade de pacientes de UTI a partir de parâmetros clínicos do escore SOFA e avaliar se a redução de dimensionalidade com PCA melhora o desempenho de quatro algoritmos de aprendizado de máquina: CART, SVM, Random Forest e XGBoost.

## Contexto

O **SOFA** (*Sequential Organ Failure Assessment*) é um escore usado em UTIs para medir a disfunção de seis sistemas orgânicos: respiratório, coagulação, hepático, cardiovascular, neurológico e renal. Quanto maior o escore, maior a disfunção e o risco de morte. Identificar cedo os pacientes graves ajuda a equipe a priorizar o cuidado.

O banco `data/SOFA_db.csv` tem 500 pacientes e 13 colunas: um identificador, a classificação de gravidade (Controlada, Grave ou Muito grave) e 11 variáveis clínicas (PaO2/FiO2, plaquetas, bilirrubina, PAM, noradrenalina, adrenalina, dopamina, dobutamina, Glasgow, creatinina e diurese).

Como a classe "Muito grave" tinha só 13 pacientes, ela foi excluída, seguindo a abordagem da aula. O problema virou uma classificação binária balanceada entre **Controlada (250)** e **Grave (237)**. Adrenalina e Dopamina foram removidas por serem zero em todos os pacientes, e sobraram 9 variáveis preditoras.

## Metodologia

1. **Análise exploratória:** estrutura do banco, valores ausentes, estatísticas descritivas, distribuições por classe e correlações.
2. **Pré-processamento:** divisão estratificada 80/20 (389 pacientes no treino e 98 no teste), remoção de variáveis constantes e padronização. Todos os parâmetros foram estimados só no treino, para evitar vazamento de informação.
3. **Experimento I (dados originais):** CART (critérios Gini e entropia), SVM (kernels linear e radial), Random Forest e XGBoost. Os hiperparâmetros foram escolhidos por validação cruzada estratificada (5 folds, 15 combinações por modelo) pela maior AUC, usando `tidymodels` e `workflow_set`.
4. **PCA:** componentes calculados no treino com `FactoMineR`, análise da variância explicada, scree plot e contribuições das variáveis.
5. **Experimento II (dados com PCA):** os mesmos quatro modelos, treinados com os componentes que explicam 80% da variância (`step_pca` dentro da receita).
6. **Comparação:** acurácia, sensibilidade, especificidade, precisão, F1 e AUC-ROC no mesmo conjunto de teste, além de matrizes de confusão, curvas ROC e análise dos pacientes classificados incorretamente.
7. **Desafio:** comparação de PCA com 70%, 80%, 90% e 95% da variância.

## Estrutura do projeto

```
.
├── Classificacao_SOFA.Rmd        # Relatório da avaliação final (classificação + PCA)
├── README.md
├── reports/                      # Gráficos gerados pelo relatório (PNG)
├── data/
│   ├── SOFA_db.csv               # Banco usado no projeto
│   ├── biodados.csv              # Bancos usados nas aulas
│   ├── dados_aula2.csv
│   └── gene_expression.tab
└── aula/                         # Scripts e materiais das aulas
    ├── 1_aula_tipos_dados.Rmd
    ├── 2_aula_dataframes.Rmd
    ├── 3_tidyverse.Rmd
    ├── 4_visualizacao.Rmd
    ├── 5_pca.Rmd
    ├── 6_Clustering.Rmd
    ├── 7_ClassificacaoML.Rmd
    ├── Aula7_Benckmark_R.Rmd
    ├── Classificacao.html        # Aula de classificação (benchmark de modelos)
    └── Clustering.html           # Aula de clusterização (hierárquico e k-means)
```

## Principais resultados

**Desempenho no conjunto de teste (98 pacientes; classe positiva = Grave)**

![Métricas no teste: dados originais × PCA](reports/comparacao-metricas-1.png)

- **Melhor modelo:** o Random Forest com os dados originais teve a maior AUC na validação cruzada (0,998) e no teste (1,000), errando só 1 paciente. Com PCA, Random Forest e XGBoost empataram nesse mesmo resultado.
- **Variáveis mais importantes:** Creatinina, PaO2/FiO2, Plaquetas e Bilirrubina, ou seja, os sistemas renal, respiratório, de coagulação e hepático. No XGBoost, só a Creatinina respondeu por 49% do ganho.
- **PCA:** 6 componentes explicam 80% da variância e 7 explicam 90%, uma redução de 9 para 6 dimensões. O PC1 (32,2%) é um eixo de disfunção orgânica e separa bem as classes. O PC2 (15,7%) é um eixo cardiovascular (dobutamina, noradrenalina e PAM).
- **Efeito do PCA:** o CART foi o mais beneficiado (AUC de 0,942 para 0,998), e o XGBoost também melhorou (acurácia de 0,969 para 0,990). Random Forest e SVM ficaram praticamente iguais, e o Random Forest foi o modelo mais estável entre os cenários. Não houve ganho de tempo de processamento.
- **Erros:** os pacientes classificados incorretamente são casos de fronteira, e com PCA nenhum paciente grave deixou de ser identificado (sensibilidade de 1,00 em todos os modelos).
- **Desafio:** 70% da variância (5 componentes) já deu praticamente o mesmo desempenho que 95%.
- **Conclusão:** neste banco, a classificação com as **variáveis originais** é a estratégia recomendada: o PCA não melhorou o melhor modelo e faz perder a interpretação clínica das variáveis. Ele não deve ser uma etapa obrigatória e é mais útil em bancos com muitas variáveis em relação ao número de amostras.

Como o teste tem apenas 98 pacientes, diferenças de um ou dois acertos entre os modelos devem ser interpretadas com cautela.

## Como reproduzir

Pacotes de R necessários:

```r
install.packages(c("tidyverse", "tidymodels", "ggpubr", "FactoMineR", "factoextra",
                   "corrplot", "knitr", "rpart.plot", "ranger", "kernlab", "xgboost"))
```

Para gerar o relatório em HTML, abra `Classificacao_SOFA.Rmd` no RStudio e clique em **Knit**, ou rode:

```r
rmarkdown::render("Classificacao_SOFA.Rmd")
```

A renderização leva cerca de 2 a 3 minutos e usa semente fixa (`set.seed(2026)`), então os resultados são reproduzíveis.
