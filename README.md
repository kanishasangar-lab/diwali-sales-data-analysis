# Diwali Sales Data Analysis

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of Diwali sales data using Python. The objective is to understand customer purchasing behaviour, identify popular product categories, and analyze sales patterns across different customer segments.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Dataset
The dataset contains customer and sales-related information, including:
- User ID and Customer Name
- Gender and Age
- Marital Status
- State and Zone
- Occupation
- Product Category
- Number of Orders
- Purchase Amount

## Project Workflow
1. Imported the required Python libraries.
2. Loaded and explored the dataset.
3. Checked missing values and removed unnecessary columns.
4. Cleaned the dataset and handled data types.
5. Performed exploratory data analysis.
6. Created visualizations to identify customer and sales trends.

## Key Analysis & Data Visualizations

### 1. Gender Analysis

**Gender Distribution**

![Gender Distribution](visualizations/gender_distribution.webp)

**Sales by Gender**

![Sales by Gender](visualizations/sales_by_gender.webp)

### 2. Age Group Analysis

**Age Group Distribution**

![Age Group Analysis](visualizations/age_group_distribution.png)

**Age Group by Gender**

![Age Group by Gender](visualizations/age_group_by_gender.webp)

**Sales Amount by Age Group**

![Sales Amount by Age Group](visualizations/sales_amount_by_age_group.png)

### 3. Marital Status Analysis

**Marital Status Distribution**

![Marital Status](visualizations/marital_status_distribution.webp)

**Marital Status by Gender**

![Marital Status by Gender](visualizations/marital_status_by_gender.png)

### 4. Occupation Analysis

**Customer Distribution by Occupation**

![Occupation Analysis](visualizations/occupation_distribution.webp)

**Sales by Occupation**

![Occupation Sales](visualizations/sales_by_occupation.webp)

### 5. State-wise Analysis

**Orders by State**

![Orders by State](visualizations/orders_by_state.png)

### 6. Product Category Analysis

**Product Category Analysis**

![Product Category](visualizations/product_category_analysis.png)

**Product Category vs Orders**

![Product Category Orders](visualizations/product_category_vs_orders.png)
## Key Findings
- Female customers account for a larger share of buyers and purchasing amounts in the analysis.
- Customers in the 26–35 age group represent a major buyer segment.
- Uttar Pradesh, Maharashtra, and Karnataka are among the leading states by order volume.
- IT, Healthcare, and Aviation are among the occupations highlighted in the analysis.
- Food, Clothing, and Electronics are among the popular product categories.

## Project Structure

```text
diwali-sales-data-analysis/
│
├── data/
│   └── Diwali Sales Data.csv
│
├── notebooks/
│   └── diwali_sales_analysis.ipynb
│
├── images/
│   ├── gender_distribution.png
│   ├── sales_by_gender.png
│   ├── age_group_analysis.png
│   ├── age_group_by_gender.png
│   ├── marital_status.png
│   ├── marital_status_by_gender.png
│   ├── occupation_analysis.png
│   ├── occupation_sales.png
│   ├── orders_by_state.png
│   ├── product_category.png
│   └── product_category_orders.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone this repository.
2. Install the required Python libraries:

   `pip install -r requirements.txt`

3. Open the Jupyter Notebook.
4. Ensure the dataset is available in the correct folder.
5. Run the notebook cells to reproduce the analysis.

## Conclusion

This project demonstrates the application of Python in data cleaning, exploratory data analysis, data visualization, and identifying customer purchasing patterns. It provides insights into customer demographics and purchasing behaviour during Diwali sales.

## Author

**Kanisha Sangar**


