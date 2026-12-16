# 📊 Tata Data Visualisation: Empowering Business with Effective Insights (Task 3)

## 🚀 Project Overview
This repository contains my Python-based visual analytics solution for **Task 3 (Creating Effective Visuals)** of the **Tata Group Data Visualisation Virtual Experience Program** on Forage. 

Using an online retail transaction dataset, this project translates raw sales data into executive-ready insights tailored for the **CEO** and **CMO** to guide revenue forecasting, international market expansion, and high-value customer retention.

---

## 🛠️ Tech Stack & Tools
* **Language:** Python 3
* **Environment:** Google Colab (Jupyter Notebooks)
* **Libraries:** `Pandas`, `Matplotlib`, `Seaborn`, `Plotly`

---

## 🧹 Data Cleaning & Preparation
Before building the visuals, strict data quality rules were enforced to ensure executive accuracy:
* **Removed Invalid Transactions:** Filtered out cancelled orders (`Quantity < 1`) and zero/negative pricing anomalies (`UnitPrice <= 0`).
* **Feature Engineering:** Created a `Revenue` metric (`Quantity × UnitPrice`) and extracted `Year` and `Month` time-series attributes from `InvoiceDate`.

---

## 📂 Repository Structure & Business Questions

Each business question is modularized into an independent, reproducible Google Colab notebook:

| Notebook | Executive Stakeholder | Business Objective | Visualization Type |
| :--- | :--- | :--- | :--- |
| **[`Question_1.ipynb`](./Question_1.ipynb)** | **CEO** | Analyze monthly revenue seasonality across **2011** to inform next year's revenue forecast. | Time-Series Line Chart |
| **[`Question_2.ipynb`](./Question_2.ipynb)** | **CMO** | Identify the **Top 10 revenue-generating countries** (excluding the UK) alongside unit volume sold. | Dual-Axis Grouped Bar Chart |
| **[`Question_3.ipynb`](./Question_3.ipynb)** | **CMO** | Pinpoint the **Top 10 highest-revenue customers** to drive VIP retention and loyalty strategies. | Ranked Horizontal Bar Chart |
| **[`Question_4.ipynb`](./Question_4.ipynb)** | **CEO** | Visualize **global product demand** (excluding the UK) in a single geographic view to spot expansion opportunities. | Interactive Choropleth World Map |

---

## 💡 Key Executive Insights
1. **Strong Q4 Seasonal Surge (2011):** Revenue remained steady from January to August before climbing sharply in **September** and peaking in **November**, highlighting critical Q4 holiday demand for inventory and cash-flow planning.
2. **European Markets Lead International Growth:** Excluding the United Kingdom, **Netherlands, EIRE (Ireland), Germany, and France** dominate both total revenue and unit demand—making them prime targets for localized marketing campaigns.
3. **High Revenue Concentration Among Top Accounts:** A small group of top-tier wholesale/repeat customers drives substantial revenue, underscoring the importance of dedicated account management and retention incentives.
4. **Untapped Global Footprint:** Beyond Western Europe, markets like **Australia and Japan** show promising demand, while large parts of North America and Asia represent untapped expansion opportunities.

---

## ▶️ How to Run
1. Click any `.ipynb` notebook link in the table above.
2. Select **"Open in Colab"** at the top of the notebook preview.
3. Upload the `Online Retail` dataset when prompted and run all cells to generate the visuals.
