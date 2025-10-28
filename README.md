# us-household-income-sql
SQL Data Cleaning &amp; Exploration project using the US Household Income dataset — focusing on data quality, deduplication, and exploratory analysis
US Household Income – SQL Data Cleaning & Exploration  

![SQL](https://img.shields.io/badge/SQL-MySQL-blue?logo=mysql&logoColor=white)
![EDA](https://img.shields.io/badge/EDA-Exploratory%20Data%20Analysis-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> Real-world SQL project focused on cleaning, standardizing, and exploring the **US Household Income** dataset using MySQL.  
> Completed as part of *Alex Freberg’s SQL course (AnalystBuilder)*.

---

Skills Used
SQL (MySQL), Data Cleaning, Data Exploration, Window Functions, Joins, Aggregations, EDA, Data Quality Checks  

---

Project Overview
This project demonstrates advanced SQL techniques for cleaning and analyzing large datasets.  
It focuses on identifying duplicates, fixing data inconsistencies, and performing exploratory data analysis to uncover meaningful insights into income distribution across the United States.  

---

Key Steps  

### 1. Duplicate Removal  
- Detected duplicate `id` values using `GROUP BY` and `HAVING`.  
- Used `ROW_NUMBER()` and a MySQL-safe self-join method for batch deletions.  

### 2. Data Quality Fixes  
- Corrected spelling errors in `State_Name`.  
- Standardized `Type` values (e.g., “Boroughs” → “Borough”).  
- Filled missing `Place` values using contextual matches.  

### 3. Exploratory Data Analysis (EDA)  
- Compared total land and water area by state.  
- Ensured table consistency between `US_Household_Income` and `US_Household_Income_Statistics`.  
- Calculated average mean and median incomes by state and type.  
- Identified top and bottom states by average income.  
- Analyzed income variation by area type, filtering out underrepresented categories.  

---


## 🚀 Next Steps
- Build Tableau / Power BI dashboards for state- and city-level income visualization.  
- Explore correlations between geographic and socioeconomic factors.  

---

## 📚 Credits
*Data used for educational purposes (AnalystBuilder / Alex Freberg).*  



