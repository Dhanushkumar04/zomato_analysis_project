![Zomato Logo](https://github.com/Dhanushkumar04/zomato_analysis_project/blob/main/Zomato_Logo.webp)

# Zomato Data Analysis Using Python

<p align="center">
  <img src="images/zomato-logo.png" alt="Zomato Logo" width="250"/>
</p>

<h1 align="center">Zomato Data Analysis Project</h1>

<p align="center">
  <b>Exploratory Data Analysis using Python</b>
</p>

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python. The objective is to understand restaurant categories, customer votes, ratings, approximate cost for two people, table-booking availability, and online-ordering patterns.

The project uses Python libraries such as Pandas, Matplotlib, and Seaborn to clean, analyze, summarize, and visualize the dataset. It also explores ten business questions to identify useful patterns and insights from the available restaurant records.

## Project Objectives

- Understand the structure and characteristics of the dataset.
- Inspect data types and summary statistics.
- Convert restaurant ratings into numeric values.
- Rename columns for easier analysis.
- Check for missing values and duplicate records.
- Analyze restaurant categories, votes, and ratings.
- Compare average ratings and approximate costs across restaurant types.
- Examine table-booking and online-ordering availability.
- Answer ten analytical questions using Python and visualizations.

## Dataset Overview

The dataset contains **148 restaurant records and 7 columns**.

| Column | Description |
|---|---|
| `name` | Restaurant name |
| `online_order` | Online ordering availability |
| `book_table` | Table booking availability |
| `rate` | Restaurant rating |
| `votes` | Number of customer votes |
| `approx_cost(for two people)` | Approximate cost for two people |
| `listed_in(type)` | Restaurant category |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### 1. Importing Libraries and Loading Dataset

Imported the required Python libraries and loaded the Zomato CSV dataset into a Pandas DataFrame.

### 2. Data Inspection

- Displayed the dataset records.
- Checked the dataset dimensions.
- Inspected column names and data types.
- Examined the dataset information.

### 3. Data Cleaning and Preparation

- Converted restaurant ratings from text format (e.g., `4.1/5`) into numeric values.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values.
- Checked for duplicate records.

**Data quality results:**
- Total records: 148
- Total columns: 7
- Missing values: 0
- Duplicate records: 0

### 4. Exploratory Data Analysis

Performed analysis using Pandas aggregations, Matplotlib charts, Seaborn visualizations, and pivot tables.

## Business Questions and Analysis

The project addresses the following ten questions:

**1. How many customer votes has each restaurant type received?**

Grouped restaurant categories and calculated the total customer votes for each category.

**2. How many restaurants offer table booking?**

Analyzed table-booking availability using value counts and a pie chart.

**3. Which five restaurants have the highest number of votes?**

Identified the top five records based on customer votes and visualized them using a horizontal bar chart.

**4. Is there a relationship between restaurant ratings and customer votes?**

Used a scatter plot to explore the relationship between restaurant ratings and customer votes.

**5. What is the average rating for each restaurant type?**

Calculated and compared the average ratings across restaurant categories.

**6. Which restaurant type is most common in the dataset?**

Used a count plot to identify the most frequently occurring restaurant category.

**7. What ratings do restaurants most commonly receive?**

Analyzed the distribution of restaurant ratings using a histogram.

**8. Which restaurant type has the highest average cost for two people?**

Compared average approximate costs across restaurant categories.

**9. Do restaurants offering online ordering have higher ratings?**

Used a box plot to compare rating distributions for restaurants with and without online ordering.

**10. Which restaurant types have more records without online ordering?**

Created a pivot table and heatmap to compare online-ordering availability across restaurant categories.

## Key Insights

- Dining is the most common restaurant category, representing approximately **74.3%** of the dataset.
- Dining restaurants received the highest total customer votes, with **20,363 votes**.
- Only **8 restaurants (5.4%)** offer table booking.
- Empire Restaurant recorded the highest number of votes, with **4,884 votes**.
- The 'other' category recorded the highest average rating, approximately **3.91**.
- The most frequently occurring rating is **3.8**, with an overall average rating of approximately **3.63**.
- Buffet restaurants have the highest average approximate cost for two people, approximately **671.43**.
- Dining restaurants have the highest number of records without online ordering, with **77 records**.

## Visualizations

The project includes:

- Restaurant category distribution
- Customer votes by restaurant category
- Restaurant rating distribution
- Approximate cost distribution
- Online-ordering availability versus ratings
- Table-booking availability
- Top five restaurants by customer votes
- Restaurant category and online-ordering heatmap

## How to Run the Project

**1. Clone the repository**

```bash
git clone 
```

**2. Navigate to the project directory**

```bash
cd Zomato-Data-Analysis https://github.com/Dhanushkumar04/zomato_analysis_project.git
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and execute**

Open `zomato_analysis.ipynb` and execute the notebook cells sequentially.

Make sure `Zomato data.csv` is available in the same working directory as the notebook.

## Project Report

A detailed PDF report explaining the complete project workflow, dataset overview, data preparation, all ten analytical questions, analysis methods, findings, and conclusion is included below.

[View Zomato Data Analysis Project Report](Zomato_Data_Analysis_Project_Report.pdf)

## Conclusion

This project demonstrates the application of Python for exploratory data analysis, data preparation, aggregation, and visualization. By investigating ten business questions, the analysis identifies patterns in restaurant categories, customer votes, ratings, cost, table-booking availability, and online ordering.

The findings describe the 148 records available in the supplied dataset and should not be generalized to all Zomato restaurants.

---

**Author:** Dhanush Kumar S

**Domain:** Data Analytics | Exploratory Data Analysis

**Tools:** Python | Pandas | Matplotlib | Seaborn | Jupyter Notebook

