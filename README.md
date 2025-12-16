# Medical Data History Analysis (SQL)

## 📌 Project Overview
This project focuses on analyzing historical medical data using SQL to extract meaningful healthcare insights. The analysis covers patient demographics, admission trends, diagnoses, and doctor involvement to support data-driven decision-making in the healthcare domain.

## 🎯 Objectives
- Explore patient demographic details
- Analyze hospital admission patterns
- Identify frequently occurring diagnoses
- Study doctor–patient interactions
- Perform healthcare trend analysis using SQL

## 🗂 Database Schema
The analysis is performed on the following tables:
- **patients** – patient personal and demographic details  
- **admissions** – admission records and diagnoses  
- **doctors** – doctor information and specialties  
- **province_names** – province mapping details  

## 🔍 Key SQL Analysis Performed
- Patient filtering by gender, age, weight, and height  
- Identification of patients with missing or null medical information  
- Admission count and diagnosis frequency analysis  
- Disease analysis (e.g., Dementia, Epilepsy)  
- Gender-wise patient distribution  
- Obesity identification using BMI logic  
- City-wise and province-wise patient distribution  
- Doctor–patient relationship analysis using JOINs  

## 🛠 Tools & Technologies
- **Database:** MySQL  
- **Language:** SQL  

## 🧠 SQL Techniques Used
- Data Filtering (`WHERE`, `LIKE`, `BETWEEN`)  
- Data Cleaning (`UPDATE`, `NULL handling`)  
- Aggregate Functions (`COUNT`, `SUM`, `MAX`, `MIN`)  
- Joins (`INNER JOIN`)  
- Grouping & Filtering (`GROUP BY`, `HAVING`)  
- String & Date Functions  
- Conditional Logic  

## 📁 File Structure
- `medical_data_history_analysis.sql` – SQL queries used for medical data analysis  
- `README.md` – Project documentation  
- Medical_Data_History_SQLProject.pptx – Project presentation explaining queries and insights

## ▶️ How to Use
1. Import the medical dataset into MySQL  
2. Create the database and required tables  
3. Run the SQL queries from `medical_data_history_analysis.sql` sequentially  
4. Review query outputs to understand healthcare trends  

## 📈 Key Insights
- Identified common diseases and repeat admissions  
- Analyzed patient demographics by age and gender  
- Detected obesity patterns using height and weight  
- Highlighted diagnosis-specific doctor involvement  

## ✅ Conclusion
This project demonstrates strong SQL skills applied to real-world healthcare data. It highlights the ability to clean, analyze, and interpret structured medical datasets using SQL to generate actionable insights.

