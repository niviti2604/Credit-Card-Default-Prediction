# **Credit Card Behaviour Score Prediction Using Classification and Risk-Based Techniques**

**By:** Niviti Sharma (23117093)

---

## **Result**

**Best F₂ Score:** `0.774` at **threshold** `0.158` using **LightGBM** with hyperparameter tuning on validation dataset.

---

## **Objectives**

The project focuses on developing a **forward-looking credit behaviour scoring system** aimed at predicting whether a customer will default on their credit card payment in the upcoming billing cycle.

---

## **Dataset Overview**

* **Training Set:** `25,247` records → **27 behavioural and demographic features** + target label: `next_month_default` (`1 = Default`, `0 = No Default`)
* **Validation Set:** `5,016` records → Same as training but excluding target label.

**Features:**

1. **Demographic:** `sex`, `education`, `marriage`, `age`
2. **Behavioural:** `pay_0`, `pay_2`, `pay_3`, `pay_4`, `pay_5`, `pay_6`,
   `bill_amt1` to `bill_amt6`, `pay_amt1` to `pay_amt6`, `AVG_Bill_amt`, `PAY_TO_BILL_ratio`

---

## **Flow of the Project**

### **1. Data Loading**

* Imported necessary libraries
* Loaded datasets

### **2. Data Preprocessing**

* **Missing Values:** Handled using **median imputation**
* **Categorical Mapping** for relevant features
* **Standardization & Scaling** within a pipeline

---

## **Exploratory Data Analysis (EDA)**

Performed to understand **data distribution**, **feature importance**, and **patterns associated with default**.

1. **Target Variable Distribution**
2. **Univariate Analysis** (Numerical & Categorical Features)
3. **Bivariate Analysis**

---

## **Feature Engineering**

Created **domain-informed features** from raw transaction and repayment data:

1. **Credit Utilization Ratio** → Higher utilization (>90%) doubled default rate.
2. **Delinquency Streaks** → >3 months → sharply higher default probability.
3. **Total Billing & Payment for 6 months** → (`Total_Bill_6m`, `Total_Pay_6m`, `bill_slope`, `pay_slope`).
4. **Recent Repayment Ratio** → Differentiated near-defaulters from stable customers.
5. **Delayed Repayment** → `max_delay` useful in tree-based models.
6. **Volatility & Stability Metrics** → Captured erratic payment behaviours.

---

## **Handling Class Imbalance**

**Challenge:** Majority of non-defaulters biased model performance.

**Methods considered:**

* **Class weights:** Ineffective for complex imbalance
* **Under-sampling:** Loss of useful data
* **Over-sampling:** Overfitting risks
* **SMOTE:** Best choice when combined with class weights

**Final Strategy:** **SMOTE + Class Weights** → Increased recall & F1-score.

---

## **Model Training**

**Pipeline included:**

* Median imputation (`SimpleImputer`)
* Feature scaling (`StandardScaler`)
* Oversampling (`SMOTE`)
* Cost-sensitive classifiers (class weights or custom threshold)

**Models Evaluated:**

1. Logistic Regression
2. Random Forest
3. Gradient Boosting
4. XGBoost
5. LightGBM

**Metrics Used:**

* ROC-AUC
* Precision, Recall, F1-Score
* Confusion Matrix

---

## **Threshold Tuning for Cost Optimization**

* Evaluated thresholds `0 → 1`
* **Best F₂-score:** 0.626 at threshold 0.158 (test set)
* **Business Deployment Threshold:** 0.39 (minimized financial cost)

---

## **Final Model Selection**

* **LightGBM** chosen → highest ROC-AUC (`0.7798`) & F1-score (`0.5024`)
* Advantages: **Speed, Scalability, Performance, Interpretability**
* **Hyperparameter tuning** via `RandomizedSearchCV` improved generalization & recall.

---

## **Challenges Faced**

1. **Class Imbalance:** Required SMOTE + class weights + threshold tuning.
2. **Evaluation Metric Choice:** Balancing recall and precision was difficult.
3. **Threshold Trade-off:** Statistical vs. financial optimality.

---

## **References**

* [Credit Card Fraud Detection - GeeksforGeeks](https://www.geeksforgeeks.org/machine-learning/ml-credit-card-fraud-detection/)
* [Financial Analytics - Actian](https://www.actian.com/blog/data-analytics/financial-analytics-for-enhancing-operational-efficiency/)
* [Experian Credit Advice](https://www.experian.com/blogs/ask-experian/category/credit-advice/improve-credit/)
* [YouTube Link 1](https://www.youtube.com/watch?v=kn5hVBR40eo)
* [Line of Credit for Small Businesses - Financial Insights](https://financialinsights.in/line-of-credit-options-for-small-businesses-in-india)


