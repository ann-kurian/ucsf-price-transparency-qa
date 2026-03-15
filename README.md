# UCSF Price Transparency QA Framework
### CMS Compliance Validation · Charge Description Master · Excel

![Excel](https://img.shields.io/badge/Tool-Excel-1C2B4A)
![Regulation](https://img.shields.io/badge/Regulation-CMS--1694--F-1A7A6E)
![Dataset](https://img.shields.io/badge/Dataset-UCSF%20CDM%20June%202025-C4873A)
![Status](https://img.shields.io/badge/Status-Complete-22C55E)

---

## Overview

An end-to-end quality assurance workbook validating UCSF Medical Center's publicly available Charge Description Master (CDM) against CMS federal price transparency requirements (CMS-1694-F, effective January 2021).

The workbook applies five structured QA dimensions to a 50-row representative sample — producing an auditable, formula-driven compliance assessment with a leadership-ready summary dashboard.

**[→ Read Case Study](case_study.html)**
**[→ Download QA Workbook](UCSF_Price_Transparency_QA.xlsx)**
**[→ Source Dataset (UCSF Health)](https://www.ucsfhealth.org/about/pricing-transparency)**

---

## Key Findings

| QA Dimension | Issue | Rows Flagged | Severity |
|---|---|---|---|
| Field Completeness | Missing description or gross charge | 3 (6%) | CMS Required |
| Format Validation | Malformed CDM code | 2 (4%) | Data Quality |
| Pricing Logic | Cash price > gross charge | 2 (4%) | CMS Violation |
| Pricing Logic | Min negotiated > max negotiated | 2 (4%) | Data Entry Error |
| Anomaly Detection | Zero or null gross charge | 2 (4%) | Requires Review |
| **Overall** | **Pass all QA checks** | **42 (84%)** | **Compliant** |

---

## Workbook Structure

| Tab | Content |
|---|---|
| Cover | Project overview, dataset source, tab guide |
| 1 — CDM Sample | 50-row representative sample from UCSF CDM June 2025 |
| 2 — Field Completeness | CMS-required field presence checks (5 fields) |
| 3 — Format Validation | Code format, description length, numeric charge checks |
| 4 — Pricing Logic | Cash ≤ Gross · Min ≤ Max negotiated |
| 5 — Anomaly Detection | Zero charges, outliers ($15K+), missing payer rates |
| 6 — QA Summary | Aggregated pass rates, key findings, remediation priorities |

---

## CMS Requirements Validated

Per CMS Rule CMS-1694-F (effective January 1, 2021):

- **CDM Code** — unique identifier for each item/service
- **Description** — plain-language description of the item/service
- **Gross Charge** — full chargemaster price before any discounts
- **Discounted Cash Price** — self-pay rate (must be ≤ gross charge)
- **Payer-Specific Negotiated Rate** — rate agreed with specific insurer
- **De-identified Minimum Negotiated Charge** — lowest rate across all payers
- **De-identified Maximum Negotiated Charge** — highest rate across all payers

---

## Dataset

**UCSF Medical Center Charge Description Master — June 2025**
- Source: https://www.ucsfhealth.org/about/pricing-transparency
- Full dataset: 88,000+ rows
- Updated annually each June
- Published in compliance with CMS-1694-F

---

## Tools

`Excel` `Conditional Formatting` `Formula Logic` `CMS Compliance` `Healthcare Data QA`

---

*Portfolio project by Ann Mary Kurian — MS Marketing Intelligence, University of San Francisco*
