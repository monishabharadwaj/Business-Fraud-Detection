# Business Fraud Detection — Accredian Assignment

This notebook presents an end-to-end workflow for detecting fraudulent financial transactions.  
The dataset contains ~6.36M records and 10 features. The objective is to build and evaluate a predictive model that accurately flags fraudulent transactions and provides actionable insights for prevention.

**Process Overview**
- Data Cleaning & Preparation  
- Exploratory Analysis & Feature Engineering  
- Model Development (Logistic Regression, Random Forest, XGBoost, Neural Network, Gradient Boosting)  
- Model Evaluation & Interpretation  
- Fraud Prevention Recommendations  
- Evaluation Framework for Effectiveness

---

## 1) Data Cleaning (Missing Values, Outliers, Multicollinearity)

- **Missing values:** Inspected across all variables. Numerical nulls imputed with **median**; categorical with **mode**.  
- **Outliers:** Identified via **IQR**; for features with >5% outliers, extremes capped at the **1st/99th percentiles**.  
- **Multicollinearity:** Assessed via **correlation matrix** and **VIF**; no severe multicollinearity (VIF > 10) observed.  
- **Categoricals:** Encoded (e.g., merchant category, payment method) using label encoding.

This yielded a clean, consistent training dataset.

---

## 2) Fraud Detection Model

Models developed and compared:
- **Logistic Regression** (baseline with class weighting)  
- **Random Forest** (non-linear interactions & robustness)  
- **XGBoost** (gradient boosting with `scale_pos_weight`)  
- **Neural Network** (shallow MLP baseline)  
- **Gradient Boosting**

**Enhancements (Feature Engineering):**
- `amount_to_balance_ratio`  
- `amount_deviation` (vs. user’s historical average)  
- `is_night_transaction`  
- `high_frequency_day`  

These capture behavioral signals that improve separability beyond raw fields.

---

## 3) Variable (Feature) Selection

Primary selection via **feature importance** (Random Forest & XGBoost). Top contributors:
- Transaction Amount  
- Account Age (days)  
- Number of Transactions per Day  
- Amount-to-Balance Ratio  
- Night-Time Transaction Flag  
- Deviation from Normal Transaction Amount

This reduced noise and improved interpretability.

---

## 4) Model Performance

Evaluated with **Accuracy, Precision, Recall, F1-Score, ROC-AUC** and **Confusion Matrices**.

**Best Model:** **Random Forest**  
**Best AUC-ROC:** **0.9988**

**Best-Model Metrics (for your summary block):**
- **AUC-ROC:** 0.9988  
- **Precision:** 0.9825  
- **Recall:** 0.9562  
- **F1-Score:** 0.9692  

**Model Results Comparison**

| Model                | Accuracy | Precision | Recall  | F1-Score | AUC-ROC |
|----------------------|:--------:|:---------:|:-------:|:--------:|:-------:|
| **Random Forest**    | 0.9999   | 0.9825    | 0.9562  | 0.9692   | **0.9988** |
| Neural Network       | 0.9996   | 0.9552    | 0.7012  | 0.8087   | 0.9975  |
| Logistic Regression  | 0.9992   | 0.9404    | 0.3938  | 0.5551   | 0.9845  |
| XGBoost              | 0.9997   | 0.8956    | 0.8771  | 0.8862   | 0.9756  |
| Gradient Boosting    | 0.9995   | 0.9553    | 0.6379  | 0.7650   | 0.6686  |

---

## 5) Key Factors Predicting Fraud

- **Transaction Amount** — unusually high amounts  
- **Account Age** — newer accounts are riskier  
- **Amount-to-Balance Ratio** — large spends vs. balance  
- **Transaction Frequency** — spikes within a day  
- **Time of Transaction** — off-hours (late night/early morning)  
- **Deviation from Spending Patterns** — sudden changes

---

## 6) Do These Factors Make Sense?

Yes. These align with established fraud patterns: new accounts are more vulnerable, out-of-pattern or unusually large transactions raise risk, and off-hour activity plus frequency spikes are red flags. Findings are both statistically and business-consistent.

---

## 7) Recommended Fraud Prevention Measures

**Real-Time Monitoring**  
- Score each transaction; auto-flag high-risk cases

**Authentication & Verification**  
- Step-up MFA for high-value/unusual transactions  
- Device fingerprinting & behavioral biometrics

**Transaction Controls**  
- Dynamic limits; cooling-off periods  
- Restrictions for high-risk merchant categories

**Continuous Analytics & Monitoring**  
- Drift detection; scheduled retraining  
- Ensemble use to curb false positives

---

## 8) Evaluating Effectiveness of Preventive Actions

- **A/B Testing:** Treatment vs. control rollout  
- **KPIs:** Detection rate (TPR), false-positive rate, fraud-loss reduction, customer impact  
- **Model Monitoring:** Data drift, performance decay, latency/throughput  
- **Business Impact:** ROI from losses prevented; compliance readiness

---

## Conclusion

- Multiple models were built; **Random Forest** performed best with superior **AUC-ROC** and **recall**.  
- Key predictors were identified and grounded in business logic.  
- A practical prevention strategy and an evaluation framework were proposed.

**Enhancements Added**
- Behavioral **feature engineering**  
- **Comparative** modeling across five algorithms  
- **Interpretability**: linking predictors to risk rationale  
- **Visualization suite** (below) and **monitoring framework**

---

## Additional Enhancements (Visualizations)

To strengthen stakeholder communication and interpretability, the following charts were added:

- **Fraud Class Distribution** — highlights class imbalance  
- **Correlation Heatmap** — visual multicollinearity review  
- **ROC Curve** — threshold-wide performance view  
- **Confusion Matrix Heatmap** — intuitive error breakdown

These visuals complement the metrics and make insights easier to act on.
