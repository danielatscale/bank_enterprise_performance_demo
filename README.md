# bank_enterprise_performance

An AtScale SML semantic model of the `BANK_ENTERPRISE_PERFORMANCE` schema in database `SE_DEMO_LIBRARY`, through
the AtScale data connection `SnowflakePartner`.

- `catalog.yml` and `connections/` are the SML repository files.
- `context/` holds the inputs that the semantic model was built from;
  `context/manifest.yaml` says where they came from.
- `build.yaml` holds the project settings. `comodel` finds the project by this file.

Publish through git and AtScale Design Center.

To test the semantic model with Canary, start with `comodel canary info`: the steps,
the format of `canary-cases.yaml`, and what to do when a step fails.

## Semantic model `bank_enterprise_performance`

One galaxy model over four facts that share conformed dimensions:

| Fact | Grain | Metrics |
| --- | --- | --- |
| `FACT_DEPOSIT_SNAPSHOT` | branch x product x segment x month | Deposit Balance, Average Daily Deposit Balance, Deposit Account Count (semi-additive, last snapshot); Accounts Opened / Closed, Interest Expense |
| `FACT_LOAN_ORIGINATION` | one consumer loan | Loan Count, Origination Amount, Average Loan Amount / Interest Rate / LTV, 30 / 60 / 90+ DPD counts, Delinquent Balance |
| `FACT_PAYMENT_TRANSACTION` | client x product x month | Fee Revenue, Payment Volume, Payment Transaction Count |
| `FACT_LOAN_FACILITY_SNAPSHOT` | facility x month | Commitment, Outstanding, Undrawn, Nonperforming Balance (semi-additive); Interest Income, Average NIM bps |

Dimensions: Date (Year > Quarter > Month > Day), Market (Region > State > Market), Branch,
Product (Line of Business > Category > Product), Customer (type, segment, industry vertical,
revenue band, geography), Line of Business, Risk Rating, and the degenerate Deposit Customer
Segment, Loan Vintage and Loan Attributes (delinquency status, FICO band, term).

Calculations: QoQ and YoY growth (ParallelPeriod), Fee Revenue YTD (PeriodsToDate),
delinquency rates, deposit attrition rate, average loan size, nonperforming ratio, utilization.
