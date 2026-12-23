# Netflix Movies and TV Shows – Exploratory Data Analysis

Data cleaning and visualization of the Netflix catalog using Python.

## Dataset
[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) from Kaggle: 8,807 titles, 12 columns.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## What Was Done
- Inspected data types, missing values and duplicates.
- Filled missing `director`, `cast` and `country` values with "Unknown".
- Converted `date_added` to datetime.
- Moved duration values wrongly stored in `rating` to `duration`.
- Visualized content types, release years, ratings, countries, directors and genres.

## Key Findings
- Movies make up about 70% of the catalog, TV Shows about 30%.
- Most titles were released in recent years.
- TV-MA (36.4%) and TV-14 (24.5%) are the most common ratings.
- The United States has the most titles, followed by India and the United Kingdom.
- International Movies, Dramas and Comedies are the most common genres.
