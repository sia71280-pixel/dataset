# Data Analysis and Visualization Project

This repository contains a Python-based data analysis project that explores and visualizes a structured dataset using popular data science libraries. The analysis focuses on understanding data characteristics, summary statistics, and generating meaningful visual insights.

## Features

### 1. Data Exploration
The project utilizes the Pandas library to inspect and understand the structure of the dataset (`op.csv`). The following operations are performed:
* `df.head()` - View the initial rows of the dataset.
* `df.tail()` - Inspect the final rows of the dataset.
* `df.shape()` - Determine the total number of rows and columns.
* `df.columns` - List all the features and variables available.
* `df.describe()` - Generate key statistical summaries like mean, median, and standard deviation.

### 2. Data Visualization
Key insights are communicated through visual plots generated with Matplotlib and Seaborn:
* **Pie Charts:** To show the proportional distribution of categorical data.
* **Bar Graphs:** To compare frequencies or values across different categories.
* **Line Charts:** To analyze trends and continuous changes across data points.

## Technologies Used

* Python 3
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Getting Started

### Prerequisites
Ensure you have Python installed along with the required libraries. You can install the dependencies using pip:

```bash
pip install pandas numpy matplotlib seaborn
```

### Running the Project
1. Clone this repository to your local machine.
2. Ensure your dataset is saved as `op.csv` in the same working directory.
3. Open the Jupyter Notebook file and execute the cells sequentially to see the data exploration and visualizations.
