# TelecomX_2

# 📡 Telecom X: Churn Prediction & Data Analysis

Este projeto faz parte do **Desafio Telecom X (Parte 2)**. O objetivo é analisar o comportamento de cancelamento de clientes (Churn) em uma empresa de telecomunicações, identificando padrões críticos que levam à perda de receita e propondo estratégias baseadas em dados.

## 🛠️ Tecnologias Utilizadas

* **Python 3.x**
* **Pandas**: Manipulação e limpeza de dados (Normalização de JSON).
* **Matplotlib & Seaborn**: Visualização de dados e análise estatística.
* **NumPy**: Operações matemáticas e tratamento de valores nulos.

## 📈 Etapas do Projeto

### 1. Extração e Transformação (ETL)

O conjunto de dados original estava em formato JSON com estruturas aninhadas (`customer`, `phone`, `internet`, `account`).

* **Normalização:** Utilizado `pd.json_normalize` para achatar os dados em um DataFrame tabular.
* **Limpeza:** Tratamento de strings vazias na coluna `Churn` e conversão da coluna `Charges.Total` para o tipo numérico (float).

### 2. Análise Exploratória (EDA)

Realizamos uma análise profunda das variáveis categóricas e numéricas para entender o perfil do cliente que cancela o serviço.

### 🔍 Principais Insights (Business Intelligence)

* **Risco por Contrato:** **88,55%** dos cancelamentos ocorrem em contratos **Mensais (Month-to-month)**.
* **O "Gargalo" da Fibra:** Clientes de fibra óptica representam **69,40%** do Churn, indicando possível insatisfação com preço ou estabilidade técnica.
* **Fator de Retenção:** A ausência de serviços extras (Segurança Online e Suporte Técnico) aumenta drasticamente a taxa de cancelamento.
* **Perfil Financeiro:** O Churn é maior entre clientes que utilizam **Cheque Eletrônico** e possuem faturas mensais elevadas ($\approx$ $74.44).

## 🚀 Próximos Passos

1. **Feature Engineering:** Transformar variáveis categóricas em numéricas (*One-Hot Encoding*).
2. **Modelagem Preditiva:** Implementar modelos de Regressão Logística e Random Forest para prever a probabilidade de churn de novos clientes.
3. **Balanceamento:** Tratar o desequilíbrio da classe Churn (atualmente 25,7%) para melhorar a precisão do modelo.

---

### Como Executar

1. Clone o repositório: `git clone (https://github.com/luizaluiz/TelecomX_2/.git)`
2. Instale as dependências: `pip install -r requirements.txt`
3. Execute o notebook ou script principal para visualizar as análises.

---


