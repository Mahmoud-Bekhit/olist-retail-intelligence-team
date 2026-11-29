# Phase 01 — Business Understanding

**Project:** Olist Retail Intelligence  
**Team:** Mahmoud & Sondos  
**Status:** Business direction agreed by both teammates; technical KPI specifications subject to Phase 02 validation.  
**Tools:** Google Colab, Python, SQL, GitHub  
**Context:** A simulated marketplace management case study using historical Olist data, not an engagement commissioned by Olist.

## 1. Management problem and business objective

**Business goal: Sustainable Marketplace Growth.**

> Identify opportunities for sustainable marketplace growth by analyzing commercial performance, customer experience, and seller distribution, and provide actionable, data-driven recommendations.

Management needs to decide where to prioritize resources: improve customer experience, investigate delivery and seller performance, or explore growth opportunities across regions and product categories. We will compare the scale of problems, potential benefits and operational feasibility. Actual implementation costs, net profit and intervention effects cannot be established from the supplied dataset alone.

## 2. Stakeholders and decisions

| Stakeholder | Decision supported |
|---|---|
| Marketplace Growth / Management | Prioritize commercial opportunities and customer-experience improvements |
| Customer Experience / Support | Investigate recurring negative-review patterns and complaint themes |
| Operations / Logistics | Identify delivery stages and segments that warrant investigation |
| Commercial / Category Management | Prioritize regions and categories using observed sales performance |
| Seller Management / Acquisition | Investigate seller concentration and possible regional supply opportunities |
| CRM / Marketing (later) | Explore links between first-order experience and subsequent observed purchases |

## 3. Agreed scope and responsibilities

### Workstream A — Customer Experience (Mahmoud)

- Measure negative reviews by rate and absolute count, with review coverage reported.
- Investigate associations with delivery delays, sellers and product categories.
- Explore themes in available negative-review comments, including potential product-related issues.
- Recommend investigations and feasible interventions without presenting correlations as causes.

### Workstream B — Commercial Growth & Marketplace Supply (Sondos)

- Analyze Item GMV and growth by time, customer state and product category.
- Quantify seller concentration, seller-to-customer state flows and local fulfilment share.
- Investigate freight-to-price ratios and possible expansion opportunities; observed purchases are not proof of unmet demand.
- Distinguish merchandise value from Olist's platform revenue and profit.

### Shared extension — Customer Retention (after A and B)

- Investigate whether first-order experience and commercial/supply patterns are associated with repeat purchases.
- Use `customer_unique_id`, rather than order-specific `customer_id`, to track customers across orders, subject to key validation.
- Compare repeat definitions and equal-follow-up cohorts to address right censoring.
- Same-day orders may represent split orders, but this is not established by the data.

Both teammates own the shared data model, metric definitions and final recommendations. Each reviews the other's work. Retention, predictive modeling and deployment are later extensions, not prerequisites for the initial descriptive analysis.

## 4. Ranked business questions

| Priority | Business question | Owner |
|---|---|---|
| 1 | Where are negative reviews concentrated, considering both the rate and absolute count? | Mahmoud |
| 2 | How do negative-review rates and counts differ between late and on-time deliveries? | Mahmoud |
| 3 | Which customer states and categories contribute most to observed Item GMV and like-for-like growth? | Sondos |
| 4 | How do seller-to-customer flows, seller concentration and freight-to-price ratios vary across regions and categories? | Sondos |
| 5 | Which sellers, categories and available complaint themes are associated with unusually high negative-review rates, accounting for sample size? | Mahmoud |
| 6 | How do customer experience and commercial guardrails move over time? | Both |
| Later | Is first-order experience associated with repeat purchase within a comparable observation window? | Both |

The ordering is a proposed execution priority within the agreed two workstreams, not a claim about the relative business impact of each problem.

## 5. Shared KPI register — working definitions

**Common proposed reporting window:** orders purchased from 2017-01-01 inclusive to 2018-09-01 exclusive. Validate completeness in Phase 02. Use purchase month for comparable order cohorts and explicitly label any separate review-date analysis. Compare Jan–Aug 2017 with Jan–Aug 2018 for year-over-year growth. Report nominal monetary amounts; BRL is assumed pending source confirmation.

**Proposed commercial population:** orders excluding `canceled` and `unavailable`, with a delivered-only sensitivity view. Do not silently treat missing item records as zero-valued orders. Track all order statuses separately. Final population, review selection and missing-data rules require team sign-off after the audit.

