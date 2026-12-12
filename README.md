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

Install the libraries used in this project:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn lightgbm catboost jupyter
```

### 4. Open the Project in VS Code

Open the cloned repository in VS Code. Make sure the Python and Jupyter extensions are installed, then select your Python virtual environment as the notebook kernel.

### 5. Run the Jupyter Notebooks

Navigate to the `notebooks/` directory and open the desired `.ipynb` file.

Select the appropriate Python kernel and run the notebook cells to reproduce the data preprocessing, feature engineering, model training, and evaluation workflows.
---

## 🏗️ **Project Overview**

**Describe:**

As part of the Break Through Tech AI Program, we collaborated with Worldwide Express (WWEX) through the AI Studio to explore how machine learning can improve shipping and delivery performance.

Our project, WWEX 1B, focuses on analyzing carrier performance and identifying discrepancies between promised and actual delivery times. Using shipment data and machine learning, we aim to develop more accurate delivery time predictions and support smarter carrier selection.

Accurate delivery estimates are essential to maintaining customer trust. By improving shipment predictions and evaluating carrier reliability, this project has the potential to:
- Improve delivery estimates: Help merchants provide customers with more accurate delivery windows by closing the gap between carriers' promised dates and actual transit times.
- Strengthen customer trust: Set more realistic delivery expectations and improve the overall shipping experience.
- Reduce shipping disruptions: Help identify potential delays, minimize customer complaints, and reduce the risk of lost customers.
- Support smarter carrier selection: Use data-driven insights into carrier performance to inform shipping decisions based on reliability, speed, and cost.

---

## 📊 **Data Exploration**

**You might consider describing the following (as applicable):**

  ### Data Cleaning & Preprocessing

| **Issue** | **Solution** |
|---|---|
| Duplicate rows | Removed 81 exact duplicate shipment records. |
| Inconsistent formatting | Standardized carrier and service level names by removing extra whitespace and correcting capitalization. |
| Truncated ZIP codes | Restored missing leading zeros to ensure all ZIP codes contained five digits. |
| Missing values | Imputed missing weight and dimension values using column averages and added indicators to identify imputed records. |
| Unit conversion errors | Converted package weights incorrectly recorded in grams to pounds to maintain consistent units. |

**Potential visualizations to include:**

* Plots, charts, heatmaps, feature visualizations, sample dataset images

---

## 🧠 **Model Development**

## Model Development & Evaluation

We experimented with tree-based gradient boosting models to predict shipment transit times. We focused on improving prediction accuracy by tuning model hyperparameters, evaluating different feature sets, and comparing performance against the promised delivery date baseline.

### Models & Hyperparameters

**LightGBM**

We trained a LightGBM regression model using the following configuration:

| Hyperparameter | Value |
|---|---:|
| Learning Rate | 0.03 |
| Number of Estimators | 2,000 |
| Features Used | 30 |
| Train/Validation/Test Split | 70/15/15 |
| Early Stopping | 50 rounds |
| Random State | 1234 |

**CatBoost**

We also evaluated a CatBoost regression model with the following configuration:

| Hyperparameter | Value |
|---|---:|
| Learning Rate | 0.03 |
| Tree Depth | 6 |
| Number of Trees | 838 (maximum 1,500) |
| Features Used | 26 |
| Train/Validation/Test Split | 70/15/15 |
| Early Stopping | 100 rounds |
| Loss Function | MAE |
| Random State | 1234 |

## 📈 **Results & Key Findings**

**You might consider describing the following (as applicable):**

We used Mean Absolute Error (MAE) as our primary evaluation metric to measure the average difference between predicted and actual shipment transit times, in days.

Our models were evaluated against the promised delivery date baseline to determine whether machine learning could produce more accurate transit time estimates.

- **Promised Date Baseline MAE:** 0.825 days
- **CatBoost Test MAE:** 0.531 days
- **CatBoost Rounded Prediction MAE:** 0.468 days

---

## 🚀 **Next Steps**

- Introduce carrier capacity constraints to limit the volume of shipments assigned to each carrier.
- Explore additional machine learning models to compare performance and identify opportunities for improvement.


---

## 📝 **License**

Specify how your project can be used by others. Choose an appropriate license and link it here (e.g., MIT, Apache 2.0). Make sure your Challenge Advisor approves of the selected license type. 

**Example:**
This project is licensed under the MIT License.


---

## 🙏 **Acknowledgements** (Optional but encouraged)

A huge thank you to Arjun Srinivasan, our Challenge advisor and Ayush Amberkar, our coach, for guiding and mentoring us throughout the project!
