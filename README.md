# Housing Price Analysis: What Really Drives Property Value

## Overview
An exploratory data analysis of over 500 residential properties investigating what features actually determine house prices. This project goes beyond the common assumption that size is everything and uncovers the hidden combination of factors that quietly control pricing in the housing market.

## What This Project Covers
*   Data cleaning and validation
*   Univariate analysis of all numerical and categorical features
*   Bivariate analysis of each feature against price
*   Correlation analysis across all variables
*   Feature engineering (Amenity Score, Price Per Square Foot)
*   Visualization of distributions, relationships, and price patterns

## Key Findings
*   **Area** is the strongest single predictor of price, but it does not tell the full story alone.
*   **Bathrooms** are nearly as powerful as size in driving price upward.
*   **Air conditioning** is the strongest comfort feature, consistently separating standard homes from premium ones.
*   Houses in preferred areas have a protected price floor regardless of size or condition.
*   Premium features travel together. Houses with AC are also more likely to have more bathrooms, be in preferred areas, and be fully furnished.
*   **A third parking space** adds almost no value. Two is the practical market limit.
*   **Four bedrooms** is the sweet spot. Beyond that, extra bedrooms do not increase price.

## Tools Used
*   Python (Pandas, NumPy, Matplotlib, Seaborn)
*   Jupyter Notebook

## Dataset
**Source:** Kaggle
545 property records with 13 features including price, area, bedrooms, bathrooms, stories, parking, and several binary amenity indicators.

## Feature Engineering
*   **Amenity Score (0 to 5):** Counts the number of premium features a house has (AC, basement, guestroom, hot water heating, preferred area).
*   **Price Per Square Foot:** Normalizes price against size to reveal where location and amenities add value beyond physical dimensions.

## Acknowledgement
This project was completed as part of my learning experience with **AnalystLab Africa**.
