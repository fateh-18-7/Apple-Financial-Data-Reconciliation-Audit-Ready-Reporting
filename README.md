# Apple Financial Data Reconciliation & Audit-Ready Reporting

An Excel reconciliation exercise on Apple Inc. (AAPL) quarterly figures from FY2021–FY2023 10-K and 10-Q filings. Six errors were planted on purpose and then found, logged and corrected to produce an audit-ready dataset.

## Problem

Regulatory reporting teams receive raw financial data with duplicates, sign errors, blanks and keying mistakes. Every fix has to be traceable. This project simulates that workflow from start to finish.

## What's inside

| Sheet | Contents |
|---|---|
| 1. Raw Data (Messy) | 25 quarterly records (revenue, net income, gross profit, operating income) with 6 planted errors |
| 2. Reconciliation Workbook | Error log ERR-001 to ERR-006: type, original value, corrected value, variance, action, status |
| 3. Clean Dataset | Post-reconciliation records, each with a reconciliation flag |
| 4. Audit-Ready Report | Annual totals, year-over-year growth, key metrics and a preparer sign-off block |
| 5. Control Framework | 8-point data control checklist, each control mapped to the error it caught |

## Errors found and fixed

| ID | Type | Fix |
|---|---|---|
| ERR-001 | Duplicate entry | Excluded from the clean dataset |
| ERR-002 | Sign error (negative revenue) | Sign corrected |
| ERR-003 | Missing value | Populated from the filing |
| ERR-004 | Number stored as text | Converted to numeric |
| ERR-005 | 10x magnitude / decimal error | Corrected to the filed value |
| ERR-006 | Wrong currency label | Relabelled USD |

## Controls

Completeness, duplicates, sign errors, formatting, magnitude, currency, source verification and audit trail.

## Files

- `Apple Financial Data & Audit Report.xlsx`: the workbook
- `Apple Financial Data & Audit Report_Summary.pdf`: project summary

**Tools:** Microsoft Excel (lookups, SUM/IF, YoY calculations, structured tables)

Source: Apple Inc. public filings on SEC EDGAR. This is an independent learning project, not affiliated with Apple.
