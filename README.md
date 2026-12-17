# Retail-Profitability-Analysis-Using-Excel

## Project Overview

This project analyses retail sales data to evaluate sales performance and profitability across different months and product categories.

The objective was to calculate Net Sales, Gross Profit and Gross Profit Margin, identify business performance trends, and provide recommendations to support better business decisions.

## Business Objectives

- Calculate Net Sales and Gross Profit.
- Evaluate monthly profitability performance.
- Compare profitability across product categories.
- Identify high-performing and low-performing areas.
- Validate calculations and ensure consistency in reported results.

## Tools Used

- **Microsoft Excel:** Data storage and reporting.
- **Power Query:** Data preparation and calculated columns.
- **Power Pivot:** Data modelling, DAX measures and profitability analysis.

## Methodology

1. Loaded the supplied cleaned retail dataset into Power Query.
2. Created a Net Sales calculated column.
3. Created a Gross Profit calculated column.
4. Loaded the prepared data into the Excel Data Model.
5. Created Power Pivot measures for Total Net Sales, Total Gross Profit, Gross Profit Margin and Total COGS.
6. Created PivotTables to analyse monthly and category profitability.
7. Performed validation tests and reconciled monthly and category totals.

## Key Business Findings

### Overall Performance

| Metric | Result |
|---|---:|
| Total Net Sales | ₦716,540.00 |
| Total Gross Profit | ₦251,428.17 |
| Gross Profit Margin | 35.09% |

### Monthly Findings

- March recorded the highest Net Sales of ₦150,400.00.
- February achieved the highest Gross Profit Margin of 37.13%.
- May generated the highest Gross Profit of ₦51,560.21.
- March recorded the lowest monthly Gross Profit Margin at 33.13%.

### Category Findings

- Home recorded the highest Net Sales of ₦200,830.00.
- Home also generated the highest Gross Profit of ₦73,419.81.
- Home achieved the highest category Gross Profit Margin at 36.56%.
- Office recorded the lowest Gross Profit Margin at 33.68%.
- Accessories recorded the lowest Net Sales and Gross Profit.

## Business Recommendations

1. Review March pricing and purchasing costs to understand its lower profitability margin.
2. Maintain adequate stock levels for the strong-performing Home category.
3. Review Office category pricing and costs to improve its profitability.
4. Investigate Accessories demand and purchasing costs.
5. Improve transaction date completeness to support accurate monthly reporting.
6. Monitor Gross Profit and Gross Profit Margin alongside sales revenue.

## Validation

Three test cases were performed:

- **Normal sale:** Verified that Net Sales and Gross Profit matched expected calculations.
- **Fully returned order:** Confirmed that Net Sales and Gross Profit returned zero.
- **Missing unit price:** Confirmed that Net Sales and Gross Profit remained blank.

Monthly and category totals were also reconciled.

The ten transactions with missing dates contributed ₦17,360.00 in Net Sales and ₦6,765.29 in Gross Profit. Including these transactions reconciled the overall totals.

## Assumptions and Limitations

- Orders marked as returned (`returned = 1`) were treated as fully returned.
- Returned orders were assigned zero Net Sales and Gross Profit.
- Missing Unit Prices resulted in blank calculated values.
- Ten records had missing transaction dates and could not be assigned to specific months.
- The analysis focused on Gross Profit rather than net profit after operating expenses and taxes.
- The dataset covered January to May.

## Project Deliverables

- Excel workbook containing the prepared dataset, Power Pivot analysis and Validation worksheet.
- PDF report containing project documentation, business findings and recommendations.

## Conclusion

This project demonstrates the use of Microsoft Excel, Power Query and Power Pivot to transform retail transaction data into meaningful profitability insights.

The analysis identified the strongest-performing product category, highlighted monthly profitability differences, and provided recommendations to support pricing, inventory and profitability decisions.
