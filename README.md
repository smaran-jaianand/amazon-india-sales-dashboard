# Amazon India Sales Dashboard

**Student:** Smaran Jaianand | **Tool:** Excel

## 1. Project overview

This dashboard shows where sales and profit come from and how returns and cancellations affect the order book. It combines four views so a sales or operations team can compare the monthly trend, products, order outcomes, and performance by payment method, fulfillment method, and state.

## 2. Dataset

The original workbook contains 10,000 orders and 13 columns, dated January 1, 2024 through August 30, 2026. The file in `data/` is the unedited source. The dashboard has its own data tab so it works without a separate file connection.

## 3. Data preparation

- Checked the source for missing cells and duplicate order IDs: none found. Checked that the dates and all 10,000 rows in the dashboard match the source.
- The dashboard copy uses Excel dates for monthly groups. The monthly totals and product rankings come from formulas; no cleaned data file is needed.
- Delivered and shipped orders count toward sales, profit, and units. Returned and cancelled orders count toward total orders and their status rates, but their recorded order value is shown separately rather than included in sales.

## 4. KPI definitions

| KPI | Calculation |
| --- | --- |
| Sales / profit / units sold | Sum the recorded sales, profit, or quantity for delivered and shipped orders |
| Total orders | Count nonblank order IDs across all statuses |
| Sales orders | Count delivered plus shipped orders |
| Average order value | Sales divided by sales orders |
| Profit margin | Profit divided by sales |
| Return and cancellation rates | Returned or cancelled order count divided by total orders |
| Sales not retained | Sum the recorded order value of returned and cancelled orders; this is not accounting loss |
| Monthly sales and profit | Apply the same status rules, grouping by order date |

## 5. Dashboard preview

![Four dashboard sections](screenshots/dashboard.png)

[Read the dashboard PDF](screenshots/dashboard.pdf) · [Download the Excel workbook](dashboard/Amazon_India_Dashboard.xlsx)

## 6. Key findings

1. **Sales and profit:** Delivered and shipped orders brought in ₹14.01 crore in sales and ₹3.32 crore in profit, a 23.67% margin. July 2026 had the highest monthly sales at ₹57.05 lakh.
2. **Products:** Electronics & Mobiles accounted for 79.31% of sales. Laptop Backpack was the top product by sales at ₹2.41 crore.
3. **Returns and cancellations:** There were 485 returns (4.85%) and 500 cancellations (5.00%). Together, they accounted for ₹1.56 crore in order value, including ₹1.24 crore from Electronics & Mobiles.
4. **Payments, fulfillment and states:** UPI led payments by sales (₹7.04 crore), Amazon FBA led fulfillment (₹9.71 crore), and Maharashtra led states (₹2.66 crore). These totals show where sales are concentrated, not which method performs best.

## 7. Recommendations

1. Start with returns and cancellations in Electronics & Mobiles. Check which products account for the most order value and record the reasons before deciding what to change.
2. Keep a closer eye on stock for top sellers such as Laptop Backpack. Check whether items were out of stock when orders were cancelled before increasing inventory.
3. Compare failed-payment rates by payment method and return rates by fulfillment method. Start with UPI and Amazon FBA because they account for the most sales, but compare rates rather than raw counts.

## 8. How to use the dashboard

Open the Excel workbook and switch between **Sales & Profit**, **Category & Products**, **Orders & Revenue Loss**, and **Payment, Fulfillment & Location**. Use the `data` tab to inspect individual orders. This version uses formulas and charts, not dashboard slicers. Existing groups recalculate when orders are appended within the covered rows (through row 20,001); extend the summaries when adding new months or groups.

## 9. Limitations

The workbook shows the supplied records only. August 2026 ends on the 30th. Shipped orders are included in sales although delivery has not yet been confirmed. The data does not include reasons for returns, cancellations, or stockouts, so the dashboard shows where to investigate rather than why these outcomes happened.
