# Task 2 - Exploratory Data Analysis (EDA)

## CodSoft Data Analytics Internship

### 1. Project Objective

The objective of this task is to perform Exploratory Data Analysis (EDA) on the Superstore dataset to understand sales performance, identify trends, examine relationships between variables, and discover unusual patterns using Python.

### 2. Dataset Overview

- **Dataset:** Superstore Sales Dataset
- **Total Records:** 10,194
- **Total Columns:** 23
- **Tools Used:** Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

### 3. Analysis Performed

- **Business Metrics:** Calculated total sales, profit, orders, customers, quantity, average order value, and profit margin.
- **Descriptive Statistics:** Examined mean, median, minimum, maximum, and standard deviation.
- **Category Analysis:** Compared sales and profit across product categories.
- **Regional Analysis:** Evaluated sales and profit across different regions.
- **Sales Trend Analysis:** Examined monthly sales performance using line charts.
- **Discount vs Profit:** Compared avhoerage profit across different discount levels.
- **Outlier Detection:** Used histograms, the IQR method, and boxplots to identify unusual values.

### 4. Key Findings

**A. Category Performance**

- Technology generated the highest sales and profit.
- Furniture generated the second-highest sales but the lowest profit.
- Office Supplies generated lower sales than Furniture but considerably higher profit.

**B. Regional Performance**

- West was the leading region in both sales and profit.
- East ranked second in sales and profit.
- South recorded the lowest sales.
- Central recorded the lowest profit.

**C. Monthly Sales Trend**

- Monthly sales showed considerable fluctuations.
- Several strong sales peaks appeared during 2025 and 2026.
- Sales did not follow a consistent month-to-month growth pattern.

**D. Discount and Profit Analysis**

- The 10% discount level recorded the highest average profit of approximately 94.79.
- Average profit remained positive at discount levels up to 20%.
- Discount levels of 30% and above showed negative average profit.
- The 50% discount level recorded the lowest average profit of approximately -310.70.

These observations suggest an association between higher discount levels and lower profitability. However, discounts alone cannot be identified as the cause of losses.

**E. Outlier Detection**

The IQR method identified the following potential outliers:

| Column   | Outlier Count |
| -------- | ------------: |
| Sales    |         1,183 |
| Quantity |           175 |
| Discount |           874 |
| Profit   |         1,913 |

These observations were retained for investigation rather than automatically removed.

### 5. Conclusion

The exploratory data analysis helped identify differences in category and regional performance, monthly sales fluctuations, discount-profit relationships, and unusual transactions.

Technology and the West region emerged as the strongest performers in terms of sales and profit.

The analysis also indicated that higher discount levels were associated with lower average profits, highlighting an area that may require further business investigation.

Overall, this task provided practical experience in data exploration, statistical summaries, visualization, and identifying business insights using Python.

### 6. Files Included

- `Task_2_EDA.ipynb` - EDA implementation and visualizations.
- `README.md` - Summary of the analysis and key findings.

### Author

**Krishna Irmalwar**
CodSoft Data Analytics Intern
