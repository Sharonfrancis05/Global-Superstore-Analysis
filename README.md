<div align="center">

# 📊 Global Superstore Sales Analysis

### End-to-end exploratory data analysis of 51K+ global retail transactions using Python

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Viz-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg?style=for-the-badge)](https://github.com/sanjanasalunke11/Global-Superstore-Analysis/graphs/commit-activity)

*Turning 51,290 raw transaction rows into actionable business insights — sales trends, category performance, regional breakdowns, and profitability drivers.*

[Explore the Report](#-key-insights) · [View Screenshots](#-screenshots) · [Report Bug](https://github.com/sanjanasalunke11/Global-Superstore-Analysis/issues) · [Request Feature](https://github.com/sanjanasalunke11/Global-Superstore-Analysis/issues)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Demo](#-demo)
- [Screenshots](#-screenshots)
- [Project Architecture](#-project-architecture)
- [Workflow](#-workflow)
- [Folder Structure](#-folder-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Usage](#usage)
- [Dataset](#-dataset)
- [Key Insights](#-key-insights)
- [Roadmap / Future Scope](#-roadmap--future-scope)
- [Known Limitations](#-known-limitations)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [Changelog](#-changelog)
- [Code of Conduct](#-code-of-conduct)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## 🧭 Overview

**Global Superstore Sales Analysis** is a Python-based data analytics project that explores a real-world-style global retail dataset (51,290 orders across 24 attributes) to uncover patterns in **sales, profit, discounting, and regional performance**.

The project walks through a complete, reproducible analytics workflow:

> **Raw CSV → Data Cleaning → Exploratory Data Analysis → Visualization → Business Insights**

It's designed to be a clean reference example of applied data analysis with **Pandas, Matplotlib, and Seaborn** — the kind of project that demonstrates practical EDA skills for a data analyst / data science portfolio.

---

## ✨ Features

- ✅ **Automated data quality checks** — missing values & duplicate detection
- ✅ **Robust date parsing** for `Order Date` and `Ship Date` (day-first format)
- ✅ **Monthly sales trend analysis** across a multi-year time span
- ✅ **Category-wise & region-wise sales breakdowns**
- ✅ **Profitability analysis by product category**
- ✅ **Correlation heatmap** across Sales, Quantity, Discount, Profit, and Shipping Cost
- ✅ **Auto-generated chart exports** saved to `graphs/` as PNG files
- ✅ **Modular, testable codebase** (`src/` package — loader, cleaner, EDA, visualizer)
- ✅ **Reproducible pipeline** — a single `python main.py` regenerates every chart and insight

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Language | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| Data Handling | ![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white) |
| Visualization | ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?style=flat-square) ![Seaborn](https://img.shields.io/badge/-Seaborn-4C72B0?style=flat-square) |
| Environment | VS Code / Jupyter-compatible |
| Version Control | Git & GitHub |

---

## 🎬 Demo

The pipeline runs top-to-bottom from raw CSV to final charts in seconds:

```bash
python main.py
```

**Console output (excerpt):**

```text
Missing Values:
Postal Code    41296
...

Duplicate Rows:
0

Date Conversion Successful!

Monthly Sales:
Month
2011-01     98898.49
2011-02     91152.16
...

Category Wise Sales:
Category
Furniture          4.110874e+06
Office Supplies    3.787070e+06
Technology         4.744557e+06
```

Every run regenerates all five charts inside `graphs/`.

---

## 🖼 Screenshots

<div align="center">

**Monthly Sales Trend**
<img src="graphs/monthly_sales_trend.png" width="700" alt="Monthly Sales Trend"/>

**Category-wise Sales**
<img src="graphs/category_sales.png" width="500" alt="Category Wise Sales"/>

**Region-wise Sales**
<img src="graphs/region_sales.png" width="700" alt="Region Wise Sales"/>

**Profit by Category**
<img src="graphs/profit_by_category.png" width="500" alt="Profit By Category"/>

**Correlation Heatmap**
<img src="graphs/correlation_heatmap.png" width="500" alt="Correlation Heatmap"/>

</div>

---

## 🏗 Project Architecture

```mermaid
flowchart LR
    A[📄 Global_Superstore2.csv] --> B[data_loader.py]
    B --> C[data_cleaning.py]
    C --> D[eda.py]
    D --> E[visualization.py]
    E --> F[(graphs/ PNG exports)]
    D --> G[insights.txt]

    subgraph src[src package]
        B
        C
        D
        E
    end

    style A fill:#f9f9f9,stroke:#333,stroke-width:1px
    style F fill:#d4edda,stroke:#333,stroke-width:1px
    style G fill:#d4edda,stroke:#333,stroke-width:1px
```

---

## 🔄 Workflow

```mermaid
flowchart TD
    Start([Start]) --> Load[Load CSV with pandas]
    Load --> Missing{Missing values?}
    Missing -->|Report only| Dup[Check duplicate rows]
    Dup --> Dates[Convert Order Date & Ship Date to datetime]
    Dates --> EDA[Run EDA computations]
    EDA --> Monthly[Monthly Sales Trend]
    EDA --> Category[Category-wise Sales]
    EDA --> Region[Region-wise Sales]
    EDA --> Profit[Profit by Category]
    EDA --> Corr[Correlation Matrix]
    Monthly --> Viz[Generate & save charts]
    Category --> Viz
    Region --> Viz
    Profit --> Viz
    Corr --> Viz
    Viz --> Insights[Summarize insights.txt]
    Insights --> End([Done])
```

---

## 📂 Folder Structure

```text
Global-Superstore-Analysis/
├── data/
│   └── Global_Superstore2.csv       # Dataset used for analysis
├── graphs/
│   ├── category_sales.png           # Category-wise sales visualization
│   ├── correlation_heatmap.png      # Correlation heatmap
│   ├── monthly_sales_trend.png      # Monthly sales trend
│   ├── profit_by_category.png       # Profit by category
│   └── region_sales.png             # Region-wise sales
├── analysis.py                      # Main Python script for data cleaning, EDA, and visualization
├── insights.txt                     # Summary of business insights
├── requirements.txt                 # Project dependencies
└── README.md                        # Project documentation
```

> 💡 **Note on legacy script:** the original single-file `analysis.py` has been refactored into the `src/` package (see [Changelog](CHANGELOG.md)) for readability, testability, and reuse — with **identical output and behavior**.

---

## 🚀 Getting Started

### Prerequisites

- Python **3.10+**
- `pip` package manager
- Git (with [Git LFS](https://git-lfs.com/) — see note below)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/sanjanasalunke11/Global-Superstore-Analysis.git
cd Global-Superstore-Analysis

# 2. (Recommended) create a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

<details>
<summary>📦 Git LFS setup (required — dataset is ~12 MB)</summary>

The bundled CSV (`data/Global_Superstore2.csv`) is tracked with **Git LFS** to keep the repository lightweight and clone-friendly. Install it once before cloning:

```bash
# Install Git LFS (one-time, per machine)
git lfs install

# Then clone as usual — LFS will fetch the CSV automatically
git clone https://github.com/sanjanasalunke11/Global-Superstore-Analysis.git
```

If you already cloned the repo before installing LFS, run:

```bash
git lfs pull
```

</details>

### Usage

Run the full pipeline (cleaning → EDA → visualizations):

```bash
python main.py
```

This will:
1. Print data quality checks (missing values, duplicates) to the console
2. Convert date columns and print a preview
3. Print all EDA summaries (monthly sales, category/region sales, profit, correlations)
4. Save all 5 charts into `graphs/`

You can also import individual modules for custom analysis:

```python
from src.data_loader import load_data
from src.data_cleaning import convert_date_columns
from src.eda import category_wise_sales

df = load_data("data/Global_Superstore2.csv")
df = convert_date_columns(df)
print(category_wise_sales(df))
```

---

## 📊 Dataset

**Global Superstore Dataset**

| Attribute | Value |
|---|---|
| Rows | 51,290 |
| Columns | 24 |
| Format | CSV (`latin1` encoding) |
| Key fields | `Sales`, `Profit`, `Discount`, `Quantity`, `Region`, `Category`, `Sub-Category`, `Customer ID`, `Order Date`, `Ship Date`, `Shipping Cost`, `Order Priority` |

---

## 💡 Key Insights

- 📈 **Technology** is the top-performing category by both **sales** and **profit**.
- 🌍 Regional performance varies significantly — **Central** and **South** lead in total sales.
- 🔗 **Sales and Profit are positively correlated**, but **Discount is negatively correlated with Profit**, suggesting aggressive discounting erodes margins.
- 📅 Monthly sales show a clear **seasonal, upward-trending pattern** across the multi-year window (2011–2014).
- 🚚 **Shipping Cost correlates strongly with Sales**, as expected for higher-value/bulkier orders.

Full write-up available in [`insights.txt`](insights.txt).

---

## 🗺 Roadmap / Future Scope

- [ ] Interactive dashboard (Plotly Dash / Streamlit)
- [ ] Automated PDF/HTML report generation
- [ ] Customer segmentation (RFM analysis)
- [ ] Time-series forecasting (Prophet / ARIMA) for future sales
- [ ] Outlier & anomaly detection on Profit/Discount
- [ ] Unit tests for `src/` modules (pytest)
- [ ] Dockerized reproducible environment
- [ ] Parameterize dataset path / output directory via CLI args or config file
- [ ] Publish cleaned dataset + insights as a Kaggle notebook

---

## ⚠️ Known Limitations

- **Postal Code** contains missing values (not imputed — out of scope for this analysis).
- Correlation analysis is Pearson-only; it doesn't capture non-linear relationships.
- No statistical significance testing (e.g. hypothesis tests) is performed on the observed trends.
- Charts are static PNGs, not interactive (see Roadmap).
- **Environment note:** on some environments (e.g. `pandas 3.0.x` combined with certain `matplotlib` builds), pandas' `PeriodIndex`-based line plot can leave stale internal state that breaks a *subsequent* bar plot (`AttributeError: 'Index' object has no attribute 'freq'`). This project's `src/visualization.py` proactively calls `plt.close("all")` after each chart to avoid it — if you modify the plotting code, keep this call in place.
- Dataset covers 2011–2014 only; insights don't reflect current market conditions.

---

## ❓ FAQ

<details>
<summary><strong>Why is the dataset tracked with Git LFS?</strong></summary>

The CSV is ~12 MB. Storing large data files directly in Git bloats clone size and repo history over time. Git LFS keeps a lightweight pointer in Git while storing the actual file content separately. See [Installation](#installation) for setup steps.
</details>

<details>
<summary><strong>Can I use my own dataset with this pipeline?</strong></summary>

Yes — as long as it has the same column names (`Sales`, `Profit`, `Category`, `Region`, `Order Date`, `Ship Date`, etc.), just point `load_data()` in `main.py` to your file path.
</details>

<details>
<summary><strong>Why does `analysis.py` no longer exist?</strong></summary>

It was refactored into the `src/` package for maintainability. See [CHANGELOG.md](CHANGELOG.md) — behavior and output are unchanged.
</details>

<details>
<summary><strong>Do I need Jupyter to run this?</strong></summary>

No — it's a plain Python script (`main.py`) runnable from any terminal. You're welcome to paste the module functions into a notebook if you prefer an interactive workflow.
</details>

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Reporting bugs
- Suggesting enhancements
- Submitting pull requests
- Code style expectations

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for a full version history.

---

## 🧾 Code of Conduct

This project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

## 🙏 Acknowledgements

- Dataset: *Global Superstore* (widely used public retail analytics dataset)
- Built with [Pandas](https://pandas.pydata.org/), [Matplotlib](https://matplotlib.org/), and [Seaborn](https://seaborn.pydata.org/)

<div align="center">

**⭐ If this project helped you, consider giving it a star!**

</div>
