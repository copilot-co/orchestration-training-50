---
name: coordinate-investigation
description: Split a MonaSupply investigation across agents, brief each task, report findings in one format, and reconcile them into a validated result.
---

# Coordinate a MonaSupply investigation

Use this skill when a coordinator delegates investigation work to subagents, or when an agent
reports findings that another person or agent will reconcile. It does not authorize edits.

## 1. Decide whether to split the work

A task can run independently only when all of these are true:

- It uses a different evidence source, module, or question from the other tasks.
- It does not write to a file that another task reads or writes.
- It does not need another task's output to start.

If a task fails any condition, run it after the task it depends on, or keep the work with one
agent. Do not add an agent when the extra briefing and reconciliation cost more than the work saves.

## 2. Brief each task

Give every delegated task:

| Field | Content |
|---|---|
| Objective | One question the task must answer |
| Inputs | The files, commands, or services the task may treat as authoritative |
| Boundaries | Read-only unless stated; files and modules out of scope |
| Output | Findings and evidence in the session |
| Stop | When to stop and report instead of expanding scope |

## 3. Report findings in one format

For each claim, say whether it is observed, inferred, or unverified. Give the supporting file
line, issue, or exact command and output, plus what would disprove it. Flag open questions,
human decisions, and anything you could not check. Never report a command as passing without its
output. Keep findings in the session; no separate report is needed.

## 4. Reconcile

1. Compare claims in the session. Identify agreements, contradictions, and claims with no evidence.
2. For each contradiction, name the one observation that would distinguish the claims.
3. Send a targeted follow-up to the agent best placed to make that observation. Ask one question.
4. Accept a claim only when its evidence is observed and reproducible. Keep the rest as hypotheses.
5. Leave policy, ownership, and production data decisions to the named human owner.

## 5. Validate the consolidated result

Before the result is used, someone who did not produce a claim re-checks the decisive evidence:
open the cited lines, re-run the deciding command, and confirm the conclusion follows. Say who
validated it and what they observed in the session.
