# Exercise 2: Coordinating multiple agents

The feature spans shared contracts, a new Purchasing API module, the Inventory ledger, and the web
app. Contracts block the builders, while a dispute about partial shipments blocks receiving. This
exercise builds just enough of the Purchasing API to create a supplier and a draft purchase order.

<!-- provisioned-note -->
> This repository includes the exercises, scripts, and reference files in `training/`.
> Run the commands in this guide from the repository root.
<!-- provisioned-note -->

## Goal (50 minutes)

Approve a shared contract, deliver the supplier-to-draft path, and verify it without writing to
Inventory. The full Purchasing brief is not the in-class build scope. Choose a coordination route
and keep every handoff and checkpoint visible.

## Starting state

- Continue in your Exercise 1 session with the validated dependencies and scoped plan, or bring a
  Copilot-generated summary with the dependency order, owners, rejected proposal, and deferred work.
- The latest MonaSupply release is the baseline. The brief and issue 05 disagree about partial receipts.
- No one has authority to decide receipt policy through an agent prompt.

## Plan the work and approve the contract (8 minutes)

### Coordination map

Each file has one owner. A step starts only when the step it waits for has passed its checkpoint.
No dependent implementation starts before you approve the contract.

| Step | Task | Owner | Owns | Waits for | Checkpoint |
|---|---|---|---|---|---|
| 1 | Shared supplier and purchase order types | `contracts-steward` | `packages/contracts/` | Approved task split and proposed types | You approve the contract diff |
| 2 | Supplier and draft purchase order API | `api-builder` | `apps/api/src/modules/purchasing/`, its registration in `apps/api/src/app.ts`, and `moduleSchemas` in `apps/api/src/db.ts` | Approved contract | You review the API changes and routes |
| 3a | Service test for draft validation or totals | `api-builder` | Its service test file | Accepted API | No production code changed |
| 3b | HTTP test: create a supplier, then a draft | `api-builder` | Its HTTP test file | Accepted API | No production code changed |
| 4 | Independent verification | `verifier` | No files | The integrated feature branch | You review the observed output and the diff |
| 5 | Integration and approval | You | The feature branch | Verification | You accept the change and open the pull request |

Receiving (AC4) and the Inventory interface are not in this build. The purchasing owner decides the
receiving policy; the Inventory owner owns Inventory's schema.

```mermaid
flowchart LR
    P[Approved task split] --> K[1 Contract]
    K --> C1{You approve the contract}
    C1 --> A[2 API path]
    A --> C2{You accept the API}
    C2 --> T1[3a Service test]
    C2 --> T2[3b HTTP test]
    T1 --> V[4 verifier]
    T2 --> V
    V --> C3{You review and approve}
```

### Choose a coordination route

Every route follows the same map and stops at the same checkpoints. The
[coordination by surface guide](../../../shared/docs/coordination-by-surface.md) has the commands.

| Route | Surface | How the steps run | What you do |
|---|---|---|---|
| `/orchestrate` | Copilot app | A coordinating session starts child sessions; you release each dependent stage | Check assignments, agents, and diffs before releasing work |
| `/fleet` | Copilot CLI or app | Steps 1, 2, and 4 are single-agent prompts in order; `/fleet` runs Step 3 in parallel | Run each checkpoint between prompts |
| Separate sessions | Any surface; the route on GitHub.com | One session per task, started with a handoff brief | Write handoffs, integrate branches, run each checkpoint |

Use the approach you chose at the end of Exercise 1 if your surface supports it.

### Approve the task split and contract

In CLI or app, work on a feature branch and use plan mode for the prompt below. On GitHub.com,
[ask for a plan without edits](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate)
in your main session, then start with the contract task. When sessions use separate branches,
review and integrate only approved changes into one feature branch. Give dependent sessions that
branch as their base, pushed first if they run remotely.

```text
Using the verified dependencies and scoped plan from Exercise 1, confirm the work order for
supplier creation and draft purchase order creation. Do not edit files. Name the owner, files,
dependency, and completion check for each task. Keep the two focused test tasks separate and
include independent verification. Propose shared types for suppliers, purchase orders, lines,
and statuses with contracts-steward. Leave Inventory writes, receiving, and web work out.
```

