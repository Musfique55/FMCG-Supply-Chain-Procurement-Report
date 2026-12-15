# FMCG Supply Chain & Procurement Reporting Automation

An Excel and Power Query project that simulates procurement and supply chain reporting for a food and beverage business using synthetic ERP-style data.

**Tools:** Microsoft Excel, Power Query, Power Query M, CSV

## Business objectives

- Consolidate monthly procurement and goods receipt records into a refreshable reporting workflow.
- Monitor purchase order fulfillment, overdue deliveries and outstanding procurement commitments.
- Support supplier performance evaluation, inventory monitoring and material planning.

## Project progress

- [x] Automated consolidation of monthly CSV files
- [x] Data cleaning, duplicate removal and receipt quantity validation
- [x] Procurement reporting across 1,000 purchase order lines
- [x] Delivery status, outstanding quantities, overdue days and procurement value analysis
- [x] Parameter-driven reporting cutoff date
- [ ] Supplier performance and On Time In Full (OTIF) analysis — in progress
- [ ] Inventory monitoring and material shortage analysis
- [ ] Interactive Excel KPI dashboard

## Repository structure

```text
fmcg-supply-chain-analytics/
├── Supply_Chain_Report.xlsx
├── Base_Data/
│   ├── Goods_Receipts/
│   ├── Master_Data/
│   ├── Planning/
│   ├── Purchase_Orders/
│   └── Stock_Consumption/
├── Refresh_Test/
└── README.md
```

## Data overview

| Dataset | Base records (after cleaning) |
| --- | ---: |
| Purchase order lines | 1,000 |
| Goods receipts | 1,129 |
| Stock consumption | 3,000 |
| Materials | 50 |
| Suppliers | 15 |
| Material requirements | 300 |

The datasets include multiple receipts per purchase order line, partial deliveries, rejected quantities and intentionally duplicated transaction records for practicing data cleaning.

## Reporting workflow

1. Import and combine monthly CSV files using folder-based Power Query connections.
2. Standardize identifiers, assign data types and remove duplicate transaction records.
3. Validate accepted quantities against delivered and rejected quantities.
4. Aggregate goods receipts by purchase order line before merging, preventing duplication of purchase order values.
5. Use a left outer join to retain purchase order lines without receipts.
6. Calculate fulfillment status, outstanding quantities, overdue days and monetary values using a configurable reporting date.

## Business metrics

| Metric | Definition |
| --- | --- |
| Ordered value | Ordered quantity × unit price |
| Accepted value | Accepted quantity × unit price |
| Outstanding quantity | Maximum of zero and ordered quantity minus accepted quantity |
| Outstanding value | Outstanding quantity × unit price |
| Overdue order line | Outstanding quantity greater than zero and expected delivery date before reporting date |
| Overdue value | Outstanding value for overdue order lines |
| OTIF (planned) | Percentage of due purchase order lines fully accepted by their expected delivery date |
| Current stock (planned) | Opening stock + accepted receipts − consumption |

Monetary values are expressed in BDT at purchase order prices, not actual invoice payments. Quantities with different units of measure are not combined into a single quantity KPI.

## How to run locally

1. Clone or download this repository and open the Excel workbook in desktop Excel with Power Query support.
2. Open **Data → Queries & Connections** and edit the source folder paths in Power Query to point to your local `Base_Data` folders. The workbook may retain paths from the original development computer.
3. Set the `ReportingDate` parameter to **14 December 2026** for the baseline report.
4. Select **Data → Refresh All** to rebuild the available reports.

### Refresh test

The `Refresh_Test` folder contains additional transactions dated 15 December 2026. Copy the new CSV files into their corresponding `Base_Data` transaction folders, change `ReportingDate` to 15 December 2026, and refresh the workbook. Do not import both folder trees together.


## Author

**Musfique Patwary**
