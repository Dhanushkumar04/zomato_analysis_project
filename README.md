![Zomato Logo](https://github.com/Dhanushkumar04/zomato_analysis_project/blob/main/Zomato_Logo.webp)

# Zomato Data Analysis Using Python

## Project Overview

This project focuses on analyzing Zomato restaurant data using Python to understand restaurant categories, customer preferences, ratings, voting patterns, approximate spending, and online ordering trends.

The analysis uses Python libraries for data handling and visualization to explore restaurant information and identify meaningful patterns from the dataset.

## Project Objectives

- Analyze the distribution of different restaurant types.
- Understand customer engagement through restaurant votes.
- Explore restaurant rating distributions.
- Examine approximate spending for two people.
- Compare restaurant ratings based on online and offline ordering.
- Understand online ordering patterns across restaurant categories.
- Visualize findings using charts and plots.

## Dataset Description

The project uses a Zomato restaurant dataset containing **148 records and 7 columns**.

| Column | Description |
|---|---|
| `name` | Restaurant name |
| `online_order` | Indicates whether online ordering is available |
| `book_table` | Indicates whether table booking is available |
| `rate` | Restaurant rating |
| `votes` | Number of customer votes |
| `approx_cost(for two people)` | Approximate cost for two people |
| `listed_in(type)` | Restaurant category |

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data loading and manipulation |
| NumPy | Imported for numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis environment |

## Project Workflow

### 1. Importing Libraries

Imported the required Python libraries:

- Pandas
- NumPy
- Matplotlib
- Seaborn

### 2. Data Loading and Exploration

- Loaded the Zomato CSV dataset using Pandas.
- Created a DataFrame for analysis.
- Examined the dataset using `head()`, `info()`, and DataFrame display.
- Identified the available columns, data types, and record count.

### 3. Data Preprocessing

The restaurant rating column initially contained values in a format such as `4.1/5`.

- Created a custom function named `handleRate()`.
- Extracted the rating value before the `/` separator.
- Converted the extracted value into a floating-point number.
- Applied the function to the `rate` column.

This made the rating column suitable for numerical analysis and visualization.

### 4. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand different aspects of restaurant performance and customer preferences.

**A. Restaurant Type Analysis**

Used a Seaborn count plot to visualize the distribution of restaurants across different categories.

**B. Customer Votes Analysis**

Grouped restaurant records by category and calculated the total number of votes for each restaurant type. Visualized the results using a Matplotlib line plot.

**C. Rating Distribution Analysis**

Used a histogram to examine how restaurant ratings are distributed across the dataset.

**D. Approximate Cost Analysis**

Used a count plot to explore the frequency distribution of approximate spending for two people.

**E. Online vs Offline Ordering Analysis**

Used a box plot to compare restaurant ratings based on online ordering availability.

**F. Online Ordering by Restaurant Type**

Created a pivot table using restaurant category and online ordering availability. Visualized the distribution using a Seaborn heatmap.

## Key Findings

Based on the analysis performed:

- Dining restaurants account for the majority of restaurant records.
- Dining restaurants received the highest total number of customer votes.
- Most restaurant ratings fall within the 3.5–4.0 range.
- Offline-ordering restaurants generally show lower ratings compared with online-ordering restaurants in the analyzed dataset.
- Dining restaurants primarily have offline ordering, whereas cafes show a greater presence of online ordering.

## Python Concepts Applied

- Data loading using `pd.read_csv()`
- DataFrame creation and exploration
- Custom Python functions
- String manipulation and type conversion
- Pandas `groupby()`
- Pandas `pivot_table()`
- Matplotlib plots
- Seaborn count plots
- Histograms
- Box plots
- Heatmaps

## Project Structure

```text
Zomato-Data-Analysis/
│
├── Zomato data.csv
├── zomato_analysis.ipynb
└── README.md
```

## How to Run the Project

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Required Python libraries

### 1. Clone the Repository

```bash
git clone https://github.com/Dhanushkumar04/zomato_analysis_project.git
```

### 2. Navigate to the Project Directory

```bash
cd zomato_analysis_project
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `zomato_analysis.ipynb` and execute the cells sequentially.

**Note:** Keep `Zomato data.csv` in the same directory as the notebook because the notebook loads the dataset using its filename.

## Conclusion

This project provided hands-on experience in working with restaurant data using Python. Through data preprocessing, exploratory data analysis, and visualization, I explored restaurant categories, customer engagement, ratings, spending patterns, and online ordering preferences.

The project strengthened my understanding of Pandas, data manipulation, and visualization techniques while demonstrating how exploratory data analysis can help identify useful patterns from real-world datasets.

## Author

**Dhanush Kumar**

Data Analytics | Python | SQL | Power BI


