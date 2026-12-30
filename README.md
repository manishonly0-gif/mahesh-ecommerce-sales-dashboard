# Mahesh E-commerce Sales Dashboard (Power BI)
An interactive, single-page Power BI dashboard for exploring e-commerce sales, profit, products, customers and payment methods.

## Dashboard Preview

![Mahesh E-commerce Sales Dashboard](./mahesh-dashboard.png.png)

## Questions it answers
- What are the total sales amount, quantity, profit and order value?
- Which states and customers bring in the most sales?
- Which sub-categories are the most profitable?
- How does profit change month by month?
- How is quantity split across categories and payment modes?
## Dashboard contents
| Visual | Shows |
|---|---|
| KPI cards | Sales amount, quantity, profit, AOV |
| Bar chart | Top states by sales amount |
| Bar chart | Top sub-categories by profit |
| Column chart | Top customers by sales amount |
| Column chart | Profit by month |
| Donut chart | Quantity by category |
| Donut chart | Quantity by payment mode |
| Slicers | Filter by quarter and state |
## Data model
The report uses two tables:
- **Orders:** order date, customer name, state
- **Details:** amount, profit, quantity, category, sub-category, payment mode, AOV
## Tools
Power BI Desktop (data modelling, Top N filters, slicers, custom background)

## 🛠 Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization

## 📈 Key Performance Indicators

- Total Sales
- Total Profit
- Total Quantity
- Average Order Value

## 📁 Dataset

- Details.csv
- Orders.csv
## How to open
1. Download or clone this repository.
2. Open `mahesh_ecommerce_sales_dashboard.pbix` in a recent version of Power BI Desktop.
3. Use the quarter and state slicers to explore the data.
## Author
**Manish Kumar Sharma**, Data Analyst, Kolkata
