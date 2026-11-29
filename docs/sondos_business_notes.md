# Business Understanding — Sondos

**Author:** Sondos  
**Phase:** 01  
**Status:** Draft v4 — revised after Mahmoud’s review  
**Note:** Draft prepared from an initial inspection of the 9 Olist tables. Every number below comes from that inspection. Every hypothesis is marked untested. To be reviewed and defended by Sondos with Mahmoud.

---

## A. Business objectives (2–3 proposals)

- **Objective 1 — Commercial Growth.** Identify which states and product categories are driving or losing revenue between Jan 2017 and Aug 2018, so the Commercial team can decide where to focus growth.
- **Objective 2 — Customer Value.** Measure true repeat purchase (excluding same-day split orders) and compare the first orders of returning vs. non-returning customers, so CRM can decide what to improve in the first customer experience.
- **Objective 3 — Marketplace Supply–Demand Balance.** Identify states and categories where demand is served by distant or highly concentrated sellers, so Seller Acquisition can decide where to recruit new sellers.

**My chosen objective and justification:**

**Chosen (umbrella) objective:** Identify where the marketplace should expand (which states, categories, and seller supply) in order to grow revenue and repeat purchase, using Jan 2017 – Aug 2018 data.

The three proposals are combined into one story: *supply (sellers) → experience (shipping/delivery) → customer return → revenue growth.* Objectives 1 and 3 are the core. Objective 2 is the first to be dropped if time is short.

**Justification**

- **Decision.** A marketplace-growth owner (see Section B) must decide where to invest: which regions to grow, and which sellers or categories to recruit or support.
- **Data support.**
  - Revenue, category, state and seller fields exist and join cleanly: `orders`, `order_items`, `products`, `customers`, `sellers`. Every `customer_id` in `orders` exists in `customers`, and every `order_id` in `order_items` exists in `orders`.
  - Sellers are more concentrated in SP than customers are: SP holds 1,849 of 3,095 sellers (about 60%) but 41,746 of 99,441 customer orders (about 42%).
  - Only about 3.1% of real customers (2,997 of 96,096 `customer_unique_id`) appear on more than one order, so repeat purchase looks like a weak point.
- **Limits.**
  - The data has no cost, profit, marketing channel, campaign or discount fields. We measure revenue, not profit, and we cannot say *why* a customer bought.
  - The period is only about two years, so a customer who returns later is invisible.
  - Relationships between distance, shipping, delivery and repeat purchase will be correlations, not proven causes.

---

## B. Stakeholders and decisions

| Stakeholder | Decision that should improve | Linked objective |
|---|---|---|
| Head of Marketplace Growth (primary owner of the umbrella objective) | Which states, categories and seller supply to prioritize for expansion | Umbrella |
| Commercial / Category Management | Which categories and states to push, and where shipping cost may be hurting sales | 1 |
| CRM / Marketing | What to improve in the first order experience to raise repeat purchase | 2 |
| Seller Acquisition / Seller Management | Which regions and categories to recruit sellers for, and how to reduce dependence on a few large sellers | 3 |
| Operations / Logistics (secondary) | Where shipping cost and delivery performance need attention (input to Objectives 1 and 3) | 1, 3 |

---

## C. At least five business questions, ranked by priority

1. **(Obj 1)** Which states and product categories contributed most to revenue growth or decline between Jan 2017 and Aug 2018?
2. **(Obj 3)** In which states is demand served mostly by sellers from *other* states (seller state → customer state flow), and does this show up as a higher freight-to-price ratio?
3. **(Obj 2)** What is the true repeat-purchase rate once same-day split orders are separated from real returns?
4. **(Obj 2)** Do the first orders of returning customers differ from those of non-returning customers (delivery delay, review score, freight ratio, category)?
5. **(Obj 1/3)** In which categories and states does freight consume the largest share of the item price?
6. **(Obj 1)** What drove the order spike in Nov 2017 (4,631 orders in Oct 2017 vs 7,544 in Nov 2017): which categories and states? No cause is assumed, since the data has no promotion fields.
7. **(Obj 3)** How concentrated is revenue among sellers, and which categories are most exposed if a top seller leaves?

