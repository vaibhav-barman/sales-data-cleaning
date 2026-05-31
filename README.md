# 📊 Sales Data Cleaning and Preprocessing

## 📌 Project Overview

This project focuses on cleaning and preprocessing a real-world sales dataset using Python and Pandas.

The objective was to identify and resolve common data quality issues such as missing values, inconsistent formats, and incorrect data types to prepare the dataset for further analysis and visualization.

---

## 🎯 Objectives

* Identify missing values
* Check and remove duplicate records
* Convert date columns to proper datetime format
* Handle incomplete address information
* Standardize column names
* Verify data quality after cleaning
* Save a cleaned dataset for future analysis

---

## 🛠️ Tools Used

* Python
* Pandas
* Jupyter Notebook
* VS Code
* Git & GitHub

---

## 📂 Dataset Information

* Total Records: 2,823
* Total Columns: 25
* Dataset Type: Sales Transactions
* Source: Kaggle Sample Sales Dataset

Key columns include:

* Order Number
* Sales
* Product Line
* Customer Name
* Country
* Territory
* Order Date
* Deal Size

---

## 🧹 Data Cleaning Steps

### 1. Missing Value Analysis

Missing values were identified using:

```python
df.isnull().sum()
```

Columns with missing values:

* addressline2
* state
* postalcode
* territory

---

### 2. Duplicate Record Check

Duplicate records were checked using:

```python
df.duplicated().sum()
```

Result:

* No duplicate records found

---

### 3. Date Conversion

The `orderdate` column was converted from object type to datetime format.

```python
df["orderdate"] = pd.to_datetime(df["orderdate"])
```

---

### 4. Handling Missing Values

The following replacements were made:

| Column       | Replacement    |
| ------------ | -------------- |
| addressline2 | Not Provided   |
| state        | Not Applicable |
| postalcode   | Unknown        |
| territory    | Unknown        |

---

### 5. Standardizing Column Names

Column names were converted to lowercase for consistency.

Example:

```text
ORDERNUMBER → ordernumber
ORDERDATE → orderdate
CUSTOMERNAME → customername
```

---

## ✅ Final Verification

After cleaning:

* No missing values remained
* No duplicate records existed
* Date columns were properly converted
* Column names were standardized

---

## 📸 Screenshots

The repository includes screenshots demonstrating:

* Dataset Preview
* Dataset Information
* Missing Values Analysis
* Duplicate Record Check
* Data Cleaning Process
* Final Verification

---

## 📁 Project Structure

```text
sales-data-cleaning/
│
├── Dataset/
│   ├── sales_data_sample.csv
│   └── cleaned_sales_data.csv
│
├── Screenshots/
│
├── sales_data.ipynb
│
└── README.md
```

---

## 🚀 Outcome

The dataset was successfully cleaned and transformed into a structured format suitable for:

* Exploratory Data Analysis (EDA)
* Business Intelligence Dashboards
* Power BI Projects
* SQL Analysis
* Machine Learning Workflows

---

## 👨‍💻 Author

Vaibhav Barman

GitHub: https://github.com/vaibhav-barman
