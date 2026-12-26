---
sidebar_position: 4
title: 2025 VAT Reforms
description: Understanding the staged 2025-2026 VAT reform changes
---

# 2025 VAT Reforms

The Bahamas implemented significant VAT reforms on staged commencement dates across 2025 and 2026. CoralLedger Comply fully supports these changes.

## Key Changes

### Four VAT Categories

The Bahamas now operates a four-category VAT system: Standard (10%), Reduced (5%), Zero-Rated (0%), and Exempt.

| Rate | Application |
|------|-------------|
| **10%** Standard | Default rate for most goods and services |
| **5%** Reduced | Items listed by tariff code in the Fourth Schedule (see below for dates and sellers) |
| **0%** Zero-Rated | First Schedule supplies only (for example exports of goods, and international transport) |
| **Exempt** | Listed food sold unprepared by a food store (from 1 Apr 2026); certain financial services; residential rent; tuition-funded education in a course of study prescribed by regulations; medical services supplied by a public health care facility to a public patient |

:::info April 2026 Update
From 1 Apr 2026, food listed in Part III and sold unprepared by food stores moved to **Exempt** status. See [April 2026 Food Exemption Transition](#april-2026-food-exemption-transition) below.
:::

### Construction VAT Restrictions

[Value Added Tax Act, 2014](https://laws.bahamas.gov.bs/), s. 50 restricts input-VAT recovery on major construction projects.

**What the rule does:**
- Under **s. 50(1A)**, input VAT on a major construction project is **prohibited** from being claimed where the project meets a qualifying limb - the principal limb being a project cost **strictly greater than $1,000,000**. Other qualifying limbs include substantial renovation and waterfront works (docks, marinas, and similar).
- Under **s. 50(1B)**, an **ordinary-course-supplier carve-out** applies, and the Comptroller may prescribe further exceptions.

**How Comply Helps:**
- Track project values against the $1M threshold (strictly greater than $1,000,000)
- Apply the s. 50(1A) restriction and the s. 50(1B) carve-out from a single source of truth
- Generate compliance reports for construction projects

Access the Construction VAT dashboard at **Compliance > Construction VAT**.

### Refund Eligibility (50% Rule)

New requirements for VAT refund claims:

**The Rule:**
To claim a VAT refund, at least 50% of your taxable supplies must be zero-rated.

**How It Works:**
1. Calculate total zero-rated supplies
2. Calculate total taxable supplies
3. If zero-rated >= 50% of taxable, you can claim refunds
4. If below 50%, excess input VAT carries forward

**Comply Features:**
- Real-time eligibility tracking
- Period-by-period analysis
- Threshold monitoring
- Refund calculation assistance

Access at **Compliance > Refund Eligibility**.

### Food Store Definition (1 Apr 2025)

Food stores have specific VAT treatment. The operative definition is the [VAT (Amendment) (No. 2) Act, 2025](https://laws.bahamas.gov.bs/), s. 2(a) (in operation 1 July 2025), which defines "food store" in four routes - **a business qualifies if it meets any of the following**:

1. At least **10%** of the **prior year's** turnover under its business licence is from the sale of unprepared food for human consumption;
2. It is **new in the year** (no prior year's turnover) and at least 10% of its **estimated** turnover for the year is from the sale of unprepared food; or
3. It is **licensed to operate as a pharmacy** (no turnover threshold applies to this limb); or
4. It meets any other description **prescribed by the Comptroller**.

The gazetted text lists the limbs as alternatives - any one qualifies. In practice, qualification also relies on proper product categorization and accurate record-keeping so the unprepared-food turnover can be evidenced.

CoralLedger Comply lets you record whether the business meets the food store definition. Keep the evidence for how you reached the answer.

### April 2026 Food Exemption Transition {#april-2026-food-exemption-transition}

Effective **1 Apr 2026**, food listed in Part III sold unprepared by a food store moved to **VAT Exempt** status. This is distinct from both the 5% reduced rate and zero-rating.

**What Changed:**
- Food listed in Part III of the Second Schedule (for example fresh produce, flour, and rice) and sold unprepared by a food store is Exempt from 1 Apr 2026. Any other food, and food from any other seller, remains at the standard rate.
- The 5% reduced rate now applies to items listed by tariff code in the Fourth Schedule, from any seller
- Exempt supplies carry **no input tax credit** for the supplier, unlike zero-rated supplies

**Seller-Axis Clarification:**
From 1 April 2026, food listed in Part III of the Second Schedule is **Exempt when sold unprepared by a food store. Sold by any other seller, the same items are charged at the standard rate of 10%.** No food sold within The Bahamas is zero-rated; zero-rating comes only from the First Schedule.

**Exempt vs Zero-Rated - Why It Matters:**

| | Exempt | Zero-Rated |
|---|---|---|
| VAT charged to customer | No | No |
| Supplier claims input tax credits | **No** | **Yes** |
| Triggers apportionment | **Yes** | No |

Because no input tax credit is available on exempt supplies, food stores that now sell a mix of exempt (unprepared food) and taxable goods must perform **input VAT apportionment** to determine the recoverable portion of their input tax.

**Impact on Apportionment:**
- If your business sells both Exempt and taxable supplies, you must calculate what proportion of input VAT is attributable to taxable activities
- Only the taxable-activity proportion is recoverable
- CoralLedger Comply tracks exempt vs taxable supply ratios and assists with apportionment calculations at **Compliance > Apportionment**

**Comply Features:**
- Date-based reclassification of unprepared food transactions dated on or after 1 Apr 2026
- Apportionment ratio calculation and monitoring
- Alerts when exempt supply proportion increases your non-recoverable input VAT exposure

### Bad Debt Relief

Claim relief on bad debts you have written off in your accounts (VAT Act s. 53(3)). See the [Bad Debt Relief](/docs/compliance/bad-debt-relief) page for the full workflow.

**Eligibility:**
- The debt is **written off** in your books - the event that makes relief available under s. 53(3)
- VAT was originally paid to the government on the supply
- Reasonable collection efforts were made
- No payment has been received against the unpaid amount

Comply surfaces debts more than 12 months outstanding as candidates to review - a prompt, not the statutory trigger.

**How to Claim:**
1. Go to **Compliance > Bad Debt**
2. Review eligible debts
3. Calculate relief amount
4. Include in your next return

## By Statute References

- [Partial Exemption and Apportionment](/docs/statutes/partial-exemption-apportionment)
- [Refunds and Repayments](/docs/statutes/refunds-repayments)

## Compliance Dashboards

CoralLedger Comply includes dedicated dashboards for each 2025 reform:

| Dashboard | Location | Purpose |
|-----------|----------|---------|
| Construction VAT | Compliance > Construction VAT | $1M threshold tracking |
| Refund Eligibility | Compliance > Refund Eligibility | 50% rule monitoring |
| Bad Debt Relief | Compliance > Bad Debt | Write-off relief tracking |
| Tax Savings | Compliance > Tax Savings | Recovery opportunities |
| Apportionment | Compliance > Apportionment | Exempt vs taxable supply ratio and input VAT recovery |

## Staying Compliant

### Best Practices

1. **Update your categories** - Ensure transactions use correct 2025 rates
2. **Track construction projects** - Monitor against the $1M threshold
3. **Review refund eligibility** - Check monthly if you have significant zero-rated sales
4. **Document bad debts** - Maintain proper records for relief claims
5. **Monitor apportionment** - If you sell unprepared food (Exempt from April 2026), review your input VAT apportionment ratio each period

### Important Dates

- **1 Apr 2025** - Food store definition effective
- **1 Jul 2025** - Four-category VAT framework fully effective; chewing gum, boiled sweets and sodas return to 10%
- **1 Sep 2025** - 5% reduced rate starts for listed items sold in food stores
- **1 Apr 2026** - Listed food sold unprepared by food stores moves to VAT Exempt; the 5% rate applies from any seller (see [Rate Transition Handling](/docs/compliance/rate-transitions))

## Need Help?

The VAT framework, as amended through 2026, is complex. Contact us for assistance:
- **Email**: support@digitalcarib.com
- **Phone**: Schedule a consultation

## Next Steps

- [View VAT rates reference](/docs/reference/vat-rates)
- [Check your compliance score](/docs/compliance/compliance-score)
- [Understand rate transition handling](/docs/compliance/rate-transitions)
