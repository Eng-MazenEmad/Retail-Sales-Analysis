# 🛒 Retail Sales Analysis

> **DEPI Graduation Project · Team Avengers** — end-to-end analysis of retail sales transactions (March 2020 – March 2025): data cleaning, SQL/Python analysis, sales-vs-target tracking, and a Power BI dashboard.
>
> 📁 **Project Drive Folder:** [Google Drive – Retail Sales Analysis](https://drive.google.com/drive/folders/1IaR6dlKhy8Sf0_L9PkmhPhph-2IleFbZ?usp=sharing)

## 💡 Project Idea
A comprehensive data analysis project focused on analyzing retail store sales data. The project involves data cleaning, exploratory data analysis (EDA) using SQL and Python to extract key business insights (such as category and regional performance impact), and designing an interactive Power BI or Tableau dashboard to present the final findings.

## 📌 Project Overview

This project turns raw retail order records into business insight. It covers:

1. **Data cleaning** of 1,219 raw transaction lines into 1,207 analysis-ready lines (standardized schema, dates, numerics, categories, duplicates).
2. **Exploratory analysis** in SQL (PostgreSQL) and Python (Pandas, Matplotlib) answering 10 business questions on categories, regions, segments, channels, discounts, returns, delivery and targets.
3. **Power BI dashboard** (`Dashboard/Final Dashboard.rar`) built on a star-style model of Orders, Products, Customers, Returns, Targets and a Date table.

## 👥 Team Members

| Member Name | Role |
| :--- | :--- |
| Mazen Emad Abdelsattar Sabbah | Team Leader |
| Ahmed Ali Mohsen Ibrahim | Member |
| Abram Makarem Fouad Hnain | Member |
| Jovany George Adel Helmy | Member |
| Khaled Mohammed Ali Ahmed | Member |
| Zyad Aly Mohamed Aly | Member |

## 📅 Work Plan (4-Week Roadmap)

### **Week 1: Data Preprocessing & Cleaning**
- **Tasks:** Build a data model, handle missing values, clean and preprocess raw data using SQL and Python (Pandas, Matplotlib).
- **Deliverables:** Cleaned dataset ready for analysis & Data preprocessing notebook.

### **Week 2: Analysis Questions Phase**
- **Tasks:** Formulate and answer key business questions (e.g., impact of product categories and regions on sales and profit performance) using SQL and Python.
- **Deliverables:** Set of documented analysis questions and answered insights.

### **Week 3: Deep Dive & Advanced Insights**
- **Tasks:** Perform deeper statistical analysis on sales trends, customer behavior, and profit margins using Pandas and visualization libraries.
- **Deliverables:** Advanced analytical charts and statistical summary reports.

### **Week 4: Dashboard & Final Presentation**
- **Tasks:** Design an interactive Power BI or Tableau visualization dashboard to display findings, and prepare the final presentation report.
- **Deliverables:** Power BI / Tableau Dashboard, Final Report, and Presentation.

## ⚙️ Roles & Responsibilities
- **Data Engineer / SQL Specialist:** Responsible for data modeling, cleaning, and preprocessing (Week 1).
- **Data Analyst:** Responsible for formulating business questions, exploratory data analysis, and deriving insights (Week 2 & 3).
- **BI / Visualization Developer:** Responsible for building the Power BI or Tableau dashboard and compiling the final presentation (Week 4).

## 📊 KPIs (Key Performance Indicators)
- **Data Quality:** 100% handling of missing/duplicate records during preprocessing.
- **Insight Generation:** Successfully answering all core business performance questions regarding categories, regions, and profits.
- **Dashboard Usability:** Clean, interactive, and responsive Power BI or Tableau dashboard covering all project metrics.

## 👨‍🏫 Instructor & Group

| Instructor Name | Group Code |
| :--- | :--- |
| Amr Ayyad | CAI5_DAT3_S1_DEPI5 |

> Full methodology, datasets, dashboard, and presentation files are available in the [Project Drive Folder](https://drive.google.com/drive/folders/1IaR6dlKhy8Sf0_L9PkmhPhph-2IleFbZ?usp=sharing), `reports/`, and the analysis notebook.

## 🗂️ Repository Structure



```

Retail-Sales-Analysis/
├── Datasets/
│   ├── Raw_Sales.csv                  # Source transactions (1,219 lines, messy headers and values)
│   ├── Raw_Targets.csv                # Monthly targets by category (183 rows)
│   ├── Cleaned_Sales.csv              # Analysis-ready transactions (1,207 rows, 23 columns)
│   └── Cleaned_Targets.csv            # Cleaned targets (183 rows)
├── src/
│   └── Retail_Sales_Analysis.ipynb    # Cleaning pipeline, outlier checks, SQL analysis, charts
├── Dashboard/
│   └── Final Dashboard.rar            # Power BI project (PBIP): report pages + semantic model
├── Infographic/
│   └── Retail Sales Analysis Infographic   # Visual overview of the project and tools used
├── Documentation & Presentation/
│   ├── Retail_Sales_Documentation       # Project report, methodology, and data dictionary
│   └── Retail_Sales_Presentation        # Slide deck summarizing insights and findings
└── README.md

```
