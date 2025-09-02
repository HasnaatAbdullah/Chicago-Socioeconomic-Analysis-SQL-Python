# Chicago-Socioeconomic-Analysis-SQL-Python
# Analyzing a Real-World Dataset with SQL and Python

In this project, I analyzed a **real-world socioeconomic dataset** from the **City of Chicago** using **SQL** and **Python**.  
I stored the dataset in an **SQLite database**, explored the data, and solved different example problems to improve my SQL skills while also performing basic analysis in Python.

---

## **Objectives**

After completing this project, I was able to:

- Understand a dataset of selected **socioeconomic indicators** in Chicago.
- Learn how to **store and query data** using an **SQLite database**.
- Use SQL queries to extract insights from real-world data.
- Perform **basic analysis in Python** to explore the dataset.

---

## **Dataset Overview**

The dataset, released by the **City of Chicago**, contains **socioeconomic indicators** for different **community areas** from **2008 to 2012**.  
It includes six public health–related indicators and a **hardship index**.

### **Key Variables**

| **Variable** | **Description** |
|-------------|------------------|
| `ca` | Unique Community Area Number |
| `community_area_name` | Name of the community area |
| `percent_of_housing_crowded` | % of occupied housing units with more than one person per room |
| `percent_households_below_poverty` | % of households living below the poverty line |
| `percent_aged_16_unemployed` | % of people aged 16+ who are unemployed |
| `percent_aged_25_without_high_school_diploma` | % of people aged 25+ without a high school diploma |
| `percent_aged_under_18_or_over_64` | % of population under 18 or over 64 years old (dependents) |
| `per_capita_income_` | Per capita income for the community area |
| `hardship_index` | Index score (1–100) showing the overall hardship level |

> **Note:** A **higher hardship index** means a greater level of economic and social hardship.

---

## **Project Overview**

In this project, I performed the following steps:

1. Loaded the dataset into an **SQLite database**.
2. Connected to the database using Python.
3. Explored the data using **SQL queries**.
4. Performed **basic analysis** in Python to understand trends.
5. Used queries to answer example questions, such as:
   - Which community area has the highest hardship index?
   - Which area has the lowest per capita income?
   - Correlation between education level and poverty.

---

## **Technologies Used**

- **Python 3.x**
- **SQLite** → For database storage
- **Pandas** → For data analysis
- **NumPy** → For numerical operations
- **Matplotlib & Seaborn** → For visualization
- **Jupyter Notebook** → For interactive coding and exploration

---

## **Project Structure**

