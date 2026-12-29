---
title: Supplier purchase orders
labels: [purchasing]
---

Purchasing staff need a traceable way to order products and record supplier deliveries in MonaSupply.
Read `docs/requirements/supplier-purchase-orders.md` before proposing implementation tasks.

Coordinate the contracts, API, Inventory integration, and web view. The brief assumes full receipts.
Issue 05 reports a policy conflict; a person must resolve it before receiving is implemented.

Sub-issues:
- Purchasing: shared contracts for suppliers and purchase orders
- Purchasing: suppliers and purchase order API
- Purchasing: receive stock against a purchase order
- Purchasing: Purchasing view in the web app
- Receiving: most deliveries arrive in more than one shipment
- Reorder from low stock
