# WWEX-1B: Delivery Performance and Smart Carrier Selection for Multi-Carrier Shipping


### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Nabilah Nisar    | @Nabilah2025  | Data preprocessing, LGB model development, overall project coordination            |
| Nishant Vinod Nambiar   | @nishant-nambiar     | Data cleaning, CatBoost model development, model evaluation and error analysis  |
| Samia Mayssan     | @simsima23  | Counterfactual carrier recommendation, model training and optimization            |
| Priya Mehta      | @pmehta       | Counterfactual carrier recommendation, model training and optimization  |
| Chris Park       | @chrispark    | Model evaluation, performance analysis, results interpretation           |

---

## 🎯 **Project Highlights**

- Developed a **CatBoost regression model** to predict shipment transit times and improve delivery performance across multi-carrier shipping networks.
- Achieved a **0.51-day Mean Absolute Error (MAE)**, outperforming the approximately 0.84-day promised-date baseline.
- Conducted **feature engineering and model comparison** to identify key factors influencing transit times, including shipment characteristics, carrier performance, weather, congestion, and seasonality.
- Generated actionable insights into delivery performance and carrier reliability to support data-driven carrier selection and shipping decisions at **Worldwide Express**.
- Implemented data preprocessing and validation strategies to address real-world data quality challenges, including missing values, inconsistent carrier labels, ZIP code formatting, and anomalous shipment weights.

---

## 👩🏽‍💻 **Setup and Installation**

**Provide step-by-step instructions so someone else can run your code and reproduce your results. Depending on your setup, include:**

* How to clone the repository
* How to install dependencies
* How to set up the environment
* How to access the dataset(s)
* How to run the notebook or scripts

---

## 🏗️ **Project Overview**

**Describe:**

- How this project is connected to the Break Through Tech AI Program
- Your AI Studio host company and the project objective and scope
- The real-world significance of the problem and the potential impact of your work

---

## 📊 **Data Exploration**

**You might consider describing the following (as applicable):**

* The dataset(s) used: origin, format, size, type of data
* Data exploration and preprocessing approaches
* Insights from your Exploratory Data Analysis (EDA)
* Challenges and assumptions when working with the dataset(s)

**Potential visualizations to include:**

* Plots, charts, heatmaps, feature visualizations, sample dataset images

---

## 🧠 **Model Development**

All models train on `notebooks/engineered_features.csv`, the engineered feature set (not
raw data), with a 70/15/15 train/validation/test split (`SEED = 1234`) and hyperparameters
chosen on validation only, reported on a held-out test split.

### Transit-time regression

CatBoost and LightGBM regressors predict `transit_days` directly. CatBoost's tuned model
reached a **0.51-day MAE**, beating the ~0.84-day MAE of just trusting the promised
delivery date (see `models/catboost_transit.ipynb`, `models/lgb_transit.ipynb`).

### Quantile regression (P10 / P50 / P90)

The same CatBoost model was retrained with a `MultiQuantile` loss to output a delivery
**window** (P10–P90 days) instead of a single point estimate, for calibrated
customer-facing promises. On the test set, P10/P90 coverage landed within a point of
their 10%/90% targets, with a mean P10–P90 interval width of 1.61 days
(`models/catboost_transit.ipynb`, section 10–11).

Beyond the regression and quantile work above, we also built a separate late-delivery
classifier — see the "Late-Delivery Classification" section below.

---

## 🚦 **Late-Delivery Classification**

Separately from the regression and quantile work above, we built a classifier for
`is_late` (`1` if `transit_days > promised_days`, else `0`) — a binary lateness-risk score
usable before a shipment even ships. CatBoost, LightGBM, and logistic regression were each
tuned with a 1000-draw random hyperparameter search (selected by PR-AUC on validation,
since late shipments are only ~27% of rows), then compared head-to-head on the same
held-out test split (`models/is_late_model_comparison.ipynb`):

| Model | PR-AUC | ROC-AUC | Precision | Recall |
|---|---|---|---|---|
| **CatBoost (kept)** | **0.769** | **0.896** | 0.669 | 0.740 |
| LightGBM | 0.766 | 0.894 | 0.736 | 0.614 |
| Logistic Regression | 0.736 | 0.880 | 0.720 | 0.573 |
| Base rate | 0.268 | 0.500 | — | — |

CatBoost was kept as the lateness-risk model: it edged out the others on both ranking
metrics, and its native categorical handling fits this data's high-cardinality columns
(carrier, origin/destination metro) well. Carrier identity, ship day-of-week, and weather
severity were the strongest predictors of lateness — carrier choice outweighs every other
factor, which directly motivates the carrier-selection half of this project. See
`models/catboost_is_late.ipynb` and `models/README.md` for the full writeup.

![Precision–recall curve for the is_late classifier](models/assets/is_late_pr_curve.png)

---

## 📈 **Results & Key Findings**

**You might consider describing the following (as applicable):**

* Performance metrics (e.g., Accuracy, F1 score, RMSE)
* How your model performed
* Insights from evaluating model fairness

**Potential visualizations to include:**

* Confusion matrix, precision-recall curve, feature importance plot, prediction distribution, outputs from fairness or explainability tools

---

## 🚀 **Next Steps**

**You might consider addressing the following (as applicable):**

* What are some of the limitations of your model?
* What would you do differently with more time/resources?
* What additional datasets or techniques would you explore?

---

## 📝 **License**

Specify how your project can be used by others. Choose an appropriate license and link it here (e.g., MIT, Apache 2.0). Make sure your Challenge Advisor approves of the selected license type. 

**Example:**
This project is licensed under the MIT License.

---

## 📄 **References** (Optional but encouraged)

Cite relevant papers, articles, or resources that supported your project.

---

## 🙏 **Acknowledgements** (Optional but encouraged)

Thank your Challenge Advisor, host company representatives, TA, and others who supported your project.
