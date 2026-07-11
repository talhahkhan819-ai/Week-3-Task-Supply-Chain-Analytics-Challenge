# 🚚 Supply Chain Analytics Challenge | LogicStack Data Analysis Internship — Week 3

## 📌 Project Overview
This project is Week 3 of my Data Analysis Internship at **LogicStack**. The focus this week shifted from retail data to a real-world **supply chain / humanitarian logistics dataset**, covering shipments, vendors, delivery timelines, and freight costs for HIV/AIDS-related medical supplies distributed across dozens of countries.

The goal was to apply Python for data cleaning and exploratory analysis, then build a Power BI dashboard to communicate delivery performance, cost efficiency, and vendor/country patterns to a business audience.

## 🎯 Objective
- Clean and prepare a messy, real-world logistics dataset using Python
- Analyze delivery performance (delays, transit time) and cost efficiency (freight, line item value)
- Identify shipment patterns by country, vendor, and shipment mode
- Build a clean, decision-ready Power BI dashboard

## 🗂️ Dataset
**Source:** Supply Chain Dataset (SCMS Delivery History Dataset) — ~10,300 shipment records
**Fields include:** shipment IDs, country, vendor, product/item details, shipment mode, scheduled vs. delivered dates, freight cost, unit price, and insurance cost.

## 🛠️ Tools Used
- **Python** (Pandas, NumPy, Matplotlib) — data cleaning & EDA
- **Power BI** — interactive dashboard & DAX-based KPIs
- **Jupyter Notebook** — analysis environment

## ✅ Tasks Completed

### Part 1 — Python Analysis
1. **Data Loading:** Imported the dataset, reviewed shape (10,324 rows × 33 columns), column names, and first 10 rows.
2. **Data Cleaning:**
   - Converted all date columns (PQ sent, PO sent, scheduled/delivered/recorded dates) to proper `datetime` format
   - Identified missing values across the dataset
   - Handled missing values: filled `Dosage` and `Shipment Mode` with mode, `Line Item Insurance (USD)` with 0
   - Converted `Weight (Kilograms)`, `Freight Cost (USD)`, and `Unit Price` from text to numeric, filling non-numeric entries (e.g. "Freight Included in Commodity Cost") with 0
3. **Exploratory Data Analysis:**
   - Shipment mode distribution and total shipments per country
   - Delivery delay (Delivered vs. Scheduled date) and average delivery time (PO sent → delivered)
   - Delayed vs. on-time shipment counts
   - Total freight cost, average line item value, total insurance cost
4. **Group-Based Analysis:** Country vs. shipments, Vendor vs. freight cost, Product Group vs. line item value, Shipment Mode vs. average delay
5. **Visualizations:** Bar chart (Country vs. Shipments), Pie chart (Shipment Mode Distribution), Line chart (Delivery Trend Over Time)

### Part 2 — Power BI Dashboard
Built a **Supply Chain Performance Dashboard** with:
- **KPI Cards:** Total Shipments, Total Freight Cost, Average Delivery Delay, Total Line Item Value
- **Bar Chart:** Country vs. Total Shipments
- **Line Chart:** Delivery Trend Over Time
- **Pie Chart:** Shipment Mode Distribution
- **Column Chart:** Vendor vs. Total Cost
- **Insight Panel:** Delay status, cost efficiency, top-performing country

## 📊 Key Insights (Python Analysis)
1. **Air dominates shipments** — Air accounts for ~62.7% of all shipments, followed by Truck (27.4%), Air Charter (6.3%), and Ocean (3.6%), reflecting the time-sensitive nature of medical supply distribution.
2. **Shipments are concentrated in a handful of countries** — South Africa (1,406), Nigeria (1,194), and Côte d'Ivoire (1,083) alone account for a large share of total shipment volume.
3. **Freight is a modest share of total value** — Total freight cost (~$68.8M) represents roughly 4% of the total line item (commodity) value shipped (~$1.63B), indicating relatively efficient freight spend at scale.
4. **Delivery is early on average, but delays still occur** — The average delivery delay across the dataset is about −6 days (shipments tend to arrive ahead of the originally scheduled date), yet about 1,186 shipments (~11.5%) were still delivered after their scheduled date.
5. **ARV products drive the dataset** — Antiretroviral (ARV) medicines account for roughly $1.41B of the $1.63B total line item value, confirming this is primarily an HIV/AIDS treatment supply chain.
6. **Air Charter is the costliest mode per shipment** — Air Charter shipments cost roughly $13,700 on average per shipment (vs. ~$4,200 for Truck and ~$9,700 for Ocean), despite making up only 6.3% of shipments.

## 📈 Key Insights (Power BI Dashboard)
1. The KPI panel shows **10K total shipments**, **$68.82M total freight cost**, an **average delivery delay of −6.02 days**, and **$1.63B total line item value** — giving a one-glance summary of scale and performance.
2. The **Delay Status** insight reads "Excellent," consistent with the negative average delay seen in the Python analysis — shipments are, on balance, arriving ahead of schedule.
3. **South Africa** is confirmed as the top-performing country by shipment volume, with the bar chart showing a clear drop-off after the top 3–4 countries, and the vendor column chart shows freight cost is heavily concentrated in one dominant fulfillment source.

## 💡 Business Recommendations
1. **Right-size the use of Air Charter.** Since Air Charter shipments cost roughly 3x more per shipment than Truck shipments, LogicStack (or any similar supply chain operator) should evaluate which Air Charter shipments could shift to Truck or standard Air routes without compromising urgent delivery needs — this could meaningfully reduce freight spend.
2. **Diversify vendor/fulfillment concentration.** With freight cost heavily concentrated in a single fulfillment source, building relationships with 2–3 additional reliable vendors per region would reduce dependency risk and could improve price competition on freight rates.

## 📁 Repository Structure
```
├── Week_3_Task_Supply_Chain_Analytics_Challenge_Using_Python.ipynb   # Python analysis notebook
├── SCMS_Delivery_History_Dataset.csv                                 # Raw dataset
├── Country vs Shipments.png                                          # Bar chart
├── Shipment Mode Distribution.png                                    # Pie chart
├── Delivery Trend Over Time.png                                      # Line chart
├── Supply Chain Performance Dashboard.pbix                           # Power BI dashboard file
├── Supply Chain Performance Dashboard.png                            # Dashboard screenshot
└── README.md                                                         # Project documentation
```

## 📷 Screenshots

**Country vs. Shipments**
![Country vs Shipments](./Delivery%20Trend%20Over%20Time.png)

**Shipment Mode Distribution**
![Shipment Mode Distribution](./Shipment%20Mode%20Distribution.png)

**Power BI Dashboard**
![Supply Chain Performance Dashboard](./Supply%20Chain%20Performance%20Dashboard.png)

> Note: Update the image filenames/paths above once uploaded to GitHub (use `%20` in place of spaces if filenames contain spaces, to avoid broken image links).

## 🔗 Connect
This project is part of my public data analytics portfolio, built during my Data Analyst Internship at **LogicStack**.

**Author:** Talha Ali
**Role:** Data Analyst Intern @ LogicStack
