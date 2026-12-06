# E-Commerce Revenue Leakage & Margin Optimization Analysis

End-to-end exploratory data analysis, data quality auditing, and financial KPI modeling on **50,350 Indian e-commerce transactions (2024–2025)** using **Python (Pandas, NumPy, Matplotlib, Seaborn)**.

## Business Problem
Top-line gross order logs showed **₹233.42 Cr** in order volume, but raw accounting tables masked severe operational leakage and margin distortion. The objective of this analysis was to:
1. Audit and remediate data integrity defects in raw order logs before computing KPIs.
2. Quantify realized revenue vs. revenue leaked to cancellations and returns.
3. Evaluate SKU revenue concentration and promotional discount effectiveness.
4. Diagnose root causes behind order-level negative profit incidents (~22% of orders).

---

## Data Cleaning & Validation Audit (`50,350` $\rightarrow$ `49,965` Valid Records)
- **Exact Deduplication:** Identified and removed **350 exact duplicate `Order_ID` rows** (`50,350` $\rightarrow$ `50,000` unique orders).
- **Algebraic Imputation:** Recovered **300 missing `Discount` values** with 100% precision using the accounting identity $\text{Discount} = 1 - \frac{\text{Sales}}{\text{Quantity} \times \text{Unit\_Price}}$, verified against valid promotional tiers (`0%` to `30%`).
- **Corrupted Record Quarantine:** Removed **35 accounting-corrupted rows** (`0.07%`) exhibiting impossible negative values (`Quantity < 0`, `Unit_Price < 0`, or `Sales < 0`) that violated line-item totals.
- **Schema & Entity Standardization:** Normalized **60 inconsistent `Product` strings $\rightarrow$ 15 canonical SKUs** and **20 `Region` variants $\rightarrow$ 5 standard regions**; verified 1-to-1 `City -> Region` mapping and preserved `NaT`/`NaN` on dates/ratings to avoid statistical distortion.

---

## Key Analytical Findings & Visualizations

### 1. Order Status Leakage (`33.31%` Gross Value Lost)
![Order Leakage](images/chart1_order_leakage.png)
- **Evidence:** Only **66.69%** of orders (`33,322` orders; **₹154.70 Cr**) are realized (`Delivered` + `Shipped`), while **16.75%** are `Returned` (**₹39.80 Cr**) and **16.56%** are `Cancelled` (**₹38.92 Cr**)—yet the raw ledger still books positive profit on cancelled/returned rows.
- **Recommendation:** Separate gross demand from net realized revenue in BI reporting, enforce order-state constraints so cancelled orders cannot log delivery/rating records, and capture structured `Cancellation_Reason` / `Return_Reason` tags at checkout/RMA.
- **Expected Impact:** Recovering just **10%** of leaked orders yields **+₹7.87 Cr** in realized sales and **+₹77.7 Lakhs** in net profit.

### 2. High SKU Revenue Concentration (`56.41%` from 3 SKUs)
![SKU Concentration](images/chart2_sku_concentration.png)
- **Evidence:** Order volume is evenly distributed (~2,100–2,300 realized orders per SKU), but **Laptop (26.90%)**, **Smartphone (17.92%)**, and **Tablet (11.59%)** generate **56.41% (₹87.27 Cr)** of realized sales. Low-ticket items like `Mouse` (`0.93%`) and `Backpack` (`1.31%`) consume equal order-processing volume for minimal profit contribution.
- **Recommendation:** Launch checkout cross-sell bundles pairing high-ticket anchors with high-margin accessories (`Laptop + Mouse`, `Smartphone + Power Bank`, `Tablet + Backpack`).
- **Expected Impact:** Lifting accessory attach rates on top-3 SKU orders increases Average Order Value (AOV) without incurring separate shipping/fulfillment overhead.

### 3. The Discount Erosion Paradox (`-27.5%` Profit per Order)
![Discount Erosion](images/chart3_discount_erosion.png)
- **Evidence:** Across discount tiers from `0%` to `30%`, average basket size remains completely flat (**`2.66`–`2.71` units/order**), while average profit per order falls **27.5%** from **₹4,955.72** (`0%`) to **₹3,595.06** (`30%`). Additionally, **~22.1%** of orders incur negative profit regardless of discount tier, region, or category.
- **Recommendation:** Cap blanket promotional discounts at **15%–20%**, restrict `25%–30%` discounts strictly to multi-unit bundle thresholds (`Quantity >= 3`), and update the order schema to capture **COGS and Fulfillment/Shipping Cost** to isolate unit-level cost overruns.

### 4. Quarterly Stability & YoY Growth (`2024–2025`)
![Quarterly Trends](images/chart4_quarterly_trends.png)
- **Evidence:** Quarterly realized sales held steady between **₹18.38 Cr** and **₹19.92 Cr** across all 8 quarters with operating margins between **9.69% and 10.33%**, delivering **+4.39% YoY net profit growth** (`₹7.54 Cr` in 2024 $\rightarrow$ `₹7.87 Cr` in 2025).

---

## Tech Stack
- **Python 3.12:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`
