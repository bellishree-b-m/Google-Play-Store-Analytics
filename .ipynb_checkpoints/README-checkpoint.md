# 📱 Google Play Store Analytics
### A Data-Driven Analysis of App Performance and User Engagement

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red)

---

# 📌 Executive Summary

The Google Play Store hosts millions of applications across diverse categories. Understanding which factors influence app popularity and user satisfaction can help developers and businesses make informed decisions.

This project analyzes over 10,000 Google Play Store applications using Python to uncover trends in app categories, installs, ratings, pricing models, and user engagement. Through data cleaning, exploratory data analysis, and visualization, the project provides actionable insights into the mobile app ecosystem.

---

# 🎯 Business Objectives

This project answers the following business questions:

- Which app categories dominate the Google Play Store?
- Which categories receive the highest number of installs?
- Do free apps outperform paid apps?
- Which categories achieve the highest average ratings?
- Is there a relationship between reviews and installs?
- How are app ratings distributed?
- Which apps generate the highest user engagement?
- Which apps have the highest install counts?

---

# 📂 Dataset

**Source:** Kaggle
L. Gupta, "Google Play Store Apps," Feb 2019. [Online]. Available: https://www.kaggle.com/lava18/google-play-store-apps

Dataset contains information including:

- App Name
- Category
- Rating
- Reviews
- Installs
- Price
- Content Rating
- Android Version
- Last Updated

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

# 🧹 Data Cleaning

The following preprocessing steps were performed:

- Removed duplicate records
- Investigated missing values
- Cleaned Install counts
- Converted Reviews to numeric values
- Converted Price to numeric values
- Removed rows with critical missing values
- Retained missing ratings for analyses where appropriate

---

# 📊 Exploratory Data Analysis

The following analyses were performed:

1. Distribution of apps across categories
2. Categories with the highest installs
3. Free vs Paid app comparison
4. Highest-rated app categories
5. Reviews vs Installs relationship
6. Distribution of app ratings
7. Most reviewed applications
8. Most installed applications

---

# 📈 Key Business Insights

### 📌 Category Distribution

- Family contains the largest number of applications.
- Game and Tools are also highly competitive categories.

---

### 📌 User Demand

- Game is the most installed category.
- Communication apps rank second in total installs.

---

### 📌 Pricing Strategy

- Free applications dominate the Play Store in total installs.
- Paid apps account for only a small fraction of overall downloads.

---

### 📌 User Satisfaction

- Events achieved the highest average rating.
- Categories with fewer apps can have higher average ratings, so results should be interpreted carefully.

---

### 📌 User Engagement

- Applications with more installs generally receive more reviews.
- This indicates a positive relationship between popularity and user engagement.

---

## 📷 Sample Visualizations

### Top Categories by Number of Apps

![Top Categories](images/top10_categories.png)

### Total Installs by Category

![Installs](images/top10_installs_by_category.png)

### Free vs Paid Apps

![Free vs Paid](images/free_vs_paid_installs.png)

### Reviews vs Installs

![Reviews vs Installs](images/reviews_vs_installs.png)

---

# 📌 Limitations

- Install counts are provided as ranges (for example, "1,000,000,000+") rather than exact values.
- Missing ratings were retained and excluded only from analyses requiring rating values.
- This analysis is based on a snapshot of the Google Play Store dataset.

---

# 🔮 Future Improvements

- Build an interactive Power BI dashboard
- Perform sentiment analysis on user reviews
- Create predictive models for app ratings
- Deploy an interactive dashboard using Streamlit

---

# 👩‍💻 Author

**Bellishree B M**

Bachelor of Engineering – Electronics & Telecommunication Engineering

Interested in Data Analytics, Business Intelligence, AI, and Cloud Technologies.