<img width="1536" height="1024" alt="Amazon-Sales" src="https://github.com/user-attachments/assets/60e20aaa-3b14-4943-91b2-e0c36346b91d" />


<div align="center">

# 📊 Amazon UK Marketplace Sales, Product & Customer Analytics
### *End-to-End Business Intelligence & Advanced DAX Solution in Microsoft Power BI*

**`Power BI Desktop`** • **`Advanced DAX`** • **`Star Schema Modeling`** • **`Time Intelligence`** • **`E-Commerce BI`**

</div>

---

## 📌 Executive Summary

> 🎥 **Watch Live Interactive Dashboard Walkthrough:** [Click Here to View Demo on LinkedIn]([Paste_Your_LinkedIn_Post_Link_Here](https://lnkd.in/p/gkGyxRuN))


This project delivers an **executive-grade, 4-page interactive Power BI Business Intelligence solution** analyzing **Amazon UK Marketplace** performance from **January to October 2026**. Built for leadership, category managers, and supply chain teams, the report transforms raw transactional records into actionable decisions across **gross revenue (£182.95K)**, **net profit (£100.84K)**, **July Prime Day promotional trade-offs**, **SKU return risks**, and **Prime subscription loyalty**.

---

## 🎯 Executive KPI Scorecard (Jan – Oct 2026)

| Pillar | Key Metric | Performance | Business Impact & Insight |
| :--- | :--- | :--- | :--- |
| 💰 **Top-Line Growth** | Gross Revenue | **£182.95K** | `+29.4%` MoM growth; **London (£40K)** leads UK territories |
| 📈 **Profitability** | Net Profit & Margin | **£100.84K (`55.12%`)** | Beats `55.0%` benchmark; Prime Day dips margin to `50.68%` |
| 📦 **Product Velocity** | Units Sold & Rating | **5,000 Units (`4.14★`)** | `+25.9%` MoM unit growth across `1,396` verified reviews |
| 👑 **Prime Loyalty** | Prime Revenue Share | **£110.44K (`60.4%`)** | `90.45%` repeat buyer rate; **£233.06** average CLV |
| ⚡ **Prime Day Surge** | July Event Revenue | **£28.28K (`+64.5%`)** | Single month drives **15.5%** of total 10-month revenue |
| 🚚 **Fulfillment Health** | Cancel & Return Rate | **`1.95%` / `8.55%`** | **Next-Day Express** records lowest return rate (`7.24%`) |

---

## 🏗️ Data Architecture & Star Schema Model
The semantic model adheres to **Star Schema** best practices, connecting a high-granularity fact table to three normalized dimension tables (full metadata documented in [`data_dictionary.csv`](data_dictionary.csv)):

* **[`orders.csv`](orders.csv) *(Fact Table)*:** ~3,000 unique orders (~5,000 line items) capturing gross sales, COGS, net profit, discount percentages, payment methods, shipping tiers, and fulfillment statuses.
* **[`products.csv`](products.csv) *(Dimension Table)*:** Multi-brand SKU catalog spanning 6 departments (*Electronics, Home & Kitchen, Sports & Outdoors, Office Products, Beauty & Personal Care, Books*).
* **[`customers.csv`](customers.csv) *(Dimension Table)*:** 800 UK registered buyers enriched with regional geography, Prime subscription status (`Yes`/`No`), and custom DAX RFM-style loyalty tiers.
* **`Calendar_Table` *(DAX Date Dimension)*:** Dynamic time-intelligence table enabling `MTD`, `QTD`, `YTD`, cumulative running totals, and month-over-month variance analysis.

---

## 🖥️ Interactive Dashboard Walkthrough

### 1️⃣ Executive Sales Overview
> *Monitors top-line revenue trajectory, UK regional dominance, and monthly category rank shifts.*

![Executive Sales Overview](sales%20overview.png)

* **Geographic Concentration:** **London (£40K)**, **North West (£26K)**, and **South East (£25.16K)** generate over **50%** of total UK sales.
* **Core Revenue Engines:** **Electronics (`31%`)** and **Home & Kitchen (`26%`)** together drive **57%** of marketplace revenue.
* **Volume vs. Margin Trade-Off:** Dual-axis combo analysis reveals that while **July Prime Day** hits peak sales volume, aggressive discounting compresses profit margin from `~56%` down to **`50.68%`**.

---

### 2️⃣ Product & Category Performance
> *Evaluates promotional discount elasticity, brand profitability, and SKU-level return risks.*

![Product & Category Performance](product%20performance.png)

* **AI Root-Cause Drill-Down:** Integrated an interactive **Decomposition Tree** splitting **£100.84K Net Profit** across `Category → Brand → Product Name`.
* **Discount Elasticity:** Scatter analysis compares regular baseline discounts (**`3.79%`**) against Prime Day promotional pricing (**`12.3%`**).
* **Return Risk Mitigation:** Conditional formatting heatmaps highlight high-return SKUs (`8.55%` overall return rate) to prioritize vendor quality audits.

---

### 3️⃣ Customer & Prime Membership Analytics
> *Tracks Prime subscription retention, checkout preferences, and high-value VIP cohorts.*

![Customer & Prime Membership Analytics](customer%26prime.png)

* **Prime Subscription Engine:** Prime subscribers generate **`60.4%` (£110.44K)** of total revenue through higher order frequency rather than larger basket size (**£61.05 AOV**).
* **RFM Customer Segmentation:** Engineered a DAX `SWITCH` calculated column segmenting buyers into **VIP Champions**, **Loyal Repeaters**, and **One-Time Buyers**, paired with a `RANKX` **Top 10 VIP Leaderboard**.
* **Checkout Behavior:** **Credit/Debit Cards (`57.4%`)** and **Apple Pay / Digital Wallets** lead customer checkout preferences.

---

### 4️⃣ Shipping, Operations & Prime Day Impact
> *Measures delivery tier efficiency, shipping fee collection, and peak-event fulfillment load.*

![Shipping, Operations & Prime Day](shipping%20and%20prime.png)

* **Prime Day Lift:** July generated **£28.28K** (**`+64.5%`** above the monthly average), surpassing the `15.0%` revenue contribution benchmark (**`15.5%`**).
* **Delivery Tier Optimization:** **Next-Day Prime (`44.67%`)** leads order volume, while **Next-Day Express** maintains the lowest return rate (**`7.24%`**).
* **Operational Efficiency:** Order cancellation rate is tightly controlled at **`1.95%`**, beating the `2.0%` internal SLA target.

---

## 💡 Strategic Business Recommendations
1. **Optimize Prime Day Discount Tiers:** Cap maximum promotional discounts on high-margin Electronics & Kitchen SKUs at `15–20%` during peak events to protect net profit margins above `53%`.
2. **Targeted Return Reduction:** Audit product sizing, packaging, and descriptions for top-returned items to reduce the `8.55%` return rate toward a `<7.0%` target.
3. **VIP Loyalty & Re-Engagement Campaigns:** Offer early Prime Day access to **VIP Champions** (`RANKX` Top 10) and deploy targeted free-shipping vouchers to convert **One-Time Buyers** into **Loyal Repeaters**.

---

## 🧠 Advanced DAX & UX Engineering
All DAX measures and calculated columns are documented in [`Dax_Measure.dax.txt`](Dax_Measure.dax.txt):
* **Dynamic Ranking & Top-N Filtering:** `RANKX`, `ALLSELECTED`, `TOPN`, `KEEPFILTERS`, `HASONEVALUE`
* **Time Intelligence:** `DATESYTD`, `DATESQTD`, `REMOVEFILTERS`, `DATEDIFF`
* **Interactive UX & Segmentation:** `SWITCH`, `SELECTEDVALUE`, `MAXX`, `AVERAGEX`
* **Visual Storytelling:** Custom Page Navigator, Dynamic KPI Reference Labels (`+Value` badges), Conditional Accent Bars, Dual-Axis Combo Charts, Ribbon Charts, AI Decomposition Tree, and Risk Heatmaps.

---

## 🚀 How to Explore This Project
1. Download [`Amazon UK Sales Dashboard.pbix`](Amazon%20UK%20Sales%20Dashboard.pbix).
2. Open it in **Microsoft Power BI Desktop** (free version).
3. Use the **Page Navigator** buttons (`Executive Overview`, `Product Performance`, `Customer Analytics`, `Operations & Prime Day`) and top slicers to interact with the visuals.

---

<div align="center">

### 👩‍💻 Built by **Dharshini A** | Aspiring Data Analyst
*Open to Data Analyst & Business Intelligence Roles*

</div>
