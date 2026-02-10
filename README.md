# Leasing-Churn-Prediction
A machine learning project for landlord to predict customer churn in leasing contracts.
  
##  Introduction
Customer churn in leasing contracts is a major challenge for investment properties, leading to revenue loss for landlord and reduced customer lifetime value. This project builds a machine learning model to predict whether a customer will churn (terminate or not renew a lease) or remain, enabling proactive retention strategies.

## Dataset
Since real leasing datasets are not publicly available, a synthetic dataset was generated to simulate realistic scenarios.
Key features include:
- Demographics: Age, income, occupation type
- Contract details: Contract length, monthly payment
- Behavior: Payment delays, service requests
- Engagement: Satisfaction score, customer support interactions
Target variable: Churn (0 = retain, 1 = churn)

## Methodology
- Data Generation: Synthetic dataset created using logical business rules.
- Exploratory Data Analysis (EDA): Visualizations to understand churn drivers.
- Modeling: Logistic Regression, Random Forest, and XGBoost.
- Evaluation Metrics: Accuracy, Precision, Recall, F1‑score, ROC‑AUC.

## Results
- Top predictors: Payment delays, satisfaction score, and income.
- Best model: XGBoost achieved the highest ROC‑AUC score.
- Business insight: Customers with frequent payment delays and low satisfaction are at highest risk of churn.

## Business Impact
Reducing churn by even 10% could save significant leasing revenue annually.
This model provides actionable insights for customer retention strategies such as targeted offers, improved support, and proactive outreach.

## How to Run
- Clone the repository:
git clone https://github.com/yourusername/leasing-churn-mvp.git
- Install dependencies:
pip install -r requirements.txt
- Run the notebook or training script:
python src/train_model.py



## Repository Structure
├── data/               # Synthetic dataset

├── notebooks/          # Jupyter notebooks for EDA & modeling

├── src/                # Python scripts (data generation, training)

├── results/            # Model outputs, charts

├── README.md           # Project documentation

└── requirements.txt    # Dependencies



## Future Work
- Enhance synthetic data realism with advanced simulation techniques.
- Experiment with deep learning models.
- Deploy as an API or interactive dashboard.

## Acknowledgments
- Dataset is synthetic, created for demonstration purposes.
- Inspired by churn prediction studies in telecom and subscription industries.
