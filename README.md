# World Layoffs - Data Cleaning & Exploratory Data Analysis (SQL)

## Project Overview
This project involves a comprehensive deep dive into a global layoffs dataset to uncover trends and patterns. The project was divided into two major phases: **Data Cleaning** and **Exploratory Data Analysis (EDA)**. 

The goal was to transform a "dirty" raw dataset into a structured format ready for visualization and to extract meaningful business insights regarding the economic impact of layoffs.

## Technical Skills Demonstrated
- **Data Cleaning:** Removing duplicates using `ROW_NUMBER()`, standardizing inconsistent text, and handling null/blank values.
- **Advanced SQL Techniques:** Utilizing **CTEs** (Common Table Expressions) and **Window Functions** (`SUM() OVER`) for time-series analysis.
- **Data Transformation:** Converting strings to `DATE` types and performing multi-table **Self-Joins** to populate missing information.
- **Problem Solving:** Identifying data integrity issues (like "double-counting" world totals) and applying filters to ensure accurate reporting.

## Key Insights
- **Temporal Trends:** Created a Rolling Total of layoffs that highlights specific "spikes" in 2022 and 2023.
- **Company Rankings:** Identified the top companies by layoff volume using ranking functions.
- **Industry Impact:** Analyzed which sectors (Tech, Retail, etc.) were hit hardest over specific periods.

## How to Run the Script
1. Import the raw CSV file into MySQL Workbench.
2. Run the `Data_Cleaning.sql` script to prepare the data.
3. Execute the `EDA_Project.sql` script to generate the insights.

## Tools Used
- **Database:** MySQL Workbench
- **Language:** SQL
