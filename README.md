
# Video Game Sales: Regional Preferences Analysis



**Course:** DATA 115 — Intro to Data Analytics  
**Author:** Jillian Spector  


## Overview
This project analyzes regional video game sales to understand how gaming preferences differ across North America, Europe, Japan, and other global markets. Using the Kaggle *Video Game Sales* dataset, the analysis compares top-selling genres and platforms, examines similarities between regions, and explores how sales trends have changed over time.


## Big Question
**How do video game sales preferences differ across major global regions—and what patterns emerge when comparing genres and platforms across these regions?**


## Dataset
Source: Kaggle — Video Game Sales (GregorUT)  
Rows: 16,598  
Key fields: Name, Platform, Genre, Publisher, Year, NA/EU/JP/Other sales, Global sales


## Key Findings
- North America and Europe show very similar preferences, with Action games dominating both regions.
- Japan demonstrates distinct preferences, particularly a strong emphasis on Role-Playing games.
- The PlayStation 2 is the highest-selling platform globally, while Japan shows stronger performance for handheld platforms such as the Nintendo DS.
- Sales in North America and Europe are strongly correlated, while Japan’s sales patterns differ noticeably.
- Global video game sales increased steadily from the mid-1990s, peaked around 2008–2009, and had a steep decline in later years.


## Visual Highlights

### Top Genres by Region
![Top Genres — North America](figs/top_genres_NA_Sales.png)
![Top Genres — Europe](figs/top_genres_EU_Sales.png)
![Top Genres — Japan](figs/top_genres_JP_Sales.png)


### Top Platforms by Region
![Top Platforms — North America](figs/top_platforms_NA_Sales.png)
![Top Platforms — Europe](figs/top_platforms_EU_Sales.png)
![Top Platforms — Japan](figs/top_platforms_JP_Sales.png)


### Regional Similarity
![Correlation Heatmap](figs/regional_correlation_heatmap.png)


### Sales Over Time
![Sales Over Time](figs/regional_sales_over_time.png)


## Methods Used
- Data cleaning and validation with pandas
- Grouping and aggregation by genre and platform
- Visualization with matplotlib
- Correlation analysis across regional sales
- 

## What I Learned
This project helped me better understand how exploratory data analysis can reveal meaningful regional differences in consumer behavior. I gained hands-on experience cleaning real-world data, validating assumptions, creating effective visualizations, and interpreting correlations. I also learned how presentation choices can influence how analytical results are communicated to different audiences.


## Full Report
📘 The complete analysis, code, and detailed discussion can be found here:  
👉 [View Notebook on GitHub](https://github.com/JillianBSpector/video-game-sales-regional-preferences/blob/main/Spector_Final_Project.ipynb)  
👉 [Download Notebook](https://raw.githubusercontent.com/JillianBSpector/video-game-sales-regional-preferences/main/Spector_Final_Project.ipynb)



---

## Files in this Repo
- `final_project_report.ipynb` — full analysis + report (Jupyter Notebook)
- `figs/` — exported figures used in the report

