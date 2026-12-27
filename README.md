# Insurance Agency Performance Dashboard

Power BI dashboard analysing insurance agency premium, retention, loss ratio and hit ratio across 6 states (2005–2015).

## Business Problem
An insurance group works with independent agents and needs clear metrics to compare performance by agency, state, product line and quoting system.

## Dashboard

### Agency Overview
![Agency Overview](images/01_agency_overview.png)

### Retention and Growth
![Retention and Growth](images/02_retention_growth.png)

### Hit Ratio
![Hit Ratio](images/03_hit_ratio.png)

## Data Preparation
- Replaced `99999` placeholder values with blanks across 36 columns.
- Split one wide file of 213,328 rows into `Performance`, `DimAgency` and `Quotes` tables.
- Unpivoted 16 quote and bound columns to compare quoting systems.
- Kept quote data at agency level to avoid double counting.

## Data Model and Measures
`DimAgency` has a one-to-many relationship with both `Performance` and `Quotes`.

DAX measures include Total Premium, Retention Ratio, Loss Ratio, Hit Ratio and Premium Growth.

## Key Findings
- Total written premium is 4.19bn, with Ohio contributing the largest share.
- Retention is 87.25% overall, highest in PA (88.5%) and lowest in IN (82.8%).
- Premium grew only 3.31% between 2006 and 2013.
- Commercial Line premium rose from 152M to 190M, while Personal Line fell from 261M to 237M.
- Commercial quotes convert far better than Personal quotes (47.6% vs 11.6%).

## Recommendations
- Investigate why Personal Line premium is falling.
- Review low-converting quoting systems such as ELINKS (2.1%) and PLRANK (3.4%).
- Study practices in high-retention states to improve retention in Indiana and Michigan.

## Notes
2005 and 2015 contain partial-year data. Quote data has no year or state breakdown.

## Files
- `insurance_agent_performance.pbix`: Power BI report
- `data/`: zipped source data
- `images/`: dashboard screenshots
