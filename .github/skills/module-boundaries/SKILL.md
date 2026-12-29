---
name: module-boundaries
description: Keep MonaSupply module ownership and migration boundaries intact.
---

# MonaSupply module ownership

| Module | Owns | Declared reads |
|---|---|---|
| Products | `products` | None |
| Orders | `orders`, `order_items` | Use Products and Inventory services |
| Inventory | `inventory`, `inventory_adjustments` | `products` |

- Only a module writes to its own tables. Use its service interface for cross-module operations.
- Add migrations to the owning module's `migrations.ts`, with IDs like
  `inventory/002-add-ledger-reference`.
- Do not edit or reorder an existing migration.
- When a change needs another module's table or schema, identify that owner and request a coordinated
  change. The owner makes and tests the change, then records any new cross-module read in `readsTables`.
- Run `npm run typecheck` and `npm test`, including the migration-boundary tests.
