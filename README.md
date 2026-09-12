# AI Bootcamp 6 - Agentic AI Business Canvas

## Project Overview

This project models an agentic AI workflow for inventory and order management. The available data connects current product stock, reorder thresholds, supplier lead times, and customer orders so an AI agent can identify stock risks and recommend operational actions.

## Files

- `inventory_data.csv` contains the product catalog and inventory details:
	- Product ID and product name
	- Current stock level
	- Reorder level
	- Restock lead time in days
- `order_data.csv` contains customer order details:
	- Order, customer, and product IDs
	- Quantity ordered
	- Order and delivery dates
	- Current order status

## Current Data Findings

- **Widget A** has 150 units in stock against a reorder level of 100, so no immediate replenishment is indicated.
- **Component C** has 60 units in stock against a reorder level of 50, so its inventory should be monitored.
- **Gizmo B** has only 5 units in stock against a reorder level of 20. It requires replenishment, with a stated restock lead time of 14 days.
- Order `ORD003` requests 10 units of Gizmo B and is marked **Awaiting Stock**, which is consistent with the current inventory shortage.
- The other recorded orders are in **Processing** or **Dispatched** status.

## Proposed Agentic AI Workflow

1. **Inventory Monitoring Agent** compares each product's stock level with its reorder level.
2. **Order Analysis Agent** links open orders to affected products and checks whether available stock can satisfy demand.
3. **Risk Assessment Agent** prioritizes shortages using order status, quantity, and supplier lead time.
4. **Recommendation Agent** proposes actions such as creating a replenishment request, escalating a delayed order, or notifying the customer.
5. **Human Approval Step** allows an operations team member to review and approve purchase or customer-communication actions.

## Business Objective

Reduce stockouts and delayed deliveries by detecting inventory risks early, prioritizing the most urgent orders, and supporting faster replenishment decisions.

## Data Limitations and Next Steps

The sample data is intentionally small and does not include supplier details, unit costs, demand history, safety stock, or purchase-order records. A production version should add those fields and validate date formats, order quantities, and inventory updates before enabling automated actions.

