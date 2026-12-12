# Lumina Ridge Resort – Booking Cancellation Analysis

## Project Overview

This project investigates room booking cancellations for **Lumina Ridge Resort (LRR)**, a hypothetical hotel group operating in Melbourne, Victoria.

The objective was to analyse historical booking data, identify factors associated with cancellations, and develop machine learning classification models to predict whether a booking would result in an arrival or cancellation.

The analysis combines exploratory data analysis (EDA) and supervised machine learning to identify patterns in customer booking behaviour and provide insights that could support better revenue management and operational planning.


## Project Context

Academic project completed as part of **MIS140 – Introduction to Artificial Intelligence and Analytics**, Deakin University.

The project involved independently conducting data analysis, developing machine learning models, evaluating predictive performance and interpreting findings in a business context.

**Grade: High Distinction**
## Objectives

- Assess and preprocess historical booking data to ensure data quality.
- Explore booking patterns and identify variables associated with cancellations.
- Investigate the relationship between booking lead time and cancellation behaviour.
- Develop and evaluate machine learning classification models.
- Identify influential features and translate findings into business recommendations.

## Dataset Overview

The dataset contained **32,647 booking records and 17 columns**, covering reservation details and customer booking information.

Key variables included:
- Room Type
- Booking Type
- Lead Time in Days
- Average Room Price
- Number of Special Requests
- Existing Customer
- Previous Cancellations
- Booking Status

### Data Preprocessing

The preprocessing stage involved:
- Converting `From Date` into an appropriate datetime format.
- Identifying and removing 39 records with missing dates.
- Transforming relevant numerical variables into categorical data types.
- Removing `Booking ID` as it was a unique identifier with no analytical value.
- Retaining outliers where they provided potentially valuable booking insights.

**Final dataset:** 32,608 records and 16 features.

## Exploratory Data Analysis

The exploratory analysis focused on booking status and lead time to identify patterns associated with cancellations.

Key areas investigated included:

- **Booking Status:** Examining the distribution of arrived and cancelled bookings.
- **Lead Time by Booking Status:** Comparing booking lead times between arrivals and cancellations.
- **Lead Time by Breakfast:** Investigating differences across breakfast options.
- **Lead Time by Room Type:** Exploring booking behaviour across room categories.
- **Lead Time by Booking Type:** Comparing online, offline, corporate, aviation and complimentary bookings.

### Key Findings

- Bookings with longer lead times showed a greater tendency towards cancellation.
- Luxury Buffet Breakfast bookings generally had longer lead times.
- Saturn and Neptune room types showed comparatively longer booking lead times.
- Online and offline bookings demonstrated wider lead-time distributions than other booking types.
- Lead time emerged as an important variable in understanding cancellation behaviour.

## Machine Learning Approach

Two supervised classification approaches were developed to predict booking status.

The target variable was `Booking Status`, consisting of two classes:
- Arrived
- Cancelled

An 80/20 train-test split was used for model evaluation.

### Model 1: Random Forest Classifier

Random Forest was selected for its ability to capture non-linear relationships and handle varied feature types.

**Initial evaluation:**
- Accuracy: 88%
- Arrived recall: 93%
- Cancelled recall: 79%

The model demonstrated stronger performance in identifying arrivals than cancellations.

### Model 2: Histogram-Based Gradient Boosted Tree (GBT) Classifier

A Histogram-Based Gradient Boosted Tree classifier was developed as an alternative approach.

The model was further investigated through hyperparameter tuning and post-hoc threshold analysis.

**Initial evaluation:**
- Accuracy: 86%
- Arrived recall: 93%
- Cancelled recall: 71%

**Post-hoc analysis:**
- Accuracy: 89%
- Arrived recall: 92%
- Cancelled recall: 82%

The post-hoc analysis improved the model's ability to identify cancelled bookings compared with its initial performance.

## Feature Importance

Permutation feature importance was used to investigate the contribution of individual features to the model's predictive performance.

The most influential features included:
1. Lead Time in Days
2. Number of Special Requests
3. Average Room Price
4. Booking Type

Lead time was the most influential feature, reinforcing the findings from the exploratory analysis.

## Business Insights & Recommendations

The findings suggest that booking lead time is an important consideration for cancellation management.

Potential recommendations for Lumina Ridge Resort include:

- Reviewing cancellation policies for bookings made significantly in advance.
- Monitoring bookings with longer lead times to identify potential cancellation risks.
- Investigating booking patterns across room and booking types.
- Using predictive insights to support room allocation and revenue management decisions.

These insights could help the business develop more targeted cancellation management strategies.

## Tools & Technologies

- **Python** – Data analysis and machine learning
- **Pandas** – Data manipulation and preprocessing
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualisation
- **Scikit-learn** – Classification modelling, model evaluation and feature importance

## Key Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Analysis
- Supervised Machine Learning
- Classification Modelling
- Random Forest
- Gradient Boosting
- Hyperparameter Tuning
- Model Evaluation
- Business Insights & Recommendations
