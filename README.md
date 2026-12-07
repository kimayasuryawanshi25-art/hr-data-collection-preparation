# HR Data Cleaning and Preparation

## Project Overview
This project focuses on cleaning and preparing an HR dataset using Python and Pandas as part of an HR Data Analyst Internship.

The objective is to improve data quality, handle inconsistencies, validate records, and prepare the dataset for further analysis.

## Dataset Information
- **Original Dataset:** Messy_HR_Dataset.csv
- **Original Records:** 3,150
- **Original Columns:** 39
- **Final Records:** 3,000
- **Final Columns:** 38

## Tools & Technologies
- Python
- Pandas
- NumPy
- Google Colab
- Excel / CSV

## Methodology
1. Initial data assessment
2. Duplicate record identification and removal
3. Unnecessary column removal
4. Date format standardization
5. Missing value analysis
6. Categorical data inspection and text standardization
7. Email and Employee ID validation
8. Numerical data validation
9. Data type correction
10. Final data validation and export

## Project Structure

```text
HR-Data-Cleaning/
│
├── data/
│   └── Messy_HR_Dataset.csv
│
├── output/
│   └── HR_Cleaned_Dataset.csv
│
├── notebooks/
│   └── HR_Data_Cleaning.ipynb
│
├── README.md
└── requirements.txt
```

## How to Run

Clone the repository:

```bash
git clone <https://github.com/kimayasuryawanshi25-art/hr-data-collection-preparation.git>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter Notebook or Google Colab and execute the cells sequentially.

## Final Dataset Summary

|          Metric          | Result |
|--------------------------|--------|
| Original Records         | 3,150  |
| Cleaned Records          | 3,000  |
| Duplicate Rows Removed   | 150    |
| Columns Removed          | 1      |
| Final Columns            | 38     |
| Remaining Duplicate Rows | 0      |

## Author

**Kimaya Pramod Suryawanshi**

Computer Engineering Student

HR Data Analyst Intern