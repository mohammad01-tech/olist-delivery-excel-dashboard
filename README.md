# Olist Delivery Performance Dashboard (Excel)

An Excel analysis of 95,299 delivered Brazilian e-commerce orders: how often deliveries arrive after the estimated date, which states and product categories are most affected, and how late delivery relates to review scores. Built with Power Query, formulas, PivotTables and slicers, and checked against an earlier SQL analysis of the same data.

![Dashboard preview](dashboard/dashboard.png)



---

## 1. Problem Statement & Business Questions

An online marketplace promises each customer an estimated delivery date. When an order arrives after that date, customers can leave worse reviews, and the revenue tied to those orders is exposed. This project asks where that happens.

The dashboard answers four questions:

1. How often are orders delivered after the estimated date, and how do review scores change as delivery slips?
2. Which states have the highest late-delivery rates, once very small states are excluded?
3. Which product categories carry the most revenue in late orders?
4. Do the answers change when the data is filtered to one state or one category?

This project reuses the dataset from my [SQL analysis of the same data](https://github.com/mohammad01-tech/ecommerce-satisfaction-sql-analysis), but asks different questions (state-level reliability, category-level revenue at risk) and rebuilds the data from the raw tables. The SQL results serve as a validation checkpoint, not as the story.

## 2. Dataset Overview

| Item | Detail |
|---|---|
| Source | Olist Brazilian E-Commerce Public Dataset (Kaggle) |
| Raw files used | orders, order_items, order_reviews, customers, products, product_category_name_translation |
| Source size | 99,441 orders |
| Analysis table | `fact_orders`: 95,299 rows × 22 columns |
| Grain | One row per delivered order |
| Time coverage | Purchases from 2016 to 2018 (first and last years are partial) |
| Currency | Brazilian reais (R$) |
| Geography | 27 Brazilian state codes (26 states plus the Federal District) |

Key fields in `fact_orders`:

| Field | Meaning |
|---|---|
| `order_id` | Unique order key |
| `customer_state` | State of the customer |
| `order_delivered_customer_date`, `order_estimated_delivery_date` | Actual and promised delivery datetimes |
| `review_score` | 1 to 5 stars (one usable review per order) |
| `order_value` | Sum of item prices in the order (excludes freight) |
| `freight`, `n_items` | Total freight and number of items |
| `category` | English category of the order's most expensive item |
| `delay_days` | Delivered minus estimated, in days (negative = early) |
| `delay_bucket` | Early / On time / Late / Very late |
| `is_late` | 1 if `delay_days` > 0 |
| `low_score` | 1 if `review_score` is 1 or 2 |
| `revenue_late` | `order_value` if the order is late, else 0 |
| `state_eligible` | "Yes" if the state has at least 500 orders |

## 3. Data Quality Audit

Issues found before analysis, and what each would have caused if ignored:

| Issue | Size | Consequence if ignored |
|---|---|---|
| Orders marked "delivered" with no delivery date | 8 orders | They cannot be measured against the estimate, and an earlier version of my SQL query silently labelled them "Very late" |
| Orders with more than one review | 547 orders (over a third with conflicting scores) | The correct score is ambiguous, so these orders are excluded |
| Orders with several item rows | Many | Joining raw items to orders repeats each order once per item and inflates every count and average |
| Products with no category | 610 products, which leaves 1,364 orders as "unknown" | Revenue by category would be understated or dropped |
| Small states | Several states under 500 orders | A state with few orders produces unstable rates (one state reached 23.3% on fewer than 500 orders) |
| Locale formatting | Windows regional settings | Currency displayed as `$11,19,563` (dollar sign, Indian digit grouping) for a Brazilian-real value |

## 4. Data Cleaning & Transformation

**Power Query (steps in order)**

1. Loaded each raw CSV as a connection only, and set the date columns to Date/Time instead of text.
2. **Reviews:** kept only orders with exactly one review (`reviews_clean`), because the correct score is ambiguous for duplicates.
3. **Items:** grouped to one row per order (sum of price, sum of freight, count of items) *before* merging, to avoid row fan-out.
4. **Category:** joined products and the English translation table, replaced missing names with `unknown`, and assigned each order the category of its most expensive item.
5. **Fact table:** filtered to `order_status = delivered`, removed orders with no delivery date, then merged customers (left), reviews (inner) and items (left).
6. **Checkpoint after every merge:** row count must stay at 95,299.

**Calculated columns (Excel)**

| Column | Rule | Why |
|---|---|---|
| `delay_days` | delivered − estimated (fractional days) | Keeps the same time precision as the SQL analysis |
| `delay_bucket` | ≤ −7 Early, ≤ 0 On time, ≤ 7 Late, otherwise Very late | A week either side of the promise is a meaningful customer experience |
| `is_late` | 1 if `delay_days` > 0 | Late rate = average of this flag |
| `low_score` | 1 if `review_score` ≤ 2 | Share of low reviews = average of this flag |
| `revenue_late` | `order_value` × `is_late` | Revenue in late orders, by category or state |
| `state_eligible` | Lookup from a `Lists` sheet: Yes if the state has 500+ orders | Lets the "500+ orders" rule and "Top 10" live on different pivot fields |

**Validation against SQL and pandas (the `Validation` sheet)**

| Check | Result |
|---|---|
| Total orders | 95,299 matches |
| Early / On time / Late / Very late counts | 70,528 / 17,149 / 4,390 / 3,232 match |
| Average score by bucket | 4.32 / 4.20 / 3.18 / 1.73 match |
| % low review by bucket | 8.96% / 10.20% / 36.08% / 78.43% match |
| Late rate: SP, RJ, MG | 5.85% / 13.28% / 5.52% match |

Every decision above is also recorded in the workbook's `Cleaning_Log` sheet.

## 5. Dashboard Walkthrough & Key Findings (Question → Answer)

**Q1. How often are orders late, and how do reviews change?**
8.00% of orders (7,622 of 95,299) arrive after the estimated date. Review scores fall steadily as delivery slips: 4.32 for orders delivered a week or more early, 4.20 on time, 3.18 when late, and 1.73 when delivered more than 7 days after the estimate. The share of 1–2 star reviews rises from 8.96% (early) to 78.43% (very late). Late delivery is strongly associated with poor reviews. This is an association, since the data cannot rule out other causes.

![](dashboard/reviewsbybucket.png)

**Q2. Which states have the highest late rates?**
Among states with at least 500 orders, the highest rates are MA (19.4%, 708 orders), CE (15.2%), BA (13.7%) and RJ (13.3%, 12,142 orders). Six of the top ten (MA, CE, BA, PA, PB, PE) are in northern or north-eastern Brazil. The largest states are much lower: SP is 5.85% (40,056 orders) and MG is 5.52% (11,217 orders). The chart shows order counts next to rates so that a high rate on a small base reads differently from one on a large base.
![](dashboard/late_rate_by_state.png)

**Q3. Which categories carry the most revenue in late orders?**
The largest amounts are in health_beauty (R$ 109K), watches_gifts (R$ 102K), bed_bath_table (R$ 88K), sports_leisure (R$ 84K) and computers_accessories (R$ 73K). Total revenue in late orders is R$ 1.12M. These categories have late rates close to the 8.0% overall rate, so their revenue at risk reflects their size more than unusual lateness. The gap between states (5.5% to 19%) is much wider than the gap between large categories.
![Dashboard preview](dashboard/categories_revenue_late.png)
**Q4. Do the answers hold under filters?**
The state slicer re-calculates the KPIs, the review-score chart and the category chart. The category slicer does the same for the KPIs, the review-score chart and the state chart. For example, selecting SP shows 40,056 orders at 5.85%, and selecting RJ shows 12,142 orders at 13.28%.

**Caveats and edge cases**
- The dataset has no seller location, so distance as an explanation for the regional pattern is plausible but untested.
- A state's top-10 ranking under a category filter rests on small samples, because the 500-order rule is based on all orders.
- Before building the state pivot, I predicted MG would have the highest late rate among the three largest states. The data showed RJ highest and MG lowest.
- Orders with duplicate reviews were excluded, and customers who re-review often had a problem, so scores could be slightly optimistic.

## 6. Tools, Architecture & Limitations

**Stack:** Excel (Power Query, structured tables, COUNTIFS / SUMIFS / AVERAGEIFS, VLOOKUP, nested IF, GETPIVOTDATA, PivotTables, PivotCharts, slicers). The SQL results (SQLite) and pandas were used for validation only.

**Workbook structure**

| Sheet | Purpose |
|---|---|
| `Dashboard` | KPI cards, three charts, two slicers |
| `Dash_Data` | The pivots that feed the dashboard |
| `fact_orders` | The cleaned order-level table (95,299 rows) |
| `Validation` | Checks against SQL and pandas, with OK / CHECK flags |
| `Cleaning_Log` | Every cleaning decision and its row count |
| `Lists` | State order counts and the 500-order eligibility flag |
| `Pivot_State`, `Pivot_Category` | Supporting pivots |

**Refresh and slicer behavior**
- After any change to the data or helper columns, use **Data → Refresh All**.
- The state slicer is deliberately not connected to the state pivot, and the category slicer is not connected to the category pivot. Excel removes a Top 10 filter when a slicer on the same field is cleared, so those two charts always show a stable top 10.
- The "500+ orders" rule runs on a separate `state_eligible` field, because Excel allows only one value filter per field.

**Limitations**
- **Late is defined against the estimated date,** not against a customer's expectation.
- **Category is the most expensive item** in each order. A category's revenue therefore includes other items in the same order.
- **Revenue is item price only** and excludes freight.
- **Association, not causation.** Nothing here shows that late delivery causes low scores.
- **Coverage:** only delivered orders with a delivery date and a single review are included, and the 500-order cutoff for states is a judgement call.
- **Time effects** are not analysed. The dataset has partial first and last years.

**Lessons recorded in the workbook**
- Adding a column in Power Query shifted the column letters and silently broke formulas that pointed to old positions. The validation sheet caught it, and new helper columns now go at the end of the table.
- `COUNTBLANK` on a whole column counts the empty cells below the data (953,276 in this workbook), so counts are always bounded to the table.
