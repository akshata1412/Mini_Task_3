This dataset contains monthly social media trend data across multiple countries and platforms.
It tracks content activity, views, and engagement metrics over time.

Rows: 480

Columns: 8

country → Country name

platform → Social media platform

year_month → Time (YYYY-MM format)

n_videos → Number of videos posted

views → Total views

avg_er → Average engagement rate

avg_velocity → Growth speed of trends

trend_label → Category/label for the trend

📈 Visualizations

We created 10 graphs to analyze trends in the dataset:

Number of videos per country

Number of videos per platform

Monthly trend of views (line plot)

Average engagement rate by platform (bar plot)

Distribution of engagement rate (KDE plot)

Distribution of growth velocity (histogram)

Boxplot of views per platform

Violin plot of engagement rate per platform

Top 10 countries by total views

Relationship between engagement rate & velocity (scatter plot)

📌 Insights

Some platforms have consistently higher engagement than others.

A few countries dominate in terms of total views.

Engagement rates vary significantly between platforms.

Growth velocity and engagement often show correlation.

🛠 Tools Used

Python

Pandas – Data handling

Seaborn & Matplotlib – Visualization

🚀 How to Run
pip install pandas seaborn matplotlib


Run the Jupyter Notebook (.ipynb) or Python script (.py) to generate all graphs.

✨ This project helps analyze monthly content & engagement trends across countries and platforms, providing insights into how digital content performs globally.