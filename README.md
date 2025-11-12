<p align="center">
  <img src="images\dashboard-image.png" alt="Titanic Dashboard Preview" width="800"/>
</p>
# 🛳️ Titanic Data Analysis & Visualization Dashboard

## 📋 Project Overview
This project explores the **Titanic dataset** to understand the factors that affected passenger survival.  
The analysis includes **data cleaning**, **exploratory data analysis (EDA)**, **visualizations**, and a **Power BI interactive dashboard** to display key insights.

---

## 🎯 Objectives
- Clean and preprocess the dataset to handle missing and inconsistent values.
- Perform in-depth **exploratory data analysis (EDA)**.
- Visualize key relationships between features (age, class, gender, fare, etc.).
- Build a **predictive model** to estimate the probability of passenger survival.
- Create an **interactive Power BI dashboard** summarizing all findings.

---

## 🧹 Data Cleaning
- Handled missing values in `Age`, `Cabin`, and `Embarked` columns.  
- Converted categorical features (`Sex`, `Embarked`) into numerical or labeled form.  
- Removed duplicates and outliers using interquartile range (IQR).  
- Standardized column names and ensured consistent data types.

---

## 📊 Exploratory Data Analysis (EDA)
The EDA focused on uncovering survival patterns:
- Survival rate by **gender**, **passenger class**, and **embarkation point**.
- Distribution of **age**, **fare**, and **family size**.
- Correlation heatmaps to identify strong relationships between features.
- Visuals created using **Matplotlib**, **Seaborn**, and **Plotly** for interactivity.

---

## 📈 Visualization Highlights
- 📍 **Bar Charts** comparing survival rates across classes and genders.  
- 🧭 **Heatmaps** showing correlations between numeric features.  
- 🧮 **Histograms** for Age and Fare distributions.  
- 📊 **Pie Charts** for embarkation distribution.  
- 🎨 Clean, minimalist design for clarity and insight.

---

## ⚙️ Tools & Technologies
| Category | Tools |
|-----------|--------|
| Data Analysis | Python (Pandas, NumPy) |
| Visualization | Matplotlib, Seaborn, Plotly |
| Dashboard | Power BI |
| Model Building | Scikit-learn |
| Version Control | Git & GitHub |

---

## 📂 Project Structure
titanic-dashboard-powerbi/
│
├── data/
│ └── titanic.csv
│
├── images/
│ └── dashboard-image.ipynb
│
├── dashboard/
│ └── titanic_dashboard.pbix
│
├── README.md




---

## 🧠 Key Insights
- **Females** had a much higher survival rate than males.  
- **1st-class passengers** were more likely to survive than those in lower classes.  
- Age and fare showed moderate correlation with survival probability.  
- Families traveling together had higher chances of mixed outcomes depending on cabin class.

---


## 📊 Power BI Dashboard
The **Power BI dashboard** summarizes the full analysis interactively:
- Filters by class, gender, and embarkation point.
- Dynamic visuals for survival distribution.
- Clear storytelling layout for presentation or portfolio showcase.

---

## 📎 References
- [Kaggle: Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
- [Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/)

---

## ✍️ Author
**Alqassam Alsaeedi**  
📧 [alqassamalsaeedi@gmail.com](mailto:alqassamalsaeedi@gmail.com)  
💼 [GitHub Profile](https://github.com/alqassamalsaeedi-hub)

---

> _This project is part of a personal data analytics portfolio demonstrating data cleaning, visualization, and storytelling using Python and Power BI._
