# Water Quality Analysis

## Project Overview
Water Quality Analysis is a data analytics project that explores water quality parameters using Python. The project focuses on understanding the dataset, performing data cleaning, conducting Exploratory Data Analysis (EDA), and creating visualizations to identify patterns and relationships in water quality data.

## Objectives
- Understand and analyze the water quality dataset.
- Perform data cleaning and preprocessing.
- Identify missing values and handle data type inconsistencies.
- Analyze the distribution of water quality parameters.
- Identify outliers using statistical techniques.
- Study correlations between different numerical variables.
- Create meaningful visualizations to understand the data.

## Tools and Technologies
- **Python** – Programming and data analysis
- **Google Colab** – Development environment
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization

## Dataset
The project uses a CSV dataset containing water quality information.

The dataset is imported into Google Colab using Python and explored to understand its structure, columns, data types, and statistical properties.

## Project Workflow

### 1. Data Loading
- Imported the CSV dataset using Pandas.
- Examined the dataset using `head()`, `info()`, and `describe()`.

### 2. Data Cleaning
- Checked for missing values.
- Examined and converted data types where required.
- Prepared the dataset for further analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyzed the statistical distribution of numerical variables.
- Examined pH values and categorized them into acidic, neutral, and alkaline groups.
- Calculated skewness to understand data distribution.
- Identified potential outliers using the Interquartile Range (IQR) method.

### 4. Data Visualization
Created visualizations to understand the dataset, including:
- Histograms to examine data distributions.
- Box plots to analyze pH categories and identify outliers.
- Correlation analysis to understand relationships between numerical variables.

## Key Learning Outcomes
- Practical experience with Python data analysis libraries.
- Understanding of data cleaning and preprocessing.
- Hands-on experience with Exploratory Data Analysis.
- Improved understanding of statistical concepts such as skewness, correlation, and IQR.
- Experience creating visualizations using Matplotlib and Seaborn.

## Project Files
- `Water_Quality.ipynb` – Google Colab notebook containing the analysis and visualizations.
- `Water_Quality.csv` – Dataset used for the analysis.

## How to Run the Project
1. Clone or download this repository.
2. Open the `.ipynb` file using Google Colab or Jupyter Notebook.
3. Upload the CSV dataset if it is not already accessible.
4. Run the notebook cells sequentially.
5. Explore the analysis and visualizations.

## Conclusion
This project provided hands-on experience in analyzing water quality data using Python. It demonstrates the application of data cleaning, statistical analysis, Exploratory Data Analysis, and data visualization techniques in a practical data analytics project.

---

**Project Category:** Data Analytics

**Developed using:** Python | Pandas | NumPy | Matplotlib | Seaborn | Google Colab

## Data Visualizations

The following visualizations were created during the analysis to explore water quality parameters, understand data distributions, identify potential outliers, and examine relationships between variables.

### 1. pH Value Distribution
![pH Distribution](images/ph_distribution.png)

### 2. Dissolved Oxygen by Temperature Category (Outlier Analysis)
![Dissolved Oxygen by Temperature Category](images/dissolved_oxygen_temperature_category.png)

### 3. Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### 4. pH Category Distribution
![Histogram](images/histogram.png)
