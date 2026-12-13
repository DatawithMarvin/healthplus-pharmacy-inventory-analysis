HealthPlus Pharmacy – Inventory Intelligence and Business Performance Analysis

Project Overview

The project focuses on using sales, inventory, purchasing and product records to understand business performance and support better inventory management decisions.

The aim was not just to build dashboards, but to investigate practical business questions such as:

- Which products have the highest inventory value?
- Which batches have expired or are approaching expiry?
- How long can current stock support sales?
- Which products generate the highest revenue and gross profit?
- How much does the pharmacy spend on purchases?
- Are purchasing quantities keeping pace with sales?

Tools Used

- Microsoft Excel – source data preparation, organisation and validation.
- Microsoft Power BI – data modelling, DAX calculations, analysis and visualisation.

Project Dataset

The workbook contains four worksheets:

1. Product Record
2. Inventory Record
3. Sales Record
4. Purchase Record

The dataset contains pharmacy records, including 30 products, 60 inventory batches and 200 sales transactions covering September to November 2026.

The records were structured to support analysis across product, batch, sales and purchasing activities.

Analysis and Report Pages

1. Management Overview

Provides a summary of sales revenue, gross profit, usable stock, inventory value, expired stock value and near-expiry stock value.

2. Inventory Analysis

Examines product-level stock positions, inventory value, estimated stock coverage and batch-level expiry exposure.

3. Purchasing Analysis

Compares supplier expenditure with product purchasing quantities, sales and remaining usable stock.

4. Sales and Profitability

Analyses product revenue, gross profit, sales quantities and purchase sell-through.

5. Management Action Plan

Presents business findings alongside recommended actions and their priorities.

Key Findings

The analysis identified several findings within the datasets:

- Total sales revenue was approximately ₦995,000.
- Total gross profit was approximately ₦212,000.
- Expired stock value was ₦52,000.
- Near-expiry stock value was approximately ₦289,000.
- Toothbrush stock coverage was approximately 20.75 days.
- Amlodipine 5mg stock coverage was approximately 131.63 days.
- Asaba Pharmaceutical Supplies recorded purchase expenditure of ₦845,500.
- Paracetamol 500mg had 270 units purchased, 50 units sold and 155 units of usable stock remaining.
- Mosquito Repellent recorded the highest purchase sell-through at 30%.
- Folic Acid Tablets recorded the lowest purchase sell-through at 15.56%, with 76 usable units remaining and no near-expiry stock identified.

Management Recommendations

Based on the findings, the project developed recommendations including:

- Review expired batches and strengthen expiry monitoring.
- Review products with low stock coverage to assess replenishment needs.
- Prioritise appropriate stock rotation for products with near-expiry batches.
- Review purchasing quantities for products with high stock coverage.
- Review future purchase quantities against sales demand for products with low purchase sell-through.

Technical Work

The project involved:

- Creating relationships between the four Power BI tables.
- Developing DAX measures and calculated columns.
- Calculating gross profit and inventory value.
- Estimating stock coverage using average daily sales.
- Classifying inventory batches by expiry status.
- Calculating purchase sell-through.
- Applying conditional formatting to expiry monitoring.
- Building management-focused reports and recommendations.

Project Limitations and Assumptions

Stock coverage is an estimate based on average daily sales during the available reporting period. It is not a guaranteed stockout date.

Expiry classifications use project-defined thresholds and should be adapted to the pharmacy's approved inventory procedures.

Purchase sell-through is calculated as total quantity sold divided by total quantity purchased. It does not account for opening stock or differences in purchase timing, so it should not be treated as a complete measure of demand or proof of overstocking.

Supplier lead times and delivery reliability were not included in the dataset. Therefore, the project does not claim to calculate a fully operational reorder point.

Project Files

- "HealthPlus Pharmacy Inventory Analysis.xlsx" – source workbook.
- "HealthPlus Pharmacy - Inventory Intelligence and Business Performance Analysis.pbix" – Power BI report.
- "Screenshots/" – report pages, data model and DAX calculation evidence.

Conclusion

This project demonstrates how Excel and Power BI can be used together to organise business records, investigate inventory and sales performance, identify potential risks and communicate practical recommendations to management.

The focus is on turning business data into information that can support better decisions.

Power BI Report Screenshots

The following screenshots provide an overview of the analysis and management reports developed for this project.

Report Page| Screenshot
Management Overview| "View Screenshot" (Screenshots/01_ Management Overview.png)
Inventory Analysis| "View Screenshot" (Screenshots/02_ Inventory Analysis.png)
Purchasing Analysis| "View Screenshot" (Screenshots/03_ Purchase Analysis.png)
Sales and Profitability| "View Screenshot" (Screenshots/04-Sales-and-Profitability.png)
Management Action Plan| "View Screenshot" (Screenshots/05-Management-Action-Plan.png)

Technical Evidence

- "Power BI Data Model" (Screenshots/06-Power-BI-Data-Model.png)
- "Stock Coverage DAX" (Screenshots/DAX-01-Stock-Coverage.png)
- "Expired Stock Value DAX" (Screenshots/DAX-02-Expired-Stock-Value.png)
- "Purchase Sell-Through DAX" (Screenshots/DAX-03-Purchase-Sell-Through.png)
- "Other DAX Calculation" (Screenshots/DAX-04-Other-Calculation.png)
