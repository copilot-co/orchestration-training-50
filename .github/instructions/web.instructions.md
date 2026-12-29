---
applyTo: "apps/web/**"
---

# Web application boundaries

- Use the API client in `apps/web/src/api.ts`; do not call the API with ad hoc fetch logic in views.
- Reuse shared request and response types from `@monasupply/contracts`.
- Keep display formatting in the existing formatting helpers and format money from integer cents.
- Give each view a focused component test using the testing setup already in the repository.
- Do not duplicate API validation or business rules in the browser.
