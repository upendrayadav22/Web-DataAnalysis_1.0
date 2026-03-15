# Website Performance Analysis 📊

## Overview
This project analyzes website traffic data to understand **user behavior, traffic sources, and engagement patterns** using Python.

## Dataset
The dataset contains **3182 records** with metrics such as:
- Users
- Sessions
- Engaged Sessions
- Engagement Rate
- Event Count
- Channel Group
- DateHour

## Data Processing
- Converted `DateHour` to datetime format
- Converted numeric columns to proper numeric types
- Created an `Hour` column for time-based analysis

## Key Analysis
- Sessions and Users trend over time
- Total Users by Channel
- Average Engagement Time by Channel
- Engagement Rate Distribution
- Engaged vs Non-Engaged Sessions
- Traffic by Hour and Channel (Heatmap)

## Conclusion
- Most traffic comes from **Direct and Organic Social channels**.
- Traffic varies depending on the **time of day**.
- Some channels generate **higher engagement and user interaction**.
- Focusing on **high-performing channels and peak hours** can improve website performance.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn
