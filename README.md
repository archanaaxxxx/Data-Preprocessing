# Customer Churn Data Preprocessing

## 📌 Project Overview

This project focuses on **data cleaning and feature scaling** using the Customer Churn dataset. The dataset contains customer information such as credit score, age, geography, balance, tenure, number of products, and whether the customer exited the bank.

The main purpose of this project is to prepare raw data for further **Machine Learning analysis and modelling**.

## 📂 Dataset

The project uses the **Churn_modelling.csv** dataset.

* **Rows:** 10,000
* **Columns:** 14
* **Target Variable:** `Exited`

### Important Columns

| Column          | Description                                  |
| --------------- | -------------------------------------------- |
| RowNumber       | Row number of the customer                   |
| CustomerId      | Unique customer ID                           |
| Surname         | Customer surname                             |
| CreditScore     | Customer credit score                        |
| Geography       | Customer's country                           |
| Gender          | Customer gender                              |
| Age             | Customer age                                 |
| Tenure          | Number of years with the bank                |
| Balance         | Customer account balance                     |
| NumOfProducts   | Number of bank products used                 |
| HasCrCard       | Whether the customer has a credit card       |
| IsActiveMember  | Whether the customer is an active member     |
| EstimatedSalary | Estimated customer salary                    |
| Exited          | Indicates whether the customer left the bank |

## 🧹 Data Cleaning

The `Data Cleaning.ipynb` notebook performs basic data cleaning operations.

### Steps Performed

1. Imported required Python libraries.
2. Loaded the `Churn_modelling.csv` dataset.
3. Checked the dataset information using `df.info()`.
4. Checked missing values using `df.isnull().sum()`.
5. Identified missing values in:

   * `Gender` – 12 missing values
   * `Age` – 12 missing values
6. Removed columns containing missing values using `dropna(axis=1)` as one cleaning approach.
7. Calculated the mean and median of the `Age` column.
8. Filled missing `Age` values using the mean.
9. Verified that the `Age` column contains no missing values after cleaning.

The mean age calculated in the notebook is approximately **38.93**, while the median age is **37**.

## ⚖️ Feature Scaling

The `Features_Scaling.ipynb` notebook demonstrates feature scaling using two techniques:

### 1. Min-Max Scaling

`MinMaxScaler` is used to transform values into a range between **0 and 1**.

The notebook applies Min-Max scaling to the `Age` and `Tenure` features.

### 2. Standard Scaling

`StandardScaler` is used to standardize the features.

The notebook applies Standard Scaling to the `Age` and `Tenure` columns and also demonstrates scaling on a sample NumPy array.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Google Colab / Jupyter Notebook

## 📁 Project Structure

```text
Customer-Churn-Data-Preprocessing/
│
├── Churn_modelling.csv
├── Data Cleaning.ipynb
├── Features_Scaling.ipynb
└── README.md
```

## 🎯 Objective

The objective of this project is to understand and implement important **data preprocessing techniques**, including:

* Loading datasets
* Exploring dataset information
* Identifying missing values
* Handling missing values
* Selecting required features
* Min-Max Scaling
* Standard Scaling

These preprocessing steps help prepare the dataset for further **machine learning tasks**.

## 📊 Dataset Summary

The dataset initially contains **10,000 records and 14 columns**. The `Gender` and `Age` columns contain 12 missing values each.

The dataset contains numerical and categorical features, making it useful for practicing common data preprocessing techniques.

## 🚀 Future Scope

The cleaned and scaled data can be used for:

* Exploratory Data Analysis (EDA)
* Data visualization
* Feature engineering
* Machine learning model training
* Customer churn prediction
* Model evaluation

## 👩‍💻 Author

**Archana Devi M**
