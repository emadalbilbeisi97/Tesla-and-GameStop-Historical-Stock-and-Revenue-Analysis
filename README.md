# Tesla and GameStop: Historical Stock and Revenue Analysis

**Prepared by: Emadaldin Albilbeisi**

Portfolio presentation of a guided data-analysis exercise comparing historical Tesla (TSLA) and GameStop (GME) share prices with quarterly revenue. The notebook keeps the original code-cell sequence while rewriting the explanatory text for a public portfolio.

> **Learning-project disclosure:** This work was completed while practicing data-analysis skills through Coursera and IBM Skills Network. It is presented as a learning project, not as an original course or data product.

## What this project does

- Downloads historical share-price data with `yfinance`.
- Retrieves quarterly revenue tables from the educational data pages linked below.
- Cleans the revenue values and plots both measures in separate static panels.
- Shows share prices through June 14, 2021, and revenue through April 30, 2021.

The figures are static comparisons, not an interactive dashboard. Price and revenue have different units and reporting frequencies; the charts do not imply that one causes the other.

## Data sources and limitations

- **Share prices:** Yahoo Finance via the `yfinance` Python package. Data availability and adjustments are controlled by that service and can change.
- **Tesla quarterly revenue:** [Skills Network educational data page](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm).
- **GameStop quarterly revenue:** [Skills Network educational data page](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/stock.html).

The revenue pages are static educational snapshots, not live financial filings. Check company filings for authoritative financial data. This project is for learning and is not investment advice.

## Run locally

1. Use Python 3.10 or later.
2. Create and activate a virtual environment.

   ```powershell
   py -3.10 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

   macOS/Linux users can activate the environment with
   `source .venv/bin/activate`.

3. Open `stock_revenue_analysis.ipynb` in VS Code or Jupyter and select the
   `.venv` Python kernel.
4. Run **Restart Kernel and Run All Cells**. An internet connection is
   required to retrieve the market and revenue data.

The notebook also includes a `%pip` cell for installing packages into the
active Jupyter kernel. `requirements.txt` is recommended for reproducible
environment setup outside the notebook.

## Results and Visualizations

### Tesla: Historical Share Price and Quarterly Revenue

![Tesla historical share price and quarterly revenue](./images/tesla_stock_revenue.png)

This visualization compares Tesla's historical closing share price with its quarterly revenue over the periods available in the project data. The chart shows both measures separately because they use different units and reporting frequencies.

### GameStop: Historical Share Price and Quarterly Revenue

![GameStop historical share price and quarterly revenue](./images/gamestop_stock_revenue.png)

This visualization compares GameStop's historical closing share price with its quarterly revenue over the periods available in the project data. It provides a static historical comparison and does not establish a relationship or causal effect between the two measures.

## Project structure

```text
portfolio/
├── README.md
├── requirements.txt
├── stock_revenue_analysis.ipynb
└── images/
    ├── gamestop_stock_revenue.png
    └── tesla_stock_revenue.png
```

## Attribution

The workflow was practiced as part of a guided Coursera / IBM Skills Network exercise. The revenue pages and `yfinance` data service are credited above. Assignment prompts and course instructions have been replaced with portfolio-oriented explanations.
