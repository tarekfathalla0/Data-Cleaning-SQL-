# 🧹 SQL Data Cleaning Project  
A practical SQL project focused on cleaning and preparing raw data for analysis.  
The goal of this project is to apply real-world data cleaning techniques to ensure data accuracy, consistency, and usability.

---

## 📌 Project Overview  
This project demonstrates how to clean and transform a dataset using SQL.  
It includes all essential data cleaning steps such as:
- Handling missing and null values  
- Removing duplicate records  
- Standardizing data formats  
- Fixing inconsistent categories  
- Converting data types  
- Creating staging tables  
- Validating results after cleaning  

All SQL queries used during the cleaning process are included in this repository.

---

## 🗂️ Dataset  
The dataset used in this project contains information about company layoffs.  
It includes fields such as:
- Company  
- Industry  
- Country  
- Date  
- Number of laid-off employees  
- Percentage layoffs  
- Funding details  
- Stage  

> **Note:** The raw dataset is included in the repository under the `/data` folder.

---

## 🛠️ SQL Techniques Used  
This project covers many core SQL skills, including:

### 🔹 Common Table Expressions (CTEs)  
Used to simplify complex queries and remove duplicates.

### 🔹 Window Functions  
- `ROW_NUMBER()` — detect duplicate rows  
- `COUNT()` — validate row counts  

### 🔹 Data Standardization  
- TRIM spaces  
- LOWER/UPPER for consistent text  
- Merging inconsistent category values  

### 🔹 Date Cleaning  
- Converting string dates to proper `DATE` data type  
- Fixing invalid or inconsistent date formats  

### 🔹 Removing Duplicates  
Used:
```sql
ROW_NUMBER() OVER(PARTITION BY ...) AS row_num
Then removed rows with row_num > 1.

🧪 Steps Performed
1️⃣ Create a staging table

To protect the raw data and perform cleaning safely.

2️⃣ Identify & remove duplicates

Using window functions.

3️⃣ Fix null and blank values

Using NULLIF() and proper filling techniques.

4️⃣ Clean text fields

Trim spaces

Fix inconsistent capitalization

Standardize industry and country values

5️⃣ Clean and convert dates

Ensure they follow a consistent format.

6️⃣ Validate final results

Check:

Row counts

Nulls

Unique values