Approve the task split and proposed types before authorizing the steward to edit. Check the split
against the coordination map.

**With `/orchestrate`,** use the prompt below in your main session, with `/orchestrate` before it,
to start a contracts-steward child session. Otherwise, give this task to `contracts-steward`
directly. Include the approved types if you are using a separate session.

```text
Run only the contract task with contracts-steward on the feature branch. Write the approved
supplier and draft purchase order types in packages/contracts/src/index.ts. Return the diff
for review. Do not start API, Inventory, receiving, or web work.
```

Open each child session as it starts. Compare its assignment with the prompts in this exercise and
send a correction if a constraint is missing. Release one stage at a time after the preceding
checkpoint.

**Checkpoint: contract approval.** Review the contract diff, then integrate the approved contract
into the feature branch before any API work starts. Send changes back to `contracts-steward` if
needed.

## Build the API path (22 minutes)

After approving the contract, give `api-builder` its location and this single-agent task. If you
use `/orchestrate`, ask the coordinator to start just this API child on the updated branch:

```text
Use the accepted contract and the validated dependencies from Exercise 1. Implement only supplier
creation and draft purchase order creation (parts of AC1 and AC2). Apply the brief's validation and
integer-cents rules. Purchasing owns its migrations and tables (AC5). Do not write to Inventory or
build list/detail, status transitions, receiving, or web actions. Report the changed files and routes
in the session so I can brief the test tasks.
```

**Checkpoint: API accepted.** Review the API changes and routes before releasing the two test
tasks.

## Coordinate the tests (10 minutes)

Pass the approved routes and contract to both test tasks: one `api-builder` task owns the service
test for draft validation or totals, and another owns the HTTP test that creates a supplier and then
a draft. Use `/fleet` in CLI or app, assign just this parallel stage to your coordinator, or start
separate sessions from the same approved API branch with a handoff brief each. Watch `/tasks`,
the child sessions, or the session logs. Confirm which
agent took each test, that neither waited on the other, and that neither touched production code.
Review both results before integrating them.

## Verify and review (10 minutes)

Verification is independent: `verifier` did not write the change. Give it the integrated branch
and test paths. Ask it to run lint, typecheck, tests (including the migration-boundary tests), and
build; review the observed output. If checks cannot
run in the cloud, run them with `verifier` in the prepared checkout on the same revision.
Review the diff for accepted shared types, integer cents, and Purchasing's ownership boundary.
Reject reusing `inventory_adjustments.order_id` or writing directly to Inventory.

**Checkpoint: your approval.** Open the PR to `main` in your learner repository after accepting the
verified change. Leave it unmerged for Exercise 3; do not wait on hosted checks to start that
exercise.

The partial shipment disagreement remains open. Do not implement AC4 or add a receive button before
the purchasing owner approves a policy in the Copilot session. When Exercise 4 asks for the
proposed Inventory interface, use the interface and owner from your Exercise 1 session or its
summary instead of a repository file.

## Stretch: Purchasing view

Outside the timed exercise, complete the additional API endpoints the view needs before asking
`web-builder` to implement AC6 with a component test. Before reviewing it, copy the third-party
`web-design-guidelines` skill into `.github/skills/web-design-guidelines/`, including its license:

```bash
mkdir -p .github/skills/web-design-guidelines
cp -R "$PWD/training/shared/skills/web-design-guidelines/." .github/skills/web-design-guidelines/
```

Use it to review accessibility and responsive behavior. Treat it as review guidance, not a
replacement for component tests or the business acceptance criteria. Confirm the view uses the API
client and accepted shared types.

## You should now have

- [ ] A contract-first plan with one owner for shared types
- [ ] Observed coordination: which agent or session took each task and when each checkpoint passed
- [ ] An accepted contract, with Inventory ownership preserved and receiving deferred
- [ ] Supplier creation and draft purchase order creation, with focused service and HTTP tests
- [ ] Observed verification results and a reviewed pull request
- [ ] Optional: a Purchasing view for AC6 with a component test, reviewed with the web design skill

Next: [Exercise 3: Automating workflows](03-automating-workflows.md).
