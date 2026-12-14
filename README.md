# Power BI Dashboards

Power BI dashboards built to practise end-to-end BI work: cleaning raw data, shaping a data model, writing DAX measures and designing interactive reports that answer business questions.

---

## 1. Amazon Product Analytics Dashboard

**File:** `Amazon Product Analytics DAshboard.pbix` · **Data:** `amazon.csv` (1,400+ Amazon India products)

**Business questions**
- How are products, prices and ratings spread across categories?
- How deep are discounts, and how many products sit in each discount band?
- Which individual products combine strong discounts with high ratings and many reviews?

**What's in the report**
- **KPI cards (DAX measures):** Total Products, Average Selling Price, Average Rating, Average Discount %
- **Category analysis:** product count, total discounted price and ratings by main category
- **Discount bands:** share of products by discount band (calculated column)
- **Product table:** actual vs. discounted price, discount %, rating and rating count per product
- **Interactive slicers:** category, rating and discount band

**Skills shown:** Power Query data cleaning (price/percentage text → numbers, main category extracted from the category path), calculated columns, DAX measures, KPI design, interactive filtering.

---

## 2. Grocery Price Tracker (Food Prep Dashboard)

**Files:** `Food Prep Dashboard` (Power BI report) · `Apocolypse Food Prep.xlsx` (source data)

Tracks food product prices across stores and over time to find where and when to buy.

- **KPI cards:** average and minimum price
- **Store comparison:** average price by store
- **Product comparison:** average price per product (column chart and treemap)
- **Price trend:** average price over time with a Year → Quarter → Month → Day drill-down
- **Slicers:** store and product

---

## How to open

1. Download the `.pbix` file (for the food dashboard, rename `Food Prep Dashboard` to `Food Prep Dashboard.pbix`).
2. Open it in **Power BI Desktop** (free, Windows).
3. Use the slicers to filter the report.

## Tools

Power BI Desktop · Power Query · DAX · Excel

---

**Author:** Armaan Singh – MSc Business Analytics & Data Science, IE University · [LinkedIn](https://www.linkedin.com/in/armaan-singh-116731322/)
