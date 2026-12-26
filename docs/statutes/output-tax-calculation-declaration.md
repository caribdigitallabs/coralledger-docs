---
sidebar_position: 5
title: Output Tax Calculation and Declaration
description: Output VAT computation duties and return declaration workflow
---

# Output Tax Calculation and Declaration

Statutory Basis: [Value Added Tax Act, 2014 (as amended by the VAT (Amendment) (No. 2) Act, 2021)](https://laws.bahamas.gov.bs/), s. 10

## What statute says

[Value Added Tax Act, 2014 (as amended by the VAT (Amendment) (No. 2) Act, 2021)](https://laws.bahamas.gov.bs/), s. 10 establishes the **Standard rate** of VAT. Registered persons must calculate output VAT on taxable supplies and declare those amounts in the correct return period.

The Bahamas VAT system applies four categories:

- **Standard** (10%) - most goods and services, per s. 10
- **Reduced** (5%) - items listed by tariff code in the Fourth Schedule; from 1 Sep 2025 when sold in a food store (including a licensed pharmacy), and from any seller from 1 Apr 2026
- **Zero-Rated** (0%) - qualifying exports (per s. 22) and specified essentials
- **Exempt** - supplies where no VAT is charged and no input tax is recoverable (certain financial services, residential rent, etc.); also, from 1 Apr 2026, food listed in Part III of the Second Schedule sold unprepared by a food store

Output tax is not just a single total. It is a structured declaration that depends on correct categorization, timing, and adjustment handling across all sales-related activity.

### Seller-axis rule for unprepared food

The April 2026 food exemption applies on a **seller axis**:

| Seller type | Unprepared food | Prepared food |
|---|---|---|
| **Food store** (listed goods only) | **Exempt** | Standard 10% |
| **Any other seller** (e.g., convenience store, fast-food outlet, hotel) | **Standard 10%** | Standard 10% |

The treatment turns on three recorded facts: whether the seller met the food store definition at the time of supply, whether the goods are listed in the schedule in force at the time of supply, and whether they were sold unprepared, as the VAT Act defines that word. No food sold within The Bahamas is zero-rated; zero-rating comes only from the First Schedule.

## What platform does

CoralLedger Comply aggregates categorized transactions into return-period summaries and populates DIR-oriented return outputs. It highlights missing categories, unusual values, and validation issues before finalization.

The Generate Return flow makes output tax transparent by showing category-level totals and the resulting net VAT position. Users can inspect and correct source data before creating a finalized return export.

## Customer responsibility

You remain accountable for the correctness of category decisions and supporting records behind each output figure. Comply calculates based on the data you approve; it does not replace management review.

Before submission, your team should confirm completeness (all taxable supplies included), correctness (rates and category treatment), and adjustments (credit notes, write-offs, corrections) for the filing period.

## Related by-topic guides

- [Generate VAT Return](/docs/vat-returns/generate-return)
- [VAT Categorization](/docs/transactions/categorization)
