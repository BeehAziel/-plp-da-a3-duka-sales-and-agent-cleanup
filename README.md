# PLP Data Analysis Assignment 3
## Duka Sales Exploration and Agent Transaction Cleanup

### Project Overview

This project focuses on exploring retail sales data and cleaning agent transaction records using Python, Pandas, and NumPy.

The first notebook analyses Duka sales across five branches, identifying revenue trends, product performance, branch performance, and sales patterns. It also exports filtered sales records and creates an Excel workbook for further analysis.

The second notebook cleans agent transaction records by removing duplicates, standardizing transaction types, handling missing values, converting dates, identifying potential outliers, and merging agent information. A reusable cleaning pipeline is also developed.

### Tools and Technologies

- Python
- Pandas
- NumPy
- Google Colab
- Microsoft Excel
- GitHub

### Project Files

- `generate_data.py` – Generates the Duka sales dataset.
- `duka_sales_exploration.ipynb` – Explores and analyses Duka sales.
- `excel/duka_branch_summary.xlsx` – Excel workbook containing sales analysis.
- `outputs/premium_online_coast_capital.csv` – Filtered premium online sales.
- `cleaning_pipeline.py` – Reusable agent transaction cleaning function.
- `agent_cleanup.ipynb` – Agent transaction cleaning and analysis.
- `outputs/agent_transactions_clean.csv` – Final cleaned transaction dataset.
- `requirements.txt` – Required Python libraries.

### Key Findings

1. Nairobi recorded the highest Duka branch revenue at KES 26,106,100.
2. Laptops generated the highest product revenue at KES 41,535,000.
3. Seven agent transactions worth KES 27,156 were linked to an unknown agent ID, AG099.

### How to Run

1. Clone or download this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open the notebooks using Google Colab or Jupyter Notebook.
4. Run the notebook cells in order.

### Data Privacy

The datasets used in this project are generated for educational analysis. In real financial systems, transaction data should be protected through appropriate access controls, secure storage, data minimization, and compliance with Kenya's Data Protection Act, 2019.

### Author

PLP Data Analysis Assignment 3