**Why are questions 1–3 the highest priority?**
Each one maps directly to one objective (1, 3 and 2), so together they cover the whole story. They can be answered with tables we already understand, without heavy modeling. Each leads to a clear decision for a named stakeholder. Question 3 is also a prerequisite for Objective 2: until we separate same-day split orders from real returns, any retention number is unreliable. Questions 4–7 are diagnostic and add depth once 1–3 are answered.

---

## D. KPI definitions

All KPIs use `order_purchase_timestamp` between **2017-01-01 and 2018-08-31** (2016 and Sep–Oct 2018 are nearly empty).

| KPI | Exact definition/formula | Level (order/customer/item) | Filters / period | Why it matters |
|---|---|---|---|---|
| **Primary KPI: Item GMV (Gross Merchandise Value)** | `SUM(order_items.price)`, excluding freight. This is the value of goods sold through the platform, **not Olist’s own revenue** (commission and costs are unknown) | Item (aggregated by state, category, month) | Main view: orders not `canceled`/`unavailable`. Sensitivity view: `delivered` only. Growth compared on the same months (Jan–Aug 2017 vs Jan–Aug 2018). State = customer state | Direct measure of marketplace sales volume; the base for Objective 1 |
| **Supporting 1: Observed Cross-Day Repeat Purchase Rate** (working name) | Customers (`customer_unique_id`) with orders on **2+ different calendar days** ÷ total distinct `customer_unique_id`. Alternative definitions are compared in Section I.2 (≥24 h, ≥7 d, ≥30 d between first and last order) | Customer | Same period; orders not canceled/unavailable | Measures retention for Objective 2. A different calendar day is not proof of two independent purchase experiences, so the definition is tested for sensitivity |
| **Supporting 2: Freight-to-Price Ratio** | `SUM(freight_value) ÷ SUM(price)` | Item (aggregated by category and state) | Same filters. Overall figure on the inspection: about 16.6% | Shows where shipping may discourage purchases or burden low-price products |
| **Supporting 3: Local Fulfilment Share** (replaces the Seller Supply Index as the main Objective 3 measure) | For each customer state: share of items sold by sellers located in the **same state**, plus share sold by SP sellers (from the `seller_state` → `customer_state` flow). The old index (state seller share ÷ state Item GMV share) is kept only as an exploratory view | Item (aggregated by customer state) | Same period. Seller state from `sellers`, customer state from `customers` | A seller can sell to customers in other states, so seller share alone cannot prove a supply shortage. The flow shows where demand is actually served from |

Currency is not stated in the data (assumed BRL). To be confirmed.

---

## E. Hypotheses — NOT YET TESTED

- **H1:** Freight-to-price ratio is higher in states whose customers are served mostly by sellers from other states (low Local Fulfilment Share).
- **H2:** A meaningful share of the apparent repeat customers are same-day split orders, so the Observed Cross-Day Repeat Purchase Rate is clearly below the naive 3.1%. (Motivation: a first check suggested roughly 999 of 3,345 consecutive repeat order pairs are less than one day apart.)
- **H3:** First orders that were delivered late or received a low review score are associated with a lower probability that the customer returns.
- **H4:** Revenue growth between 2017 and 2018 is concentrated in a small number of states and categories rather than being broad-based.

None of these has been tested formally. Results may support, reject or only partly support them. Preliminary descriptive signals (not formal tests) are in Section I.

---

## F. Data needs, uncertainty and limitations

**Tables and fields that may help**

| Need | Tables / fields |
|---|---|
| Revenue, freight, items per order | `order_items` (`price`, `freight_value`, `order_id`, `product_id`, `seller_id`) |
| Order dates, status, delivery performance | `orders` (all timestamp and status columns) |
| Real customer identity and state | `customers` (`customer_unique_id`, `customer_state`), linked via `orders.customer_id` |
| Category (English names) | `products`, `product_category_name_translation` |
| Seller location and concentration | `sellers`, `order_items.seller_id` |
| Distance seller → customer (approximate) | `geolocation` through zip prefix |
| First-experience signals | `order_reviews` (`review_score`), delivery vs estimated date |
| Payment behavior (optional) | `order_payments` |

**Data quality issues that may affect the analysis (documented, not yet fixed)**

