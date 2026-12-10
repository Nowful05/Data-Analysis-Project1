# Beginner Data Analysis Project: Retail Sales & Customer Insights

A beginner-friendly, end-to-end project for learning how to turn retail sales data into useful business insights with **SQL, Python, and Power BI**. Use **Visual Studio Code (VS Code)** to work with the project files and **GitHub** to store and share your work.

## Project idea

Explore a small retail shop's sales to answer questions such as:

- Which products and categories earn the most revenue?
- How do sales change over time?
- Which regions perform best?
- Who are the returning customers?
- What actions could help the shop improve sales?

This is a practice project. Use a public sample dataset or make a small fictional dataset yourself. Do not upload private customer information.

## Tools and what each one does

| Tool | How it is used |
| --- | --- |
| SQL | Store, filter, join, and summarize sales data in a SQLite database. |
| Python | Clean and explore the data, calculate metrics, and export analysis-ready files. |
| Power BI Desktop | Build interactive charts and a dashboard from the cleaned files. |
| Visual Studio Code (VS Code) | Edit Python, SQL, and project documentation in one place. |
| Git and GitHub | Track changes and back up/share the project repository. |

> **Visual Studio or VS Code?** This guide uses Visual Studio Code, the lightweight editor commonly used for Python and SQL. You can use full Visual Studio if you prefer, but the setup may differ.

## Folder structure

```text
Data-Analysis-Project1/
├── data/
│   ├── raw/                 # Original CSV files; keep these unchanged
│   └── processed/           # Cleaned files for analysis and Power BI
├── docs/                    # Data dictionary, notes, and project decisions
├── notebooks/               # Optional Jupyter notebooks for exploration
├── powerbi/                 # Power BI report (.pbix) and dashboard notes
├── python/                  # Python cleaning and analysis scripts
├── reports/                 # Final charts, screenshots, and findings
├── sql/                     # SQL schema and analysis queries
├── requirements.txt         # Python packages used by the project
└── README.md
```

## Data fields to use

Use a CSV with one row per sale item and these columns (or document how your columns differ):

| Column | Example | Meaning |
| --- | --- | --- |
| `transaction_id` | `T1001` | Identifier for the transaction |
| `sale_date` | `2025-01-15` | Date of the sale |
| `customer_id` | `C025` | Fictional or anonymized customer identifier |
| `product` | `Notebook` | Product name |
| `category` | `Stationery` | Product category |
| `quantity` | `2` | Number of units sold |
| `unit_price` | `4.50` | Price per unit |
| `region` | `North` | Sales region |

Calculate revenue as `quantity * unit_price`. If your dataset has discounts, returns, or taxes, explain how you treat them in `docs/`.

## Setup

### 1. Install the tools

- Install [Git](https://git-scm.com/downloads).
- Install [Visual Studio Code](https://code.visualstudio.com/) and its **Python** extension.
- Install [Python](https://www.python.org/downloads/) (Python 3.10 or later is a good starting point).
- Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) if you use Windows. On other platforms, check Microsoft's current Power BI options; Power BI Desktop is not natively available for macOS.
- For SQLite, use Python's built-in `sqlite3` module, or install a SQLite editor such as DB Browser for SQLite.

### 2. Get the project from GitHub

In a terminal:

```bash
git clone https://github.com/Nowful05/Data-Analysis-Project1.git
cd Data-Analysis-Project1
code .
```

If the `code` command is unavailable, open VS Code and choose **File → Open Folder**, then select the cloned project folder.

### 3. Create a Python environment

Run these commands from the project root.

**Windows (PowerShell):**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS or Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

If activation is blocked, consult the Python documentation for your operating system or run the environment's Python executable directly. The `.venv` folder is local and should not be committed.

### 4. Add your data

Put the original CSV in `data/raw/`. Keep it unchanged so you can always return to the source. Save cleaned, derived data in `data/processed/`. Large, licensed, or sensitive datasets should not be committed; describe how to obtain them instead.

## Recommended workflow

1. **Understand the question:** Write down the business questions and define each metric.
2. **Inspect the source:** Record its origin, columns, date range, and any limitations in `docs/`.
3. **Analyze with SQL:** Create or import a SQLite database, then write queries in `sql/` for revenue, product performance, monthly trends, and regional comparisons.
4. **Clean with Python:** Use pandas to check missing values, duplicates, data types, and invalid quantities or prices. Export a clean CSV to `data/processed/`.
5. **Visualize with Power BI:** Import the processed CSV, create clear visuals and useful filters, and save the report in `powerbi/`.
6. **Share the findings:** Add a short summary and recommendations to this README or a report in `reports/`.
7. **Track your work:** Commit small, meaningful changes to Git and push them to GitHub.

## Beginner analysis checklist

- [ ] Confirm dates, data types, missing values, and duplicate rows.
- [ ] Define revenue consistently (`quantity * unit_price`, unless the dataset says otherwise).
- [ ] Compare revenue and quantity by product and category.
- [ ] Review monthly revenue trends and regional performance.
- [ ] Build a Power BI dashboard with clear titles, units, and filters.
- [ ] Write three evidence-based findings and one practical recommendation.
- [ ] Document assumptions and the source of the data.

## Python dependencies

Install the packages listed in `requirements.txt` after creating and activating the virtual environment. Add any additional package you use to that file so another person can reproduce your Python setup.

## Git basics

After making changes, review and save them:

```bash
git status
git add .
git commit -m "Add initial sales analysis"
git push
```

For collaborative work, create a feature branch and open a pull request instead of committing directly to the shared default branch.

## Project deliverables

- SQL scripts that answer documented questions.
- Python code or notebooks that validate, clean, and summarize the data.
- A Power BI report saved in `powerbi/` (if the file is too large, share a link or screenshots instead).
- A concise findings report with charts, assumptions, and recommendations.

## License

This project is released under the MIT License. Check the dataset's own license and terms before sharing data or derived material.
