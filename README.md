# PR2-Myntra-sale-product-analysis-dashboard

<a id="top"></a>
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=280&color=0:1A0B3B,45:D6007F,100:FF6F1A&text=MYNTRA%20SALES%20DASHBOARD&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=POWER%20BI%20%C2%B7%20SALES%20%26%20PRODUCT%20ANALYTICS&descSize=20&descAlignY=58&animation=twinkling" width="100%" alt="Myntra Sales Dashboard banner"/>

# 🛍️ Myntra Sales & Product Analytics Dashboard

### ✨ *Turning 180K orders into clear, colourful business insights* ✨

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-D6007F?style=for-the-badge&labelColor=1A0B3B)
![Pages](https://img.shields.io/badge/Pages-3-FF6F1A?style=for-the-badge&labelColor=1A0B3B)
![Slicers](https://img.shields.io/badge/Slicers-3-780AED?style=for-the-badge&labelColor=1A0B3B)
![Data](https://img.shields.io/badge/Data%20as%20of-09--Dec--2026-6A1B9A?style=for-the-badge&labelColor=1A0B3B)
![Status](https://img.shields.io/badge/Status-Completed-2E7D32?style=for-the-badge&labelColor=1A0B3B)

<br/>

<a href="#overview"><img src="https://img.shields.io/badge/🚀%20OVERVIEW-1A0B3B?style=for-the-badge&labelColor=D6007F" alt="Overview"/></a>
<a href="#pages"><img src="https://img.shields.io/badge/📑%20REPORT%20PAGES-1A0B3B?style=for-the-badge&labelColor=D6007F" alt="Report Pages"/></a>
<a href="#dataset"><img src="https://img.shields.io/badge/🗃️%20DATASET-1A0B3B?style=for-the-badge&labelColor=D6007F" alt="Dataset"/></a>
<a href="#design"><img src="https://img.shields.io/badge/🎨%20DESIGN-1A0B3B?style=for-the-badge&labelColor=D6007F" alt="Design"/></a>
<a href="#use"><img src="https://img.shields.io/badge/🛠️%20HOW%20TO%20USE-1A0B3B?style=for-the-badge&labelColor=D6007F" alt="How to use"/></a>

</div>

---

![Home Page](images/home-page.png)

---

## 💡 At a Glance

- 🛒 **Shop** – see what customers are buying across categories and brands
- 🔍 **Discover** – find top products, top city tiers and best-stocked sizes
- 📈 **Grow** – spot revenue and order trends to guide smarter decisions
- 🎛️ **One-click filters** – pick a slicer and the whole page updates instantly

---

## 📊 Key Numbers

<div align="center">

| 💰 Total Revenue | 📦 Total Orders | 🏷️ Total Products |
|:---:|:---:|:---:|
| **₹ 118.90 Cr** | **180K** | **3K** |

<sub>Data as of 09-Dec-2026</sub>

</div>

<table align="center">
<tr>
<td align="center" width="25%"><h2>📑</h2><h3>3</h3><sub><b>REPORT PAGES</b></sub></td>
<td align="center" width="25%"><h2>💡</h2><h3>2</h3><sub><b>KPI CARDS</b></sub></td>
<td align="center" width="25%"><h2>📊</h2><h3>10</h3><sub><b>CHARTS</b></sub></td>
<td align="center" width="25%"><h2>🎛️</h2><h3>3</h3><sub><b>SLICERS</b></sub></td>
</tr>
</table>

> [!TIP]
> 🎛️ **Use the slicers.** On the Sales Overview page, pick a Brand, Category or City Tier to filter the whole page. Clicking any chart also cross-filters the other visuals.

> [!NOTE]
> 🖼️ Every page uses a **1920 x 1080** canvas with its own custom-designed background.

<a id="overview"></a>

## 🚀 Project Overview

This is an interactive **Power BI report** built on **Myntra** order, product and inventory data. It has three parts: a **Home page** for navigation, a **Sales Overview** for orders and revenue, and a **Product Analysis** page for products, stock and order status.

### 🔭 Questions this report answers

| | Question | Where to look |
|:-:|---|---|
| 💰 | How many **orders** and how much **revenue** do we have? | 🏠 Home and 📊 Sales Overview cards |
| 📈 | How do orders and revenue change month by month? | 📊 Area charts |
| 🏷️ | Which **brands and categories** sell the most? | 📊 Bar and column charts |
| 🏙️ | Which **city tiers** bring the most orders and revenue? | 📊 Donut and 📦 column charts |
| 📏 | Which **sizes** hold the most inventory? | 📦 Inventory chart |
| 🚚 | How are orders split by **status**? | 📦 Order status donut |
| 🛒 | Which **products** perform best? | 📦 Product table |

### 🗂️ Report Flow

```mermaid
flowchart LR
    H["🏠 HOME<br/>Landing and navigation"]:::home --> S["📊 SALES OVERVIEW<br/>2 cards · 5 charts · 3 slicers"]:::sales
    H --> P["📦 PRODUCT ANALYSIS<br/>5 charts · product table"]:::prod
    S <--> P
    classDef home fill:#1A0B3B,stroke:#FF6F1A,color:#ffffff,stroke-width:2px
    classDef sales fill:#6A1B9A,stroke:#D6007F,color:#ffffff,stroke-width:2px
    classDef prod fill:#D6007F,stroke:#FF6F1A,color:#ffffff,stroke-width:2px
```

<div align="center"><a href="#top"><img src="https://img.shields.io/badge/⬆️-BACK%20TO%20TOP-D6007F?style=for-the-badge&labelColor=1A0B3B" alt="Back to top"/></a></div>

<a id="pages"></a>

## 📑 Report Pages

### 🏠 1. Home Page

The landing page and navigation hub of the report.

| Element | Details |
|---|---|
| 🕒 **Header** | Project title and *Data as of: 09-Dec-2026* |
| 💰📦🏷️ **KPI cards** | Total Revenue, Total Orders and Total Products |
| 📊 **Navigation card** | **Sales Overview** – revenue and orders, orders by category, brand and city tier, filters |
| 📦 **Navigation card** | **Product Analysis** – products, inventory by size, revenue by brand and city tier, product table, order status |
| 🔘 **Buttons** | **Open Report →** for both pages |

### 📊 2. Sales Overview

**Goal:** understand how much is selling and where.

| Visual | Type | Fields | What it tells you |
|---|:-:|---|---|
| **Total Orders** | 🔢 Card | Total Orders | Total number of orders |
| **Revenue (Cr)** | 🔢 Card | Revenue Cr | Revenue in crores |
| **Orders trend** | 📈 Area | Order Date (Month), Total Orders | How orders move month by month |
| **Revenue trend** | 📈 Area | Order Date Corrected (Month), Total Revenue | How revenue moves month by month |
| **Brand × Category** | 📊 Column | Brand_Name, Category, Total Orders | Orders by brand and category |
| **Orders by Brand** | 📊 Bar | Brand_Name, Total Orders | Brand comparison |
| **Orders by City Tier** | 🍩 Donut | City_Tier, Total Orders | Share of orders from each city tier |

**🎛️ Slicers:** `Brand_Name` · `Category` · `City_Tier`

### 📦 3. Product Analysis

**Goal:** understand what is selling and what is in stock.

| Visual | Type | Fields | What it tells you |
|---|:-:|---|---|
| **Products by Category** | 🍩 Donut | Category, Total Products | Product share by category |
| **Order Status** | 🍩 Donut | Order_Status, Total Orders | How orders are split by status |
| **Inventory by Size** | 📊 Column | size, Sum of inventory | Stock available in each size |
| **Revenue by City Tier** | 📊 Column | City_Tier, Total Revenue | Which city tier earns the most |
| **Net Revenue by Brand** | 📊 Bar | Brand_Name, Net_Revenue | Brand comparison by earnings |
| **Product table** | 🧾 Table | Product_Name, Brand_Name, Category, Total Orders, Total Revenue | Detailed product view |

<div align="center"><a href="#top"><img src="https://img.shields.io/badge/⬆️-BACK%20TO%20TOP-D6007F?style=for-the-badge&labelColor=1A0B3B" alt="Back to top"/></a></div>

<a id="dataset"></a>

## 🗃️ Dataset Details

| Table | Purpose | Key columns |
|---|---|---|
| 🧾 `myntra_orders_master` | Main orders table that feeds most visuals | Brand_Name, Category, City_Tier, Order_Date, Order_Status |
| 🛒 `myntra_product_catalog` | Product details | Product_Name, Brand_Name, Category |
| 📏 `size_inventory` | Stock by size | size, inventory |
| 🎉 `myntra_festive_orders` | Festive-season orders | Used in the Revenue Cr measure |

<details>
<summary><b>🧮 Measures (click to expand)</b></summary>

<br/>

| Measure | Where it is used | Meaning |
|---|---|---|
| Total Orders | Cards, charts, table | Number of orders for the current filter selection |
| Total Revenue | Charts, table | Total sales for the current filter selection |
| Revenue Cr | Revenue card | Revenue shown in crores |
| Total Products | Product donut | Number of products in the catalog |
| Net_Revenue | Brand bar chart | Net revenue by brand |

</details>

<details>
<summary><b>⚙️ Data Model and Preparation (click to expand)</b></summary>

<br/>

- `myntra_orders_master` is the main table.
- A corrected order date (*Order Date Corrected*) is used for the revenue trend.
- Power BI's date hierarchy is used for the monthly charts.
- Brand, Category and City Tier work as both slicers and chart axes.

</details>

<a id="design"></a>

## 🎨 Design & Theme

The report uses a **purple, magenta and orange** gradient theme inspired by Myntra's look, with a deep navy background and glowing neon-style cards.

<div align="center">

![Purple](https://img.shields.io/badge/Royal%20Purple-%236A1B9A?style=for-the-badge&labelColor=6A1B9A)
![Violet](https://img.shields.io/badge/Electric%20Violet-%23780AED?style=for-the-badge&labelColor=780AED)
![Magenta](https://img.shields.io/badge/Myntra%20Magenta-%23D6007F?style=for-the-badge&labelColor=D6007F)
![Orange](https://img.shields.io/badge/Sunset%20Orange-%23FF6F1A?style=for-the-badge&labelColor=FF6F1A)
![Navy](https://img.shields.io/badge/Midnight%20Navy-%231A0B3B?style=for-the-badge&labelColor=1A0B3B)

</div>

- 🖼️ Custom full-page backgrounds (1920 x 1080) on every page
- 🧩 Custom icons on cards and buttons
- 📐 Same layout on both report pages, so users never feel lost
- 🕒 A *Data as of* date in the header for clarity

<a id="use"></a>

## 🛠️ Tools & How to Use

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-6A1B9A?style=for-the-badge)
![Modeling](https://img.shields.io/badge/Data-Modeling-FF6F1A?style=for-the-badge)
![Navigation](https://img.shields.io/badge/Navigation-Buttons-780AED?style=for-the-badge)

</div>

| Step | Action |
|:-:|---|
| 1️⃣ | Download or clone this repository |
| 2️⃣ | Open `Myntra_Sales_Product_Analysis_PR2_POWER_BI.pbix` in **Power BI Desktop** |
| 3️⃣ | Start on the **HOME** page and use **Open Report →** to move between pages |
| 4️⃣ | Use the Brand, Category and City Tier slicers to filter the data |
| 5️⃣ | Open **PRODUCT ANALYSIS** to check products, stock and order status |

### 📁 Project Structure

```text
📦 Myntra-Sales-Product-Analysis
 ┣ 📜 Myntra_Sales_Product_Analysis_PR2_POWER_BI.pbix
 ┣ 📂 images
 ┃ ┗ 🖼️ home-page.png
 ┗ 📜 README.md
```

## 🎯 Conclusion

This project turns plain order tables into an interactive business story. In one place you can track **orders and revenue**, compare **brands, categories and city tiers**, and understand **products, inventory and order status**.

### 📚 What I Learned

- Designing a **multi-page report** with a clear home page and navigation
- Creating **DAX measures** that react to slicers
- Choosing the **right chart** for each question (trend, comparison, share)
- Keeping a **consistent colour theme** across the whole report

### 🔭 Future Improvements

- [ ] Add **drill-through** from brand to product details
- [ ] Add **month-over-month and year-over-year growth** cards
- [ ] Publish to **Power BI Service** with scheduled refresh
- [ ] Create a **mobile layout** for the report

<div align="center">

<br/>

![Author](https://img.shields.io/badge/Author-Kavita%20Khushalani-D6007F?style=for-the-badge&logo=powerbi&logoColor=white)
![Made with](https://img.shields.io/badge/Made%20with-💜-FF6F1A?style=for-the-badge&labelColor=1A0B3B)

⭐ If you like this project, give the repository a **Star**!

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:FF6F1A,50:D6007F,100:1A0B3B&section=footer&reversal=true&text=THANK%20YOU&fontColor=ffffff&fontSize=50&fontAlignY=62&animation=twinkling" width="100%" alt="Thank you"/>

</div>
