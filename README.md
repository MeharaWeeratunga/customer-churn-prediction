# Customer Churn Prediction

A machine learning classification project that predicts whether a telecom customer is likely to churn based on customer demographics, account details, and subscribed services.

The goal of this project was to understand the complete machine learning workflow for a classification problem, from data preprocessing and exploratory analysis to model evaluation and selection.


## Dataset

This project uses the **IBM Telco Customer Churn** dataset obtained from Kaggle.

Dataset: :[contentReference[oaicite:0]{index=0}](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset)

The dataset was originally published as part of the IBM Sample Data Sets and is widely used for machine learning classification and customer churn prediction tasks. :contentReference[oaicite:1]{index=1}

The dataset contains information about telecom customers, including:

- Demographics
- Services subscribed
- Contract type
- Payment method
- Monthly and total charges
- Churn status

**Target Variable**

- `Churn Value`
  - `0` – Customer stayed
  - `1` – Customer churned



## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook



## Project Workflow

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Engineering
- Feature Encoding
- Train-Test Split
- Logistic Regression
- Decision Tree Classification
- Random Forest Classification
- Model Evaluation
- Feature Importance Analysis
- Model Comparison
- Model Saving



## Models Implemented

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier



## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|---------:|----------:|--------:|----------:|
| Logistic Regression | 80.27% | 64.55% | 56.95% | 60.51% |
| Decision Tree (Depth = 5) | 78.78% | 59.45% | **63.10%** | **61.22%** |
| Random Forest | 79.84% | **65.10%** | 51.87% | 57.74% |



## Final Model

The Decision Tree classifier (`max_depth = 5`) was selected as the final model.

Although Logistic Regression achieved the highest accuracy, the Decision Tree achieved the highest Recall and F1 Score. Since the objective of this project is to identify customers who are likely to churn, Recall was considered the most important evaluation metric. Missing a customer who is actually going to leave is generally more costly than incorrectly flagging a customer who would have stayed.

The trained model has been saved using Joblib and is available in the `models/` directory.



## Feature Importance

Using the Random Forest model, the most influential features were:

- Total Charges
- Monthly Charges
- Tenure Months
- Payment Method (Electronic Check)
- Dependents

These results indicate that customer billing information and service duration have a significant impact on predicting churn.



## What I Learned

Through this project, I gained practical experience with:

- Exploratory Data Analysis (EDA)
- Data preprocessing
- Feature engineering
- One-hot encoding
- Logistic Regression
- Decision Trees
- Random Forests
- Model evaluation using Accuracy, Precision, Recall, and F1 Score
- Feature importance analysis
- Saving trained models using Joblib



## Project Structure

```
customer-churn-prediction/
│
├── data/
├── models/
│   └── decision_tree_model.pkl
├── notebooks/
│   └── customer_churn_prediction.ipynb
├── requirements.txt
├── LICENSE
├── README.md
└── .gitignore
```

---

## License

This project is licensed under the MIT License.
