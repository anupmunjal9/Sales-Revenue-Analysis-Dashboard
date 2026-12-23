# Blinkit Sales & Revenue Analytics Dashboard

An interactive **Power BI** business intelligence dashboard built to analyze **Blinkit** sales performance, outlet efficiency, product category trends, and customer ratings across multiple store tiers and sizes.

---

## Dashboard Preview

### 1. Total Sales View

![Blinkit Sales Analytics Dashboard - Total Sales](./Screenshot/Screenshot%202026-12-23%20152908.png)

### 2. No of Items View

![Blinkit Sales Analytics Dashboard - No of Items](./Screenshot/Screenshot%202026-12-23%20152925.png)

### 3. Average Sales View

![Blinkit Sales Analytics Dashboard - Average Sales](./Screenshot/Screenshot%202026-12-23%20152943.png)

### 4. Average Rating View

![Blinkit Sales Analytics Dashboard - Average Rating](./Screenshot/Screenshot%202026-12-23%20152957.png)

> **Tip:** Make sure the screenshot filenames in your repository match the paths above, or update the image links after uploading.

---

## Project Overview

This project transforms raw retail sales data into actionable business insights using interactive KPI tracking, dynamic filtering, and visual storytelling. It is designed to help stakeholders monitor total sales, evaluate product performance across four metric views, and compare outlet types across different locations.

---

## Key Features

* **Data Integration:** Built to ingest and clean structured data from **Excel, CSV, or database** sources.
* **KPI Tracking Cards:**
  * **Total Sales:** `$1.20M` (`1,201.68K` exact table total)
  * **Average Sales:** `$140.99`
  * **Number of Items:** `9K` (`8,523` exact count)
  * **Average Rating:** `3.92`
* **Dynamic Metric Switcher:** Interactive buttons to toggle the central visuals across:
  * **Total Sales**
  * **No of Items**
  * **Average Sales**
  * **Average Rating**
* **Interactive Slicers & Filters:**
  * Outlet Location Type (`Tier 1`, `Tier 2`, `Tier 3`)
  * Outlet Size (`Small`, `Medium`, `High`)
  * Rating
  * **Clear All Slicers** button for quick reset
* **Data Visualizations:**
  * **Item Fat Content** (Donut Chart): Low Fat vs. Regular split across Sales, Items, Avg Sales, and Avg Rating
  * **Item Type Performance** (Horizontal Bar Chart): Ranking of all 16 product categories
  * **Location Type & Fat Content** (Clustered Bar Chart): Tier-wise product preference across Tier 1, Tier 2, and Tier 3
  * **Outlet Type Summary Table** (Matrix): Sales, Avg Sales, Item Count, and Ratings by outlet format
  * **Items by Location Type** (Funnel Chart): Item distribution across Tiers
  * **Sales by Outlet Size** (Donut Chart): Revenue contribution by store size
  * **Total Sales Trend** (Line Chart): Multi-year sales performance up to **2022**

---

## Key Business Insights

1. **Top-Performing Outlet Format:** **Supermarket Type1** generates the highest share of sales (**\$787.55K** across **5,577** items), far outperforming Grocery Stores (**\$151.94K**) and other supermarket types.
2. **Leading Product Categories:**
   * **By Sales & Volume:** **Fruits and Vegetables** (`$178.12K`, `1,232` items) and **Snack Foods** (`$175.43K`, `1,200` items) lead the portfolio.
   * **By Average Rating:** **Meat** (`3.98`), **Household** (`3.95`), **Canned** (`3.95`), and **Baking Goods** (`3.95`) rank highest.
3. **Product Preference:** **Low Fat** products account for the majority of total sales (**\$776.32K** vs. **\$425.36K** for Regular) and item volume (**6K** vs. **3K**), while both segments share an identical average rating of **3.92**.
4. **Outlet Size Contribution:** **Medium** (`$507.9K`) and **Small** (`$444.79K`) outlets drive most sales compared to **High** (`$248.99K`) outlets.
5. **Sales Trend Peak:** Annual sales rose from **\$78K** to a peak of **\$205K** in **2018**, before stabilizing around **\$129K–\$131K** in **2020–2022**.
6. **Consistent Customer Satisfaction:** Average ratings remain remarkably stable across all outlet formats (**3.91 – 3.93**).

---

## Repository Structure

```text
blinkit-sales-analytics-dashboard/
│
├── README.md
└── Screenshot/
    └──Screenshot 2026-12-23 152908.png   # Total Sales view
    └──Screenshot 2026-12-23 152925.png   # No of Items view
    └──Screenshot 2026-12-23 152943.png   # Average Sales view
    └──Screenshot 2026-12-23 152957.png   # Average Rating view
├── Blinkit_Sales_Dashboard.pbix       # Power BI dashboard file (replace with your actual file name)
└── data/
    └── blinkit_sales_data.csv         # Raw/cleaned dataset (if applicable)
```

---

## How to Use

1. **Clone the repository:**

   ```bash
   git clone https://github.com/anupmunjal9/Sales-Revenue-Analysis-Dashboard.git
   ```

2. **Open the dashboard file** in **Power BI Desktop**.

3. **Update the data source path** if prompted, then click **Refresh**.

4. Use the **left-panel slicers** and **top metric buttons** to explore the data interactively.

---

## Tools & Skills Demonstrated

* Power BI & Interactive Dashboard Design
* Data Cleaning & Transformation
* Data Modeling & KPI Creation
* Data Visualization & Business Insight Generation
* *(Add any other specific tools you used, e.g., DAX, Power Query, SQL, Excel)*

---

## Author

* **Name:** *Anup S. Munjal*
* **LinkedIn:** (https://www.linkedin.com/in/anupmunjal/)
* **GitHub:** (https://github.com/anupmunjal9)

