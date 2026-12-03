# Hotel Booking Demand Analysis

📓 Google Colab Notebook

Run the Project in Google Colab:https://colab.research.google.com/drive/1hzitxOzjC_aRbxu7t5saaKyTpnECxJHf?usp=sharing

## Project Overview

This project focuses on analysing hotel booking data to understand customer booking behaviour, cancellation patterns, room pricing, and other important factors affecting hotel reservations.

Using Python, I performed data cleaning, preprocessing, feature engineering, and Exploratory Data Analysis (EDA) to identify meaningful patterns and insights from the dataset.

## Dataset

**Dataset:** Hotel Booking Demand

**Source:** Kaggle – Jesse Mostipak

[Hotel Booking Demand Dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

## Objectives

- Understand hotel booking patterns.
- Analyse booking cancellation behaviour.
- Compare City Hotels and Resort Hotels.
- Identify customer booking trends.
- Examine relationships between different booking variables.
- Discover meaningful insights through data visualization.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Project Workflow

### 1. Data Loading and Understanding
Loaded the dataset and explored its structure, dimensions, data types, and statistical information.

### 2. Data Cleaning and Preprocessing
Handled missing values, removed duplicate records, and corrected data types.

### 3. Feature Engineering
Created five new features:
- Total Guests
- Total Nights
- Arrival Date
- Arrival Month Number
- Family Booking Indicator

### 4. Filtering and Aggregation
Filtered booking records and calculated summary statistics based on hotel types and other variables.

### 5. Exploratory Data Analysis (EDA)
Performed descriptive and exploratory analysis to understand numerical and categorical variables.

### 6. Univariate Analysis
Examined individual variables to understand their distributions and frequencies.

### 7. Bivariate Analysis
Analysed relationships between two variables, including hotel type, lead time, ADR, customer type, and booking cancellation.

### 8. Multivariate Analysis
Used GroupBy operations, pivot tables, and correlation analysis to understand relationships between multiple variables.

### 9. Data Visualization
Created histograms, count plots, box plots, bar charts, and correlation heatmaps.

## Key Insights

- City Hotels received more bookings than Resort Hotels.
- Transient customers represented the largest customer category.
- Online Travel Agencies contributed the highest number of bookings.
- Cancelled bookings generally had higher lead times.
- City Hotels recorded a higher average ADR than Resort Hotels.
- Transient customers showed higher cancellation rates across both hotel types.

## Final Dataset

After data cleaning and preprocessing:

- Total Records: 87,396
- Total Columns: 37
- Duplicate Records: 0
- Missing Values: 0

## Project Files

| File | Description |
|---|---|
| `hotel_bookings.ipynb` | Complete analysis notebook |
| `README.md` | Project documentation |
| `requirements.txt` | Required Python libraries |

## Conclusion

This project helped me gain practical experience in data cleaning, feature engineering, exploratory data analysis, statistical analysis, and data visualization using Python.

The analysis provided insights into hotel booking behaviour, customer preferences, room pricing, and cancellation patterns.
