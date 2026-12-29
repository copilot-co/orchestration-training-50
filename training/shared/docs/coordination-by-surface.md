# Coordinating agents by surface

Use this guide in Exercises 1, 2, and 5 to run the same coordination decisions in Copilot CLI, the
Copilot app, or Copilot on GitHub.com. The surfaces do not have the same features. Each exercise
names the decision; this guide shows how to carry it out where you work.

Checked against GitHub Docs and the GitHub Changelog in December 2026. Commands and availability
change. Type `/` in the CLI or app to see the commands available in your current context.

## Client and execution environment

Two separate choices decide how a session behaves:

- **Client:** where you type and watch. Copilot CLI, the Copilot app, or GitHub.com.
- **Execution environment:** where the agent runs tools and edits files.

| Execution environment | Where the work runs | How you select it | Continues on other surfaces |
|---|---|---|---|
| This computer | Your machine and checkout, including `localhost` | Default in CLI; **This computer** in the app | Does not migrate. CLI `/remote` can let you steer it remotely where policy allows; the work still runs locally. |
| Local sandbox | Your machine, with restricted file, network, and credential access | App `/sandbox on`; project settings | No |
| Cloud sandbox | A GitHub-hosted environment | **Cloud** in the app or GitHub.com; <kbd>Ctrl</kbd>+<kbd>E</kbd> before the first CLI message | Yes, on eligible accounts. Follow and steer the same session from supported clients. |
| Cloud agent task | GitHub-hosted, works on a branch and can open a pull request | Assign an issue or start a task on GitHub.com; CLI `/delegate` | Yes. Track it at [github.com/copilot](https://github.com/copilot) and in the CLI Sessions tab. |

Practical consequences for this training:

- A cloud session's `localhost` is not your computer. It cannot reach the MonaSupply API you
  started locally. Run local-only checks in your prepared checkout and paste the command and output.
- A cloud session needs the scenario branch, including `.github/agents/`, pushed to GitHub.
- The [connected cloud experience](https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/)
  is generally available with paid Copilot plans, subject to organization and enterprise policy.
  Session continuity does not give every client the same commands.
- Cloud sessions are not available for GitHub Enterprise Server or Azure DevOps repositories. Use
  local sessions there.
- To continue a local session elsewhere, ask Copilot for a short handoff summary and paste it into
  the new session. See [Handoff brief](#handoff-brief).

## GitHub CLI and Copilot CLI

These are different tools. Both appear in the exercises.

| | GitHub CLI | Copilot CLI |
|---|---|---|
| Command | `gh` | `copilot` |
| Purpose | GitHub operations: repositories, issues, pull requests, Actions, projects | An interactive or programmatic agent session in your terminal |
| Examples in this course | `gh repo fork`, `gh pr create`, `gh aw compile` | `/agent`, `/fleet`, `/tasks`, `/delegate`, `/resume` |
| Agent work | `gh agent-task create --custom-agent NAME` starts a cloud agent task (preview) and `gh agent-task view --log` shows its log | Runs agents locally or hands work to the cloud |

Slash commands such as `/fleet` are typed inside a Copilot CLI or app session, never after `gh`.

## Three coordination patterns

| Pattern | What happens | Choose it when | Watch for |
|---|---|---|---|
| Single-agent execution | One agent, or one specialist, does the task in one context | The task is small, sequential, or needs one consistent view | Context overload on broad tasks |
| Parallel delegation | Independent tasks run at the same time in separate contexts | Tasks share no files and no task needs another's output | Hidden dependencies, shared files, extra usage |
| Sequential or staged coordination | Work runs in stages; each stage starts only after a checkpoint accepts the previous result | Later work depends on a validated result or an approved decision | Skipped checkpoints, unverified handoffs |

Most real work mixes them: a parallel stage, a human checkpoint, then a single specialist. Before
you choose, list the tasks, what each one waits for, and who checks each result.

## Capabilities by surface

"Native" means the surface provides the capability. "You coordinate" means you run the steps
yourself with separate sessions and handoffs. Both teach the same decision.

| Capability | Copilot CLI | Copilot app | Copilot on GitHub.com |
|---|---|---|---|
| Select a custom agent | Native: `/agent`, `--agent=NAME`, or name it in the prompt | Native: `/agent`, or name it in the prompt | Native: agent dropdown in the prompt box |
| Parallel delegation in one session | Native: `/fleet` | Native: `/fleet` | You coordinate: one cloud session per task |
| Orchestrated child sessions | You coordinate: separate sessions | Native: `/orchestrate`; `/spawn` for one child | You coordinate: separate cloud sessions |
| Sequential coordination | Plan mode, then one stage per prompt | Plan mode, `/orchestrate` with checkpoints, or one stage per prompt | Ask for a plan, then one session or follow-up per stage |
| Session handoff | `/resume`, `--resume`, Sessions tab, `/delegate` to the cloud | Cloud sessions open on any client; `/fork`; handoff brief for local sessions | Cloud sessions open on any client; handoff brief for others |
| Isolate changes | `--worktree`, `/fork worktree`, branches | **New worktree** per session | Each session works on its own branch from a base branch you choose |
| Monitor progress | `/tasks`, sessions sidebar | Sidebar, session timeline, child sessions | Session log at github.com/copilot or the agents panel |
| Review changes | `/diff`, `/review` | Session changes, `/review` | **Diff**, the `copilot/` branch, the pull request |
| Verify outcomes | Run checks locally or with `@verifier` | Run checks in the session, `/terminal`, or with `@verifier` | Cloud agent can run tests in its environment; rerun local-only checks in your checkout |

Optional, preview, or policy-dependent: `/orchestrate` and `/spawn` are Copilot app commands whose
availability depends on context. Copilot Projects in the app are in public preview. `gh agent-task`
is in preview. CLI remote control depends on organization policy.

## Copilot CLI

1. **Select agents.** Use `/agent`, start with `copilot --agent=NAME`, or name the agent in the
   prompt, for example `Use the verifier agent to ...`.
2. **Parallel work.** Plan first (<kbd>Shift</kbd>+<kbd>Tab</kbd> or `/plan`). Then use
   `/fleet PROMPT` for independent tasks and name the custom agent for each. Check the actual
   assignments rather than assuming Copilot delegated. Repeat critical scope constraints in each
   brief: the CLI does not give custom subagents the session's repository instructions by default.
3. **Sequential work.** Run one stage per prompt in the main session. Do not include a dependent
   stage in the same `/fleet` prompt as the work it waits for.
4. **Handoffs.** Name sessions with `/rename`. Return with `/resume` or `copilot --resume=NAME`.
   `/delegate` sends a task to cloud agent, which opens a draft pull request.
5. **Isolation.** Start a separate session with `copilot --worktree` for work that must not share a
   working tree.
6. **Monitor.** `/tasks` lists subagent tasks; press <kbd>Enter</kbd> on one to see its details.
7. **Review and verify.** Use `/diff` and run the repository checks yourself or with `@verifier`.

## Copilot app

1. **Select agents.** Use `/agent`, or name the agent in the prompt.
2. **Parallel work.** Use `/fleet PROMPT` in an active session for independent tasks.
3. **Orchestrated work.** Use `/orchestrate PROMPT` to have the session create and guide child
   sessions. State the dependency order and ask it to pause for approval. A prompt is not an
   enforced gate. If you cannot observe the pause, assign only the current stage and issue the
   next assignment yourself after review. Open child sessions from the sidebar to inspect them.
4. **Sequential work.** Use **Plan** mode and approve the plan before it runs.
5. **Handoffs.** Cloud sessions can be opened from any client. For local sessions, use a handoff
   brief or `/fork` to branch the conversation.
6. **Isolation.** Choose **New worktree** for each session that edits files.
7. **Review and verify.** Review the session's changes, run `/review`, and run checks with
   `/terminal` or `@verifier`.

## Copilot on GitHub.com

1. **Start.** At [github.com/copilot](https://github.com/copilot) or the repository **Agents** tab,
   select the learner repository, the environment, and the scenario branch as the base branch.
2. **Select agents.** Open the agent dropdown in the prompt box and choose the named custom agent.
3. **Parallel work.** Start one session per independent task, each with its agent and the same
   shared context.
4. **Sequential work.** Ask for a plan without edits first. Sessions do not automatically open
   pull requests. Start a dependent session only after
   you accept the previous result, with the integrated branch as its base.
5. **Handoffs.** Bring each session's result into your main session as a handoff brief, or steer a
   session with a follow-up prompt.
6. **Monitor.** Open each session log to see the agent's reasoning, tools, and test runs.
7. **Review and verify.** Use **Diff** and the `copilot/` branch. Integrate only approved changes,
   then verify on that revision. Run local-only checks in your prepared checkout.

## Handoff brief

Use a handoff brief whenever work moves between sessions, agents, or surfaces without a native
handoff. Ask Copilot to draft it, then check it before you paste it into the receiving session:

```text
Write a handoff brief for the next task. Include: the goal; the validated inputs and their
evidence; the files this task owns and the files it must not change; what it waits for; the
completion check; and what to return. Leave out anything not yet validated.
```

A good brief makes the dependency visible. If you cannot fill in "waits for" or "completion check",
the task is not ready to start.

## Make coordination observable

Whatever the surface, confirm these before you accept a result:

- **Who did the work:** the agent or session that took each task.
- **What it waited for:** whether a dependent task started only after its checkpoint.
- **What it changed:** files per task, checked against the owner in your plan.
- **What it observed:** commands and output, not statements that checks passed.

## References

- [Delegating and parallelizing work with agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents)
- [Speeding up task completion with `/fleet`](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/speed-up-task-completion)
- [Copilot CLI command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference)
- [Invoking custom agents in Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/invoke-custom-agents)
- [About custom agents and subagents in Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents)
- [Allowing and denying tool use](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools)
- [Delegating tasks to Copilot from the CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/delegate-tasks-to-cca)
- [Working with multiple Copilot CLI sessions](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/work-with-multiple-sessions)
- [Working with agent sessions in the Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions)
- [Copilot app slash commands](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands)
  and [built-in skills](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/built-in-skills)
- [Working with projects in the Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/working-with-projects)
- [Kick off a task with Copilot agents on GitHub](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task)
- [Managing agent sessions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents)
- [Research, plan, and iterate on code changes](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate)
- [About cloud sandboxes](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes)
- [`gh agent-task` manual](https://cli.github.com/manual/gh_agent-task)
- [GitHub Changelog: Copilot](https://github.blog/changelog/?label=copilot)
