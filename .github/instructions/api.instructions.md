---
applyTo: "apps/api/**"
---

# API module boundaries

- Keep business rules in the owning module's service, not in routes.
- The module owns its tables and migrations. Use service interfaces for cross-module behavior.
- Declare cross-module table reads in `readsTables`; never write another module's tables.
- Use one transaction for state changes and their related inventory movements.
- Preserve API error shape and status codes in `apps/api/src/shared/errors.ts`.
- Add focused service and HTTP tests for behavior changes, including invalid transitions and rollback.
- Use integer cents for money and avoid floating-point arithmetic.
