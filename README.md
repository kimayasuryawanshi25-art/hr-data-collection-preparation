# HR Employee Data Collection, Cleaning & Validation using Python

## Project Overview

This project focuses on collecting, exploring, cleaning, and validating an HR employee dataset using Python. The objective is to prepare structured and reliable data for further HR analytics.

The project demonstrates practical data preparation techniques using Pandas and NumPy, including data quality assessment, data type inspection, categorical and numerical analysis, consistency checks, and data cleaning.

## Objectives

- Load and understand an HR employee dataset.
- Assess data quality and identify potential issues.
- Examine missing values and duplicate records.
- Analyze numerical and categorical variables.
- Validate selected business rules and data consistency.
- Prepare and export a cleaned dataset.

## Dataset Information

- **Dataset:** IBM HR Analytics Employee Attrition Dataset
- **Records:** 1,470
- **Original columns:** 35
- **Cleaned columns:** 32
- **Format:** CSV

The dataset is fictional and intended for educational and analytical purposes. It does not represent verified employee records from an actual organization.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Google Colab
- Git and GitHub

## Project Structure

```text
hr-data-collection-preparation/
│
├── data/
│   ├── raw_HR_data.csv
│   └── cleaned_HR_data.csv
│
├── notebooks/
│   └── HR_Data_Collection_and_Preparation.ipynb
│
├── README.md
└── .gitignore
```

## Data Preparation Workflow

1. Dataset collection and loading
2. Initial dataset inspection
3. Data type assessment
4. Missing value and duplicate assessment
5. Categorical data assessment
6. Numerical data profiling
7. Cross-column validation
8. Data cleaning and preparation
9. Final validation and export

## Key Results

- Analyzed 1,470 employee records.
- Assessed all 35 original columns.
- Found no missing values or duplicate rows.
- Identified three constant columns.
- Removed the three constant columns from the analytical working copy.
- Obtained a cleaned dataset with 1,470 records and 32 columns.
- Verified the exported CSV by loading it back into Pandas.

## Project Deliverables

- **Jupyter Notebook:** Python code and execution outputs.
- **Raw Dataset:** Original dataset, retained unchanged.
- **Cleaned Dataset:** Prepared dataset after the documented cleaning process.
- **Methodology Report:** Detailed explanation of the workflow, assessment, cleaning, and validation.

---

*This project was completed as part of a Data Analyst Internship – Week 1: Data Collection & Preparation.*