- `customers`: zip prefix stored as integer; 23,995 rows have 4 digits (all SP), consistent with lost leading zeros.
- `geolocation`: 261,831 fully duplicated rows; 31 latitudes and 37 longitudes outside Brazil's range; 19,015 distinct zips for about 1M rows. 278 customer zips and 7 seller zips are missing from the table.
- `order_reviews`: 814 repeated `review_id`; 547 orders with more than one review.
- `orders`: 775 orders without items; some delivered orders miss dates (for example 14 delivered orders without `order_approved_at`).
- `order_payments`: 249 of 98,665 orders where total payments differ from items + freight by more than 1.
- `products`: 610 products without category.
- Coverage: 2016 and Sep–Oct 2018 are nearly empty, so the reliable window is Jan 2017 – Aug 2018.

**What cannot be inferred**

- Profit, margin or ROI (no costs).
- Which marketing channel, campaign or discount drove a purchase (no such fields).
- Why a customer bought or did not return (only that they did or did not within about two years).
- Causation: distance, shipping and delivery relationships will be correlations.
- Exact distances: zip prefixes are areas, not addresses.
- Abandoned carts or lost sales (only completed orders are recorded).

---

## G. What a useful business deliverable looks like

A short decision pack for the Head of Marketplace Growth:

1. **One-page executive summary:** the 3–4 main findings, each with a number and a recommended action.
2. **Dashboard with three pages**, one per objective:
  - Revenue by state, category and month (Obj 1)
  - Observed Cross-Day Repeat Purchase Rate and first-order comparison (Obj 2)
  - Seller Supply Index map by state and seller concentration (Obj 3)
3. **State/category expansion priority table:** where to recruit sellers or push growth first, with the evidence behind each row.
4. **Limitations slide:** what the data cannot say, so decisions are not over-trusted.

A deliverable is useful if a stakeholder can read it and know *what to do next* and *how sure we are*.

---

## H. Open questions for Mahmoud / tech-lead review

*Update: the four review points received on this draft are answered in Section J.*

1. Is combining three objectives under one umbrella acceptable, or should the scope be narrowed to Objectives 1 and 3?
2. Is "different calendar days" a good rule to separate true repeat purchases from split orders, or should a longer window (for example 7 days) be used?
3. Should delivery performance be a core KPI or only a diagnostic supporting metric?
4. Which orders count as revenue: only `delivered`, or everything except `canceled`/`unavailable`? (Orders still in progress affect the Aug 2018 edge.)
5. Is state-level analysis enough for the Seller Supply Index, or should it use a finer level (such as city)?
6. Is the currency BRL? Should values be adjusted for inflation, or is nominal revenue acceptable for a two-year window?
7. For orders with several sellers, should revenue be attributed per item (current plan) or per order?
8. How should the 775 orders without items be treated in revenue and order counts?

---

## I. Preliminary evidence from the first data inspection

*Descriptive only. Window: orders purchased Jan 2017 – Aug 2018. Main view excludes `canceled` and `unavailable`. Item GMV = item price excluding freight; currency assumed BRL. First-pass figures, to be re-computed and validated in Colab after data preparation. They differ slightly from earlier sections because of these filters.*

### I.1 Commercial Growth (Objective 1)

Item GMV in the window is about 13.45M across 97,905 orders. Average order value is 137.4 but the median is 86.9, so a few large orders pull the mean up. Item GMV peaks in Nov 2017 (about 1.00M).

![Monthly Item GMV](charts/01_monthly_revenue.png)

![Top 8 categories by Item GMV](charts/02_top_categories.png)

**Like-for-like growth (same months: Jan–Aug 2017 vs Jan–Aug 2018):**

| View | Jan–Aug 2017 | Jan–Aug 2018 | Growth |
|---|---|---|---|
| Not canceled/unavailable (main) | 3.08M | 7.34M | +138% |
| Delivered only (sensitivity) | 2.99M | 7.22M | +141% |

Only 1,699 of 97,910 non-canceled orders in the window (1.7%) are not yet `delivered`, so the choice of view barely changes the picture.

![Growth by state, Jan–Aug](charts/03_growth_by_state.png)

- Growth is above 100% in all top 8 states, from +104% (RJ) to +166% (SP). It looks broad-based at state level, which does not support H4 so far. Category-level growth has not been checked.
- Nov 2017 is a peak month and is outside the Jan–Aug comparison. We do not know why it peaked: there are no promotion fields.

