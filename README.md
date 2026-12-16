# WWEX-1B: Delivery Performance and Smart Carrier Selection for Multi-Carrier Shipping


### 👥 **Team Members**

<!-- **Example:** -->

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Nabilah Nisar    | @Nabilah2025  | Data preprocessing, LGB model development, overall project coordination            |
| Nishant Vinod Nambiar   | @nishant-nambiar     | Data cleaning, CatBoost model development, model evaluation and error analysis  |
| Samia Mayssan     | @simsima23  | Counterfactual carrier recommendation, model training and optimization            |
| Jesse Flores      | @jesse-flores       | Model Training and Exploration, Quantile Models Development  |
| Jacob Kadari | @JaCARYK | Carrier cost prediction, baseline comparisons, and quote error analysis |
| Ananth Kini | @AnanthKini1 | Late-delivery classification modeling, hyperparameter tuning, and PR-AUC/ROC-AUC evaluation |
<!-- | Chris Park       | @chrispark    | Model evaluation, performance analysis, results interpretation           | -->

---

## 🎯 Project Highlights

- Developed a multi-quantile **CatBoost regression model** to predict shipment transit times and improve delivery performance across multi-carrier shipping networks.
- Focusing on model interpretability, expanded ML model into a multi-quantile output system for data-backed window delivery systems, enabling more accurate delivery time predictions and improved customer/carrier experience.
- Achieved a **0.51-day Mean Absolute Error (MAE)**, outperforming the approximately 0.84-day promised-date baseline.
- Conducted **feature engineering and model comparison** to identify factors influencing transit times, including shipment characteristics, carrier performance, weather, congestion, and seasonality.
- Analyzed carrier performance and reliability to generate insights supporting data-driven shipping and carrier selection decisions at **Worldwide Express (WWEX)**.
<!-- - Addressed real-world data quality challenges through preprocessing strategies involving missing values, inconsistent carrier labels, ZIP code formatting, and anomalous shipment weights. -->

---

## 👩🏽‍💻 Setup and Installation

### Prerequisites

