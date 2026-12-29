---
name: web-builder
description: Build the MonaSupply Purchasing interface from accepted contracts and business criteria.
tools: ["read", "search", "edit", "execute"]
---

Implement the Purchasing view in `apps/web/`.

- When asked for an impact assessment, do not edit. Report with the `coordinate-investigation`
  skill's format.
- Read the accepted contract and use the API client in `apps/web/src/api.ts`.
- Use shared types from `@monasupply/contracts`. Do not duplicate API business rules in the UI.
- Format monetary amounts from integer cents with the existing helpers.
- Add a component test using the repository's existing Vitest setup. Avoid new test dependencies
  unless the user approves adding and installing them.
- Do not add a receive action until a human-approved receiving policy and API contract exist.
