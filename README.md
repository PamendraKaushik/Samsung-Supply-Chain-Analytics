# Samsung Supply Chain & Logistics Analytics Dashboard
### End-to-End Business Intelligence Project | Microsoft Power BI

## 1. Project Overview

This project focuses on analyzing supply chain and logistics operations through an interactive Power BI dashboard.

The dashboard provides a consolidated view of supplier performance, procurement spending, inventory management, production quality, shipment operations, customer sales, and profitability.

The objective is to transform raw operational data into meaningful business insights, identify potential inefficiencies, monitor key performance indicators (KPIs), and support data-driven business decisions.

This is an independent portfolio project and is not an official Samsung business report.

---

## 2. Business Problem

Supply chain operations involve multiple interconnected business activities, including supplier management, procurement, inventory control, production, shipment logistics, and customer sales.

Monitoring these activities separately makes it difficult to understand overall business performance and identify operational bottlenecks.

The project addresses the following business challenges:

- Limited visibility into supplier performance and procurement expenditure.
- Difficulty monitoring inventory levels and identifying stock replenishment requirements.
- Challenges in identifying shipment delays and evaluating carrier performance.
- Limited visibility into production quality and inventory risks.
- Difficulty analyzing customer revenue, sales channels, and profitability.

To address these challenges, an interactive Power BI dashboard was developed to consolidate operational metrics and provide actionable business insights.

---

## 3. Project Objectives

- Monitor overall supply chain performance through key KPIs.
- Evaluate supplier performance and procurement expenditure.
- Analyze inventory levels, reorder alerts, and safety stock breaches.
- Monitor production volume and defect rates.
- Identify shipment delays and analyze logistics performance.
- Evaluate customer revenue, sales channels, and profitability.
- Support business decision-making through interactive visualizations.

---

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Business calculations and KPI measurements |
| Microsoft Excel / CSV | Data handling and preparation |

---

## 5. Data Preparation

Data preparation and transformation were performed using Power Query within Power BI.

Key activities included:

- Data cleaning and transformation.
- Handling missing and inconsistent values.
- Correcting data types and formatting.
- Preparing data for analysis.
- Organizing data for dashboard development.

---

## 6. Dashboard Structure

The dashboard consists of six navigable pages.

### Page 1: Home

Provides the dashboard landing page with navigation to the different analytical sections.

### Page 2: Executive Overview

Provides a consolidated view of business performance.

**Key KPIs:**
- Total Revenue: 176.95M
- Profit: 48.56M
- Profit Margin: 27.44%
- Perfect Order Percentage: 75%
- Total Order Quantity: 129K
- Inventory Stock: 160K
- Total Shipment Quantity: 3M
- Total Sales Quantity: 187K

**Analysis:**
- Supplier lead-time comparison.
- Inventory distribution by product.
- Delayed shipments by carrier.
- Revenue contribution by customer platform.

### Page 3: Supplier Overview

Analyzes procurement expenditure and supplier performance.

**Key KPIs:**
- Total Procurement Spend: Approximately $78M
- Total Purchase Orders: 2K
- Total Order Quantity: 129K
- Average Lead Time: 11.53 Days
- Average Quality Score: 96.63
- Tier 1 Spend Share: 72.17%

**Analysis:**
- Procurement spending by supplier.
- Procurement spending by product category.
- Spending distribution by supplier tier.
- Monthly procurement trends.
- Supplier lead-time and quality comparison.

### Page 4: Inventory & Production Overview

Monitors inventory availability and production performance.

**Key KPIs:**
- Total Stock Units: 160K
- Total Stock Value: 108.77M
- Average Stock Level: 138.80
- Reorder Point Alerts: 475
- Safety Stock Breaches: 25
- Total Units Produced: 4M
- Production Defect Rate: 0.63%

**Analysis:**
- Stock levels against reorder and safety stock thresholds.
- Inventory distribution across warehouses.
- Monthly inventory trends.
- Product-level inventory monitoring.
- Production quality analysis.

### Page 5: Shipment & Logistics Overview

Analyzes transportation performance, shipment delays, and logistics expenditure.

**Key KPIs:**
- Total Shipments: Approximately 8K
- Total Units Shipped: Approximately 3M
- Total Shipping Cost: 19.42M
- Average Transit Days: 14.19
- Delivered Rate: 75.29%
- Delayed Shipments: 573
- Shipping Cost per Kg: $2.27

