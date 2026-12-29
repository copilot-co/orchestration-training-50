# Optional feature availability

The learning objectives do not depend on preview or plan-limited features. Track manifests list
these capabilities with an availability note and fallback. Confirm access before the session and
use the fallback when unavailable. The [coordination by surface guide](coordination-by-surface.md)
shows the equivalent path on each surface.

| Capability | Exercise | Availability requirement | Fallback |
|---|---:|---|---|
| Copilot cloud agent on GitHub.com | 1, 2, 5 | Cloud agent enabled on the learner repository with the scenario branch pushed | Use Copilot CLI or the Copilot app with the prepared checkout |
| `/orchestrate` in the Copilot app | 2 | Built-in skill in the Copilot app; availability depends on context. Not in Copilot CLI or on GitHub.com | `/fleet` for the parallel step with single-agent prompts for the ordered steps, or separate sessions with handoff briefs |
| Copilot Automations | 3 | Local automations in the Copilot app. Cloud automations need a private or internal repository, a paid Copilot plan, write access, and cloud agent and automations allowed; not available in public repositories | Run the prompt once in an ordinary session as a manual run, and watch the instructor's shared cloud automation |
| Dynamic workflows (optional extension) | 3 | Public preview in the Copilot app, Copilot CLI with experimental features on, and the Copilot SDK; not Copilot on the web or legacy request-based annual plans | Skip the extension; no exercise depends on it |
| Copilot Projects (optional) | 5 | Projects preview available in the Copilot app | Coordinate in a Copilot session and use the branch or pull request for human review |

The [GitHub Agentic Workflows](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/)
open source project is generally available. Its `gh-aw` extension is used in Exercise 3A.
Learners install it and configure Copilot authentication during the
[Exercise 3 preflight](automation-preflight.md). It needs GitHub Actions and either
organization-billed `copilot-requests: write` or a repository `COPILOT_GITHUB_TOKEN` secret. If the
class cannot configure either, learners tell the instructor and evaluate the instructor's run or the
labeled reference output in their guide, rather than sharing credentials. Learner repositories are
public by default, so Exercise 3B uses local automations unless a learner has a private or internal
repository. GitHub Projects built-in automation is an optional instructor comparison only.
