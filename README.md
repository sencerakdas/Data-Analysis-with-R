# Statistical Data Analysis & Hypothesis Testing with R 📊

This repository contains a comprehensive statistical analysis project developed using **R Markdown**. It explores various datasets through hypothesis testing, regression modeling, and data visualization.

## 🚀 Analysis Overview
The project is divided into several key statistical evaluations:
- **Single Population Hypothesis Testing:** Analyzing TOEFL scores using Shapiro-Wilk and t-tests.
- **Dependent & Independent Sample t-tests:** Comparing pre/post course results and control vs. treatment groups (energy drink impact on sprint times).
- **Multiple Linear Regression (OLS):** - Analyzing factors affecting student GPA (Attendance, Study Hours, etc.).
  - Investigating global economic growth rates using the **AER (Applied Econometrics with R)** dataset.

## ✨ Key Features
- **Normality Testing:** Extensive use of `shapiro.test` for distributional assumptions.
- **Data Visualization:** Comparative boxplots and scatter plots using `ggplot2` and base R.
- **Predictive Modeling:** Using `lm()` for multiple regression and calculating predicted values based on mean independent variables.

## 🛠️ Requirements
To run this analysis, you will need the following R packages:
```R
library(readr)
library(ggplot2)
library(dplyr)
library(readxl)
library(AER)
