# DAX Measures

This document lists the core DAX measures used to power the KPI cards and visuals in the dashboard.

---

## Sum of Amount

Total sales value across all orders (or the currently filtered selection).

```dax
Sum of Amount = SUM(Details[Amount])
```

Powers the **Sum of Amount** KPI card.

---

## Sum of Profit

Total profit across all orders (or the currently filtered selection).

```dax
Sum of Profit = SUM(Details[Profit])
```

Powers the **Sum of Profit** KPI card and the **Profit by Month**, **Profit by Sub-Category**, and **Profit by Customer** visuals.

---

## Sum of Quantity

Total number of units sold.

```dax
Sum of Quantity = SUM(Details[Quantity])
```

Powers the **Sum of Quantity** KPI card and the **Sum of Quantity by Category** donut chart.

---

## Sum of AOV

Average Order Value, aggregated across the current filter context.

```dax
Sum of AOV = SUM(Details[AOV])
```

> If AOV isn't a stored column , calculate it instead as:
> ```dax
> Average Order Value = DIVIDE([Sum of Amount], DISTINCTCOUNT(Orders[Order ID]))
> ```

## Quantity by Payment Mode %

Used to calculate the percentage share shown in the **Quantity by PaymentMode** donut chart. Power BI calculates this automatically when "Show value as % of total" is applied to the visual, but it can also be done explicitly:

```dax
Quantity % of Total =
DIVIDE(
    [Sum of Quantity],
    CALCULATE([Sum of Quantity], ALL(Details[PaymentMode]))
)
```

---

## Category Share %

Used for the **Sum of Quantity by Category** donut chart percentages.

```dax
Category Share % =
DIVIDE(
    [Sum of Quantity],
    CALCULATE([Sum of Quantity], ALL(Details[Category]))
)
```
