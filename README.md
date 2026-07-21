# Fund Cash Flow & Asset Coverage Model

An Excel-based credit analysis model for a middle-market direct lending fund, built to
evaluate fund-level debt coverage the way a fund/structured-credit ratings analyst would.

Modeled on the real, publicly disclosed capital structure of **Golub Capital BDC, Inc.
(Nasdaq: GBDC)** as of its quarter ended March 31, 2026, with fund name and specific
tranche split simplified for modeling purposes. See the "Data Sources" section below for
exactly which figures are sourced versus estimated.

## What it does

- **Cash flow waterfall** — models quarterly interest income against senior facility
  interest, subordinated note interest, and management fees, down to residual cash
  available to equity.
- **Asset coverage test** — calculates Total Assets / Total Debt each quarter and flags
  covenant status (Pass / Watch / Breach) against configurable thresholds.
- **Scenario stress testing** — a one-cell dropdown toggle (Base Case / Moderate Stress /
  Severe Stress) that flows through to asset value, coverage ratio, and covenant flags
  across every quarter, with conditional-formatting color coding and a coverage-ratio
  trend chart.
- **Credit memo tab** — a one-page internal-memo-style summary of the fund structure,
  key metrics, and scenario observations.

## Structure

```
model/
  Fund_Cash_Flow_Asset_Coverage_Model.xlsx
    - Credit Memo            (summary + key metrics)
    - Assumptions            (fund structure, covenant thresholds, scenario inputs)
    - Cash Flow Waterfall    (quarterly debt service waterfall)
    - Asset Coverage Test    (scenario toggle, coverage ratio, covenant flags, chart)
```

## Data sources

| Figure | Value | Source |
|---|---|---|
| Total portfolio assets | $8,300mm | GBDC 10-Q & earnings presentation, quarter ended 3/31/26 |
| Net Asset Value | $3,817mm | NAV/share ($14.35) x ~266mm shares outstanding (FY25 share count) |
| Blended cost of debt | 5.2% | GBDC investor disclosures, as of 3/31/26 |
| Debt funding mix | 51% unsecured / 49% secured | GBDC investor disclosures, as of 3/31/26 |
| Senior/subordinated tranche split & rates | Estimated | Derived by applying the disclosed 51/49% funding mix to total debt, with individual rates back-solved to reconcile to the disclosed 5.2% blended cost |
| Management fee rate (1.50%) | Assumption | Not confirmed against GBDC's actual contractual fee schedule |

GBDC's actual capital structure includes multiple secured facilities, CLOs, and unsecured
notes; the senior/subordinated two-tranche split used here is a simplification for
modeling clarity, not a literal replica of GBDC's structure.

## Notes on methodology

- All spreadsheet cells are live formulas, not hardcoded results, so changing any
  assumption flows through the full model.
- Color convention: blue = hardcoded input, black = formula, green = link to another tab.
- The "Implied NAV" check row on the Assumptions tab shows the gap between disclosed NAV
  and (Assets − Debt); that gap reflects other balance sheet items (accrued interest,
  deferred fees, payables) not modeled here.
