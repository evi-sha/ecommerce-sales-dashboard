# Ecommerce Sales Dashboard

An end-to-end Power BI dashboard built to help an ecommerce business understand where its revenue and profit actually come from — and where they're leaking.

![Ecommerce Sales Dashboard](screenshots/dashboard-overview.png)

---

## Business Problem

The business was sitting on order-level data — amounts, profit, quantity, payment mode, category, customer, state — but had no consolidated way to answer basic operating questions:

- Which product categories and sub-categories are actually driving profit, versus just driving volume?
- Are customers paying in ways that are convenient for them, or costly for the business (e.g. heavy reliance on Cash on Delivery)?
- Which states and customers contribute most to profit, and where is the business overexposed to a small number of accounts?
- How is profit trending month over month, and are there dips worth investigating?

Without a single view of this, decisions on inventory, marketing spend, and payment incentives were being made on gut feel rather than data.

---

## Approach

I built a single-page interactive dashboard in Power BI Desktop, using slicers for **Quarter** and **State** so the business can move from a national view down to a specific region in two clicks.

The data model is split into two tables — order **Details** (amount, profit, quantity, AOV, category, sub-category, payment mode) and **Orders** (customer, city, state, order date) — joined on Order ID, with DAX measures for Sum of Amount, Sum of Profit, Sum of Quantity, and Sum of AOV.

Six visuals cover the core questions: a monthly profit trend, payment mode split, profit by sub-category, quantity by category, profit by sub-category at the state level, and profit by customer — so the same dashboard works for a quick KPI check or a deeper investigation.

---

## Insights

**Cash on Delivery dominates, and that's a cost problem, not just a preference.** COD accounts for 44% of all orders by quantity — nearly 2.5x the next closest method (UPI at 18%). COD carries higher fulfillment cost and return risk than digital payments, so this is a clear lever: incentivizing UPI or card payments could materially improve margins without touching pricing.

**Clothing drives volume, but not the most profit.** Clothing makes up 63% of quantity sold, yet when you look at profit by sub-category, **Printers** — an Electronics sub-category — comes out on top, ahead of clothing items like Phones and Accessories. This is a classic volume-versus-margin mismatch: the business may be over-indexing marketing and inventory spend on the category that moves the most units rather than the one that earns the most.

**Profit is geographically concentrated.** Maharashtra, Madhya Pradesh, Delhi, and Uttar Pradesh account for the bulk of state-level profit, with Maharashtra clearly in the lead. This suggests regional marketing and logistics investment would see better returns focused on these four states rather than spread evenly nationwide.

**Customer profit is concentrated in a handful of accounts.** Harivansh, Shiva, Madhav, and Sarita are the top profit-contributing customers by a wide margin over the rest of the base. This is worth flagging as a retention risk — losing even one or two of these customers would have an outsized impact on profit, so a loyalty or account-management strategy aimed specifically at top-tier customers could protect against that exposure.

**Profit trend across Q1 is positive but volume-driven.** Profit climbed steadily from January through March, in line with overall order volume — there's no sign yet of margin expansion, just more orders. Worth watching whether profit growth in future quarters comes from selling smarter (better mix, better payment incentives) or just selling more.

**Average Order Value is healthy but masks category-level variation.** The blended AOV looks strong overall, but it's pulled up by higher-ticket Electronics items like Printers. A category-level AOV breakdown would likely show Clothing running well below the average, meaning the high order count in Clothing isn't translating into comparable basket value.

**Furniture is a small but possibly under-leveraged category.** At only 18% of quantity sold, Furniture is the smallest category — but if its margin per unit is comparable to or better than Clothing's, it could be a candidate for targeted growth rather than being treated as an afterthought in merchandising decisions.

**Quarter-over-quarter comparison is the natural next step.** This dashboard currently gives a strong Q1 read; the real value comes from repeating this view across Q2–Q4 to see whether COD dependency, category mix, and top-customer concentration are stable patterns or specific to early-year buying behavior.

---

## How to Explore It Yourself

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone this repo:
   ```bash
   git clone https://github.com/Evisha/ecommerce-sales-dashboard.git
   ```
3. Open `reports/pr-ecommerce.pbix`
4. Use the Quarter and State slicers in the top right to drill into any region or time period

No Power BI installed? `reports/pr-ecommerce.pdf` has a static export of the full dashboard.

---

## Tools Used

Power BI Desktop for the dashboard and data model, DAX for calculated measures, and CSV/Excel as the underlying data source.

---

## Author

**Evisha Jaison**
[GitHub](https://github.com/Evisha) · evishajaison831@gmail.com
