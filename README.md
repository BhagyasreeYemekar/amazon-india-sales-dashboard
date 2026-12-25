# Amazon India Sales Dashboard

**Student:** Bhagyasree Yemekar | **Tool used:** Power BI Desktop

## 1. Project overview

Manoj needs a simple management dashboard to submit to his manager, Ravi, who comes from a non-technical background. This project builds a one-page Power BI dashboard on 10,000 Amazon India orders. It covers sales, profit, products, order status (including returns and cancellations), payment methods, fulfilment methods and state-wise performance. This lets Ravi understand how the business is doing without any technical knowledge.

## 2. Dataset

- **File:** `data/Amazon_Sales_Data_India.xlsx` (original, unedited, one sheet)
- **Size:** 10,000 rows and 13 columns: Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State
- **Date range:** 1 Jan 2024 to 30 Aug 2026 (32 months)
- **Coverage:** 5 categories (5 products each, 25 products in total), 5 payment methods, 3 fulfilment methods, 4 order statuses (Delivered, Shipped, Returned, Cancelled) and 10 states
- **Sales column:** Total_Sales_INR equals Quantity x Unit_Price_INR x (1 - Discount_Pct), so it is already after discount.

What each section of the brief asked for:

1. **Overall Sales & Profit Performance:** Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, Profit Margin % and a monthly sales and profit trend.
2. **Category & Product Performance:** category-wise sales, profit and units sold, and the Top 10 products by sales.
3. **Order Status & Revenue Loss:** delivered, shipped, returned and cancelled orders, return rate %, cancellation rate % and category-wise returns and cancellations.
4. **Payment, Fulfilment & Geographic Performance:** sales and profit by payment method and by fulfilment method, and state-wise sales, profit and orders.

## 3. Data preparation

All preparation was done in Power Query inside Power BI. The original Excel file was never edited.

- **Checks done:**
  - **Missing values:** checked every column with Power Query's column quality tool. All 13 columns are 100% valid, with 0% empty and 0% errors.
  - **Duplicates:** Order_ID has 10,000 distinct and unique values for 10,000 rows, so there are no duplicate orders.
  - **Consistency:** the distinct counts are 5 categories, 25 products, 5 payment methods, 3 fulfilment methods, 4 order statuses and 10 states. This means there are no spelling variants.
  - **Data types:** Order_Date was stored as text (for example "2024-04-12"), so I changed it to a Date type. The first and last dates after conversion (1 Jan 2024 and 30 Aug 2026) match the source file.
- **Fields I created** (Power Query custom columns):
  - `Month_Start` = `Date.StartOfMonth([Order_Date])`, used for the monthly trend.
  - `Net_Sales_INR` = 0 if Order_Status is Cancelled or Returned, otherwise Total_Sales_INR.
  - `Revenue_Lost_INR` = Total_Sales_INR if Order_Status is Cancelled or Returned, otherwise 0.
- **How I treated cancelled and returned orders:** I kept all 10,000 orders in the data. The source file keeps their full sales value but records zero profit, so profit is unaffected. Total Sales and Total Orders count every order, which matches the raw file (₹ 15.58 Cr). On top of that, I added **Net Sales** (Delivered + Shipped only) and **Revenue Lost** (Cancelled + Returned) cards, so the dashboard shows both what was booked and what was actually kept. Return and cancellation rates are calculated on all orders. I did this because deleting these orders would hide the revenue-loss story the brief asks for.
- **Cleaned file:** no separate cleaned dataset was created. All cleaning lives in the Power Query steps of the `.pbix` file.
- **Build steps:** (1) created the repository and uploaded the original data; (2) loaded the data into Power BI, ran the checks, fixed the date type and created the three fields; (3) wrote the measures; (4) built the cards and charts for the four sections; (5) added slicers; (6) formatted the dashboard (₹ Cr units, titles, labels, colours, layout); (7) checked the KPI cards against the source totals and exported the PDF and PNG.

## 4. KPI definitions

All money values are shown in ₹ crore (1 Cr = 10,000,000). All KPI cards are linked Power BI measures, so they change with the slicers.

| KPI | Definition (Power BI measure) | Value |
|---|---|---|
| Total Sales | `DIVIDE(SUM(Sales[Total_Sales_INR]), 10000000)`, all orders | ₹ 15.58 Cr |
| Total Profit | `DIVIDE(SUM(Sales[Profit_INR]), 10000000)` | ₹ 3.32 Cr |
| Net Sales | `DIVIDE(SUM(Sales[Net_Sales_INR]), 10000000)`, Delivered + Shipped only | ₹ 14.01 Cr |
| Revenue Lost | `DIVIDE(SUM(Sales[Revenue_Lost_INR]), 10000000)`, Cancelled + Returned | ₹ 1.56 Cr |
| Total Orders | `COUNTROWS(Sales)` | 10,000 |
| Total Units Sold | `SUM(Sales[Quantity])` | 24,926 |
| Average Order Value | `DIVIDE(SUM(Sales[Total_Sales_INR]), COUNTROWS(Sales))` | ₹ 15,579 |
| Profit Margin % | `DIVIDE(SUM(Sales[Profit_INR]), SUM(Sales[Total_Sales_INR]))` | 21.29% |
| Delivered, Shipped, Returned, Cancelled Orders | `CALCULATE(COUNTROWS(Sales), Sales[Order_Status] = "Delivered")` (same pattern for each status) | 8,147 / 868 / 485 / 500 |
| Return Rate % | `DIVIDE([Returned Orders], [Total Orders])` | 4.85% |
| Cancellation Rate % | `DIVIDE([Cancelled Orders], [Total Orders])` | 5.00% |

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)