### I.2 Customer Value (Objective 2)

Real customers in the window: 94,707. Sensitivity of the repeat definition:

| Definition | Repeat rate |
|---|---|
| Naive: 2+ orders | 3.04% |
| 2+ different calendar days | 2.17% |
| Last order at least 24 h after first | 2.14% |
| Last order at least 7 days after first | 1.97% |
| Last order at least 30 days after first | 1.57% |

The exact number depends on the definition (1.6% to 3.0%), but every definition says repeat purchase is low. About 29% of the naive "repeat customers" only have orders on the same day.

![Naive vs cross-day repeat rate](charts/04_repeat_naive_vs_true.png)

![Repeat rate by first-order experience](charts/05_first_order_repeat.png)

- Using the calendar-day definition: first order on time → 2.21% repeat vs late → 1.62%; first review 4–5 → 2.26% vs 1–2 → 1.75%.
- **Caution:** differences are about 0.5 points, no significance test has been run, late joiners had less time to return, and these are correlations. The first-order comparison has not been repeated under the alternative definitions. H3 is not confirmed.

### I.3 Marketplace Supply–Demand Balance (Objective 3)

**Where items actually come from (customer state → seller state):** overall only 36.1% of items are sold by a seller in the customer’s own state, and 71.4% are sold by SP sellers.

| Customer state | Item GMV share | Active-seller share | Same-state sellers | SP sellers | Freight / price |
|---|---|---|---|---|---|
| SP | 38.3% | 59.7% | 76.3% | 76.3% | 13.8% |
| RJ | 13.4% | 5.5% | 7.6% | 66.6% | 16.8% |
| MG | 11.7% | 7.9% | 13.0% | 66.3% | 17.1% |
| PR | 5.0% | 11.3% | 14.3% | 64.0% | 17.3% |
| BA | 3.8% | 0.6% | 2.1% | 71.4% | 19.7% |
| ES | 2.0% | 0.8% | 0.4% | 73.0% | 18.1% |

(Selected states; the charts show the top 10 by Item GMV.)

![Where items come from](charts/08_seller_to_customer_flow.png)

![Item GMV share vs seller share (exploratory)](charts/06_supply_vs_demand.png)

![Freight ratio by state](charts/07_freight_ratio.png)

- In every non-SP state in the top 10, SP sellers supply about 64–73% of items, whatever the state’s own seller share. PR has 11.3% of sellers but only 14.3% of its customers’ items come from local sellers, which explains why the seller-share index looked inconsistent for PR.
- The top 10% of sellers bring 67.3% of Item GMV (3,029 active sellers).
- SP has the lowest freight ratio (13.8%), BA the highest (19.7%). The link to distance or to dependence on SP sellers is **not tested** yet and needs a distance measure after `geolocation` cleaning.
- **Cannot tell yet:** exact seller–customer distance, or the cost of recruiting sellers.

---

## J. Review log — Mahmoud’s four points

| # | Review point | Response | Change made |
|---|---|---|---|
| 1 | Item Revenue is not Olist’s revenue (commission and costs unknown); rename it | Agreed | Renamed to **Item GMV** everywhere in this document, with an explicit note that it is not platform revenue |
| 2 | Seller share ÷ revenue share cannot prove a seller shortage, because sellers sell across states | Agreed, and the data confirms it: only 36.1% of items are sold within the same state, and 71.4% come from SP sellers | Added the seller → customer state flow and **Local Fulfilment Share** as the main Objective 3 measure; the old index is exploratory only; H1 was rewritten around the flow |
| 3 | Name the repeat rate “Observed Cross-Day…” and test alternative definitions | Agreed | Renamed; compared 5 definitions (3.04% to 1.57%) in I.2. Conclusion (low repeat) is stable, the exact level is not |
| 4 | Compare the same months in both years; decide between non-canceled and delivered-only | Agreed. The earlier chart compared Jan–Jun in both years, so it was already like-for-like, but covered 6 months only | Growth now compares Jan–Aug vs Jan–Aug (+138%, about 140% either way). Main view = non-canceled/unavailable excluded; delivered-only kept as the sensitivity view because only 1.7% of orders differ |
