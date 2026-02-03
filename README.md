# 🚀 Jornada Machine Learning: Semana 7
## Interpretabilidade de Modelos e Explainable AI (XAI) com SHAP

> **Foco:** Abrir a "Caixa Preta" de modelos complexos (Random Forest) para explicar suas decisões tanto em nível global (tendências) quanto local (por cliente), garantindo transparência, confiança e compliance (LGPD).

---

### 🎯 Objetivos de Aprendizado
- [x] **Diagnóstico:** Compreender por que a *Feature Importance* tradicional é insuficiente (não indica se o impacto é positivo ou negativo).
- [x] **Teoria:** Entender o conceito de **SHapley Additive exPlanations (SHAP)**, derivado da Teoria dos Jogos (Prêmio Nobel), que calcula a contribuição marginal de cada feature.
- [x] **Prática Global:** Gerar e interpretar **Beeswarm Plots** para visualizar como variáveis afetam o modelo macroscopicamente.
- [x] **Prática Local:** Gerar e interpretar **Force Plots** para explicar o "porquê" de uma previsão específica (nível do cliente).
- [x] **Aplicação de Negócio:** Utilizar SHAP para justificar recusas de crédito ou decisões automatizadas perante clientes e reguladores.

---

### 🛠️ Stack Tecnológico
* **Linguagem:** Python
* **Modelagem:** `scikit-learn` (`RandomForestClassifier`)
* **Explainability:** `shap` (Biblioteca padrão da indústria)
* **Visualização:** `matplotlib`
* **Dados:** `shap.datasets.adult` (Censo demográfico para predição de renda)

---

### 📚 Fundamentação Teórica: Por que SHAP?

Modelos de árvore (Random Forest, XGBoost) são conhecidos como "Caixas Pretas". Diferente de uma Regressão Linear, eles não possuem coeficientes simples ($y = ax + b$).

**O Problema da Feature Importance Tradicional:**
Ela nos diz *quais* variáveis o modelo usou, mas não *como*.
* *Exemplo:* "Idade" é importante. Mas idade alta aumenta ou diminui o risco? A importância tradicional não diz.

**A Solução SHAP:**
O SHAP atribui um valor de contribuição para cada feature que, somado, explica a diferença entre a **Média do Modelo (Base Value)** e a **Previsão Final**.
$$Previsão = BaseValue + \sum (Valores SHAP)$$

---

### 💻 O Projeto Prático

Utilizamos um modelo de Random Forest para prever se uma pessoa ganha mais de $50k/ano baseando-se em dados do censo (Idade, Educação, Horas trabalhadas, etc).