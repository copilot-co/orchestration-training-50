# Track: Feature Delivery

Purchasing staff place supplier orders by email and later enter generic stock adjustments. The
business wants supplier purchase orders in MonaSupply so orders, receipts, and inventory movements
are traceable. The work crosses shared contracts, a new API module, inventory ownership, and the web
app. You will coordinate the delivery and resolve a policy disagreement about partial shipments.

**Best for:** teams coordinating a business feature across API contracts, service boundaries, tests,
and user interface work.

## Setup

Follow the [training start guide](../../README.md).

## Exercises

| # | Exercise | You will produce |
|---|---|---|
| 1 | [Approaches to agent coordination](exercises/01-approaches-to-agent-coordination.md) | Validated dependencies, a scoped implementation plan, and a coordination approach for Exercise 2 |
| 2 | [Coordinating multiple agents](exercises/02-coordinating-multiple-agents.md) | An accepted contract and a tested API path to create a supplier and a draft purchase order |
| 3 | [Automating workflows](exercises/03-automating-workflows.md) | A pull request review workflow that maps acceptance criteria to evidence, and a Copilot automation that prepares a weekly purchasing status |
| 4 | [Guardrails and human control](exercises/04-guardrails-and-human-control.md) | A least-privilege agent, a reviewed workflow boundary, a verified ruleset, and an owner-approved receiving plan |
| 5 | [Design your agent system](exercises/05-design-your-agent-system.md) | A design in Copilot and an independently verified low-stock quantity rule ready for human review |

```mermaid
flowchart LR
  setup[Setup: business brief and issues] --> e1[1: compare approaches and plan the implementation]
  e1 --> e2[2: contracts and API]
  e2 --> e3[3: automate acceptance evidence]
  e2 --> e4[4: decide receipt policy and plan receiving]
  e3 --> e4
  e4 --> e5[5: design and test a low-stock quantity rule]
```

## Files and agent roles

The setup step installs `requirements-analyst`, `contracts-steward`, `api-builder`, `web-builder`,
and the shared `verifier` for independent, no-edit verification. The contracts steward owns shared types; the API builder owns
Purchasing code; the web builder consumes accepted contracts. Inventory schema changes stay with the
Inventory owner. During impact assessments, agents report in the format defined by the shared
`coordinate-investigation` skill. The agent profiles are starting configurations to evaluate and
refine.

| Path | Contents |
|---|---|
| `scenario/files/` | Supplier purchase order requirements and receipt policy options |
| `scenario/issues/` | Feature epic, dependent work, policy conflict, and follow-up |
| `scenario/agents/` | Preconfigured Feature Delivery agent profiles |
| `track.json` | App version, verification commands, prerequisites, and provisioning steps |

Next: [Exercise 1: Approaches to agent coordination](exercises/01-approaches-to-agent-coordination.md).
