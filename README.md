# Chocolate Sales Project Analysis by Tableau

The Decomposition Tree instantly reveals top contributors: Australia leads in sales volume, with Mallorie Waber as the top-performing sales representative. Sales Trend shows consistent growth with a clear upward trajectory and smoothed 3-month moving average. Top 5 Products ranking identifies best-sellers, led by premium dark chocolate variants. Detailed breakdown table includes YoY growth by product, country contribution, and individual sales person performance.
Use the slicers (Year, Product, Country) to explore specific segments and drill into the data interactively.


![Chocolate Sales Project Analysis Dashboard](https://github.com/user-attachments/assets/76ebe3ad-dfb8-425c-b962-889d4d27b773)

# 📈 KPIs

1️⃣ Total Sales Revenue
Definition: SUM(Amount($))
Why it matters: Shows overall business performance and is the top-level KPI for management.
2️⃣ Total Boxes Shipped
Definition: SUM(Boxes Shipped)
Why it matters: Helps understand volume movement, logistics load, and demand strength.
3️⃣ Average Revenue per Box
Definition: SUM(Amount($)) / SUM(Boxes Shipped)
Why it matters: Indicates pricing effectiveness and product mix quality.
4️⃣ Top Performing Country (by Sales)
Definition: Country with highest SUM(Amount($))
Why it matters: Identifies strongest markets and helps focus regional strategies.
5️⃣ Top Salesperson Contribution %
Definition: Sales of Top Salesperson / Total Sales * 100
Why it matters: Measures dependency on top performers and sales team efficiency.


# 📈 Business Analysis Questions

1️⃣ Which country generates the highest sales revenue?
Visual:

 Bar chart (Country vs Total Sales)
Business Insight: Helps decide where to increase marketing, inventory, or sales teams.
2️⃣ Which products contribute the most to total sales?
Visual:

 Bar chart or Tree Map (Product vs Sales Amount)
Business Insight: Identifies best-selling chocolates and low-performing products.
3️⃣ How do sales trend over months?
Visual:

 Line chart (Sales_Month vs Total Sales)
Business Insight: Reveals seasonality, festive demand, or slow months.
4️⃣ Who are the top 5️ salespersons by revenue?
Visual:

 Ranked bar chart (Sales Person vs Sales Amount)
Business Insight: Supports performance-based incentives and training needs.
5️⃣ Is higher shipment volume always leading to higher revenue?
Visual:

 Scatter plot (Boxes Shipped vs Amount($))
Business Insight: Shows pricing variation and identifies premium vs low-margin sales.
🧠 Dashboard Layout
Top Section (KPIs):

 Total Sales Revenue

 Total Boxes Shipped

 Avg Revenue per Box

 Top Country

 Top Salesperson %
Middle Section:

 Sales by Country (Bar Chart)

 Sales Trend by Month (Line Chart)
Bottom Section:

 Product-wise Sales (Tree Map)

 Salesperson Performance (Bar Chart)
