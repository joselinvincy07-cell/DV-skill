#  House Sales Data Analysis

##  Project Overview

This project focuses on analyzing house sales data using Python and Data Visualization techniques. It explores the relationship between property prices and different housing features, such as living area, property grade, waterfront status, and geographical location.

The project uses data analysis and visualization libraries to understand housing price patterns and present insights through meaningful graphs.

## Objectives

- Analyze house sales data using Python.
- Understand the relationship between living area and property prices.
- Compare property prices across different house grades.
- Analyze price differences between waterfront and non-waterfront properties.
- Visualize geographical property price distribution.
- Perform data cleaning and preprocessing.

##  Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Google Colab / Jupyter Notebook** – Development environment

##  Dataset

**Dataset Name:** KC House Sales Dataset (`kc_house_data.csv`)

The dataset contains house sales information, including:

- Price
- Living Area (sqft_living)
- Property Grade
- Waterfront Status
- Latitude
- Longitude

##  Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Inspected the dataset using `head()`, `tail()`, `info()`, and `describe()`.
3. Removed extra spaces from column names.
4. Converted important columns into numeric data types.
5. Removed missing values from selected columns.
6. Filtered out records with non-positive house prices and living areas.

##  Data Visualizations

This project includes four major visualizations:

### 1. Living Area vs Property Price
- Uses a regression plot.
- Shows the relationship between house living area and property price.

### 2. Price Distribution Across Property Grades
- Uses a box plot.
- Compares house prices across different property grades.

### 3. Price by Waterfront Status
- Uses a box plot.
- Compares prices of waterfront and non-waterfront properties.

### 4. Geographic Property Price Distribution
- Uses a scatter plot.
- Displays house locations using latitude and longitude.
- Represents property prices through different colors.

##  Project Structure

```text
House-Sales-Data-Analysis/
│
├── house_sales_data_dv_week_10.py
├── House_Sales_Data_DV_Week_10.ipynb
├── kc_house_data.csv
└── README.md
```

##  How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone <your-repository-url>
```

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

**Step 3:** Place the `kc_house_data.csv` dataset in the appropriate location.

**Step 4:** Open the Jupyter Notebook or Python file.

**Step 5:** Run the code to perform data analysis and generate visualizations.

**Note:** Update the dataset file path according to your system.

##  Expected Outcome

The project generates visual representations of house sales data to help understand:

- The relationship between living area and property prices.
- Price distribution across property grades.
- Differences in prices based on waterfront status.
- Geographical distribution of property prices.


