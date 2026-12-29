# Credit Risk Scorecard — Indian NBFCs

<div align="left">
  <img src="https://img.shields.io/badge/Excel-FFB000?style=flat-square&logo=microsoftexcel&logoColor=0A0D12" alt="Excel" />
  <img src="https://img.shields.io/badge/Power_BI-FFB000?style=flat-square&logo=powerbi&logoColor=0A0D12" alt="Power BI" />
  <img src="https://img.shields.io/badge/Desk-Credit_Risk-0A0D12?style=flat-square&labelColor=0A0D12&color=FFB000" alt="Credit Risk" />
</div>

## Overview

A fundamental credit-quality ranking model covering **8 Indian Non-Banking Financial Companies (NBFCs)** over a **5-year annual financial cycle**. The project standardizes financial disclosures from **Screener.in**, scores each issuer against sector benchmarks in a weighted **Microsoft Excel** model, and visualizes asset-quality trajectories and relative credit standing in **Power BI**.

---

## Scorecard Metrics (6 Core Ratios)

| Risk Pillar | Metric | Analytical Purpose |
| :--- | :--- | :--- |
| **Asset Quality** | `GNPA%` (Gross Non-Performing Assets) | Measures loan-book delinquency and credit impairment stress |
| **Capital Buffer** | `Capital Adequacy Ratio (CAR)` | Evaluates regulatory capital cushion available to absorb credit losses |
| **Balance-Sheet Leverage** | `Debt-to-Equity (D/E)` | Tracks gearing intensity and wholesale funding dependence |
| **Asset Profitability** | `Return on Assets (ROA)` | Captures core lending profitability across deployed assets |
| **Equity Return** | `Return on Equity (ROE)` | Measures shareholder return generation relative to leverage |
| **Earnings Cushion** | `Net Profit Margin` | Assesses bottom-line margin resilience after provisioning costs |

---

## Methodology

1. **5-Year Panel Compilation:** Compiled 5 years of annual financial ratios for 8 Indian NBFCs from Screener.in disclosures across all 6 metrics.
2. **Benchmark Scoring (`1–10` Scale):** Scored each NBFC from `1` to `10` per metric relative to industry benchmarks, adjusting for metric polarity (lower `GNPA%` and `D/E` earn higher scores; higher `CAR`, `ROA`, `ROE`, and `Net Profit Margin` earn higher scores).
3. **Weighted Excel Credit Model:** Combined metric-level scores into a weighted composite scorecard ranking all 8 NBFCs by overall credit quality.
4. **Power BI Risk Surveillance Dashboard:** Built an interactive dashboard featuring multi-year **NPA trend lines** and a **credit-risk scatter plot**, surfacing the **top 3 creditworthy NBFCs** at a glance.

---

## Author

**Sanika Patil**
PGDM Finance (Batch 2025–2027), N. L. Dalmia Institute of Management Studies & Research
[@sanikapatil-fin](https://github.com/sanikapatil-fin) · [LinkedIn](https://www.linkedin.com/in/sanikapatilfin/) · [sanika.anil.patil@nldalmia.edu.in](mailto:sanika.anil.patil@nldalmia.edu.in)
