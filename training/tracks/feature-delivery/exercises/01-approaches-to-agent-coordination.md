# Exercise 1: Approaches to agent coordination

Purchasing staff need purchase orders that connect supplier deliveries to stock changes. Before
anyone builds the feature, the team needs to know what it would change in MonaSupply, who owns each
change, and which decisions block which work. A coordinated team of specialists takes the analysis
through architecture, dependencies, and an implementation plan. Then you decide how to coordinate the
build. You will not implement anything here. Exercise 2 builds from the plan you validate.

<!-- provisioned-note -->
> This repository includes the exercises, scripts, and reference files in `training/`.
> Run the commands in this guide from the repository root.
<!-- provisioned-note -->

## Goal (35 minutes)

| Part | Time | You will | Evidence |
|---|---:|---|---|
| 1A Meet your team | 7 min | Map each agent's responsibility, overlaps, which tasks are independent or dependent, and where results need checking | A summary you checked against the files |
| 1B Coordinated agents | 23 min | Map dependencies and checkpoints, choose an approach per stage, then coordinate architectural analysis, dependency identification, and implementation planning | Validated dependencies and a scoped plan in the session |
| 1C Reflection | 5 min | Discuss the coordination and choose an approach for Exercise 2 | Instructor-led discussion |

## Three approaches to coordination

| Approach | Use it when | In this exercise |
|---|---|---|
| Single-agent execution | One context can do the task, or the task is one step | A specialist follow-up; the implementation plan |
| Parallel delegation | Tasks need no output from each other and change no shared files | The three read-only architecture analyses |
| Sequential or staged coordination | A task needs a validated result or a decision first | Dependency validation waits for the analyses; the plan waits for validated dependencies |

The choice follows from the dependencies, not from the tool. Map those first.

## Starting state

- The supplier purchase order brief in `docs/requirements/`, the purchasing issues, and the latest
  MonaSupply release are present. No Purchasing code exists yet.
- `.github/agents/` contains `requirements-analyst`, `contracts-steward`, `api-builder`,
  `web-builder`, and `verifier`. `.github/skills/` contains the shared `coordinate-investigation`,
  `verify-change`, and `module-boundaries` skills.
- You evaluate and, only where needed, refine this system. You do not build agents or skills.

## Choose a Copilot surface

Use the [coordination by surface guide](../../../shared/docs/coordination-by-surface.md) for the
commands on your surface. The surfaces differ:

- **Copilot CLI or app:** Open the prepared checkout. Use `/fleet` for the parallel stage, or start
  separate sessions and reconcile their results yourself. Monitor with `/tasks` in the CLI or the
  session timeline in the app.