A PDF version is in [screenshots/dashboard.pdf](screenshots/dashboard.pdf), so the dashboard can be read without Power BI.

## 6. Key findings

1. **Electronics & Mobiles carries the business.** It earns ₹ 12.36 Cr, which is 79.3% of total sales, and ₹ 2.63 Cr of the ₹ 3.32 Cr profit (about 79%). Its five products are also the top five sellers overall. The 20 products in the other four categories add only ₹ 3.22 Cr together. *Meaning:* the business depends on a handful of electronics products, so a problem with any of them would hit total results hard.
2. **Sales were flat for two years, with a recent lift.** Sales were ₹ 5.70 Cr in 2024 and ₹ 5.74 Cr in 2025 (+0.7%). From January to August, 2026 reached ₹ 4.14 Cr against ₹ 3.85 Cr in 2025 (+7.5%). The peak month is July 2026 at ₹ 0.64 Cr, and the lowest is April 2025 at ₹ 0.39 Cr. July was above the ₹ 0.49 Cr monthly average in all three years. *Meaning:* 2026 is the first sign of growth after a flat period, and mid-year is the strongest season.
3. **About 10% of sales is lost to returns and cancellations.** 485 orders were returned (4.85%) and 500 were cancelled (5.00%), which is ₹ 1.56 Cr of revenue. Net Sales are ₹ 14.01 Cr against Total Sales of ₹ 15.58 Cr. Electronics accounts for ₹ 1.24 Cr of this loss and has the highest return rate (5.39%). Apparel has the highest cancellation rate (5.74%). *Meaning:* booked sales overstate the money actually kept, and the loss is concentrated where sales are largest. Margin on Net Sales is 23.67%, higher than the 21.29% on all sales, because lost orders carry zero profit.
4. **Profit margin is steady at about 21%, so profit follows sales volume.** Margin is 20.9% to 21.6% across categories, 21.0% to 22.0% across payment methods and 20.3% to 21.8% across fulfilment methods. The only weak spot is Merchant-fulfilled (FBM) orders at 20.33%. *Meaning:* growing the biggest categories and channels grows profit, and there is no high-margin niche to chase.
5. **Sales are concentrated in a few channels and states.** UPI brings 50.4% of sales (₹ 7.85 Cr), Amazon fulfilment (FBA) handles 69.0% (₹ 10.75 Cr), and Maharashtra, Karnataka and Delhi together make up 49.0% (₹ 7.64 Cr). Kerala and Rajasthan are the smallest states at ₹ 0.66 Cr each (4.2%). *Meaning:* the business relies on a few payment, fulfilment and geographic strongholds, and several states offer room to grow.

## 7. Recommendations

1. **Reduce returns and cancellations in Electronics first.** Electronics causes ₹ 1.24 Cr of the ₹ 1.56 Cr lost and has the highest return rate (5.39%) (Finding 3). The business should review product descriptions, packaging and delivery promises for the top five electronics products. Cutting the overall return and cancellation rate by just one percentage point would recover roughly ₹ 0.16 Cr (about 100 orders at the average order value of ₹ 15,579).
2. **Grow Home & Kitchen and Apparel to reduce dependence on Electronics.** Electronics gives 79% of sales (Finding 1), and the other categories earn the same margin of about 21% (Finding 4). Shifting the mix therefore costs no profit margin. Apparel sells the second-most units (6,452) but is only third in sales (₹ 0.98 Cr), so bundles or premium ranges could raise value per order.
3. **Fix weak fulfilment channels.** Amazon FBA carries 69% of sales with the lowest cancellation rate (4.55%), while Seller Flex has the highest cancellation rate (6.31%) and Merchant-fulfilled has the lowest margin (20.33%). The business should review Seller Flex dispatch and stock handling and the cost of merchant fulfilment. It could also move more volume to FBA (Findings 4 and 5).

## 8. How to use the dashboard

- Three slicers sit at the top: **Order Date** (move the slider handles or type dates), **Category** (dropdown) and **State** (dropdown). Every card and chart updates, and the slicers can be combined. For example, choosing Maharashtra shows ₹ 2.96 Cr of sales and 1,840 orders.
- Click the **eraser icon** on a slicer to clear it.
- Hover over any bar or point to see its exact value.
- The Top 10 Products chart always shows the top 10 for the current selection.
- The dashboard is one long page, so scroll down through the four sections. The PDF and PNG in `screenshots/` show the full page.

## 9. Limitations

- The dataset has no customer, cost or return-reason columns, so the dashboard cannot explain why orders are returned or cancelled, and it cannot show repeat buyers.
- Profit is recorded as zero for cancelled and returned orders in the source, so shipping and return costs are not visible.
- 868 orders are still "Shipped". Some may later be returned or cancelled, so Revenue Lost may be understated.
- Geography is state-level only (no city or pin code), and there are no targets, competitor benchmarks or forecasts.
- All results are descriptive. They show what happened, not what will happen.

## 10. Repository structure

```
amazon-india-sales-dashboard/
├── README.md
├── data/
│   └── Amazon_Sales_Data_India.xlsx
├── dashboard/
│   └── Amazon_India_Dashboard.pbix
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