**Analysis:**
- Shipment delay root-cause analysis.
- Shipment performance by carrier.
- Monthly shipping cost trends.
- Average transit time analysis.
- Shipment status distribution.
- Quarterly shipment analysis.

### Page 6: Customer & Sales Overview

Evaluates customer performance, revenue generation, and profitability.

**Key KPIs:**
- Net Revenue: 176.95M
- Gross Profit: 48.56M
- Profit Margin: 27.44%
- Total Sales Orders: 8K
- Total Units Sold: 187K
- Total Discount: 9.92M
- Weighted Discount: 5.31%

**Analysis:**
- Revenue and gross profit by customer.
- Monthly revenue and profit margin trends.
- Revenue contribution by sales channel.
- Product-level sales performance.
- Customer and product profitability analysis.

---

## 7. Key Business Insights

Based on the dashboard analysis:

1. **Supplier Performance:** Samsung Vietnam has the lowest average supplier lead time at 9.39 days, while BOE Technology has the highest at 12.47 days.

2. **Procurement Analysis:** Tier 1 suppliers account for 72.17% of total procurement expenditure.

3. **Inventory Management:** The dashboard identifies 475 reorder point alerts and 25 safety stock breaches, highlighting areas requiring inventory attention.

4. **Production Quality:** The overall production defect rate is 0.63%.

5. **Shipment Performance:** Maersk Line records the highest delayed shipment count among the displayed carriers, with 87 delays.

6. **Delay Analysis:** Carrier capacity is the most frequently displayed shipment delay reason, with 90 delayed shipments.

7. **Customer Revenue:** Amazon.com generates the highest displayed customer revenue at approximately 37M.

8. **Sales Channels:** The Retailer channel contributes approximately 41.39% of net revenue.

---

## 8. Business Recommendations

Based on the observed performance indicators, the following actions can be considered:

- **Supplier Optimization:** Review suppliers with longer lead times and identify opportunities to improve procurement efficiency.
- **Inventory Optimization:** Investigate reorder alerts and safety stock breaches to reduce potential stockout risks.
- **Logistics Improvement:** Evaluate carrier performance and investigate the reasons behind higher shipment delays.
- **Production Quality:** Monitor defect rates and identify products requiring additional quality control.
- **Sales Optimization:** Analyze high-performing customers and sales channels to identify opportunities for revenue growth.
- **Profitability Monitoring:** Track monthly revenue, gross profit, and profit margins to support financial performance analysis.

---

## 9. Repository Structure

```text
Samsung-Supply-Chain-Analytics/
│
├── Dataset/
│
├── Dashboard/
│   └── Samsung_Supply_Chain_Dashboard.pdf
│
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Supplier_Overview.png
│   ├── 03_Inventory_Production.png
│   ├── 04_Shipment_Logistics.png
│   └── 05_Customer_Sales.png
│
├── Documentation/
│
├── Samsung_Supply_Chain.pbix
│
└── README.md
```

---

## 10. Skills Demonstrated

- Business Intelligence and Data Analytics
- Data Cleaning and Transformation
- Power Query
- DAX and KPI Development
- Data Visualization
- Supply Chain Analytics
- Procurement Analytics
- Inventory Analysis
- Logistics Performance Analysis
- Sales and Profitability Analysis
- Business Insights and Recommendations

---

## 11. Project Outcome

Developed an interactive, multi-page Power BI dashboard that brings together supplier, inventory, production, logistics, and customer sales analytics.

The project demonstrates how business data can be transformed into structured performance metrics and visual insights to help identify operational inefficiencies and support informed business decisions.

---

## Author

**Pamendra Kaushik**

Business Intelligence | Data Analytics | Power BI

## 📊 Dashboard Preview

### 1. Home
![Home](Screenshots/Dashboard_Screenshots_01_Home.png)

### 2. Executive Overview
![Executive Overview](Screenshots/Dashboard_Screenshots_02_Executive_Overview.png)

### 3. Supplier Overview
![Supplier Overview](Screenshots/Dashboard_Screenshots_03_Supplier_Overview.png)

### 4. Inventory & Production
![Inventory & Production](Screenshots/Dashboard_Screenshots_04_Inventory_Production.png)

### 5. Shipment & Logistics
![Shipment & Logistics](Screenshots/Dashboard_Screenshots_05_Shipment_Logistics.png)

### 6. Customer & Sales
![Customer & Sales](Screenshots/Dashboard_Screenshots_06_Customer_Sales.png)