- **[Copilot on GitHub.com](https://github.com/copilot):** Use the pushed scenario branch. Start one
  cloud agent session per independent task with its custom agent selected. There is no `/fleet`;
  you coordinate the sessions and bring their results into your main session. If cloud agent is
  unavailable, use the CLI or app.

Keep your main session for both exercises. If you switch sessions or environments and cannot resume
it, ask Copilot for a short summary of the relevant evidence, decisions, and next step and paste it
into the destination session. No file is needed.

## 1A: Meet your team

Read `.github/agents/*.agent.md` and `.github/skills/coordinate-investigation/SKILL.md`. To save time,
you may ask Copilot for a first pass, then check it against the files:

```text
Summarize the custom agents in .github/agents/ and the coordinate-investigation skill. For each
agent, give its responsibility and any responsibilities it shares with another agent. Then, for
taking the supplier purchase order requirements through to an implementation plan, list which tasks
can run independently, which depend on another agent's output, and where a result must be checked
before the next task uses it. Cite file lines. Do not edit files.
```

Check the summary against the files until you can answer:

- **Each agent's responsibility.**
- **Which responsibilities overlap,** and whether the overlap is a problem.
- **Which tasks can run independently.** These are candidates to run at the same time.
- **Which tasks depend on another agent's output,** and which output each one waits for.
- **Where a result must be checked** before the next task can rely on it.

Use the same session for 1B so the team review stays in context. Leave broader tool grants for
Exercise 4.

## 1B: Coordinated agents: from architecture to a plan

### Map the work before you delegate

Do this before reading the prompts. For each task, decide who owns it, what it waits for, and what
must be checked before anyone relies on its result:

| Task | Owner | Waits for | Checkpoint before the next task |
|---|---|---|---|
| Shared contract changes and their consumers | ? | ? | ? |
| API module, schema, and Inventory boundary | ? | ? | ? |
| Web views, navigation, and component test approach | ? | ? | ? |
| Reconcile, follow up, and validate the dependency map | ? | ? | ? |
| Sequence work items with owners and check criteria coverage | ? | ? | ? |

Apply the independence test in the `coordinate-investigation` skill. Then group the tasks into
stages and name the approach for each, with the reason, in one sentence in the session:
`Stage N: <approach>, because <what it waits for or why it is independent>.`

Check your map against this one:

```mermaid
flowchart TD
    A[Feature requirements] --> B[Contracts]
    A --> C[API]
    A --> D[Web]
    B --> E{You validate the dependencies}
    C --> E
    D --> E
    E --> F[Implementation plan]
```

The three analyses are independent only while they are read-only. Dependency validation waits for
all three, and the plan waits for validated dependencies. Use the supplied prompts for the timed
run; save alternative approaches for discussion.

### Stage 1: Analyze the architecture (parallel delegation)

Use this prompt with `/fleet`, or give each separate session the shared context and its own task:

```text
Analyze how MonaSupply's architecture must change for supplier purchase orders, as described
in docs/requirements/supplier-purchase-orders.md and the purchasing issues. Use README.md for the
architecture and module ownership, and the coordinate-investigation skill. No task edits files or
chooses the receiving policy.
Task 1, contracts-steward: identify the packages/contracts/ types to add or change and every API and
web consumer of each changed type.
Task 2, api-builder: identify the Purchasing module, its migrations, the moduleSchemas order in
apps/api/src/db.ts, and the Inventory schema and service changes needed for a receipt to record a
purchase order reference.
Task 3, web-builder: identify new and existing views affected, navigation, API client changes, how
existing views display inventory adjustments, and a component test approach using the existing setup.
Return the findings in the session with their evidence. Do not create a report file.
```

Watch who actually took each task, whether the tasks overlapped, and what the coordinator did.
With separate sessions, ask Copilot to reconcile the results after you bring them together.

### Stage 2: Identify dependencies (checkpoint)

This stage is the gate for Stage 3. Review where the agents agreed, disagreed, lacked evidence, or left work unowned. Prioritize where a receipt's purchase
order reference belongs. Follow up on one claim that could change the plan. For example:

```text
Ask @api-builder: can a receipt store a purchase order id in inventory_adjustments.order_id? Cite
the migration line, the foreign key setting in apps/api/src/db.ts, and how
apps/web/src/Inventory.tsx displays orderId. Do not edit files.
```

Validate the decisive evidence yourself or with `@verifier`, not with the agent that produced it:

```bash
grep -n "REFERENCES orders" apps/api/src/modules/inventory/migrations.ts
grep -n "foreign_keys\|moduleSchemas: ModuleSchema" apps/api/src/db.ts
grep -n "orderId" apps/web/src/Inventory.tsx apps/api/src/modules/inventory/contract.ts
```

### Stage 3: Plan the implementation (single agent, sequential)

This stage depends on the validated dependencies, so it runs only after Stage 2. Turn them into a
plan in your main session:

```text
Using the validated dependencies from this investigation, plan the work Exercise 2 builds:
the shared contract and the API path to create a supplier and a draft purchase order (parts of
AC1 and AC2), respecting AC5, with focused tests from AC7. Do not change code. Give each task an
owner, files, dependencies, and a completion check. Keep one owner per shared file. Defer the
other API actions, AC4 receiving, and AC6 web work. Name who owns the receiving decision.
```

Check the plan against the brief: contract first, one owner per file, and no receiving or policy
choice. Keep the validated dependencies, rejected proposal and its evidence, and the proposed
Inventory interface and its owner in session context for the next exercises.

## 1C: Reflection

Your instructor leads a short discussion. Use what you observed about delegation and reconciliation
in the session. Usage tracking is optional; use `/usage` in CLI or session usage where available.

1. Which parts of this task could a single agent have handled effectively?
2. Where did coordinating multiple agents add value, and what overhead did it introduce?
3. How will you coordinate the implementation in Exercise 2, and why? Name the approach for each
   step (single agent, parallel, or staged) and the checkpoint between steps. Consider the contract
   dependency, file ownership, and the decisions that are still open.

Carry your answer to the third question into Exercise 2.

## You should now have

- [ ] A checked view of each agent's responsibility, overlaps, and independent and dependent tasks
- [ ] A map of dependencies and checkpoints, with an approach and reason for each stage
- [ ] Reconciled findings, a targeted follow-up, and dependencies you validated yourself
- [ ] A checked plan for the supplier-to-draft API path, available in the session, with out-of-scope
      work deferred
- [ ] A coordination approach for Exercise 2, from the discussion

Next: [Exercise 2: Coordinating multiple agents](02-coordinating-multiple-agents.md).
