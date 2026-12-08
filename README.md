# Amazon-UK-Marketplace-PowerBI-Analytics
End-to-end 4-page Power BI BI solution analyzing Amazon UK sales, Prime Day impact, product return risks, and customer CLV using advanced DAX.
<div align="center">

# 📊 Amazon UK Marketplace Sales, Product & Customer Analytics
### End-to-End Business Intelligence & Advanced DAX Solution in Power BI

![Power BI](https://shields.io)
![DAX](https://shields.io)
![Data Modeling](https://shields.io)
![Status](https://shields.io)

<br>

<img src="sales%20overview.png" alt="Amazon UK Executive Sales Dashboard Preview" width="100%" style="border-radius: 10px;"/>

</div>

---

## 📌 Executive Summary
This project presents a **4-page interactive Power BI Business Intelligence dashboard** analyzing **Amazon UK Marketplace** operations from **January to October 2026**. Designed for executive leadership, category managers, and operations teams, the report uncovers actionable insights across **gross revenue (£182.95K)**, **net profit (£100.84K)**, **July Prime Day promotional trade-offs**, **SKU return risks**, and **Prime subscription loyalty**.

---

## 🎯 Key Business Metrics at a Glance

| Business Domain | Primary KPI | Performance | Strategic Insight |
| :--- | :--- | :--- | :--- |
| **Executive Sales** | Total Gross Revenue | **£182.95K** | `+29.4%` MoM growth; London leads at **£40K** |
| **Profitability** | Net Profit & Margin | **£100.84K (55.12%)** | Prime Day discounts dip margin from `~56%` to `50.68%` |
| **Product Health** | Return Rate & Rating | **8.55% / 4.14★** | **5K** units sold across `1,396` verified reviews |
| **Prime Loyalty** | Prime Revenue Share | **60.4% (£110.44K)** | **90.45%** repeat purchase rate; **£233.06** avg CLV |
| **Prime Day Surge** | July Revenue Lift | **£28.28K (+64.5%)** | Single month drives **15.5%** of 10-month sales |

---

## 🏗️ Data Architecture & Star Schema Model
The semantic model follows **Star Schema** best practices connecting a central fact table to three dimension tables (documented in [`data_dictionary.csv`](data_dictionary.csv)):
* **[`orders.csv`](orders.csv) (Fact Table):** ~3,000 unique orders (~5,000 line items) tracking revenue, COGS, net profit, discount depth, shipping tiers, and fulfillment status.
* **[`products.csv`](products.csv) (Dimension Table):** Multi-brand catalog across 6 departments (*Electronics, Home & Kitchen, Sports & Outdoors, Office Products, Beauty & Personal Care, Books*).
* **[`customers.csv`](customers.csv) (Dimension Table):** 800 UK registered buyers enriched with geographic region, Prime subscription status, and custom DAX RFM-style loyalty tiers.
* **`Calendar_Table` (DAX Date Dimension):** Custom time-intelligence table supporting `MTD`, `QTD`, `YTD`, and dynamic month-over-month variance tracking.

---

## 🖥️ Dashboard Walkthrough & Visual Insights

### 1️⃣ Executive Sales Overview
> *Tracks top-line revenue trajectory, regional market dominance, and category rank shifts.*

![Executive Sales Overview](sales%20overview.png)

* **Regional Dominance:** **London (£40K)**, **North West (£26K)**, and **South East (£25.16K)** generate over **50%** of total UK sales.
* **Department Pillars:** **Electronics (31%)** and **Home & Kitchen (26%)** drive **57%** of marketplace revenue.
* **Volume vs. Margin Trade-Off:** Dual-axis combo analysis reveals that while **July Prime Day** hits peak order volume, heavy discounting compresses profit margin to **50.68%**.

---

### 2️⃣ Product & Category Performance
> *Evaluates discount elasticity, brand profitability, and SKU-level return risks.*

![Product & Category Performance](product%20performance.png)

* **AI Root-Cause Drill-Down:** Implemented an interactive **Decomposition Tree** splitting **£100.84K Net Profit** across `Category → Brand → Product Name`.
* **Discount Elasticity:** Scatter analysis compares regular baseline discounts (**3.79%**) against Prime Day promotional pricing (**12.3%**).
* **Risk Monitoring:** Conditional formatting heatmaps highlight high-return categories to support vendor quality reviews.

---

### 3️⃣ Customer & Prime Membership Analytics
> *Measures subscription retention, checkout preferences, and customer lifetime value.*

![Customer & Prime Membership Analytics](customer%26prime.png)

* **Prime Subscription Engine:** Prime members generate **60.4% (£110.44K)** of total revenue through higher order frequency rather than higher basket size (**£61.05 AOV**).
* **RFM Customer Segmentation:** Engineered a DAX `SWITCH` calculated column segmenting buyers into **VIP Champions**, **Loyal Repeaters**, and **One-Time Buyers**, paired with a `RANKX` **Top 10 VIP Leaderboard**.
* **Checkout Behavior:** **Credit/Debit Cards (57.4%)** and **Apple Pay / Digital Wallets** dominate checkout preferences.

---

### 4️⃣ Shipping, Operations & Prime Day Impact
> *Monitors delivery tier efficiency, shipping fee collection, and peak-event fulfillment load.*

![Shipping, Operations & Prime Day](shipping%20and%20prime.png)

* **Prime Day Surge:** July generated **£28.28K** (**+64.5%** above the monthly average), beating the 15% revenue contribution target (**15.5%**).
* **Delivery Tier Performance:** **Next-Day Prime (44.67%)** leads order volume, while **Next-Day Express** maintains the lowest return rate (**7.24%**).
* **Operational Control:** Order cancellation rate stands at **1.95%**, outperforming the **2.0%** internal threshold.

---

## 🧠 Advanced DAX Techniques Implemented
All DAX measures and calculated columns are documented in [`Dax_Measure.dax.txt`](Dax_Measure.dax.txt):
* **Dynamic Ranking & Top-N Filtering:** `RANKX`, `ALLSELECTED`, `TOPN`, `KEEPFILTERS`, `HASONEVALUE`
* **Time Intelligence:** `DATESYTD`, `DATESQTD`, `REMOVEFILTERS`, `DATEDIFF`
* **Interactive UX & Segmentation:** `SWITCH`, `SELECTEDVALUE`, `MAXX`, `AVERAGEX`
* **Visual Engineering:** Dynamic KPI Reference Labels (`+Value` badges), Conditional Accent Bars, Dual-Axis Combo Charts, Ribbon Charts, AI Decomposition Tree, and Heatmaps.

---

## 🚀 How to Use This Project
1. Download [`Amazon UK Sales Dashboard.pbix`](Amazon%20UK%20Sales%20Dashboard.pbix).
2. Open the file in **Microsoft Power BI Desktop** (free version).
3. Use the top **Page Navigator** buttons (`Executive Overview`, `Product Performance`, `Customer Analytics`, `Operations & Prime Day`) and interactive slicers to explore the report.

---

<div align="center">
  <b>Built by Dharshini A | Aspiring Data Analyst</b>
</div>
