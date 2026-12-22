# IT_Expenditure_Analysis

## Project Overview

IT Expenditure Analysis is a data analytics project that focuses on analysing an organisation's IT spending by comparing Actual Expenditure, Planned Budget, and Forecast Expenditure.

The main objective is to identify spending differences, understand monthly expenditure patterns, and help improve IT budget planning and financial control.

## Project Objectives

- Analyse overall IT expenditure.
- Compare Actual expenditure with Planned expenditure.
- Compare Actual expenditure with Forecast expenditure.
- Identify monthly overspending and underspending.
- Examine expenditure across different business areas, countries, IT areas, and cost elements.
- Provide recommendations for better budget management.

## Dataset Description

The project uses an Excel workbook named `IT Expenditure dataset.xlsx`, containing two sheets:

1. **Data:** Contains expenditure information, including Actual, Forecast, and Plan.
2. **Future Data:** Contains additional Actual expenditure records.

The dataset includes the following columns:

- Date
- Business Area
- Region
- Country
- IT Sub Area
- IT Area
- Cost Element Name
- Cost Element Group
- Cost Element Sub Group
- Actual
- Forecast
- Plan

## Tools and Technologies

- **Python** – Programming language used for data analysis.
- **Google Colab** – Environment used to write and execute Python code.
- **Pandas** – Data loading, cleaning, grouping, and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualisation.
- **Seaborn** – Data visualisation library.

## Project Workflow

### 1. Data Loading
Imported the required Python libraries and loaded both Excel sheets into Pandas DataFrames.

### 2. Exploratory Data Analysis
Examined the dataset structure, column names, data types, number of records, and statistical information.

### 3. Data Cleaning and Preparation
- Checked missing values.
- Checked duplicate records.
- Standardised month names.
- Examined numerical columns and categorical dimensions.

### 4. Data Analysis
Grouped expenditure data by relevant dimensions and calculated:

- Total Actual Expenditure
- Total Planned Expenditure
- Total Forecast Expenditure

### 5. Variance Analysis

Calculated two important financial measures:

**Actual vs Plan Variance**

`Actual Expenditure - Planned Expenditure`

**Actual vs Forecast Variance**

`Actual Expenditure - Forecast Expenditure`

Positive variance indicates Actual expenditure is higher, while negative variance indicates Actual expenditure is lower than the comparison value.

### 6. Overall IT Expenditure Analysis
Compared total Actual, Planned, and Forecast expenditure to understand the company's overall budget performance.

### 7. Monthly IT Expenditure Analysis
Compared monthly Actual, Planned, and Forecast expenditure to identify months with significant spending differences.

### 8. Data Visualisation
Created charts to present expenditure comparisons and monthly spending patterns.

## Key Findings

- Total Actual Expenditure: **866.41 million**
- Total Planned Expenditure: **900.40 million**
- Total Forecast Expenditure: **890.54 million**
- Actual vs Plan Variance: **-33.99 million**
- Budget Variance Percentage: **-3.77%**
- Actual vs Forecast Variance: **-24.13 million**
- Forecast Variance Percentage: **-2.71%**

### Monthly Findings

- January recorded the largest underspending against the planned budget.
- May and November recorded overspending.
- December recorded the highest Actual expenditure and the largest overspending against the planned budget.
- Overall Actual expenditure was lower than Planned expenditure.

## Recommendations

- Monitor IT expenditure every month.
- Investigate significant monthly budget differences.
- Improve forecasting accuracy.
- Review cost elements contributing to overspending.
- Strengthen budget planning and financial control.

## How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload the Jupyter Notebook (`it.ipynb`).
4. Upload the Excel dataset to Google Drive.
5. Update the dataset file path in the notebook if required.
6. Run the notebook cells in sequence.
7. Review the analysis tables and visualisations.

## Project Files

```text
IT-Expenditure-Analysis/
│
├── it.ipynb
├── IT Expenditure dataset.xlsx
└── README.md
```

## Conclusion

This project provides an overview of IT expenditure and highlights the differences between Actual, Planned, and Forecast spending.

The analysis shows that overall Actual expenditure was approximately 3.77% below the planned budget. However, monthly analysis identified significant variations, particularly in January and December.

The findings can help organisations improve IT budget monitoring, forecasting, and financial decision-making.

---

**Project Type:** Data Analytics

**Domain:** IT Finance and Expenditure Analysis

**Language:** Python
