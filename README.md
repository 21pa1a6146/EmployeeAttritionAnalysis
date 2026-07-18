# Employee Attrition Risk Analysis

## Business Problem
Identify which employees are at highest risk of leaving the company, so HR can act proactively through targeted retention strategies (flexible work policies, workload management, remote options).

## Dataset
IBM HR Analytics Employee Attrition dataset — 1,470 employee records with 35 features including demographics, job role, compensation, and satisfaction scores. Source: Kaggle.

## Tools Used
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Key Findings
- Overall attrition rate: **16.12%**
- Employees working overtime leave at **30.53%** vs **10.44%** for those who don't — nearly 3x higher
- Low-income employees leave at **26.12%**, more than double the rate of medium/high earners
- Sales has the highest departmental attrition at **20.63%**
- A combined "High Risk" segment (overtime + long commute) leaves at **40.59%** — nearly 3x the normal rate

## Recommendation
HR should prioritize retention efforts — flexible work arrangements, workload review, and remote/hybrid options — specifically for employees who both work overtime and have long commutes, since this combination shows the highest attrition risk of any segment analyzed.

## File
`attrition_analysis.ipynb` — full analysis with data cleaning, feature engineering, and visualizations
