# NEXUS Sales & Business Dashboard

An Excel data analysis project covering 1,500 sales orders (January to December 2025) from a practice dataset, with an interactive one-page dashboard.

**Author:** Mohammad Osman · **Case study:** [PDF](https://github.com/abubakkaru8-collab/Advanced-Sales-Analysis/blob/c0af634bfb2c8e4430f69c7068ecce94d1312ede/Excel_Data_Analysis_Portfolio_Project.pdf) · **Workbook:** [XLSX](https://github.com/abubakkaru8-collab/Advanced-Sales-Analysis/blob/c0af634bfb2c8e4430f69c7068ecce94d1312ede/Advanced_Sales_Dashboard_Practice_Data.xlsx)

![Sales dashboard](https://github.com/abubakkaru8-collab/Advanced-Sales-Analysis/blob/03005f8873a3f0cafead191fc5679033e54e6b73/Screenshot%202026-12-16%20200539.png
)

## Objectives

- Summarise revenue, profit, profit margin and order count.
- Compare performance by month, category, region, product, salesperson and payment method.
- Show the latest month against the previous month.
- Filter by region, product category, month and product.

## Tools and features

Microsoft Excel · Power Query · PivotTables · Pivot charts and slicers · `GETPIVOTDATA`, `IFERROR`, `SUM`, `COUNTA`, `EDATE`, `UNIQUE` · Structured table references

## Workflow

1. Sales, customer and product source tables.
2. Calculated columns: price, discount, cost, revenue, profit and margin.
3. Power Query: data types, duplicate removal and a product lookup join.
4. PivotTables and KPI formulas.
5. Dashboard with KPI cards, charts, slicers and navigation.

## Results

| Metric | Value |
|---|---|
| Total revenue | $37,989,902.60 |
| Total profit | $8,238,702.60 |
| Profit margin | 21.69% |
| Total orders | 1,500 |

## Key findings

- November was the peak month: $4,033,601.20 revenue and $865,616.20 profit.
- December revenue fell 35.00% and profit 32.79% from November, while orders rose 21.67%.
- Electronics led revenue (about 54.6%). Office Supplies had the highest margin (about 34.8%, derived from category totals).
- Chattogram was the top region and Rangpur the lowest by revenue.
- Standing Desk was the top product and Faria the top salesperson by revenue.

## Analysis view

![Analysis sheet](https://github.com/abubakkaru8-collab/Advanced-Sales-Analysis/blob/d8eada056705948b6132ab6b5fa94c68bcdf64aa/Screenshot%202026-12-16%20200714.png)

## Known limitations

- The change values on the Profit Margin and Total Order cards are swapped.
- The margin change (+30.51%) compares sums of order-level margins. Overall margin moved from 21.46% to 22.19%.
- The trend chart is stacked, so its upper line is revenue plus profit.
- The "Average order value" column returns each order's revenue, not an average.

## How to use

Open the workbook in desktop Microsoft Excel (needed for full slicer and Power Query support), go to the **Dashboard** sheet and use the slicers to filter.

## Repository structure

```
├── Excel_Data_Analysis_Portfolio_Project.pdf
├── Excel_Analysis_Workbook.xlsx
├── Screenshots/
│   ├── 01_Sales_Dashboard.png
│   └── 02_Analysis_Sheet.png
└── README.md
```
