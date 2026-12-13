<h1 align="center">🛍️ MYNTRA SALES &amp; PRODUCT ANALYSIS</h1>

<h3 align="center">Interactive Power BI Report</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-5A01CE?style=for-the-badge" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power%20Query-E6007E?style=for-the-badge" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Data%20Visualization-FE8D01?style=for-the-badge" alt="Data Visualization"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=E6007E&center=true&vCenter=true&width=700&height=40&lines=Explore%20your%20Sales%20%26%20Product%20Insights;Shop%20%E2%80%A2%20Discover%20%E2%80%A2%20Grow;Data%20as%20of%2009-Dec-2026" alt="Tagline"/>
</p>

---
## 📑 Table of Contents

1. 📖 [Overview](#overview)
2. ✨ [Project Highlights](#project-highlights)
3. ❓ [Problem Statement](#problem-statement)
4. 📊 [Key Metrics](#key-metrics)
5. 🔍 [Key Insights](#key-insights)
6. 💡 [Business Recommendations](#business-recommendations)
7. 🧩 [Dashboard Layout](#dashboard-layout)
8. 🖼️ [Visual by Visual Explanation](#visual-by-visual-explanation)
9. 📄 [Dashboard Pages](#dashboard-pages)
10. 🚶 [Page by Page Walkthrough](#page-by-page-walkthrough)
11. 📸 [Screenshots](#screenshots)
12. 🗂️ [Dataset](#dataset)
13. 📚 [Data Dictionary](#data-dictionary)
14. 🧹 [Data Cleaning Checklist](#data-cleaning-checklist)
15. 🔄 [Project Workflow](#project-workflow)
16. 🧮 [DAX Measures](#dax-measures)
17. 🪜 [Step by Step Build Guide](#step-by-step-build-guide)
18. 🖱️ [Interactivity](#interactivity)
19. 🎨 [Design and Theme](#design-and-theme)
20. 🚀 [How to Open This Project](#how-to-open-this-project)
21. 🛠️ [Tools and Skills](#tools-and-skills)
22. 🎓 [What I Learned](#what-i-learned)
23. 🔮 [Future Improvements](#future-improvements)
24. ⚠️ [Limitations](#limitations)
25. 🙋 [FAQ](#faq)
26. 🤝 [Contributing and Feedback](#contributing-and-feedback)
27. 🙏 [Acknowledgements](#acknowledgements)
28. 👩‍💻 [Author](#author)

---

<a id="overview"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Overview&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Overview"/>
</p>

An interactive **Sales and Product Analysis Dashboard built in Microsoft Power BI** on a **Myntra-style fashion e-commerce dataset** of **1,80,000 orders** (Jan 2023 to May 2025), designed with a bold **violet, magenta and orange Myntra-style neon theme**.

### 🎯 Objective

Give a business user a **single, clean view** of orders, revenue, brands, categories, cities and inventory, so they can quickly spot what is selling, where it is selling, and how healthy the orders are, without digging through raw rows.

### ❓ Questions this dashboard answers

- 💰 How much **revenue** and how many **orders** are we generating?
- 📈 How are **orders and revenue trending** month by month?
- 🏷️ Which **brands** and **categories** sell the most?
- 🌆 Which **city tiers** (Tier 1, 2, 3) contribute the most?
- 📦 What share of orders are **Delivered, Shipped, Cancelled or Returned**?
- 👟 How is **inventory spread across sizes** (XS to XL)?
- 🛍️ Which individual **products** perform best?

---

<a id="project-highlights"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Project%20Highlights&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Project Highlights"/>
</p>

| ✨ Highlight | Details |
| --- | --- |
| 🎨 **Custom theme** | A **violet → magenta → orange gradient** header, dark navy background, glass-style KPI cards with glowing borders, 3D shopping-cart and shopping-bag illustrations on glowing platforms, and a skyline strip at the bottom. Each KPI card has its own accent: pink for revenue, orange for orders and violet for products.

| Swatch | Color | Used for | Hex (approx.) |
| :---: | --- | --- | --- |
| ![](https://img.shields.io/badge/%20%20%20%20%20-0D022E?style=flat-square) | Midnight Navy | Page background | `#0D022E` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-1E024C?style=flat-square) | Deep Indigo | Background glow | `#1E024C` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-5A01CE?style=flat-square) | Electric Violet | Header start, Products card | `#5A01CE` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-E6007E?style=flat-square) | Myntra Magenta | Header middle, Revenue card, buttons | `#E6007E` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-FE0FBB?style=flat-square) | Neon Pink | "Myntra" title and KPI values | `#FE0FBB` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-FE8D01?style=flat-square) | Sunset Orange | Header end, Orders card, Product Analysis card | `#FE8D01` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-23E12D?style=flat-square) | Growth Green | Positive growth label | `#23E12D` |

---

<a id="problem-statement"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Problem%20Statement&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Problem Statement"/>
</p>

A fashion e-commerce business collects lakhs of order rows, but rows alone do not tell a story. Managers need quick answers:

1. **How big is the business?** (Total Orders and Revenue)
2. **What is driving sales?** (Brand and Category performance)
3. **Where is demand strongest?** (City Tier performance)
4. **How healthy are the orders?** (Delivered vs Cancelled vs Returned)
5. **What should we stock?** (Size-wise inventory and product ranking)

This dashboard turns raw order and catalog data into **one interactive report** that answers all five questions in a few clicks.

---

<a id="key-metrics"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Key%20Metrics&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Key Metrics"/>
</p>

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>🛒<br/>TOTAL ORDERS</h3><h2>180K</h2></td>
    <td align="center" width="25%"><h3>💰<br/>TOTAL REVENUE</h3><h2>₹118.90 Cr</h2></td>
    <td align="center" width="25%"><h3>📦<br/>TOTAL PRODUCTS</h3><h2>2,500</h2></td>
    <td align="center" width="25%"><h3>⭐<br/>AVG WEB RATING</h3><h2>4.10</h2></td>
  </tr>
</table>

| KPI | What it means |
| --- | --- |
| **Total Orders** | Count of unique order IDs in the current filter (KPI card on Sales Overview) |
| **Total Revenue** | Sum of Net Revenue, shown in ₹ Crore (KPI card on Sales Overview) |
| **Total Products** | Count of unique SKUs in the catalog, 2,500 in total (shown as **3K** on the Home page) |
| **Avg Web Rating** | Mean website rating of all products (from the web catalog table) |

---

<a id="key-insights"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Key%20Insights&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Key Insights"/>
</p>

- 🏆 **Nike** leads in revenue (**₹13.11 Cr**), followed by **Puma** (12.36), **HRX** (12.31), **US Polo** (12.26) and **H&M** (11.95). The top 5 are very close.
- 🛒 **Kids Wear** (₹15.82 Cr) and **School Shoes** (₹14.16 Cr) are the two biggest categories, followed by Face Wash, Lipstick and Jeans.
- 🌆 **Tier 2 cities** bring about **50%** of revenue (₹59.33 Cr), more than **Tier 1** (₹44.64 Cr, about 37.5%) and **Tier 3** (₹14.93 Cr, about 12.6%).
- 📦 Orders are split almost equally across **Delivered, Shipped, Cancelled and Returned** (about 25% each), which is a big area to improve.
- 📏 **Size M** holds the most inventory (about 4.97 lakh units), followed by L, XS, S and XL.
- ⭐ The average website rating is **4.10**, a healthy sign for product quality.
- 💡 **Idea to explore next:** build a *Delivered Revenue* measure to see how much revenue is actually realised after cancellations and returns.

---

<a id="business-recommendations"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Business%20Recommendations&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Business Recommendations"/>
</p>

> 💡 These are suggestions based on the numbers in this dashboard. Always confirm with more analysis before acting.

| # | Observation | Suggested action |
| :---: | --- | --- |
| 1 | About **25%** of orders are **Cancelled** and about **25%** are **Returned** | Find the top reasons (size issues, delivery delay, product mismatch) and fix them first |
| 2 | **Tier 2** cities give almost half of the revenue | Increase marketing and faster delivery promises in Tier 2 cities |
| 3 | **Kids Wear** and **School Shoes** lead in revenue | Keep stock strong and run seasonal campaigns such as back-to-school |
| 4 | **Nike, Puma and HRX** are the top brands | Plan joint promotions, and push mid-ranked brands with targeted offers |
| 5 | **Size M** has the highest inventory | Match stock with size demand and keep a buffer for M and L |

---

<a id="dashboard-layout"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Dashboard%20Layout&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dashboard Layout"/>
</p>

**Home Page**

| Area | Element | What it shows |
| --- | --- | --- |
| 🔝 **Header strip** | Myntra logo, title, date tag | *SALES & PRODUCT ANALYTICS* and *Data as of 09-Dec-2026* |
| ⏺️ **Top right** | 3 KPI cards | Total Revenue, Total Orders, Total Products |
| ⬅️ **Bottom left** | Sales Overview card | Open Report button for the Sales page |
| ➡️ **Bottom right** | Product Analysis card | Open Report button for the Product page |
| 🔻 **Footer** | Tagline | Shop • Discover • Grow |

**Sales Overview page**

| Area | Visual | What it shows |
| --- | --- | --- |
| 🔝 **Top row** | 2 KPI cards | Revenue (₹ Cr) and Total Orders, each with a "vs previous month" growth label |
| ⬅️ **Left side** | 3 slicers | **Brand**, **Category** and **City Tier** |
| ⏺️ **Under each card** | 2 area charts | Revenue by month and Orders by month |
| ➡️ **Top right** | Donut chart | **Orders by City Tier** |
| ⬇️ **Bottom left** | Bar chart | **Orders by Brand** |
| ⬇️ **Bottom right** | Column chart | **Orders by Brand and Category** |

**Product Analysis page**

| Area | Visual | What it shows |
| --- | --- | --- |
| ⬅️ **Top left** | Donut chart | **Total Products by Category** |
| ⏺️ **Top center** | Column chart | **Inventory by Size** (split by Brand and Category) |
| ➡️ **Top right** | Bar and column charts | **Net Revenue by Brand** and **Revenue by City Tier** |
| ⬇️ **Bottom left** | Table | Product, Brand, Category, Orders and Revenue |
| ⬇️ **Bottom right** | Donut chart | **Orders by Order Status** |

---

<a id="visual-by-visual-explanation"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Visual%20by%20Visual%20Explanation&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Visual by Visual Explanation"/>
</p>

### 1️⃣ KPI Cards (Top Row)
Two cards show the overall health of the business: **Revenue in ₹ Cr** and **Total Orders**. They change when you use a slicer, so you can see numbers for one brand, one category or one city tier.

### 2️⃣ Brand, Category and City Tier Slicers (Left)
Three slicers filter the full Sales page. Pick one or more values to focus on.

### 3️⃣ Revenue and Orders by Month (Area Charts)
Two area charts that use the month of the order date. Best for answering "is the business growing?"

### 4️⃣ Orders by City Tier (Donut)
Shows how Tier 1, Tier 2 and Tier 3 cities share the orders.

### 5️⃣ Orders by Brand and by Brand and Category
A bar chart ranks brands by orders, and a column chart splits each brand by category. Best for answering "what sells the most?"

### 6️⃣ Product Analysis Visuals
Donut charts for **Total Products by Category** and **Orders by Order Status**, column charts for **Inventory by Size** and **Revenue by City Tier**, a bar chart for **Net Revenue by Brand**, and a **product table** with orders and revenue.

### 💡 Tip for viewers
Click a bar in one chart and watch the other visuals update. Click the same bar again to clear the filter.

---

<a id="dashboard-pages"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Dashboard%20Pages&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dashboard Pages"/>
</p>

The report contains **3 pages**:

### 🏠 1. Home Page

Landing page titled **"Welcome to Myntra Analytics Dashboard!"** with the tagline *Explore your Sales & Product Insights*. It shows 3 KPI cards (**Total Revenue ₹118.90 Cr**, **Total Orders 180K**, **Total Products 3K**), a *Data as of 09-Dec-2026* tag, and two big **Open Report** cards that take you to the other pages. The footer carries the line *Shop • Discover • Grow*.

<p align="center"><img src="assets/home_page.png" alt="Home Page" width="85%"/></p>

### 📈 2. Sales Overview

KPI cards, Brand, Category and City Tier slicers, two area charts, one donut and two brand charts.

<p align="center"><img src="assets/sales_overview.png" alt="Sales Overview" width="85%"/></p>

### 🛍️ 3. Product Analysis

Category donut, inventory by size, revenue charts, order status donut and a product table.

<p align="center"><img src="assets/product_analysis.png" alt="Product Analysis" width="85%"/></p>

---

<a id="page-by-page-walkthrough"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Page%20by%20Page%20Walkthrough&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Page by Page Walkthrough"/>
</p>

<details>
<summary><b>🏠 Page 1: Home Page</b></summary>

<br/>

The landing page of the report. It greets the viewer with **Welcome to Myntra Analytics Dashboard!**, shows the three headline KPIs, and has two cards:

- **SALES OVERVIEW**: Total Revenue and Total Orders, Orders by Category, Brand and City Tier, with filters for Brand, Category and City Tier
- **PRODUCT ANALYSIS**: Total Products and Inventory by Size, Revenue by Brand and City Tier, Product-wise table and Order Status

Click **Open Report →** on a card to jump to that page. Think of it as the cover page of a book.

</details>

<details>
<summary><b>📈 Page 2: Sales Overview</b></summary>

<br/>

The main sales page. It has the 2 KPI cards, the Brand, Category and City Tier slicers, two area charts for the monthly trend, a donut for city tiers and two brand charts. Use the slicers to filter and the charts to compare. A side button takes you to the Product Analysis page.

</details>

<details>
<summary><b>🛍️ Page 3: Product Analysis</b></summary>

<br/>

A deeper look at products and orders: Total Products by Category, Inventory by Size, Revenue by City Tier, Net Revenue by Brand, Orders by Order Status and a product table (Product Name, Brand, Category, Total Orders, Total Revenue). Use it when you want to check one specific product or brand.

</details>

---

<a id="screenshots"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Screenshots&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Screenshots"/>
</p>

> 📸 Save your dashboard screenshots in the `assets` folder with these names.

| Home Page | Sales Overview | Product Analysis |
| :---: | :---: | :---: |
| <img src="assets/home_page.png" alt="Home" width="260"/> | <img src="assets/sales_overview.png" alt="Sales" width="260"/> | <img src="assets/product_analysis.png" alt="Product" width="260"/> |

---

<a id="dataset"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Dataset&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dataset"/>
</p>

| Detail | Info |
| --- | --- |
| **Source** | Practice Myntra-style e-commerce data (CSV files) |
| **Period** | January 2023 to May 2025 |
| **Data as of** | 09-Dec-2026 (as shown on the Home page) |
| **Size** | 1,80,000 orders, 2,500 SKUs, 10 brands, 13 categories, 8 cities |
| **Fields used** | Order ID, SKU, Brand, Category, Gender, Order Date, City, City Tier, Order Status, Return Flag, Quantity, Selling Price, Discount, Net Revenue, Payment Mode, Base Price, Season, Size stock, Web Rating, Review Count |

| Table | Rows | Purpose |
| --- | ---: | --- |
| `myntra_orders_master` | 1,80,000 | Main order-level fact table |
| `myntra_summer_orders` | 45,000 | Summer season orders |
| `myntra_winter_orders` | 45,000 | Winter season orders |
| `myntra_festive_orders` | 45,000 | Festive season orders (also holds a few measures) |
| `myntra_product_catalog` | 2,500 | Product master with size-wise stock |
| `myntra_web_catalog` | 2,500 | Website rating and review count |
| `size_inventory` | 12,500 | Size-wise inventory created by unpivoting the catalog |

> 🔎 Relationships use **SKU** as the key. Orders Master connects to Product Catalog and Web Catalog (many to one), and to the season tables (many to many).

---

<a id="data-dictionary"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Data%20Dictionary&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Data Dictionary"/>
</p>

| Field | Meaning |
| --- | --- |
| **Order_ID** | Unique ID of the order |
| **SKU** | Unique product code, used to join tables |
| **Brand_Name** | Brand of the product (Nike, Puma, HRX, and so on) |
| **Category** | Product group such as Kids Wear, School Shoes, Jeans or Lipstick |
| **Gender** | Men, Women, Kids or Beauty |
| **Order_Date** | Date on which the order was placed |
| **Delivered_Date** | Date on which the order was delivered |
| **City / City_Tier** | Customer city and its tier (Tier 1, 2 or 3) |
| **Order_Status** | Delivered, Shipped, Cancelled or Returned |
| **Return_Flag** | Yes or No |
| **Quantity** | Number of units in the order |
| **Selling_Price** | Price per unit after discount |
| **Gross_Merchandise_Value** | Value of goods before discount |
| **Discount** | Discount amount on the order |
| **Net_Revenue** | Revenue after discount |
| **Payment_Mode** | UPI, Credit Card, Debit Card, Wallet or COD |
| **Base_Price / Season** | Catalog price and season (Summer, Winter, Festive) |
| **XS, S, M, L, XL** | Stock available for each size in the catalog |
| **Web_Rating / Review_Count** | Website rating and number of reviews |
| **ORDER DATE CORRECTED** | Clean date column created in Power Query |

---

<a id="data-cleaning-checklist"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Data%20Cleaning%20Checklist&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Data Cleaning Checklist"/>
</p>

- [x] Check that **column names** are clear and consistent
- [x] Promote **headers** correctly in every CSV
- [x] Set correct **data types** (text, whole number, decimal, date)
- [x] **Trim and clean text** in the catalog tables
- [x] Fix **mixed date formats** (yyyy-MM-dd, MM/dd/yyyy, dd-MM-yyyy) into one clean date column
- [x] **Unpivot** the XS to XL columns to create the size inventory table
- [x] Remove **helper columns** that are not needed
- [ ] Trim spaces in `Brand_Name` of the orders table (see Limitations)

---

<a id="project-workflow"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Project%20Workflow&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Project Workflow"/>
</p>

```
📥 Load data  ➜  🧹 Clean & shape (Power Query)  ➜  🧩 Model  ➜  🧮 DAX measures  ➜  🎨 Design visuals  ➜  🔗 Add interactivity
```

1. **Load** the CSV files into Power BI Desktop
2. **Clean** them in Power Query (headers, data types, dates, unpivot)
3. **Model** the tables with SKU relationships
4. **Create measures** with DAX for orders, revenue and products
5. **Design** the pages with the violet, magenta and orange Myntra-style neon theme
6. **Add slicers**, buttons and cross-filtering for interaction

---

<a id="dax-measures"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=DAX%20Measures&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="DAX Measures"/>
</p>

> 🧮 These are the measures used in this report.

```DAX
Total Orders = DISTINCTCOUNT ( myntra_orders_master[Order_ID] )

Total Revenue = SUM ( myntra_orders_master[Net_Revenue] )

Total Products = DISTINCTCOUNT ( myntra_product_catalog[SKU] )

Revenue Cr =
"₹ " & FORMAT ( SUM ( myntra_orders_master[Net_Revenue] ) / 10000000, "0.00" ) & " Cr"
```

<details>
<summary><b>👉 Click to view the growth measures</b></summary>

```DAX
Revenue Growth % =
VAR MaxDt     = MAX ( myntra_orders_master[Order_Date] )
VAR CurrStart = DATE ( YEAR ( MaxDt ), MONTH ( MaxDt ), 1 )
VAR PrevStart = EDATE ( CurrStart, -1 )
VAR Curr =
    CALCULATE (
        SUM ( myntra_orders_master[Net_Revenue] ),
        FILTER (
            ALL ( myntra_orders_master[Order_Date] ),
            myntra_orders_master[Order_Date] >= CurrStart
                && myntra_orders_master[Order_Date] <= MaxDt
        )
    )
VAR Prev =
    CALCULATE (
        SUM ( myntra_orders_master[Net_Revenue] ),
        FILTER (
            ALL ( myntra_orders_master[Order_Date] ),
            myntra_orders_master[Order_Date] >= PrevStart
                && myntra_orders_master[Order_Date] <= EDATE ( MaxDt, -1 )
        )
    )
RETURN
    DIVIDE ( Curr - Prev, Prev )

Revenue vs Prev =
VAR MaxDt = CALCULATE ( MAX ( myntra_orders_master[Order_Date] ), ALL ( myntra_orders_master ) )
VAR CurrM = DATE ( YEAR ( MaxDt ), MONTH ( MaxDt ), 1 )
VAR PrevM = EDATE ( CurrM, -1 )
VAR Curr  = CALCULATE ( SUM ( myntra_orders_master[Net_Revenue] ), ALL ( myntra_orders_master ),
              myntra_orders_master[Order_Date] >= CurrM, myntra_orders_master[Order_Date] <= MaxDt )
VAR Prev  = CALCULATE ( SUM ( myntra_orders_master[Net_Revenue] ), ALL ( myntra_orders_master ),
              myntra_orders_master[Order_Date] >= PrevM, myntra_orders_master[Order_Date] < CurrM )
VAR G     = DIVIDE ( Curr - Prev, Prev )
RETURN
    "vs " & FORMAT ( PrevM, "MMM-YYYY" ) & ":  " & IF ( G >= 0, "▲ ", "▼ " ) & FORMAT ( ABS ( G ), "0.0%" )
```

</details>

| Measure | Why it is used |
| --- | --- |
| `DISTINCTCOUNT` | Counts unique orders and unique products |
| `SUM` | Adds up Net Revenue |
| `FORMAT` | Shows revenue as text in ₹ Crore |
| `CALCULATE` + `EDATE` | Compares the current month with the previous month |
| `DIVIDE` | Safe division that avoids divide-by-zero errors |

---

<a id="step-by-step-build-guide"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Step%20by%20Step%20Build%20Guide&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Step by Step Build Guide"/>
</p>

**Step 1: Get data**
Open Power BI Desktop, click **Home → Get data → Text/CSV**, and load all the Myntra CSV files.

**Step 2: Clean data**
Open **Transform data** (Power Query). Promote headers, fix data types, correct the order date, and unpivot the size columns. Click **Close & Apply**.

**Step 3: Build relationships**
In **Model view**, connect the tables using the **SKU** column.

**Step 4: Create measures**
In the **Data** pane, click **New measure** and write the DAX for Total Orders, Total Revenue, Total Products and Revenue Cr.

**Step 5: Add KPI cards**
Insert two **Card** visuals and drop Revenue Cr and Total Orders into them.

**Step 6: Add slicers**
Insert three **Slicer** visuals: Brand, Category and City Tier.

**Step 7: Add charts**
Insert area charts (month vs revenue and orders), a donut (City Tier), a bar chart (Brand) and a column chart (Brand and Category).

**Step 8: Add the Product Analysis page**
Create a new page and add the donuts, column charts, bar chart and the product table.

**Step 9: Apply the theme and navigation**
Set the neon background images, use pink and magenta for visuals, and add buttons linked to the other pages.

**Step 10: Test**
Click every slicer and chart to confirm that all visuals filter correctly.

---

<a id="interactivity"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Interactivity&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Interactivity"/>
</p>

- ✅ **Slicers** for Brand, Category and City Tier to filter the Sales page
- ✅ **Cross-filtering** between visuals (click a bar to highlight related data)
- ✅ **Navigation buttons** on the Home page and a side button on the Sales page
- ✅ **Date hierarchy** (Year → Quarter → Month → Day) used in the area charts

---

<a id="design-and-theme"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Design%20and%20Theme&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Design and Theme"/>
</p>

, custom branded images, a pink and orange label on the Home page, translucent KPI cards and pink-toned charts. Growth labels use green and purple text.

| Swatch | Color | Used for | Hex (approx.) |
| :---: | --- | --- | --- |
| ![](https://img.shields.io/badge/%20%20%20%20%20-0A012D?style=flat-square) | Deep Navy | Background | `#0A012D` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-2E014A?style=flat-square) | Dark Purple | Background glow | `#2E014A` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-7F017E?style=flat-square) | Magenta | Accents and visuals | `#7F017E` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-FF3F6C?style=flat-square) | Myntra Pink | Highlights | `#FF3F6C` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-D07265?style=flat-square) | Coral | Warm accents | `#D07265` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-23E12D?style=flat-square) | Growth Green | Positive growth label | `#23E12D` |

---

<a id="how-to-open-this-project"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=How%20to%20Open%20This%20Project&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="How to Open This Project"/>
</p>

1. **Download** or clone this repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Install **Power BI Desktop** (free, Windows only)
3. Double-click **`Myntra_Sales_Product_Analysis_PR2_POWER_BI.pbix`** to open it
4. If Power BI shows a data source error, go to **Home → Transform data → Data source settings** and point each CSV to its new location
5. Use the **buttons** to switch between the pages 🎉

```
📦 your-repo-name
 ┣ 📄 Myntra_Sales_Product_Analysis_PR2_POWER_BI.pbix   # Power BI report file
 ┣ 📂 data                                              # CSV source files
 ┣ 📂 assets                                            # Dashboard screenshots
 ┗ 📄 README.md                                         # Project documentation
```

---

<a id="tools-and-skills"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Tools%20and%20Skills&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Tools and Skills"/>
</p>

- **Microsoft Power BI Desktop**
- **DAX** (measures and aggregations)
- **Power Query (M language)** for data cleaning
- **Data modelling** with SKU relationships
- **Dashboard design and storytelling**
- **Interactive visuals** (slicers, cross-filtering, page navigation)

---

<a id="what-i-learned"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=What%20I%20Learned&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="What I Learned"/>
</p>

- 🧹 Cleaning messy data in **Power Query**, including mixed date formats and unpivoting
- 🧮 Writing **DAX measures** for counts, totals and month-over-month growth
- 🧩 Connecting multiple tables with **SKU relationships**
- 🎨 Designing a dashboard with a **consistent neon theme** and clear layout
- 🔗 Using **slicers, buttons and cross-filtering** to make reports interactive
- 📖 Presenting numbers as a **story**, not just a table

---

<a id="future-improvements"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Future%20Improvements&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Future Improvements"/>
</p>

- [ ] Add **Delivered Revenue** and **Return Rate %** KPIs
- [ ] Connect the growth labels to the `Revenue vs Prev` measure so they update automatically
- [ ] Add a **Season analysis** page (Summer, Winter, Festive)
- [ ] Add **Top 10 products** and **Top 10 customers** visuals
- [ ] Add a **map visual** by city
- [ ] Add **discount impact** analysis
- [ ] Publish to **Power BI Service** and share a live link

---

<a id="limitations"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Limitations&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Limitations"/>
</p>

- ⚠️ **Total Revenue** adds the Net Revenue of **all** orders, including Cancelled and Returned ones, so it shows booked revenue and not delivered revenue
- ⚠️ Some `Brand_Name` values in the orders table have a leading space (for example `" Nike"`), so brands may appear twice until the column is trimmed in Power Query
- ⚠️ The **"vs previous month"** labels on the Sales page are typed text boxes, not linked to the DAX measure yet
- ⚠️ The data source paths point to local CSV files, so they must be updated on a new computer
- ⚠️ Uses a **practice dataset**, so results are for learning and not real business decisions

---

<a id="faq"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=FAQ&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="FAQ"/>
</p>

<details>
<summary><b>Do I need Power BI Pro to open this?</b></summary>

<br/>

No. The free **Power BI Desktop** is enough to open the `.pbix` file.

</details>

<details>
<summary><b>Can I open it on Mac?</b></summary>

<br/>

Power BI Desktop works only on Windows. On Mac you can use a Windows virtual machine or the Power BI web service.

</details>

<details>
<summary><b>I see a data source error when I open the file. What should I do?</b></summary>

<br/>

The report was built with CSV files stored on a local computer. Go to **Transform data → Data source settings** and change the file paths to the folder where you saved the CSV files.

</details>

<details>
<summary><b>Why is revenue not equal to delivered revenue?</b></summary>

<br/>

The Total Revenue measure sums Net Revenue for every order status. To see delivered revenue only, create a measure filtered on Order Status = Delivered.

</details>

<details>
<summary><b>Can I use this as a template for my own project?</b></summary>

<br/>

Yes, you can learn from the layout and ideas. Please give credit by linking back to this repository.

</details>

---

<a id="contributing-and-feedback"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Contributing%20and%20Feedback&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Contributing and Feedback"/>
</p>

Suggestions are welcome! 🙌

1. **Fork** this repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Make your changes and commit them
4. Open a **Pull Request**

You can also open an **Issue** if you find a mistake or have an idea.

---

<a id="acknowledgements"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Acknowledgements&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Acknowledgements"/>
</p>

- 🛍️ **Myntra-style e-commerce** practice dataset used for learning data analysis
- 📊 **Microsoft Power BI** for the tools and learning resources
- 🎨 **Capsule Render** and **Shields.io** for the README banners and badges

---

<a id="author"></a>
<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A01CE,50:E6007E,100:FE8D01&height=110&section=header&text=Author&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Author"/>
</p>

<h2 align="center">👩‍💻 Bhavika Thadani</h2>

<p align="center"><i>Data Analytics Enthusiast &nbsp;•&nbsp; Power BI Developer</i></p>

<p align="center">💬 <i>"Turning raw data into stories that help people make better decisions."</i></p>

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>🛒<br/>ORDERS</h3><h2>180K</h2></td>
    <td align="center" width="25%"><h3>💰<br/>REVENUE</h3><h2>₹118.90 Cr</h2></td>
    <td align="center" width="25%"><h3>📄<br/>PAGES</h3><h2>3</h2></td>
    <td align="center" width="25%"><h3>🧮<br/>DAX MEASURES</h3><h2>7</h2></td>
  </tr>
</table>

<table align="center">
  <tr><th align="center">🎯 About this project</th><th align="center">Details</th></tr>
  <tr><td align="center"><b>Project</b></td><td align="center">Myntra Sales and Product Analysis</td></tr>
  <tr><td align="center"><b>Built with</b></td><td align="center">Power BI, DAX, Power Query</td></tr>
  <tr><td align="center"><b>Focus</b></td><td align="center">Dashboard design, data modelling and storytelling</td></tr>
  <tr><td align="center"><b>Data as of</b></td><td align="center">09-Dec-2026</td></tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-5A01CE?style=flat-square" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power%20Query-E6007E?style=flat-square" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Data%20Modeling-FE8D01?style=flat-square" alt="Data Modeling"/>
  <img src="https://img.shields.io/badge/Data%20Storytelling-5A01CE?style=flat-square" alt="Storytelling"/>
</p>

<h3 align="center">🤝 Let's Connect</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  &nbsp;
  <a href="https://github.com/YOUR_USERNAME"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  &nbsp;
  <a href="mailto:YOUR_EMAIL@gmail.com"><img src="https://img.shields.io/badge/Email-E6007E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<h3 align="center">⭐ Support this project</h3>

<p align="center">If this project helped you, please <b>⭐ star</b> the repo, <b>🍴 fork</b> it, or <b>📢 share</b> it with someone who is learning Power BI.</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2800&pause=1000&color=E6007E&center=true&vCenter=true&width=650&height=40&lines=Let%27s+connect+and+talk+data+%F0%9F%93%8A;If+you+like+this+project%2C+give+it+a+star+%E2%AD%90;Made+with+%E2%9D%A4%EF%B8%8F+by+Bhavika+Thadani;Thanks+for+visiting+%F0%9F%99%8F" alt="Live line"/>
</p>

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FE8D01,50:E6007E,100:5A01CE&height=120&section=footer" alt="footer" width="100%"/>
</p>
