# Customer Shopping Behavior Analysis Using Machine Learning

## Project Overview

This project analyzes customer shopping behavior using Python and Machine Learning.  
The goal is to understand customer purchasing patterns, generate business insights, and predict purchase amounts using regression models.

This is an end-to-end Data Analytics + Machine Learning project that covers:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Visualization
- Machine Learning
- Model Evaluation
- Business Insights

---

# Business Problem

An e-commerce company wants to:

- Understand customer shopping behavior
- Identify high-spending customers
- Analyze seasonal sales trends
- Understand customer preferences
- Predict customer purchase amounts
- Improve marketing and sales strategy

---

# Dataset Information

Dataset: `customer_shopping_behavior.csv`

Total Columns: 17

Features include:

| Column Name | Description |
|---|---|
| Customer ID | Unique customer identifier |
| Age | Customer age |
| Gender | Male/Female |
| Item Purchased | Purchased product |
| Category | Product category |
| Purchase Amount (USD) | Amount spent |
| Location | Customer location |
| Size | Product size |
| Color | Product color |
| Season | Purchase season |
| Review Rating | Product review rating |
| Subscription Status | Subscription status |
| Shipping Type | Shipping method |
| Discount Applied | Discount usage |
| Previous Purchases | Previous purchase count |
| Payment Method | Payment type |
| Frequency of Purchases | Customer purchase frequency |

---

# Project Workflow

## 1. Data Cleaning

- Checked missing values
- Handled null values using:
  - Median for numerical columns
  - Mode for categorical columns
- Removed duplicate records

---

## 2. Exploratory Data Analysis (EDA)

Performed analysis on:

- Gender distribution
- Category-wise sales
- Seasonal sales trends
- Subscription impact
- Payment methods
- Purchase behavior
- Customer spending patterns

Visualizations created using:
- Matplotlib
- Seaborn

---

# Sample Business Insights

- Identified top-selling categories
- Analyzed high revenue seasons
- Compared spending behavior by gender
- Found impact of discounts on sales
- Analyzed subscription customer behavior

---

# Feature Engineering

Categorical columns were encoded using:

- LabelEncoder

Example:

| Original | Encoded |
|---|---|
| Male | 1 |
| Female | 0 |

---

# Machine Learning

## Problem Type

Regression Problem

Target Variable:

```python
Purchase Amount (USD)
