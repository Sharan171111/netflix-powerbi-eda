# 📊 Netflix Data Analysis - Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-005C84?style=for-the-badge&logo=googleanalytics&logoColor=white)

## 📝 Overview
This project provides a comprehensive **Exploratory Data Analysis (EDA)** of Netflix's content library. Built with **Microsoft Power BI**, the interactive dashboard visualizes key trends, analyzing the distribution of movies and TV shows across different genres, countries, and time periods.

The goal is to derive actionable insights into Netflix's content strategy and library composition.

## 📂 Data Source
The analysis is based on the **Netflix Movies and TV Shows** dataset sourced from Kaggle.
- **Dataset Name**: `netflix_titles.csv` / `netsflix-shows-kaggle.csv`
- **Source**: [Kaggle - Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## � Screenshots
![Netflix Data Cleaning + EDA Dashboard](dashboard_screenshot.png)

## �🔍 Key Features & Insights
The dashboard includes the following key visualizations:

1.  **Show Count by Type**: A pie chart comparing the proportion of Movies vs. TV Shows (approx. 70% Movies, 30% TV Shows).
2.  **Show Count by Rating**: A bar chart analyzing the distribution of content maturity ratings (TV-MA, TV-14, TV-PG being the most common).
3.  **Global Content Distribution**: A list showing the top countries producing content, led by the United States and India.
4.  **Release Year Trends**: A histogram visualization showing the exponential growth of content added over time, peaking around 2018-2020.
5.  **Interesting Word Analysis**: A special analysis categorizing content based on description keywords.

## 🛠️ Technical Implementation
- **Data Cleaning**: Handling missing values for `Director`, `Cast`, and `Country` columns; formatting date fields.
- **DAX Measures**: Custom calculations for total distinct titles, average duration, and year-over-year growth.
- **Data Modeling**: Star schema setup (if applicable) connecting content tables with auxiliary mappings.

## 🚀 How to Use
1.  **Prerequisites**: Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2.  **Download**: Clone this repository or download the `.pbix` file.
    ```bash
    git clone <repository-url>
    ```
3.  **Open**: Launch `netflix-eda.pbix` in Power BI Desktop.
4.  **Interact**: Use slicers to filter data by Type (Movie/TV Show), Year, or Country.

---
Created by Sharan
