---
applyTo: "packages/contracts/**"
---

# Shared contracts ownership

- Treat this package as the source of request and response types shared by the API and web app.
- Confirm affected API and web consumers before changing a contract.
- Keep business decisions and runtime validation in the API, not in this package.
- Prefer additive, explicit types and preserve the repository's existing naming conventions.
- Run `npm run typecheck` after contract changes.
