# IPL-Ball-by-Ball-EDA-2008-2023
# 🏏 IPL Ball-by-Ball Data Analysis (2008–2023)

## 📌 Project Overview

The Indian Premier League (IPL) is one of the most popular and competitive T20 cricket leagues in the world. Understanding match trends and player performances can be complex.

This project performs **Exploratory Data Analysis (EDA)** on IPL ball-by-ball data from **2008 to 2023** to uncover meaningful insights into batting performances, bowling performances, match results, team achievements, and venue statistics.

The analysis uses Python libraries to clean, transform, analyze, and visualize cricket data to identify important patterns and trends across IPL seasons.

## 🎯 Project Objectives

- Analyze batting and bowling performances across IPL seasons.
- Identify Orange Cap and Purple Cap performers.
- Explore the highest six hitters and wicket takers.
- Compare batting-first and chasing team win percentages.
- Analyze IPL title wins by teams.
- Identify venues that hosted the most IPL matches.
- Explore season-wise highest and lowest targets.
- Identify players with the fastest fifties.

## 📂 Dataset Information

- **Dataset:** IPL Ball-by-Ball Data
- **Time Period:** 2008–2023
- **Total Records:** 43,455
- **Total Columns:** 34

### Important Dataset Columns

| Column | Description |
|---|---|
| Match ID | Unique match identifier |
| Date | Match date |
| Venue | Stadium name |
| Bat First | Team batting first |
| Bat Second | Team batting second |
| Batter | Batsman facing the delivery |
| Bowler | Bowler delivering the ball |
| Batter Runs | Runs scored by the batsman |
| Extra Runs | Additional runs |
| Runs From Ball | Total runs from the delivery |
| Wicket | Wicket indicator |
| Winner | Match-winning team |
| Target Score | Target set by the batting team |
| Balls Remaining | Balls remaining in the innings |
| Valid Ball | Indicates a valid delivery |

## 🛠️ Technologies & Libraries Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Google Colab** – Development environment

## 🔍 Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the IPL ball-by-ball dataset using Pandas.
- Examined the dataset structure and dimensions.

### 2. Data Exploration
- Viewed the first and last records.
- Checked column names and data types.
- Examined dataset information and missing values.

### 3. Data Cleaning
- Standardized venue names.
- Standardized IPL team names.
- Cleaned player names.
- Identified missing and duplicated values.
- Converted columns into appropriate data types.

### 4. Feature Engineering

Created additional columns to support analysis:

- `Year` – Extracted the year from the match date.
- `is_six` – Identified sixes scored by batters.
- `bowler_wickets` – Identified wickets credited to bowlers.
- `is_dot_ball` – Identified valid dot balls.

### 5. Exploratory Data Analysis (EDA)

Performed analysis to answer the following questions:

1. Who scored the highest total runs in each IPL season (Orange Cap performers)?
2. Which batsman hit the most sixes in each IPL season?
3. Who took the highest number of wickets in each IPL season (Purple Cap performers)?
4. Which bowler delivered the highest number of dot balls in each IPL season?
5. What was the highest target set in each IPL season?
6. What was the lowest target set in each IPL season?
7. How many IPL titles has each team won?
8. What is the overall win percentage of teams batting first compared to teams chasing?
9. Which player scored the fastest fifty in each IPL season?
10. Which venues have hosted the most IPL matches?

## 📊 Visualizations

The project uses different visualizations to understand IPL trends:

- Horizontal Bar Charts
- Vertical Bar Charts
- Line Charts
- Grouped Bar Charts
- Statistical Comparison Charts

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Exploratory Data Analysis using Python.
- Data cleaning and preprocessing.
- Handling missing values.
- Working with categorical and numerical data.
- Feature engineering.
- GroupBy operations and aggregations using Pandas.
- Creating meaningful visualizations.
- Extracting insights from real-world sports data.

## 📁 Project Structure

```text
IPL-Ball-by-Ball-EDA-2008-2023/
│
├── IPL_EDA.ipynb
├── ball_by_ball_ipl.csv
└── README.md
```

*Note: Update the notebook and dataset filenames to match your actual repository files.*

## 🚀 Conclusion

This project demonstrates how Exploratory Data Analysis can be used to understand IPL cricket statistics and uncover meaningful insights from ball-by-ball data.

It helped me strengthen my practical knowledge of Python, Pandas, NumPy, Matplotlib, and Seaborn while developing my Data Analytics skills.

---

## 👨‍💻 Author

**Tharun MVS**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

If you find this project interesting, feel free to ⭐ the repository!
