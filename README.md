# Fintech Transaction & Customer Segmentation Analysis

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-EDA-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Exploratory_Sample_Notebook-blue?style=flat-square)

An exploratory Python and Jupyter Notebook analysis demonstrating transaction KPI computation, month-over-month revenue growth, payment-method share breakdown, and quantile-based customer segmentation on a sample fintech transaction dataset.

---

## Project Status & Data Note

- **Status:** Completed introductory exploratory data analysis (EDA) notebook.
- **Dataset Scope:** Uses a small included sample CSV (`transaction.csv`, 10 records from January–March 2024: 8 `Success`, 2 `Failed`) to demonstrate the analytical workflow. Results are illustrative only and do not represent live payment gateway or production financial data.

---

## Overview & Analytical Workflow

```mermaid
flowchart LR
    CSV[(transaction.csv)] --> Clean[Parse Dates & Filter status == 'Success']
    Clean --> KPI[Core KPIs: Total Revenue, Count, Avg Value]
    Clean --> MoM[Monthly Revenue & MoM Growth %]
    Clean --> Mix[Payment Method Share: UPI / Card / NetBanking]
    Clean --> Seg[Quantile Customer Segmentation via pd.qcut]
```

### Metrics & Visualizations (`fintechanalysis.ipynb`)
- **Sample KPIs (Successful Transactions Only):** 8 successful transactions, total value `11,800`, average value `1,475`.
- **Monthly Revenue & Growth:** Line plot of monthly successful revenue and bar chart of month-over-month percentage change.
- **Payment Channel Mix:** Donut chart comparing revenue share across `UPI`, `Card`, and `NetBanking`.
- **Customer Concentration & Segmentation:** Top-5 customers bar chart and 3-tier quantile segmentation (`Low Value`, `Medium Value`, `High Value` using `pandas.qcut`).

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `transaction.csv` | Sample transaction records (`transaction_id`, `customer_id`, `transaction_date`, `amount`, `transaction_type`, `status`) |
| `fintechanalysis.ipynb` | Data preparation, KPI calculations, segmentation logic, and Matplotlib charts |

---

## Technology Stack

- **Language:** Python 3.9+
- **Libraries:** `pandas`, `matplotlib`
- **Environment:** Jupyter Notebook

---

## Setup Instructions

```bash
git clone https://github.com/UmerTukdi/fintech-business-insights.git
cd fintech-business-insights
python -m venv .venv
```

Activate the environment:
```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and launch Jupyter:
```bash
pip install pandas matplotlib notebook
jupyter notebook
```

Open `fintechanalysis.ipynb` and run all cells sequentially with `transaction.csv` in the repository root.
