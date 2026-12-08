# CODSOFT_TASK3
# Customer Churn Prediction

Machine learning model that predicts which bank customers are likely to leave.
Built as Task 3 of the CodSoft Machine Learning internship.

## Dataset
Churn Modelling (Kaggle): 10,000 customers, about 20% churned.

## Approach
1. Dropped identifier columns (RowNumber, CustomerId, Surname)
2. One-hot encoded Geography and Gender
3. Split 80/20 with stratification
4. Trained three models with class balancing where supported

## Results

| Model | ROC-AUC |
|---|---|
| Logistic Regression | 0.7771 |
| Random Forest | 0.8623 |
| Gradient Boosting | 0.8709 |

Best model: Gradient Boosting (87% accuracy). For churned customers, precision is 0.80 and recall is 0.50.

Random Forest catches more churners (recall 0.65) with lower precision (0.60). The better choice depends on whether missing a churner or sending an unnecessary retention offer costs more.

## Run it
1. Open the notebook in Colab
2. Upload Churn_Modelling.csv
3. Run all cells

## Tech
Python, pandas, scikit-learn, seaborn, matplotlib
