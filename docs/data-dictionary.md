# Data Dictionary

This document describes every field used in the Ecommerce Sales Dashboard, across both tables in the data model.

---

## Table: Details

Order-line level data — one row per product sold within an order.

**Order ID** — Unique identifier linking this line item to an order. Used to join with the Orders table.

**Amount** — Total sale value of the line item, before profit calculation.

**Profit** — Profit earned on this line item. Can be negative for loss-making sales.

**Quantity** — Number of units sold in this line item.

**AOV** — Average Order Value. Average amount per order, used to gauge basket size.

**Category** — High-level product grouping: Clothing, Electronics, or Furniture.

**Sub-Category** — Specific product type within a category, for example Printers, Phones, Trousers, Saree, or Bookcases.

**PaymentMode** — How the customer paid: COD, UPI, Debit Card, EMI, or Credit Card.

---

## Table: Orders

Order-level data — one row per order, containing customer and location details.

**Order ID** — Unique identifier for the order. Joins to the Details table.

**Order Date** — Date the order was placed. Used to derive Month and Quarter for time-based visuals.

**CustomerName** — Name of the customer who placed the order.

**City** — City the order was shipped to.

**State** — State the order was shipped to. Used as the State slicer in the dashboard.

---

## Relationship

`Details[Order ID]` connects to `Orders[Order ID]` in a many-to-one relationship. Each row in Details represents a product line item, and multiple line items can belong to the same order in the Orders table.

---

## Derived Fields

**Quarter** — Derived from Order Date (Q1: January–March, Q2: April–June, Q3: July–September, Q4: October–December). Powers the Quarter slicer.

**Month** — Derived from Order Date. Used in the Profit by Month visual.
