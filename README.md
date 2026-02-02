Retail Optimization: Vendor Performance & Pricing Analysis

📌 Project Overview
This project aims to improve retail operations by examining vendor performance and product profitability. The objective was to identify valuable vendors, look at profit margins, and offer recommendations for inventory and pricing strategies based on data.

The project follows a complete data pipeline: Raw Data Ingestion → PostgreSQL Management → SQL Extraction → Python EDA → Statistical Validation → Dashboard Reporting.

🛠️ Tech Stack
 - Database: PostgreSQL (Relational storage for six core datasets)

 -Data Extraction: SQLAlchemy and SQL (Joins, aggregations, filtering)

 -Analysis: Python (Pandas, NumPy)

 -Statistics: SciPy (T-Tests for performance validation)

Visualization: Matplotlib, Seaborn, Power BI, and Excel (for the final dashboard)

📊 Key Insights & Results
Based on the analysis of about $441.41 million in total sales, we discovered the following insights:

 -Profitability: The total profit margin is 38.72%, resulting in a gross profit of $134.07 million.

 -Top Contributors: A small group of vendors accounts for a large part of the business. DIAGEO NORTH AMERICA INC is the top vendor, significantly impacting total sales.

 -Vendor Efficiency: Through stock turnover analysis, we found that vendors like Dunn Wine Brokers and Circa Wines are efficient in moving inventory.

 -Capital Risk: The analysis revealed $2.71 million in Unsold Capital, showing areas where inventory is stagnant and needs pricing adjustments.

 -Statistical Significance: T-tests were conducted to compare vendor groups, confirming that differences in profit margins were significant and not random.

📂 Repository Structure
Because the raw datasets are larger than GitHub's file size limits, this repository focuses on the analytical logic:

 -01_extraction.ipynb: Logic for connecting to PostgreSQL and retrieving optimized data frames.

 -02_vendor_performance_EDA.ipynb: Detailed Exploratory Data Analysis, statistical testing, and visualization.

 -Dashboard.pdf: A high-level visual overview of the key performance indicators.

README.md: Project documentation.

⚙️ Data Pipeline Details
1.Staging: Six relational tables were imported into a local PostgreSQL instance to efficiently manage large-scale joins.

2.Querying: SQL was used to aggregate raw transaction data into a vendor_sales_summary format, minimizing data size before loading into Python.

3.Refinement: Missing values were addressed, and feature engineering was performed, such as calculating Profit Margins and Stock Turnover within Pandas.

4.Testing: The scipy.stats library was used to conduct independent t-tests on vendor categories to confirm different performance tiers.

🚀 How to Use
1.Clone the repo: git clone https://github.com/yourusername/retail-optimization.git

2.Install dependencies: pip install pandas sqlalchemy psycopg2 seaborn scipy

3.Database Note: To run the notebooks, you will need a local PostgreSQL instance. Update the create_engine connection string in the notebooks with your local credentials.

4.View Results: Open output/Dashboard.pdf for the executive summary of the findings.

## 📚 Acknowledgements
* This project was inspired by the Vendor Performance Data Analytics End-To-End Project tutorial by Tech Classes on YouTube.
* While the core analysis follows the tutorial's logic, I extended the project by:
    * Migrating the raw data from CSV to a **PostgreSQL** relational database.
    * Automating data extraction using **SQLAlchemy**.
