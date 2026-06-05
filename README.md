# Cancer Data Analysis Project

## Overview

Cancer remains one of the leading causes of death worldwide, and understanding the factors that influence its severity, treatment cost, and patient outcomes is essential for improving healthcare decisions.

In this project, I performed an end-to-end exploratory and inferential analysis on a global cancer dataset containing patient records from multiple countries between 2015 and 2024. The goal was to uncover patterns related to cancer severity, risk factors, treatment costs, survival outcomes, and demographic differences.

The project combines data cleaning, visualization, statistical analysis, and machine learning techniques to generate meaningful insights from the data.

---

## Dataset Information

The dataset contains information about cancer patients from different countries and includes variables such as:

* Age
* Gender
* Country/Region
* Cancer Type
* Cancer Stage
* Genetic Risk
* Smoking Level
* Alcohol Consumption
* Air Pollution Exposure
* Obesity Level
* Treatment Cost (USD)
* Survival Years
* Target Severity Score

The data covers multiple cancer types and provides a diverse representation of patients across different age groups and regions.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Loading and Inspection

* Loaded the dataset using Pandas
* Checked data types and structure
* Verified missing values
* Checked for duplicate records

### 2. Exploratory Data Analysis (EDA)

Performed detailed visual analysis on:

* Age Distribution
* Gender Distribution
* Country Distribution
* Cancer Type Distribution
* Cancer Stage Distribution
* Treatment Cost Distribution

Various visualizations such as histograms, KDE plots, pie charts, and bar charts were used to understand the dataset.

### 3. Inferential Analysis

The project investigates several healthcare-related questions:

* How risk factors influence cancer severity
* Early-stage diagnosis rates across cancer types
* Important predictors of cancer severity
* Economic burden of cancer treatment across countries
* Relationship between treatment cost and survival years
* Impact of cancer stage on treatment cost and survival
* Combined effect of genetic risk and smoking on severity

### 4. Predictive Analysis

Machine learning techniques were used to identify the most influential factors affecting cancer severity.

---

## Key Findings

### Age Distribution

* Patient ages range from 20 to 89 years.
* Average age is approximately 55 years.
* The dataset contains a balanced representation of both younger and older patients.

### Gender Distribution

* Male patients form the largest group in the dataset.
* Female and Other gender categories are also represented.
* The distribution allows meaningful gender-based comparisons.

### Geographic Diversity

* Data includes patients from multiple countries.
* Australia has the highest representation.
* Country-wise diversity supports international comparisons of healthcare outcomes.

### Cancer Severity Drivers

The strongest predictors of cancer severity were:

1. Smoking
2. Genetic Risk
3. Treatment Cost
4. Alcohol Use
5. Air Pollution

Age and Gender showed comparatively lower influence on severity prediction.

### Risk Factors and Severity

All major risk factors showed a positive relationship with cancer severity:

* Smoking
* Genetic Risk
* Alcohol Consumption
* Air Pollution Exposure
* Obesity

However, the relationships were relatively weak, indicating that cancer severity is influenced by multiple interacting factors rather than a single variable.

### Early Diagnosis Analysis

Most cancer types showed early diagnosis rates between 38% and 41%.

Key observation:

* Liver Cancer had the highest early diagnosis rate.
* Lung Cancer had the lowest early diagnosis rate.

This suggests additional improvements may be needed in lung cancer screening and detection.

### Economic Burden of Cancer

Significant differences were observed across countries.

* USA, Australia, and China showed higher treatment costs.
* India and Pakistan showed comparatively lower treatment costs.
* Countries with stronger public healthcare systems exhibited more stable treatment costs.

### Treatment Cost vs Survival

One of the most interesting findings was:

Higher treatment cost does not necessarily result in longer survival.

The analysis showed little to no meaningful relationship between treatment expenditure and survival years.

---

## Project Structure

```text
Cancer-Data-Analysis-Project/
│
├── cancer_data_analysis.ipynb
├── global_cancer_patients_2015_2024.csv
├── requirements.txt
├── README.md
│
└── Visualizations/
```

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/Osamah-786/Cancer-Data-Analysis-Project.git
```

Move into the project directory:

```bash
cd Cancer-Data-Analysis-Project
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
cancer_data_analysis.ipynb
```

and run all cells.

---

## Future Improvements

* Build predictive models for survival estimation.
* Develop an interactive dashboard using Streamlit.
* Perform advanced feature engineering.
* Apply explainable AI techniques for healthcare insights.
* Compare multiple machine learning algorithms for severity prediction.

---

## Conclusion

This project demonstrates how data analytics can be used to understand cancer-related patterns, identify important risk factors, and explore healthcare inequalities across countries. While several factors contribute to cancer severity, the findings highlight the importance of smoking, genetic risk, and environmental influences. The project also reveals that higher treatment costs do not automatically guarantee better survival outcomes, emphasizing the complexity of healthcare systems and patient care.
