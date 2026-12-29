# Track manifests

Every track folder under `tracks/` has a `track.json` that describes how to provision a learner's
app copy for that track and which guides to publish. The format is defined by
[`tracks/track.schema.json`](../../tracks/track.schema.json). `tracks/index.json` lists the
tracks in picker order and marks the default.

Two consumers read these files:

- `scripts/training.mjs`, which learners, trainers and CI run against an app checkout.
- `scripts/provision-training.mjs`, which provisions learner repositories from the app and
  publishes a track's exercises.

## Layout of a track

```text
tracks/<id>/
  track.json            the manifest
  README.md             track overview, the first page a learner reads
  exercises/01..05-*.md the five guides
  scenario/             files that setup applies to the app
```

Shared material lives in `shared/`: the setup guide, the coordination by surface guide
(`shared/docs/coordination-by-surface.md`), the optional Exercise 5 design template
(`shared/docs/AGENT-SYSTEM.md`), common agent overlays (`shared/agent-system/`), learning objectives,
and third-party skills (`shared/skills/`).

## Fields

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Folder name under `tracks/`. Lowercase words joined by `-`. |
| `title`, `summary` | yes | Picker label and one sentence for the picker. |
| `readme` | no | Track overview guide. Defaults to `README.md`. |
| `appRepo` in `tracks/index.json` | yes | Shared app repository owner/name. Change this one value if the source app moves. |
| `appRef` in `tracks/index.json` | yes | Release tag of `appRepo` that every track copies. Change this one value to move all tracks to a new release. |
| `app.checkoutMarker` | yes | A path that only exists in a checkout of this app. Setup refuses any other directory. |
| `app.verify` | yes | Commands, run from the app root in order, that prove a fresh copy installs and passes its checks. The provisioned start guide lists them. |
| `environments` | yes | Any of `codespaces`, `docker`, `fork`. |
| `requiredTools` | yes | Tool ids (`node`, `gh`, `copilot-cli`, `copilot-app`, `gh-aw`, `playwright`) with optional `version` and `for`. |
| `requiredFeatures` | no | Account features: `copilot-automations`, `copilot-projects`, `usage-based-billing`, `rulesets`. |
| `optionalFeatures` | no | Preview or plan-dependent capabilities, each with the `exercise` that uses it, its `availability` requirement and the `fallback` learners use without it. |
| `secrets` | no | Repository secrets the learner creates, with who sets them (`setBy`) and the exercise that needs them. |
| `repoSettings` | no | `actions` and `issues` booleans the learner repository needs enabled. |
| `labels` | no | Labels created during setup (`name`, six digit `color`, `description`). |
| `scenario` | yes | Ordered setup steps. See below. |
| `exercises` | yes | Exactly five entries `n` 1 to 5 with `title`, `guide`, optional `dependsOn` exercise numbers (`0` means setup), `objectives`, and optional `sharedSkills` listing skills learners copy using the guide. |

Paths are relative to the track folder.

## Scenario steps

Steps run in order on a fresh app copy with a clean working tree.

| `type` | Fields | What setup does |
|---|---|---|
| `overlay` | `from`, `commit` | Copies the folder over the app root and commits on `main`. |
| `assets` | `from`, `commit`, optional `to` | Copies the folder into `to` (default the app root) and commits on `main`. |
| `issues` | `from` | Opens one issue per `*.md` file. Front matter gives `title:` (use double quotes for titles containing colons) and `labels: [a, b]`. The rest is the body. |
| `branch-pr` | `from`, `branch`, `commit`, `title`, `body` | Pushes `main`, creates `branch`, copies the folder, commits, pushes and opens a pull request with the body file. Must be the last step. |

Hosted setup targets the checkout's `origin` for GitHub CLI operations and pushes. With `--local`,
setup skips labels, issues, pushes, and pull requests. `branch-pr` then leaves the checkout on
the scenario branch.

## Example

```json
{
  "$schema": "../track.schema.json",
  "id": "engineering-reliability",
  "title": "Engineering Reliability",
  "summary": "Investigate an inventory accuracy incident, correct the cause, and prevent it from recurring.",
  "app": {
    "checkoutMarker": "apps/api/src/app.ts",
    "verify": ["npm ci", "npm run lint", "npm run typecheck", "npm test", "npm run build"]
  },
  "environments": ["codespaces", "docker", "fork"],
  "requiredTools": [{ "id": "node", "version": "24.15+" }, { "id": "gh-aw", "for": "Exercise 3" }],
  "scenario": [
    { "type": "overlay", "from": "scenario/release", "commit": "Order lifecycle cleanup (#118)" },
    { "type": "overlay", "from": "scenario/files", "commit": "Add stock drift evidence" },
    { "type": "issues", "from": "scenario/issues" }
  ],
  "exercises": [
    {
      "n": 1,
      "title": "Approaches to agent coordination",
      "guide": "exercises/01-approaches-to-agent-coordination.md",
      "objectives": ["Map dependencies before choosing how to coordinate."]
    }
  ]
}
```

The example is shortened. `appRepo` and `appRef` are defined once in `tracks/index.json`, not in a
track manifest. A real manifest lists all five exercises and may include optional capabilities with
availability requirements and fallbacks.

## Commands

```bash
node scripts/training.mjs list                                  # tracks and summaries
node scripts/training.mjs validate [track]                      # schema, paths, index.json
node scripts/training.mjs setup <track> [--local] [--app path] [--branch name]  # apply the scenario
node scripts/training.mjs pin [--app path]                      # fast-forward main to appRef
```

For tracks that open a pull request, `--branch <name>` overrides the manifest's scenario branch.
To repeat setup, start from `main` and pass an unused branch name without editing the manifest
or script.

## Provisioning order for the bootstrap

1. Read `tracks/index.json` and the chosen `tracks/<id>/track.json`.
2. Resolve the app repository from `tracks/index.json`'s `appRepo` and clone it at `appRef`.
   Apply `repoSettings`.
3. Check `app.checkoutMarker` and `requiredTools` for the chosen environment.
4. Run `training.mjs setup <id> --app <checkout>` with the learner's credentials, or replay the
   scenario steps above.
5. Publish `readme`, the five guides and `shared/exercises/00-setup.md`.
6. Tell the learner which `secrets` to create and in which exercise. Never copy `instructor/` or
   track `scenario/README.md` files into learner repositories.
