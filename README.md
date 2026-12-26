# Amazon India Sales Dashboard

**Student:** Smaran Jaianand | **Tool:** Excel

## Overview

An Excel dashboard for reviewing sales and profit, product performance, returns, cancellations, payments, fulfillment and sales by state.

## Dataset

The original workbook contains 10,000 orders and 13 columns, dated January 1, 2024 through August 30, 2026. The file in `data/` is the unedited source. The dashboard has its own data tab so it works without a separate file connection.

## Data checks

- Checked the source for missing cells and duplicate order IDs: none found. Checked that the dates and all 10,000 rows in the dashboard match the source.
- The dashboard copy uses Excel dates for monthly groups. The monthly totals and product rankings come from formulas; no cleaned data file is needed.
- Delivered and shipped orders count toward sales, profit, and units. Returned and cancelled orders count toward total orders and their status rates, but their recorded order value is shown separately rather than included in sales.

## Metrics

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

## Dashboard

![Four dashboard sections](screenshots/dashboard.png)

[Read the dashboard PDF](screenshots/dashboard.pdf) · [Download the Excel workbook](dashboard/Amazon_India_Dashboard.xlsx)

## Findings

1. **Sales and profit:** Delivered and shipped orders brought in ₹14.01 crore in sales and ₹3.32 crore in profit, a 23.67% margin. July 2026 had the highest monthly sales at ₹57.05 lakh.
2. **Products:** Electronics & Mobiles accounted for 79.31% of sales. Laptop Backpack was the top product by sales at ₹2.41 crore.
3. **Returns and cancellations:** There were 485 returns (4.85%) and 500 cancellations (5.00%). Together, they accounted for ₹1.56 crore in order value, including ₹1.24 crore from Electronics & Mobiles.
4. **Payments, fulfillment and states:** UPI led payments by sales (₹7.04 crore), Amazon FBA led fulfillment (₹9.71 crore), and Maharashtra led states (₹2.66 crore). These totals show where sales are concentrated, not which method performs best.

## Recommendations

1. Start with returns and cancellations in Electronics & Mobiles. Check which products account for the most order value and record the reasons before deciding what to change.
2. Keep a closer eye on stock for top sellers such as Laptop Backpack. Check whether items were out of stock when orders were cancelled before increasing inventory.
3. Compare failed-payment rates by payment method and return rates by fulfillment method. Start with UPI and Amazon FBA because they account for the most sales, but compare rates rather than raw counts.

## How to use

1. Download [the Excel workbook](dashboard/Amazon_India_Dashboard.xlsx) and open it in Excel.
2. Use the four dashboard tabs: Sales & Profit, Category & Products, Orders & Revenue Loss, and Payment, Fulfillment & Location.
3. To inspect or add orders, open the `data` tab. Keep the column names and order unchanged.

The charts use formulas, not slicers. Existing groups recalculate for entries through row 20,001. Extend the summary formulas when adding new months or categories.

## Limitations

The workbook shows the supplied records only. August 2026 ends on the 30th. Shipped orders are included in sales although delivery has not yet been confirmed. The data does not include reasons for returns, cancellations, or stockouts, so the dashboard shows where to investigate rather than why these outcomes happened.
