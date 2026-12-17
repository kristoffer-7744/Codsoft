# Task 5 - Web Scraping and Data Collection

## CodSoft Data Analytics Internship

### 1. Project Objective

The objective of this task is to collect publicly available data from a website using Python web scraping libraries, extract structured information, clean and organize the collected data, and prepare it for further analysis.

### 2. Project Overview

This project uses the **Books to Scrape** practice website to collect book information across multiple catalogue pages.

A Python scraper was developed using Requests and BeautifulSoup to extract book details and store them in a structured dataset.

### 3. Tools and Technologies

- Python
- Requests
- BeautifulSoup
- Pandas
- Jupyter Notebook

### 4. Data Collection

The scraper collected data from all 50 catalogue pages, extracting 1,000 book records.

The following information was collected:

| Column | Description |
|---|---|
| Title | Book title |
| Price | Book price |
| Rating | Customer rating |
| Availability | Stock availability |
| Product URL | Individual book page URL |

### 5. Data Cleaning and Preprocessing

The collected data was converted into a Pandas DataFrame and checked for consistency.

The following operations were performed:

- Converted book prices from currency-formatted text into numeric values.
- Converted word-based ratings into numerical values (1–5).
- Inspected repeated book titles to distinguish repeated names from duplicate records.
- Organized the extracted information into structured columns.
- Exported the processed dataset into CSV format.

### 6. Dataset Summary

- **Source:** Books to Scrape
- **Total Records Collected:** 1,000
- **Total Features:** 5
- **Output Format:** CSV
- **Output File:** `books_scraped.csv`

### 7. Project Structure

```text
Task-5/
│
├── Task-5-Web-Scraping.ipynb
├── books_scraped.csv
└── README.md
```

### 8. How to Run

1. Install the required libraries:

   `pip install requests beautifulsoup4 pandas matplotlib seaborn`

2. Open `Task-5-Web-Scraping.ipynb` using Jupyter Notebook or JupyterLab.
3. Run the notebook cells sequentially to collect and process the data.
4. The scraped dataset will be exported as `books_scraped.csv`.

### 9. Conclusion

This project provided practical experience in web scraping, HTML parsing, data extraction, pagination, data cleaning, and structured dataset creation using Python.

The collected dataset provides a foundation for further exploratory data analysis, including price distribution, rating patterns, and book availability.

### Author

**Saikrishna Irmalwar**  
CodSoft Data Analyst Intern
