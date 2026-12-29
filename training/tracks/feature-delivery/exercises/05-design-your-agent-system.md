# Exercise 5: Design your agent system

Purchasing needs a low-stock reorder path. In this capstone, you choose how to coordinate the
work and deliver one rule the operator will rely on.

<!-- provisioned-note -->
> This repository includes the exercises, scripts, and reference files in `training/`.
> Run the commands in this guide from the repository root.
<!-- provisioned-note -->

## Goal (30 minutes)

Independently design, execute, and evaluate an agent system. Apply the coordination patterns,
automation options, guardrails, and human oversight practices from earlier exercises as useful.

## Starting state

Start a fresh branch from the current `main` in the prepared learner repository. You need the
scenario and agent profiles, not a merged supplier-to-draft path or a completed Exercise 3 run.
Reuse earlier evidence and decisions from your session or the instructor's reference; do not
assume changes on the Exercise 4 pull request are active on this branch.

## 5A: Design your approach (8 minutes)

Read [the low-stock reorder issue](../scenario/issues/06-reorder-from-low-stock.md) for the full
request. For this exercise, build only the reorder quantity rule:

- Use Inventory's existing low-stock boundary (`quantity <= lowStockThreshold`). Choose a rule
  that suggests a positive whole number of units for low stock and no suggestion above the
  threshold. Place the rule in the module that owns that decision.
- Test the suggested quantity below and at the threshold, and the absence of a suggestion above it.
- Return a suggestion only. The operator must confirm the quantity before any draft is created.
  Keep module boundaries intact: no direct writes to Inventory from Purchasing, and no UI,
  schema, or draft creation changes in the timed exercise.

Design the approach with Copilot before authorizing edits. This guide does not supply an
orchestration prompt: choose the coordination pattern yourself and write your own prompts.
Single-agent execution is a valid choice when you can justify it, for example because the change
is small and sequential. Multiple agents are not required.

Settle these points in your session before any edits:

- **Coordination pattern:** single-agent, parallel, or staged, and why it fits better than the
  alternatives.
- **Dependencies:** what can run independently, and what has to wait for another result or a
  decision.
- **Ownership:** which module owns the change, and who owns the implementation, the tests, and
  independent verification. What can each agent read, edit, or run?
- **Execution environment:** where each task runs (your checkout, a local sandbox, or a cloud
  session) and what it can reach. See
  [client and execution environment](../../../shared/docs/coordination-by-surface.md#client-and-execution-environment).
- **Checkpoints:** where a result is verified before work continues, and where a human approves,
  pauses, or redirects work.
- Could an existing workflow help without expanding scope or permissions? If not, leave it out.

Keep decisions in your Copilot session. Reuse earlier context if helpful, or paste a short
Copilot summary into a new session. The [agent system template](../../../shared/docs/AGENT-SYSTEM.md)
is an optional reference; no design document or handoff file is required.

## 5B: Execute your agent system (12 minutes)

Run the approach you designed. Reuse existing agents, workflows, and controls when they fit. If
you change the pattern mid-run, say why in the session. Watch the work, pass relevant evidence at each handoff, and adjust if
the results diverge from your plan. You may refine an agent instruction or tool grant if you
observe a gap, without relaxing the required controls.

The [coordination by surface guide](../../../shared/docs/coordination-by-surface.md) lists the
commands for each surface.

- **Copilot CLI or app:** Use the prepared checkout and a working branch. Coordinate in one
  session or use separate sessions if the work benefits from isolation.
- **Copilot on the web:** With cloud agent enabled, use the pushed branch that contains the
  scenario and agent profiles. [Plan and review changes in the session](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate).
  If you start separate sessions, manage the handoffs yourself. If cloud access is unavailable,
  use CLI or the app with the prepared checkout.

Integrating the suggestion with the draft purchase order API from Exercise 2 is optional
follow-up. No new workflow or preview feature is required.

## 5C: Validate and reflect (10 minutes)

At minute 20, switch from building to reviewing. Have someone other than the implementer run the
focused tests and inspect the diff: use a separate agent that can run tests without editing code,
or a peer verifier. Check the agreed rule, module ownership, and that no draft is created or
operator confirmation bypassed. Confirm that the tool or workflow limits you relied on were in
force. If the cloud session cannot run the tests, have the verifier use the prepared checkout
on the same revision. Review the actual test output.

Leave the implementation, tests, and any needed control changes on a branch or pull request for
human review. Keep required checks and approvals in place; do not merge during the exercise.

Discuss aloud or in the session. Explain the coordination approach you chose, the dependencies
and ownership boundaries you identified, and where independent verification or human approval was
required and why. Then say what worked, what you would change, and what you would reuse in your
own engineering environment. These decisions are assessed, not only whether the tests pass.

### Definition of done

- [ ] Focused tests show the agreed suggestion below and at the threshold and no suggestion
      above it.
- [ ] An independent verifier ran the tests and confirmed the rule is in the owning module,
      with no automatic draft creation or bypass of operator confirmation.
- [ ] The tested changes are available on a branch or pull request for human review, unmerged.
- [ ] The learner can explain their chosen coordination approach, identify dependencies and
      ownership boundaries, and justify where independent verification or human approval was
      required.
- [ ] You discussed what worked in your coordination, what to improve, and what you would reuse.
