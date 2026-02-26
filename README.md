# Marketing-Campaign-Analysis-A-B-Testing-Regression-Project

Performed marketing campaign analysis using A/B testing and regression modeling to evaluate campaign effectiveness and generate data-driven business recommendations.

## Project Overview

This project performs a comprehensive Marketing Campaign Analysis comparing Facebook Ads vs Google AdWords using:

A/B Testing

Statistical Hypothesis Testing

Regression Modeling

Time-Series Analysis

Cost Efficiency Evaluation

Using 365 days of campaign data (Jan 1 – Dec 31, 2019), the objective is to determine which platform delivers:

Higher clicks

Better conversion rates

Lower cost per conversion (CPC)

Stronger ROI

More stable long-term performance

This project simulates real-world marketing analytics work where data-driven insights directly influence advertising budget decisions.

## Business Objective

Maximize Return on Investment (ROI) by identifying the more effective advertising platform based on:

Conversions

Clicks

Engagement

Cost-effectiveness

Performance stability

## Dataset Description

Daily campaign performance data for 2019 including:

Column	Description
Date	Daily timestamp
Views	Ad impressions
Clicks	User clicks
Conversions	Completed actions
Cost	Daily ad spend
CTR	Click-Through Rate
Conversion Rate	Conversions / Clicks
CPC	Cost per Click
CPConversion	Cost per Conversion

Separate datasets were analyzed for both platforms to enable direct comparison.

## 🛠️ Tools & Technologies

Python

Pandas – Data cleaning & manipulation

NumPy – Numerical computations

Matplotlib & Seaborn – Visualization

Scikit-learn – Linear Regression & Model Evaluation

Statsmodels – T-test & Cointegration Analysis

Jupyter Notebook – End-to-end workflow

## 📈 Project Workflow

1️⃣ Data Cleaning & Preprocessing

Loaded CSV datasets

Converted date to datetime format

Removed % and $ symbols

Converted metrics to numeric types

Created time-based features:

Month

Weekday

Week number

2️⃣ Exploratory Data Analysis (EDA)

Summary statistics for clicks, conversions, and cost

Distribution analysis using histograms & KDE plots

Conversion bucket analysis

Side-by-side platform comparison

3️⃣ Correlation Analysis

Scatter plot: Clicks vs Conversions

Strong positive relationship observed

Facebook showed stronger click → conversion pathway

4️⃣ A/B Testing (Hypothesis Testing)

Two-sample T-test comparing mean conversions:

H₀: No difference between platforms
H₁: Facebook conversions > AdWords conversions

📌 Result:
p-value < significance level → Reject H₀

✅ Facebook Ads significantly outperform AdWords in conversions.

5️⃣ Regression Modeling

Linear Regression Model:

Conversions = f(Clicks)

Model Performance:

R² ≈ 0.76

MSE ≈ 2.02

Predictions:

50 clicks → ~13 conversions

80 clicks → ~19 conversions

The model can forecast conversions based on expected traffic.

6️⃣ Time-Series & Trend Analysis

Weekly Trends:

Highest conversions: Monday & Tuesday

Weekends: Moderate but stable

Monthly Trends:

Performance dips: February, April, June, August, November

Overall upward trend across the year

7️⃣ Cost & Efficiency Analysis

Monthly CPC tracked

Lowest CPC: May & November

Higher CPC → Lower efficiency

📌 Budget reallocation recommended to historically high-ROI months.

8️⃣ Cointegration Test (Long-Term Relationship)

Tested equilibrium between ad spend and conversions.

Result:

p-value < critical value

Stable long-term relationship exists

Meaning: Increased spend reliably increases conversions over time.

## 🧠 Key Business Insights

✔ Facebook is statistically more effective than AdWords

✔ Increase budget allocation in low-CPC months (May, November)

✔ Launch major campaigns early in the week

✔ Regression model useful for conversion forecasting

✔ Strong long-term spend-conversion relationship supports annual planning

## 📊 Visualizations Included

Histograms & KDE plots

Scatter plots

Weekly & monthly trend charts

Bar comparisons

Regression line plots

CPC trend analysis

## 🚀 Deliverables

Cleaned datasets

Full Jupyter Notebook

Statistical test outputs

Regression model evaluation

Visual analysis dashboards

Business recommendations

## 📌 Skills Demonstrated

A/B Testing

Hypothesis Testing

Statistical Analysis

Regression Modeling

Time-Series Analysis

Marketing Performance Evaluation

Data-Driven Decision Making
