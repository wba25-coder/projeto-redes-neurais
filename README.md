# Projeto Introdução a Redes Neurais — Análise de Risco de Crédito

Estudo experimental comparando diferentes modelos de aprendizado de máquina aplicados a um problema real de **Análise de Risco de Crédito**: com base no perfil de clientes, prever o risco de inadimplência para decidir a concessão de crédito.

Projeto desenvolvido para a disciplina de Introdução a Redes Neurais, do Centro de Informática (CIn) da Universidade Federal de Pernambuco (UFPE).

**Equipe:**
- Eduardo Luiz Silva
- Ianní Muliterno
- Tu Chin Hung
- Wellington Barbosa de Almeida

**Professor:** Germano Crispim Vasconcelos

## Sobre o projeto

O objetivo é realizar um estudo experimental sobre a aplicação de modelos de redes neurais (e outros classificadores) em um problema real de negócio. A base de dados utilizada é a [base de Análise de Risco de Crédito do CIn/UFPE](http://www.cin.ufpe.br/~gcv/web_lci/TRN), com cerca de 400 mil registros de treinamento e 130 mil de teste (~731 MB).

O trabalho segue as etapas clássicas de um experimento de aprendizado de máquina:

1. **Divisão da base de dados** — particionamento com *K-fold Cross Validation* (10-fold), reservando um fold para teste e um para validação a cada rodada.
2. **Pré-processamento e limpeza** — tratamento das variáveis do dataset e análise da distribuição das classes.
3. **Treinamento e comparação de modelos** — diversos classificadores são treinados e avaliados sobre o mesmo problema:
   - **MLP** (Multi-Layer Perceptron / Rede Neural)
   - **Random Forest** (com uma versão otimizada via busca de hiperparâmetros)
   - **Gradient Boosting**
   - **SVM** (kernels RBF, linear e polinomial)
   - **Regressão Logística**
4. **Avaliação dos resultados** — métricas de acurácia, precisão, recall, F1-score, AUC-ROC, matriz de confusão e curvas ROC para cada modelo (ver pasta `results/`).

## Estrutura do projeto

```
divisao_dataset.ipynb        # Notebook principal: contexto do projeto, download/carregamento
                              # da base, pré-processamento e divisão em folds (treino/val/teste)
experimentacao.ipynb          # Carregamento dos dados já divididos e preparação para os modelos
MLP.ipynb                     # Treinamento e avaliação do modelo MLP (rede neural)
RandomForest.ipynb            # Treinamento e avaliação do Random Forest
RandomFlorestOptimized.ipynb   # Random Forest com busca de hiperparâmetros via validação cruzada
GradientBoosting.ipynb        # Treinamento e avaliação do Gradient Boosting
svm.ipynb                     # Treinamento e avaliação do SVM (múltiplos kernels)
Regressao_logistica.ipynb      # Treinamento e avaliação da Regressão Logística

data/
  create_csv.py               # Script para converter a base de dados original (TRN) em CSV
  README.md                   # Instruções para obter e preparar a base de dados
  *.csv                       # Bases já divididas em treino / validação / teste

results/
  MLP/, rf/, GradientBoosting/, svm/    # Resultados de cada modelo: métricas, matriz de
                                          # confusão e curvas ROC (.png e .results)
```

## Como rodar

### 1. Instale as dependências

```bash
pip3 install -U imbalanced-learn
pip3 install --upgrade scikit-learn
pip3 install keras
pip3 install numpy pandas scipy matplotlib jupyter
```

### 2. Obtenha a base de dados

```bash
cd data
# baixe o arquivo TRN de http://www.cin.ufpe.br/~gcv/web_lci/TRN e coloque nesta pasta
python3 create_csv.py
```

> Este passo é necessário apenas se você quiser reprocessar a base do zero — os CSVs já divididos (`treino_total.csv`, `val_total.csv`, `teste_total.csv`) já estão incluídos na pasta `data/`.

### 3. Explore os notebooks

Abra com Jupyter Notebook/Lab, na seguinte ordem sugerida:

```bash
jupyter notebook
```

1. `divisao_dataset.ipynb` — visão geral do problema e divisão da base
2. `experimentacao.ipynb` — preparação dos dados para os modelos
3. Os notebooks de cada modelo (`MLP.ipynb`, `RandomForest.ipynb`, `GradientBoosting.ipynb`, `svm.ipynb`, `Regressao_logistica.ipynb`) — podem ser executados de forma independente

## Resultados

Os resultados de cada modelo (métricas de desempenho, matriz de confusão e curva ROC) estão disponíveis na pasta `results/`, organizados por algoritmo.

## Tecnologias

- Python 3
- [scikit-learn](https://scikit-learn.org/) — modelos de Random Forest, Gradient Boosting, SVM e Regressão Logística
- [Keras](https://keras.io/) — modelo de rede neural (MLP)
- [imbalanced-learn](https://imbalanced-learn.org/) — tratamento de desbalanceamento de classes
- pandas / numpy / scipy — manipulação e processamento dos dados
- matplotlib — visualização dos resultados (matrizes de confusão, curvas ROC)
- Jupyter Notebook

## Licença

Projeto acadêmico, desenvolvido para fins educacionais na disciplina de Introdução a Redes Neurais (UFPE).