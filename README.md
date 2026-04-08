# Crime-Analysis-Project
Project Title: Crime Data Analysis using Python
Project Description:

This project focuses on analyzing crime data from Bangladesh to identify patterns, trends, and relationships among different types of criminal activities over time and across regions.

The dataset contains information about various crime categories such as dacoity, robbery, murder, riot, kidnapping, police assault, and repression of women and children. Using data analysis and visualization techniques, the project aims to uncover meaningful insights that can help in understanding crime distribution and its evolution.

The project begins with data loading and preprocessing, including checking for missing values, understanding data types, and generating statistical summaries. After cleaning and organizing the dataset, Exploratory Data Analysis (EDA) is performed using powerful visualization libraries.

Various types of visualizations are used, such as line plots, histograms, scatter plots, bar charts, box plots, KDE plots, and treemaps. These visualizations help in analyzing crime trends over years, comparing crime rates across different areas, and identifying patterns in different crime categories.

Interactive visualizations using Plotly further enhance the analysis by allowing dynamic exploration of the dataset. Pivot tables are also used to summarize crime data across years and regions for better comparison.

Code Explanation:
1. Importing Libraries
pandas, numpy → data manipulation
seaborn, matplotlib → static visualizations
plotly → interactive visualizations
wordcloud → (imported but not used)
warnings → to ignore unnecessary warnings

2. Data Loading & Inspection
Loads dataset
Checks structure, missing values, and statistical summary

3. Custom Function
Creates treemap visualization using Plotly
Shows area-wise distribution of crimes

4. Data Visualization & Analysis
Dacoity Analysis
Line plot → trend over years
Simple plot → overall pattern
Pivot table → area-wise comparison
Robbery Analysis
Column renamed for clarity
Histogram & distribution plots
Pivot table for aggregation
Murder Analysis
Scatter plot → relationship with time
Plotly histogram + box plot → deeper distribution analysis
Speedy Trial Cases
Bar plot → yearly comparison
Distribution plot → frequency analysis
Treemap → area-based contribution
Riot Cases
KDE plot → density distribution
Plotly visualizations → interactive insights
Women & Children Repression
Regression plot → trend over time
Histogram & box plot → distribution analysis
Kidnapping
Histogram with KDE
Treemap → regional contribution
Pivot table → summarized view
Police Assault
Distribution plot → crime spread
Box plot → variation across years

Key Features of Your Project:
✔ Data preprocessing and cleaning
✔ Multiple visualization techniques
✔ Interactive dashboards using Plotly
✔ Area-wise and year-wise analysis
✔ Use of pivot tables for summarization
✔ Custom treemap function
