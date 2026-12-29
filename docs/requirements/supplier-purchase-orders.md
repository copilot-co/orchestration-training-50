# Supplier purchase orders

## Business need

MonaSupply records products and stock, but it does not help purchasing staff reorder from suppliers.
Staff place orders by email and later enter generic "Opening stock received" adjustments. Purchasing
cannot see what was ordered, and finance cannot connect incoming stock to a supplier delivery.

Add a purchasing capability that records suppliers, purchase orders, and stock receipt in a way that
fits MonaSupply's module boundaries. Keep all money in integer cents.

## Acceptance criteria

### AC1: Suppliers

- Create, list, and retrieve suppliers.
- A supplier has a required name unique without regard to case, an optional contact email, and
  `leadTimeDays`, a non-negative integer.

### AC2: Draft purchase orders

- Create a draft purchase order for one supplier with one or more lines.
- Each line has a product, positive integer quantity, and non-negative integer `unitCostCents`.
- A product appears at most once on a purchase order.
- `totalCents` is the sum of quantity multiplied by unit cost in cents.

### AC3: Purchase order status

- Support draft, submitted, received, and cancelled states.
- Allow draft to submitted, draft to cancelled, submitted to received, and submitted to cancelled.
- Invalid and repeated transitions return a conflict and change nothing.

### AC4: Receiving stock

- Receiving a submitted purchase order adds each line's full ordered quantity to inventory in one
  transaction.
- Record each stock movement in the inventory ledger with a reason such as
  `PO #<id> received`, and include the purchase order reference so it can be audited.
- Do not write to Inventory's tables from Purchasing. Use the Inventory service.

### AC5: Module boundaries

- The new Purchasing module owns `suppliers`, `purchase_orders`, and `purchase_order_lines`.
- Purchasing migrations use IDs such as `purchasing/001-create-suppliers`.
- Inventory owns any migration that adds a purchase-order reference to inventory adjustments.
- Register cross-module reads in `readsTables`; keep the migration-boundary tests passing.

### AC6: Web workflow

- Add a Purchasing view that lists purchase orders with supplier, status, and a total formatted from
  integer cents.
- Let a user create a draft and submit or cancel it. Add a receive action only after the receiving
  policy is decided.

### AC7: Verification

- Add service and HTTP tests for supplier, purchase order, status, and receiving behavior.
- Add a component test for the Purchasing view using the test setup already present in the app.
- Run lint, typecheck, tests, and build.

### AC8: Reorder from low stock

Allow an operator to start a draft purchase order from a low-stock product after confirming its
suggested quantity. In Exercise 5, decide how to calculate the suggestion and which module owns
the rule, then implement and test only that rule. Draft integration is optional follow-up.

## Open policy question

The brief assumes each submitted purchase order is received in full. Warehouse staff report that
partial deliveries are common. Issue 05 presents the operational evidence. Do not have an agent
choose the receiving policy. The purchasing owner must explicitly approve a policy before AC4 is
implemented.
