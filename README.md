# 📊 Sistema de Detecção de Fraudes Bancárias com Machine Learning

Este projeto implementa e compara múltiplos modelos de Machine Learning para a identificação de transações financeiras fraudulentas em um sistema bancário simulado. Utilizando o dataset **PaySim**, o sistema aborda desafios reais do setor financeiro, como o desbalanceamento extremo de classes, engenharia de recursos comportamentais, calibração de limiar de decisão (*threshold*) e explicabilidade do modelo.

---

## 🚀 Funcionalidades do Sistema

*   **Pipeline de Dados Automatizado:** Pré-processamento centralizado que trata variáveis numéricas e categóricas de ponta a ponta usando o `scikit-learn`.
*   **Feature Engineering Avançada:** Criação de variáveis de negócio baseadas em inconsistências de saldo de origem/destino e padrões de comportamento.
*   **Otimização de Hiperparâmetros:** Uso de `GridSearchCV` para tunar os parâmetros do modelo Random Forest.
*   **Análise Multimodelo:** Comparação detalhada entre três algoritmos:
    *   *Regressão Logística* (Modelo de Referência/Baseline)
    *   *Random Forest* (Abordagem de Conjunto/Ensemble)
    *   *XGBoost* (Algoritmo de Boosting de alta performance)
*   **Ajuste de Threshold (Limiar de Risco):** Calibração customizada para `0.3` com foco no aumento do **Recall** (capturar o maior número possível de fraudes reais).
*   **Explicabilidade Visual (SHAP):** Gráficos que mapeiam o impacto de cada variável nas decisões do modelo, garantindo transparência para a equipe de negócio.

---

## 🛠️ Tecnologias Utilizadas

*   **Linguagem:** Python
*   **Manipulação e Análise de Dados:** `pandas`, `numpy`
*   **Machine Learning:** `scikit-learn`, `xgboost`
*   **Explicabilidade:** `shap`
*   **Visualização Gráfica:** `matplotlib`, `seaborn`

---

## 📐 Métricas de Avaliação

Diferente de sistemas comuns, a **Acurácia** isolada não é uma métrica confiável aqui devido ao desbalanceamento (menos de 1% das transações são fraudes). O projeto prioriza e analisa:

1.  **Recall:** A capacidade do banco de capturar as fraudes reais. Um recall alto garante que poucas fraudes passem despercebidas.
2.  **Precision:** A certeza do modelo. Garante que o banco não bloqueie clientes legítimos por engano (falsos positivos).
3.  **Matriz de Confusão:** Mapeamento exato de Acertos vs. Erros do sistema.

---

## 📂 Estrutura do Dataset (PaySim)

O modelo foi calibrado com as seguintes colunas chave do banco de dados simulado:
*   `type`: Tipo da transação (`TRANSFER`, `CASH_OUT`, etc).
*   `amount`: O valor monetário da operação.
*   `oldbalanceOrg` / `newbalanceOrig`: Saldo da conta de origem antes e depois.
*   `oldbalanceDest` / `newbalanceDest`: Saldo da conta de destino antes e depois.
*   `isFraud`: Variável alvo (0 para legítima, 1 para fraude).

---

## 💻 Como Executar o Projeto

### Opção 1: No Kaggle Notebook (Recomendado para início rápido)
1. Crie um novo Notebook no Kaggle.
2. No painel direito, clique em **+ Add Input** e adicione o dataset **"Synthetic Financial Datasets For Fraud Detection"** (PaySim).
3. Cole o código do projeto e execute as células.

### Opção 2: Localmente (VS Code / Cursor)
1. Instale as dependências necessárias no seu terminal:
```bash
   pip install pandas numpy scikit-learn xgboost shap matplotlib seaborn