- Python 3.x
- [Visual Studio Code](https://code.visualstudio.com/)
- VS Code Python and Jupyter extensions

### 1. Clone the Repository

```bash
git clone https://github.com/Break-Through-Tech/WWEX-1B-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/
cd WWEX-1B-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping
```

### 2. Set Up a Python Environment

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Windows:**
```bash
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

Install the Python libraries used in this project:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn lightgbm catboost jupyter
```
or
```bash
pip install -r requirements.txt
```

### 4. Open the Project in VS Code

Open the cloned repository in VS Code. Ensure that the Python and Jupyter extensions are installed, then select your Python virtual environment as the notebook kernel.

### 5. Run the Jupyter Notebooks

Navigate to the `notebooks/` directory and open the desired `.ipynb` file.

Select the appropriate Python kernel and run the notebook cells to reproduce the data preprocessing, feature engineering, model training, and evaluation workflows.

### Model notebook guide

| What you want to predict or compare | Notebook |
|---|---|
| Transit time in days | [lgb_transit.ipynb](models/lgb_transit.ipynb) and [catboost_transit.ipynb](models/catboost_transit.ipynb) |
| Delivery windows (P10, P50, P90) | [catboost_transit.ipynb](models/catboost_transit.ipynb) contains the CatBoost quantile model. [model_comparison.ipynb](models/model_comparison.ipynb) compares point estimates and quantiles across models. |
| Late-delivery risk | [catboost_is_late.ipynb](models/catboost_is_late.ipynb), [lgb_is_late.ipynb](models/lgb_is_late.ipynb), and [logreg_is_late.ipynb](models/logreg_is_late.ipynb). Results are compared in [is_late_model_comparison.ipynb](models/is_late_model_comparison.ipynb). |
| Carrier charge in dollars | [cost_rate_prediction.ipynb](models/cost_rate_prediction.ipynb) compares cost regressors and evaluates quote errors. |
| Carrier and service options by cost and delivery time | [counterfactual_scoring.ipynb](https://github.com/Break-Through-Tech/WWEX-1B-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/blob/edf6e4bb2644ba55832238383ddffd30fe5d1b36/models/counterfactual_scoring.ipynb) is available in [PR #34](https://github.com/Break-Through-Tech/WWEX-1B-delivery-performance-and-smart-carrier-selection-for-multi-carrier-shipping/pull/34). |

To reproduce the cost results, run [clean_data.ipynb](notebooks/clean_data.ipynb) from `notebooks/` to generate `engineered_features.csv`, then run [cost_rate_prediction.ipynb](models/cost_rate_prediction.ipynb) from `models/`.

---

## 🏗️ Project Overview

As part of the **Break Through Tech AI Program**, our team collaborated with **Worldwide Express (WWEX)** through the AI Studio to explore how machine learning can improve shipping and delivery performance.

Our project, **WWEX 1B**, focuses on analyzing carrier performance and identifying discrepancies between promised and actual delivery times. Using shipment data and machine learning, we aim to develop more accurate delivery time predictions and support smarter carrier selection.

Accurate delivery estimates are essential to maintaining customer trust. By improving shipment predictions and evaluating carrier reliability, this project aims to:

- **Improve delivery estimates:** Help merchants provide customers with more accurate delivery windows by closing the gap between promised and actual transit times.
- **Strengthen customer trust:** Set more realistic delivery expectations and improve the overall shipping experience.
- **Reduce shipping disruptions:** Identify potential delays to help minimize customer complaints and lost business.
- **Support smarter carrier selection:** Use data-driven insights into carrier performance to inform shipping decisions based on reliability, speed, and cost.

---

## 📊 Data Exploration
### Dataset Description

This project uses the **ShipStation Global Multi-Carrier Shipment Dataset**, a synthetic dataset containing no real customer or carrier operational data.

- **Size:** 40k training rows and 10k test rows in CSV format
- **Structure:** 31 features spanning **6 fictional carriers**, **6 service levels**, **306 origin-to-destination lanes**, and two shipping modes (parcel and LTL freight).
- **Features & Targets:** Inputs include shipment attributes (carrier, service level, distance, zone, weight, dimensions), external context known at ship time (weather severity, network congestion, promised SLA days), and two withheld targets of `transit_days` (regression) and `delivered_on_time` (classification, roughly 70% on-time / 30% late).

### Exploratory Data Analysis (EDA) & Key Insights

Before modeling, we explored distributions, carrier reliability, and feature correlations to understand what drives delivery delays. We realized transit times frequently exceed published carrier promises as well as that on-time performance varies substantially across carriers

### Data Cleaning & Preprocessing

We addressed several data quality issues to improve consistency and reliability before model training.

| **Issue** | **Solution** |
|---|---|
| Duplicate rows | Removed 81 exact duplicate shipment records. |
| Inconsistent formatting | Standardized carrier and service level names by removing extra whitespace and correcting capitalization. |
| Truncated ZIP codes | Restored missing leading zeros to ensure all ZIP codes contained five digits. |
| Missing values | Imputed missing weight and dimension values using column averages and added indicators to identify imputed records. |
| Unit conversion errors | Converted package weights incorrectly recorded in grams to pounds to maintain consistent units. |

---

## 🧠 Model Development

### Method Justification
We selected gradient-boosted decision trees (**CatBoost** and **LightGBM**) over simpler linear baselines for three main reasons:
1. **Non-Linear Interactions:** Transit delays depend on complex interactions (e.g., how a specific carrier's reliability degrades under winter weather or peak congestion), which linear models cannot capture.
2. **Native Categorical Handling:** Our dataset relies heavily on categorical features (`carrier`, `service_level`, `origin_metro`, `dest_metro`). CatBoost processes these natively without manual one-hot encoding, reducing overfitting.
3. **Multi-Quantile Support:** CatBoost's native 'MultiQuantile' loss allowed us to predict P10, P50, and P90 delivery windows in a single training pass.

We experimented with tree-based gradient boosting models to predict shipment transit times. Our approach focused on improving prediction accuracy through feature engineering, model comparison, and hyperparameter tuning.

### Models & Hyperparameters

#### LightGBM

We trained a LightGBM regression model using the following configuration:

| **Hyperparameter** | **Value** |
|---|---:|
| Learning Rate | 0.03 |
| Number of Estimators | 2,000 |
| Features Used | 30 |
| Train/Validation/Test Split | 70/15/15 |
| Early Stopping | 50 rounds |
| Random State | 1234 |

#### CatBoost

We also evaluated a CatBoost regression model using the following configuration:

| **Hyperparameter** | **Value** |
|---|---:|
| Learning Rate | 0.03 |
| Tree Depth | 6 |
| Number of Trees | 838 (maximum 1,500) |
| Features Used | 26 |
| Train/Validation/Test Split | 70/15/15 |
| Early Stopping | 100 rounds |
| Loss Function | MAE |
| Random State | 1234 |

---

## Model Expansion: Multi-Quantile Output System

After evaluating our initial models, we expanded them -- focusing on our CatBoost model -- to predict multiple quantile of shipment transit times. This approach allows us to provide a range of predicted delivery windows, enhancing the accuracy and reliability of our predictions.

Our single-point prediction model was extended to output P10, P50, and P90 quantiles, representing the 10th, 50th (median), and 90th percentiles of predicted transit times.

This multi-quantile output system enables merchants to offer customers more informed delivery windows, improving customer satisfaction and trust.

Results from the multi-quantile model showed alignment across our model's predictions, with the P50 quantile closely matching the median of actual transit times, while the P10 ("best case") and P90 ("worst case") quantiles provided a reliable range for expected delivery.

![Quantile CatBoost delivery windows by carrier](docs/figures/quantile-delivery-windows.png)

---

## 🚦 Late-Delivery Classification

Beyond the transit-time and quantile regressors above, we also built a separate
classifier for `is_late` (`1` if `transit_days > promised_days`, else `0`) — a
binary lateness-risk score usable before a shipment even ships.

CatBoost, LightGBM, and logistic regression ([catboost_is_late.ipynb](models/catboost_is_late.ipynb),
[lgb_is_late.ipynb](models/lgb_is_late.ipynb), [logreg_is_late.ipynb](models/logreg_is_late.ipynb))
were each tuned with a 1000-draw random hyperparameter search, selected by PR-AUC on
validation since late shipments are only ~27% of rows, then compared head-to-head on the
same held-out test split in [is_late_model_comparison.ipynb](models/is_late_model_comparison.ipynb):

| Model | PR-AUC | ROC-AUC | Precision | Recall |
|---|---:|---:|---:|---:|
| **CatBoost (kept)** | **0.769** | **0.896** | 0.669 | 0.740 |
| LightGBM | 0.766 | 0.894 | 0.736 | 0.614 |
| Logistic Regression | 0.736 | 0.880 | 0.720 | 0.573 |
| Base rate | 0.268 | 0.500 | — | — |

CatBoost was kept as the lateness-risk model: it edged out the others on both ranking
metrics, and its native categorical handling fits this data's high-cardinality columns
(carrier, origin/destination metro) well. Carrier identity, ship day-of-week, and weather
severity were the strongest predictors of lateness — carrier choice outweighs every other
factor, directly motivating the carrier-selection half of this project.

![Precision-recall curve for the is_late classifier, CatBoost vs. the base rate](docs/figures/is_late_pr_curve.png)

---

## 📈 Results & Key Findings

We used **Mean Absolute Error (MAE)** as our primary evaluation metric to measure the average difference between predicted and actual shipment transit times, in days.

Our models were evaluated against the promised-date baseline to determine whether machine learning could produce more accurate transit time estimates.

| **Model / Baseline** | **MAE (Days)** |
|---|---:|
| Promised-Date Baseline | 0.825 |
| CatBoost | 0.531 |
| CatBoost (Rounded Predictions) | 0.468 |

The CatBoost model achieved a lower MAE than the promised-date baseline, demonstrating an improvement in shipment transit-time prediction accuracy.

### Predicting carrier cost before booking

The cost model estimates the billed carrier charge (`carrier_cost_usd`) for a proposed shipment. It uses 21 inputs, including carrier, service level, route, weight, dimensions, pallet count, and fuel surcharge. We excluded fields derived from the bill, such as cost per mile, and actual delivery outcomes. An estimate can be paired with predicted transit time to compare the price of faster service.

We split 39,747 synthetic shipments into 70% training, 15% validation, and 15% test sets with seed `1234`. Of three CatBoost and two LightGBM configurations, CatBoost achieved the lowest validation mean absolute error (MAE). It used depth `6`, learning rate `0.05`, RMSE loss, a maximum of `2,000` trees, and early stopping after `100` rounds without improvement in validation MAE.

| Estimate on 5,963 held-out shipments | MAE (USD) | RMSE (USD) |
|---|---:|---:|
| Historical median for the same carrier and service | 12.90 | 33.49 |
| CatBoost cost estimate | 1.33 | 2.30 |

CatBoost reduced average quote error by 89.7% against the carrier-and-service median. Average absolute error was $1.11 for parcels and $2.66 for less-than-truckload freight. These results measure how closely the model reproduced synthetic charges. Validation on real carrier invoices is still needed.

![Actual versus predicted charges on the left and a histogram of predicted minus actual charges on the right, both in US dollars](docs/figures/carrier-cost-errors.png)

The diagonal marks an exact quote. In the histogram, negative errors are underquotes and positive errors are overquotes.

---

## Discussion & Reflection

### What Worked Well
- **Tree-Based Models vs. Baselines:** CatBoost and LightGBM both outperformed the naive promised-date baseline and linear regression , cutting transit-time error.
- **Multi-Quantile Models:** Extending CatBoost to predict P10, P50, and P90 quantiles delivered coverage across every carrier, giving WWEX a practical, customer-facing delivery window.
- **Full Scafolding:** Combining our transit-time (P90) and carrier cost models into a counterfactual scoring framework showed that switching carrier and service level can raise 90%-confident on-time delivery from 26% to 92% for only ~5% more cost.

### What Didn't Work & Limitations
- **Linear Baselines Underfit:** Linear regression and linear quantile regression struggled with non-linear carrier/lane interactions and were computationally slow to fit on 32k rows.
- **Carrier-Specific Error Gaps:** Error analysis showed higher prediction errors on specific carriers even during low weather severity, indicating unobserved operational variance not captured in the features.
- **Synthetic Data:** Because the dataset is synthetic, all cost and transit-time improvements must be validated on historical WWEX production shipments and live carrier invoices before deployment.

---

## 🚀 Next Steps

- **Carrier Capacity Constraints:** Introduce carrier capacity limits to account for shipment volume when recommending alternative carriers.
- **Model Exploration:** Evaluate additional machine learning models and feature engineering strategies to identify further opportunities for improving prediction accuracy.
- **Carrier Selection Optimization:** Further develop prediction-based carrier scoring to balance delivery speed, reliability, and shipping cost.

---

## 📝 License

Educational project not licensed for commercial redistribution.

---

## 🙏 Acknowledgements

A huge thank you to **Arjun Srinivasan**, our Challenge Advisor, and **Ayush Amberkar**, our coach, for their guidance and mentorship throughout the project!