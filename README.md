# WWEX-1B: Delivery Performance and Smart Carrier Selection for Multi-Carrier Shipping


### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Nabilah Nisar    | @Nabilah2025  | Data preprocessing, LGB model development, overall project coordination            |
| Nishant Vinod Nambiar   | @nishant-nambiar     | Data cleaning, CatBoost model development, model evaluation and error analysis  |
| Samia Mayssan     | @simsima23  | Counterfactual carrier recommendation, model training and optimization            |
| Jesse Flores      | @jesse-flores       | Model Training and Exploration, Quantile Models Development  |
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
git clone <repository-url>
cd <repository-name>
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

### 4. Open the Project in VS Code

Open the cloned repository in VS Code. Ensure that the Python and Jupyter extensions are installed, then select your Python virtual environment as the notebook kernel.

### 5. Run the Jupyter Notebooks

Navigate to the `notebooks/` directory and open the desired `.ipynb` file.

Select the appropriate Python kernel and run the notebook cells to reproduce the data preprocessing, feature engineering, model training, and evaluation workflows.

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

---

## 🚀 Next Steps

- **Carrier Capacity Constraints:** Introduce carrier capacity limits to account for shipment volume when recommending alternative carriers.
- **Model Exploration:** Evaluate additional machine learning models and feature engineering strategies to identify further opportunities for improving prediction accuracy.
- **Carrier Selection Optimization:** Further develop prediction-based carrier scoring to balance delivery speed, reliability, and shipping cost.

---

## 📝 License

[Add the project license here once approved by the Challenge Advisor.]

---

## 🙏 Acknowledgements

A huge thank you to **Arjun Srinivasan**, our Challenge Advisor, and **Ayush Amberkar**, our coach, for their guidance and mentorship throughout the project!
