# E-commerce Sales Dashboard

An interactive Power BI dashboard analysing 2018 e-commerce sales: 500 orders, 1,500 line items.

![Dashboard](dashboard.png)

## Tools
Power BI, Power Query, DAX

## Data
- `Orders.csv`: order ID, date, customer, state, city
- `Details.csv`: order ID, amount, profit, quantity, category, sub-category, payment mode

The two tables are joined on `Order ID` (one order to many line items).

## What the dashboard shows
- Total sales, total profit, units sold and average order value
- Monthly profit and loss
- Top states, top customers and top profitable sub-categories
- Sales by category and payment mode
- Quarter and state filters

## Key insights
- Total sales of INR 4.38 lakh with about INR 37K profit
- Electronics leads sales (38%)
- Maharashtra and Madhya Pradesh contribute 43% of sales
- COD is the top payment mode (35% of sales)
- May, July, September and December made losses
