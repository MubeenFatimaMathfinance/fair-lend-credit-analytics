# FairLend-Credit: Ethical Loan Risk Modeling

A data science project that predicts loan defaults while measuring and reducing demographic bias in automated lending decisions.

## Objectives
- Predict loan approval outcomes using classification models on financial tabular data.
- Audit demographic disparities across sensitive attributes using fairness metrics.
- Balance predictive accuracy against equitable lending constraints.

## Tools & Libraries
- **Language:** Python (Google Colab)
- **Data & Math:** Pandas, NumPy
- **Modeling & Fairness:** Scikit-Learn, Fairlearn
- **Visualization:** Matplotlib, Seaborn

## Fairness Formulation
To measure disparity between unprivileged ($A=0$) and privileged ($A=1$) groups, Demographic Parity Difference (DPD) is evaluated as:

$$DPD = |P(\hat{Y}=1 \mid A=0) - P(\hat{Y}=1 \mid A=1)|$$

## Accuracy vs. Fairness Trade-Off
![Fairness Trade-Off Chart](fairness_tradeoff.png)

