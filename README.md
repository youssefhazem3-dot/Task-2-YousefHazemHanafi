# Customer Churn Analysis and Prediction

This project was completed as part of my **DecodeLabs Data Science Internship**. The goal of the project is to analyze telecom customer data, discover churn-related patterns, and build simple machine learning models that predict whether a customer is likely to leave the company.

## Project Overview

Customer churn is an important business problem because losing existing customers can affect company revenue and growth. In this project, I worked with a telecom customer dataset to understand customer behavior and identify the main factors related to churn.

The project covers the full beginner-friendly data science workflow:

- Data collection and dataset understanding
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Data visualization
- Predictive machine learning model building
- Model evaluation and comparison

## Dataset

The dataset used in this project is the **IBM Telco Customer Churn Dataset**.

Each row represents one telecom customer, and the columns describe customer demographics, subscribed services, account information, charges, and whether the customer churned.

### Dataset Details

| Item | Description |
|---|---|
| Dataset | Telco Customer Churn |
| Rows | 7,043 |
| Columns | 21 |
| Target Column | `Churn` |
| Problem Type | Binary Classification |
| Target Values | `Yes` / `No` |

### Main Features

Some of the important columns used in the analysis include:

- `gender`
- `SeniorCitizen`
- `Partner`
- `Dependents`
- `tenure`
- `PhoneService`
- `InternetService`
- `OnlineSecurity`
- `TechSupport`
- `Contract`
- `PaymentMethod`
- `MonthlyCharges`
- `TotalCharges`
- `Churn`

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

## 1. Data Collection and Understanding

The dataset was loaded directly from an online CSV source using Pandas. I explored the dataset structure using:

- `df.head()`
- `df.info()`
- `df.dtypes`
- `df.shape`
- `df.describe()`

This helped identify the dataset size, feature types, and the target column.

## 2. Data Cleaning and Preprocessing

The cleaning process included:

- Checking for missing values
- Converting `TotalCharges` from object type to numeric type
- Handling missing values created after conversion
- Checking for duplicate records
- Dropping `customerID` because it is only an identifier
- Converting categorical columns to category data type
- Mapping `SeniorCitizen` values from `0` and `1` to `No` and `Yes`

### Important Cleaning Step

The `TotalCharges` column was originally stored as an object, although it represents numeric values. It was converted using:

```python
pd.to_numeric(df["TotalCharges"], errors="coerce")
```

After conversion, missing values were filled using the median value.

## 3. Exploratory Data Analysis

EDA was performed to understand customer behavior and discover patterns related to churn.

The analysis focused on questions such as:

- Which customers are more likely to churn?
- Does contract type affect churn?
- Do customers with higher monthly charges churn more?
- Does tenure affect customer retention?
- Which payment methods are associated with higher churn?
- How are numerical features related to each other?

## 4. Data Visualization

Several visualizations were created to communicate the insights clearly, including:

- Boxplots for numerical columns
- Churn by contract type
- Churn by internet service type
- Churn by payment method
- Tenure distribution
- Tenure vs churn
- Monthly charges vs churn
- Total charges vs churn
- Correlation heatmap
- Confusion matrix heatmaps
- Decision tree visualization

## Key Insights

The analysis showed several useful insights:

- Customers with **month-to-month contracts** are more likely to churn.
- Customers with **lower tenure** are more likely to leave the company.
- Customers with **higher monthly charges** show a higher churn tendency.
- Payment method appears to be related to churn behavior.
- `tenure` and `TotalCharges` have a strong relationship because long-term customers usually accumulate higher total charges.

## Machine Learning Models

The target variable was `Churn`, where:

- `No` was mapped to `0`
- `Yes` was mapped to `1`

Categorical variables were encoded using one-hot encoding with `pd.get_dummies()`.

The data was split into training and testing sets using an 80/20 split with stratification to preserve the churn distribution.

### Models Used

Three classification models were trained and evaluated:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Model Results

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 80.34% |
| Decision Tree Classifier | 73.46% |
| Random Forest Classifier | 80.06% |

The best-performing model was **Logistic Regression**, achieving the highest test accuracy of approximately **80.34%**.

## Evaluation Metrics

The models were evaluated using:

- Accuracy score
- Confusion matrix
- Classification report
- Precision
- Recall
- F1-score

For Logistic Regression, the model achieved good overall performance and performed well as a baseline churn prediction model.

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/customer-churn-analysis-ml.git
```

2. Open the project folder:

```bash
cd customer-churn-analysis-ml
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

4. Open the notebook:

```bash
jupyter notebook DecodeLabs_Project2.ipynb
```

5. Run the notebook cells from top to bottom.

## Project Structure

```text
customer-churn-analysis-ml/
│
├── DecodeLabs_Project2.ipynb   # Main notebook
├── README.md                   # Project documentation
└── requirements.txt            # Project dependencies (optional)
```

## Future Improvements

This project can be improved further by:

- Adding more feature engineering
- Scaling numerical columns before Logistic Regression
- Tuning model hyperparameters
- Testing additional models such as Gradient Boosting or XGBoost
- Using ROC-AUC score for deeper model evaluation
- Handling class imbalance using techniques such as SMOTE or class weights
- Building a simple dashboard to present churn insights

## Conclusion

This project demonstrates a complete beginner-friendly data science workflow using a real-world business problem. The analysis showed that churn is strongly related to contract type, tenure, monthly charges, and payment method. The Logistic Regression model achieved the best test accuracy and can be used as a simple baseline model for predicting customer churn.

## Author

**Yousef Hazem**  
Computer Engineering Student  
Data Science Intern at DecodeLabs
