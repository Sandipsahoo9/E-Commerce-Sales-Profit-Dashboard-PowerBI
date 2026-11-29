# 🛒 E-Commerce Sales & Profit Dashboard (Power BI)

An interactive **Power BI dashboard** that analyzes sales, profit, and customer behavior for an Indian e-commerce business across **500 orders, 1,500 line items, 19 states, and 17 product sub-categories** (calendar year 2018).

The dashboard helps answer questions such as:

- Which states and customers generate the most revenue?
- Which months and product sub-categories are profitable, and which are losing money?
- How do customers prefer to pay?
- How does performance change by quarter and by state?

---

## 📸 Dashboard Preview

> Replace the image paths below with the actual file names once you upload your screenshots to the repo (e.g. in an `images/` folder).

**Full dashboard**

![Dashboard Overview](images/dashboard-overview.png)

**Interactive filters (State slicer and Quarter buttons)**

![State Slicer](images/state-filter.png)

**Quarter-wise view (Q1 selected)**

![Quarter Filter](images/quarter-filter.png)

**Combining multiple filters (Quarter + State)**

The Quarter buttons and State slicer work together, so every KPI and chart updates to the combined selection.

![Multiple Filters 1](images/multiple-filters-1.png)

![Multiple Filters 2](images/multiple-filters-2.png)

🎥 **Screen recording:** see [`demo/dashboard-demo.mp4`](demo/dashboard-demo.mp4) for a walkthrough of the interactivity.

---

## 📊 Key Metrics (All States, Full Year)

| KPI | Value |
|---|---|
| Total Sales Amount | **₹438K** |
| Total Quantity Sold | **5,615 units** |
| Total Profit | **₹37K** |
| Sum of AOV | **121K** |

> With the **Q1 (Jan–Mar)** filter applied: Amount = 161K, Quantity = 2,008, Profit = 26K.

---

## 🔍 Key Insights

- **Maharashtra** is the top state by sales, followed by **Madhya Pradesh**, **Uttar Pradesh**, and **Delhi**.
- **Clothing** dominates volume at **63%** of quantity sold, followed by Electronics (21%) and Furniture (17%).
- **Cash on Delivery (COD)** is the most popular payment mode at **44%**, then UPI (21%), Debit Card (13%), Credit Card (12%), and EMI (10%).
- **Printers** are the most profitable sub-category, followed by Bookcases, Saree, Accessories, and Tables.
- **Profit is volatile by month:** January–April and November are strong, while May, July, September, and December show losses. **November** is the peak profit month.
- **Q1 is the most profitable quarter**, contributing roughly 70% of annual profit.
- Top customers by sales include **Harivansh, Madhav, Madan Mohan, and Shiva**.

---

## 🧩 Dashboard Features

| Visual | Purpose |
|---|---|
| KPI cards | Total Amount, Quantity, Profit, and AOV at a glance |
| Bar chart: Amount by State | Compare regional sales performance |
| Donut chart: Quantity by Category | Category mix |
| Donut chart: Quantity by Payment Mode | Payment preference |
| Column chart: Amount by Customer | Top customers |
| Column chart: Profit by Month | Seasonality and loss-making months (negative values highlighted in orange) |
| Bar chart: Profit by Sub-Category | Most and least profitable products |
| **Quarter buttons** | Filter the whole dashboard by Q1 to Q4 |
| **State slicer** | Multi-select dropdown to drill into any state |

---

## 🗂️ Dataset

The raw data is in the [`data/`](data/) folder as two related CSV files.

**`Orders.csv`** (500 rows): one row per order

| Column | Description |
|---|---|
| Order ID | Unique order identifier (primary key) |
| Order Date | Date of order (DD-MM-YYYY, year 2018) |
| CustomerName | Name of the customer |
| State | State of delivery |
| City | City of delivery |

**`Details.csv`** (1,500 rows): one row per product line in an order

| Column | Description |
|---|---|
| Order ID | Links to `Orders.csv` (foreign key) |
| Amount | Sales value of the line item |
| Profit | Profit (can be negative) |
| Quantity | Units sold |
| Category | Clothing, Electronics, or Furniture |
| Sub-Category | 17 product sub-categories (Saree, Printers, Bookcases, etc.) |
| PaymentMode | COD, UPI, EMI, Credit Card, or Debit Card |

**Relationship:** `Orders (1) ──► (Many) Details` on `Order ID`

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop**: report design and interactivity
- **Power Query**: data loading, cleaning, and transformation
- **Data Modeling**: one-to-many relationship between Orders and Details
- **DAX**: measures and calculated columns (AOV, Quarter, Month, etc.)
- **Slicers, bookmarks and buttons**: quarter and state filtering
- **Conditional formatting**: highlights negative profit months
- **Custom theme and layout**: dark gradient design with card-style visuals

---

## 🚀 How to Use

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open the `.pbix` file in **Power BI Desktop** (free to download from Microsoft).
3. If the data source path breaks, go to **Home → Transform data → Data source settings** and point it to the CSV files in the `data/` folder.
4. Use the **Quarter** buttons and **State** slicer to explore the data.

---

## 📁 Repository Structure

```
├── README.md
├── data/
│   ├── Orders.csv
│   └── Details.csv
├── images/
│   ├── dashboard-overview.png
│   ├── state-filter.png
│   ├── quarter-filter.png
│   ├── multiple-filters-1.png
│   └── multiple-filters-2.png
├── demo/
│   └── dashboard-demo.mp4
└── E-Commerce-Dashboard.pbix
```

---

## 🔮 Future Improvements

- Add year-over-year and month-over-month growth indicators
- Add a profit margin % KPI
- Add a city-level map visual
- Investigate the loss-making months and sub-categories (discounting, returns, costs)
- Publish to Power BI Service for web sharing

---

## 👤 Author

**Sandip Sahoo**
📧 your.email@example.com
🔗 [LinkedIn]([https://linkedin.com/in/your-profile](https://www.linkedin.com/in/sandipsahoo97/)) | [GitHub](https://github.com/your-username)

⭐ If you found this project useful, consider giving it a star!
