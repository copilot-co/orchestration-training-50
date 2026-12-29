# Exercise 3 preflight

Complete this preflight before the session that includes Exercise 3. Nothing here is installed
during the timed exercise. If a step fails, tell your instructor and use the fallback the exercise
names. Never share credentials to work around a failure.

Checked against GitHub Docs, the GitHub Changelog, and the
[GitHub Agentic Workflows documentation](https://github.github.com/gh-aw/) in December 2026.
Commands and availability change.

## Who needs what

| Applies to | Requirement | Used in | Without it |
|---|---|---|---|
| All learners | Steps in [Exercise 0](../exercises/00-setup.md), `gh auth status` succeeds | Every exercise | Finish setup first |
| Live 3A | GitHub Actions enabled; permission to push the workflow and have its PR reviewed and merged | 3A live run | Compile if possible, then evaluate the reference output |
| Live 3A | `gh-aw` extension installed and `gh aw init` committed to the learner repository's `main` | 3A compile and run | Inspect the instructor's compiled lock and evaluate the reference output |
| Feature-specific | Copilot inference for workflows: organization-billed `copilot-requests: write` or a `COPILOT_GITHUB_TOKEN` secret | 3A live run | Evaluate the instructor's run or the reference output |
| Feature-specific | Copilot app with **Automations** in the sidebar | 3B local automation | 3B fallback |
| Feature-specific | Private or internal repository with Copilot cloud agent and automations allowed | 3B cloud automation (optional) | Use a local automation |
| Optional | Dynamic workflows access | Optional challenge | Skip it |

You do not need Copilot CLI for Exercise 3. Write the 3A workflow with the Copilot surface you used
in Exercises 1 and 2. If you plan to do 3B hands-on, use the Copilot app, which supports local
automations, `/orchestrate`, and dynamic workflows, so you do not need to switch clients again.

## 1. GitHub Agentic Workflows

Run from the prepared MonaSupply repository root on `main`. Confirm `origin` is your learner
repository, then run:

```bash
gh repo set-default origin
gh extension install github/gh-aw --pin v1.4.8
gh aw version
gh aw init
gh aw doctor
```

If the extension is already installed, check its version first. v1.4.8 is the version used for
the workshop's reference locks. Confirm a different version with your instructor before class.
`gh aw init` sets up local repository files, including `.gitattributes` for generated locks and
the dispatcher skill in `.github/skills/`. Review, commit, and push the initialization to `main`
using your repository's normal process. `gh aw doctor` checks tooling, authentication, and
repository prerequisites.

Confirm GitHub Actions is enabled and arrange reviewer or maintainer help if you cannot merge
the workflow PR yourself. Agentic workflows ignore PRs from other repositories by default; open
your Exercise 2 PR from a branch in your learner repository to that same repository's `main`.
The learner repository may itself be a fork. Do not target the upstream MonaSupply repository.

## 2. Copilot inference for the workflow (feature-specific)

A workflow that uses the Copilot engine needs its own inference credential. See
[gh-aw authentication](https://github.github.com/gh-aw/reference/auth/). Choose one:

- **Organization-owned repository with centralized Copilot billing:** the workflow sets
  `permissions: copilot-requests: write`. No secret is needed. This is not available for
  repositories owned by a personal account.
- **Personal fork, or no centralized billing:** if approved, create a fine-grained personal
  access token with the **Copilot Requests: Read** account permission. A repository administrator
  can set up approved inference if your access does not allow managing Actions secrets. To store
  your token in your own repository, substitute its `OWNER/REPO`; the command prompts for it:

  ```bash
  gh aw secrets set COPILOT_GITHUB_TOKEN --repo OWNER/REPO
  ```

  In Codespaces, add the secret in **Settings** > **Secrets and variables** > **Actions** instead.

Never paste a token into chat, issues, prompts, or files. If neither option is approved for your
account, skip this step; Exercise 3A has a fallback.

## 3. Copilot Automations (feature-specific)

[Copilot automations](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations)
save a prompt and run it on a schedule, on demand, or, in the cloud, on repository events. There are
two kinds:

| | Local automation | Cloud automation |
|---|---|---|
| Where it runs | A session on your computer, in your checkout | A Copilot cloud agent session on GitHub |
| Where you create it | **Automations** in the Copilot app | Copilot app, the repository **Agents** tab, or VS Code |
| Repository requirement | Any checkout the app can open | Private or internal repository; not available in public repositories |
| Plan and policy | Copilot app access | Copilot Pro, Pro+, Max, Business, or Enterprise; cloud agent and automations allowed for the repository; write access |

Learner repositories in this course are public by default, so most learners use a **local
automation**. Check before class:

1. Open the Copilot app and confirm **Automations** appears in the sidebar.
2. Confirm the app can open your MonaSupply checkout and that `gh issue list` works in a session
   there. A browser Codespace is not a local app checkout. Prepare a local clone for 3B or use the
   manual-run fallback.
3. Only if your learner repository is private or internal: on GitHub, open the repository's
   **Agents** tab and confirm an **Automations** pane is listed. If it is missing, an administrator
   may need to enable Copilot cloud agent or automations.

Decide now which kind you will use in 3B, so the timed exercise starts at creating the automation:

| Your repository | Use in 3B | Execution environment |
|---|---|---|
| Public (the default for this course) | **Local automation** in the Copilot app | A session on your computer, in your checkout, using your GitHub CLI login. Scheduled runs need the app open and your computer awake. |
| Private or internal, with cloud agent and automations allowed | **Cloud automation** in the Copilot app or the repository **Agents** tab | A Copilot cloud agent session on GitHub, limited to the tools you select. Runs while your computer is off. |
| Neither available | The Exercise 3B manual-run fallback | An ordinary Copilot session. It is not an automation run. |

Do not change your repository's visibility for the exercise.

## 4. Dynamic workflows (optional)

[Dynamic workflows](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/dynamic-workflows)
are in public preview in the Copilot app, Copilot CLI, and the Copilot SDK, not on Copilot on
GitHub.com. They are not available to Copilot Pro and Pro+ subscribers on existing annual plans
with legacy request-based billing. For the optional CLI example, start with
`copilot --experimental`. No exercise depends on it.

## Restricted environments

If Actions or inference is blocked, evaluate an accessible instructor run or the labeled 3A
sample. If the app or automations are blocked, run the 3B prompt once in an ordinary session.
Use the corresponding fallback only for the blocked part. Neither demonstrates a live
automation in your learner repository.

## Clean up after the course

Disable or delete any automation you created, so scheduled runs stop using your AI credits. Remove
the `COPILOT_GITHUB_TOKEN` secret and revoke the token if you created one only for this course.