| KPI | Role / owner | Working calculation and grain |
|---|---|---|
| Negative Review Rate | Primary, CX / Mahmoud | Eligible distinct rated orders with a valid selected score of 1–2 divided by eligible distinct orders with a valid selected score of 1–5; order grain. Resolve multiple reviews per order before calculation. Main scope provisionally all order statuses to capture poor experiences beyond delivered orders; report status-specific breakdowns. |
| Item GMV | Primary, Growth / Sondos | Sum of item `price` for eligible commercial orders, excluding freight; item grain. Not platform revenue or profit. Compare on the same periods and filters. |
| Total Orders | Shared commercial guardrail / Both | Count distinct eligible commercial `order_id` values by purchase month. Report all-status order counts separately. Does not measure units sold. |
| Average Order Value (AOV) | Shared commercial guardrail / Both | Item GMV divided by distinct eligible orders represented in the item numerator, excluding freight; disclose orders excluded due to missing item data. |
| Late Delivery Rate | Diagnostic / Mahmoud | Delivered distinct orders with actual delivery calendar date after estimated delivery calendar date, divided by delivered distinct orders with both dates valid. Audit timestamp anomalies and report coverage. |
| Freight-to-Price Ratio | Diagnostic / Sondos | Sum of `freight_value` divided by sum of `price` for the same eligible item population, with a positive aggregate denominator; ratio of sums, not mean of item ratios. |
| Local Fulfilment Share | Diagnostic / Sondos | Within each customer state, eligible items with known seller and customer states where seller state equals customer state, divided by eligible items with both states known. Report missing-state coverage. Same-state selling is a location proxy, not proof of local dispatch. |
| Observed Repeat Purchase Rate | Later shared metric / Both | Distinct customers with a subsequent eligible order within a fixed follow-up horizon (proposed 90 days), divided by customers eligible for complete follow-up. Test alternative time-gap rules, e.g. distinct calendar days or at least 7 days. Use first observed purchase and acknowledge incomplete pre-period history. |

**Quality companion:** Review Coverage = distinct orders with a valid selected review divided by distinct orders in the corresponding review-analysis population. Review coverage, date coverage and excluded-order counts must be visible alongside results. Do not treat these as evidence that interventions succeeded.

The two primary KPIs belong to different workstreams; no composite score or arbitrary weights are proposed. Commercial guardrails monitor business activity but do not measure profitability. No numeric improvement target is fixed before a validated baseline and stakeholder agreement.

## 6. Hypotheses — untested

- H1: Late deliveries are associated with a higher negative-review rate than on-time deliveries.
- H2: Negative-review rates vary across sellers and categories beyond simple differences in order volume.
- H3: Available negative-review text for on-time orders contains product-related complaint themes.
- H4: Some regions have lower local fulfilment shares and higher freight-to-price ratios; the relationship may vary by category and item mix.
- H5: Item GMV growth is concentrated in certain state/category segments when measured by contribution to absolute growth, not only percentage growth.
- H6 (later): Poor first-order experience is associated with lower observed repeat purchase after accounting for comparable follow-up windows.

These hypotheses may be supported, rejected or remain inconclusive. They are not causal claims.

## 7. Data needs and limitations

The nine Olist CSVs cover orders, customers, items, reviews, products, sellers, payments, geolocation and category translation. Audit their keys, grain, coverage and cardinalities before joining. Use order-level and item-level analytical tables separately where necessary to prevent inflated counts and money values.

- Costs, commissions, profit and marketing/discount data are not available in the supplied files; GMV and AOV cannot establish profitability or ROI.
- No direct evidence of actual inventory, authenticity, correct item receipt or named carriers is available. Review comments are signals, not independent verification.
- Seller location is not proof of a shipping origin or unmet regional demand. Observed transactions do not capture abandoned carts or total market demand.
- Historical observation limits repeat-purchase measurement; geolocation by ZIP prefix gives approximate locations, not exact addresses.
- Sondos's draft contains preliminary descriptive numbers and audit findings, but they must be reproduced from original data and validated in Colab before entering the official results. Mahmoud's 100-order example was hypothetical and must never be reported as Olist evidence.

## 8. Success criteria and deliverables

- Reproducible, reviewed data audit and shared metric specifications.
- Two focused descriptive analyses with evidence, sample sizes, limitations and clear recommendations.
- A shared dashboard and executive summary that connect customer experience to commercial performance without claiming causality.
- Prioritized recommendations with expected benefits and implementation uncertainties; actual intervention impact requires additional data and suitable experiments or evaluation designs.
- A well-documented GitHub repository with individual contributions, peer-reviewed pull requests and runnable Google Colab notebooks.

## 9. Scope exclusions and later work

No claims of causal impact, profit optimization, verified product authenticity, carrier ranking or proven seller shortages. No model selection, deployment or automation until the business questions, data quality and descriptive baselines are established. Retention is a shared extension, not a third parallel workstream at the start.

## 10. Team agreement and next phase

- Mahmoud: customer-experience workstream and shared project direction agreed.
- Sondos: commercial-growth workstream and shared project direction agreed.
- Team agreement: the shared objective, retention as a later link, and two initial workstreams were accepted in the project discussion.
- Individual notes remain as a record of each contributor's reasoning. This document supersedes them for shared scope, but does not overwrite them.
- Technical decisions still open: order filters, duplicate review selection, exact observation window, timestamp rules, currency confirmation and treatment of unmatched keys/items.

**Next:** Phase 02 — Data Understanding & Data Quality Audit, followed by metric sign-off. Commit this document on a feature branch and merge after peer review.
