
# Video Game Sales: Regional Preferences Analysis

**Course:** DATA 115 — Intro to Data Analytics  
**Author:** Jillian Spector  

## Overview
This project analyzes regional video game sales to understand how preferences differ across **North America, Europe, Japan, and Other regions**. Using the Kaggle “Video Game Sales” dataset, I compare **top genres**, **top platforms**, regional similarity (correlation), and **sales trends over time**.

## Big Question
**How do video game sales preferences differ across major global regions—and what patterns emerge when comparing genres and platforms across these regions?**

## Dataset
Source: Kaggle — Video Game Sales (GregorUT)  
Rows: 16,598  
Key fields: Name, Platform, Genre, Publisher, Year, NA/EU/JP/Other sales, Global sales

## Key Findings
- **North America & Europe**: very similar preferences (Action strong in both)
- **Japan**: notably different preferences (Role-Playing dominates)
- **Platforms**: PS2 dominates globally; Japan shows stronger handheld performance (e.g., DS)
- **Similarity**: NA ↔ EU correlation is much stronger than NA ↔ JP
- **Time trend**: sales rise mid-1990s, peak around **2008–2009**, then decline

---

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

## What I Learned
This project helped me better understand how exploratory data analysis can reveal meaningful regional differences in consumer behavior. I gained hands-on experience cleaning real-world data, validating assumptions, creating effective visualizations, and interpreting correlations. I also learned how presentation choices can influence how analytical results are communicated to different audiences.



## Full Report
📘 The complete analysis, code, and detailed discussion can be found here:  
👉 [Final Project Notebook](final_project_report.ipynb)

---

## Files in this Repo
- `final_project_report.ipynb` — full analysis + report (Jupyter Notebook)
- `figs/` — exported figures used in the report

