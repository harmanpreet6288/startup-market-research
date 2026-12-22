# Indian Startups: Company Status & Revenue Research (Excel)

I manually researched **1,407 Indian startups** to record each company's current status, the latest fiscal year with revenue data, and whether its revenue is above or below **₹50 Cr**. I then built an Excel summary that uses formulas to analyse this data and check its quality.

![Summary sheet](images/summary.png)

## Dataset

| Column | Description |
|---|---|
| Name | Company name |
| Status | Active, Acquired, Inactive, Defunct/Restructuring, Partially Active, Strike Off, Unsure |
| Fiscal Year | Latest year with revenue data (FY 2016-17 to FY 2025-26) |
| Revenue cr | Above ₹50 Cr / Below ₹50 Cr / Undisclosed |
| Revenue Data Source | Tracxn, Inc42, Entrackr, RoC/MCA filings, corporate filings, media reports |

## Excel skills used

- **COUNTIF / COUNTIFS:** counts by status, revenue band and fiscal year
- **VLOOKUP:** company lookup that returns status, fiscal year, revenue and source
- **HLOOKUP + MATCH:** two-way lookup that returns any column for a selected company
- **SUMPRODUCT:** unique-name and duplicate checks
- **Data validation:** dropdown lists for the lookup inputs
- **IFERROR:** keeps the lookups from showing errors
- **Filters & conditional formatting:** fiscal years and revenue bands are colour-coded, with filters on every column of Sheet1.

## Key findings

- **99.4%** of the companies (1,398) are still active.
- **37.3%** (525) report revenue **above ₹50 Cr**, **62.0%** (873) are below, and 9 don't disclose revenue.
- **82.9%** of the companies (1,166) have FY 2024-25 revenue data.
- **97.6%** of records (1,373) have both a fiscal year and a revenue band.
- **31.6%** of records (444) are confirmed by two or more sources.

## Data quality checks

| Check | Result |
|---|---|
| Blank cells in key columns | 0 |
| Duplicate company names | 1 (listed twice) |
| Revenue known, fiscal year not verifiable | 25 |
| Both fiscal year and revenue missing | 9 |

## Files

- `Company_Status_Revenue_Summary.xlsx`: Sheet1 holds the raw research data. The Summary sheet holds all the formulas and analysis.

```
project4/
├── Company_Status_Revenue_Summary.xlsx   # Main file
│     ├── Sheet1   → All researched data (status, fiscal year, revenue, source) with filters and conditional formatting
│     └── Summary  → All formulas: COUNTIF/COUNTIFS, data quality checks, VLOOKUP/HLOOKUP
├── raw data.xlsx                         # Starting list of company names, before research
├── images/
│   └── summary.png                       # Screenshot of the Summary sheet
└── README.md
```


## Sources

The data was compiled from publicly reported information on Tracxn, Inc42, Entrackr, RoC/MCA filings, company filings and media reports. Revenue is recorded only as a band (above or below ₹50 Cr), not as exact figures.

## Author

[Jaspinder Singh] · [LinkedIn](https://www.linkedin.com/in/jaspinder9)
