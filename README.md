# 📊 End-to-End Retail Analytics & Margin Optimization

<div align="center">
  
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)

  <p>An end-to-end Data Analytics project showcasing skills in <b>SQL</b>, <b>Python</b>, and <b>Power BI</b>.</p>
  <p>
    👤 <b>Author:</b> Jayesh Muley &nbsp;|&nbsp; 
    🔗 <b>GitHub:</b> <a href="https://github.com/jayesh3103">@jayesh3103</a>
  </p>
</div>

---

## 📖 Project Overview

This project analyzes a retail company's sales data to extract meaningful business insights regarding revenue, profit margins, regional performance, and the impact of discounts. The complete workflow covers data cleaning, database querying, and interactive visualization to deliver actionable strategic recommendations for optimizing business margins.

## ✨ Key Features

- **Data Processing & EDA:** Automated data cleaning and exploratory data analysis using Python (`pandas`, `numpy`, `matplotlib`, `seaborn`).
- **Database Management & SQL Analytics:** Comprehensive relational database schema with advanced SQL queries to uncover business insights.
- **Interactive Dashboards:** A fully functional Power BI dashboard providing actionable insights for non-technical stakeholders.
- **Strategic Reporting:** Detailed analysis report identifying key areas for profit optimization.

## 🛠️ Tech Stack & Tools

- **Data Processing & EDA:** Python (Pandas, NumPy)
- **Data Visualization:** Python (Matplotlib, Seaborn), Power BI
- **Database Management & Querying:** SQL (MySQL/PostgreSQL compatible)
- **Version Control:** Git & GitHub

## 📂 Project Structure

```text
.
├── data/
│   ├── sales_data.csv                 # Raw dataset (Ensure this is placed here)
│   ├── sales_data_cleaned.csv         # Cleaned dataset (Generated via Python)
│   └── summary_statistics.csv         # Aggregate stats (Generated via Python)
├── SQL Query/
│   ├── create_tables.sql              # DDL schema definition
│   └── data_analysis.sql              # Complex analytical SQL queries
├── Python/
│   ├── data_cleaning_eda.py           # Python script for ETL & EDA
│   └── visualizations/                # Auto-generated plots from Python
├── customer_behavior_dashboard.pbix   # Interactive Power BI Dashboard
├── project_report.md                  # Detailed final analysis report
└── README.md                          # This file
```

## 💡 Key Business Insights Discovered

1. **Discounting Strategy Flaw**: Higher discounts (above 20%) severely cannibalize profits without a proportionate increase in sales volume.
2. **Category Stars**: The 'Technology' category drives the highest profit margins despite having lower order volume than 'Office Supplies'.
3. **Regional Weakness**: Specific sub-regions consistently underperform, identifying clear expansion or consolidation targets.

_(Check the [`project_report.md`](project_report.md) for the full detailed analysis)._

## 🚀 How to Run This Project Locally

### 1. Clone the Repository
```bash
git clone https://github.com/jayesh3103/Retail-Sales-Analytics-Pipeline.git
cd Retail-Sales-Analytics-Pipeline
```

### 2. Set Up the Environment
Install the required Python dependencies:
```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Run the Python Analysis
Place your raw `sales_data.csv` inside the `data/` directory, then execute the data cleaning script:
```bash
cd Python
python data_cleaning_eda.py
```
This will generate cleaned datasets and exploratory visualizations in the `Python/visualizations/` folder.

### 4. Run SQL Analysis
Execute the SQL scripts located in the `SQL Query/` directory in your preferred SQL client (e.g., MySQL Workbench, DBeaver) against the generated clean CSV data.
- Run `create_tables.sql` first to establish the database schema.
- Run `data_analysis.sql` to execute the analytical queries.

### 5. View the Dashboard
Open the `customer_behavior_dashboard.pbix` file in **Power BI Desktop** to explore the interactive dashboard.

---

## 📬 Contact

For any questions or feedback, feel free to reach out:
- **Name:** Jayesh Muley
- **GitHub:** [@jayesh3103](https://github.com/jayesh3103)

<div align="center">
  <i>Developed with ❤️ by Jayesh Muley</i>
</div>
