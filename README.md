# Northline_Finance-report-FBA
FP&amp;A model for a 6-store Irish retailer in Excel &amp; Power Query: month-end close, budget vs actual by store, price/volume bridge, H2 forecast with scenarios and working capital dashboard (synthetic data).
# Northline Convenience — FP&A month-end and forecasting model

Excel / Power Query model for a 6-store Irish convenience retailer (synthetic data, Jan 2025 – Jun 2026):
month-end close, budget vs actual, variance commentary, H2 forecast and working capital.

<img width="680" height="482" alt="image" src="https://github.com/user-attachments/assets/a93ce549-739a-4b00-b878-d33a8c280d28" />

## About the data

All data in this project is **synthetic**. It was generated to practise FP&A work and does not
represent any real company, store, employee or supplier. "Northline Convenience" and its
stores are fictional.

The dataset was designed to behave like a real retailer's month-end data:

- **18 months of actuals** (Jan 2025 – Jun 2026) for 6 stores and a head office: general ledger,
  bank statements, sales by category and payroll.
- **FY2026 budget** by account, store and month, with the driver assumptions behind it.
- **Realistic patterns**: seasonality, 4- and 5-week trading months, Irish VAT-free retail
  margins by category, minimum-wage increases and energy price changes.
- **Planted issues** that a finance analyst would meet in practice: posting errors, duplicates,
  a legacy account code, cut-off and accrual errors, unreconciled bank items, and errors in the
  budget itself. Finding and correcting these is part of the project.

Because the data is synthetic, the figures and findings illustrate the analysis method,
not real business performance.

## Key findings (H1 2026)
- EBITDA €464k, €115k (20%) below budget; FY forecast €1.13m vs €1.35m budget.
- Sales +2.3% vs PY, entirely price-driven; S04 lost €100k of sales to roadworks.
- Wage rates +6.5% vs 3% budget assumption: €55k adverse in H1.
- Cash conversion cycle worsened from −19 to −10 days; €286k absorbed by working capital.

## What the model does
1. Power Query pipeline: monthly GL and bank files loaded from folders; refresh by adding a file.
2. Month-end close: bank reconciliation, 13 GL errors found and corrected through an adjustments layer.
3. Budget validation: 3 budget errors found (legacy account, missing rent, card-fee allocation).
4. Budget vs actual by store with favourable/adverse flags and commentary.
5. Price/volume bridge at store × category level.
6. H2 forecast (base and downside) built from H1 variance drivers.
7. Working capital: DIO, DSO, DPO, cash conversion cycle.

## How to use
Update the DataFolder parameter → Data → Refresh All → pick a store on the Dashboard.

## Tools
Excel, Power Query (M), SUMIFS / named ranges, waterfall and combo charts.

## Notes
- Synthetic data, created for practice (see *About the data*).
- Balance sheet balances are pre-adjustment; month-end adjustments affect the P&L only.
