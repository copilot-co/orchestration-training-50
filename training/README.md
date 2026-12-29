# Start the Feature Delivery exercises

## Done for you

Provisioning created this public repository from the latest MonaSupply release and added the
training guides. The scenario files and agents are included.

## For instructors

Share this repository's link with the class. Attendees can fork it without extra access. The
[instructor guides](https://github.com/copilot-co/offering-orchestration-test/tree/main/instructor),
including the facilitator guide and track-specific notes, are kept in the source training repository.

## Attendee setup

This shared repository is the class starting point. Create your own fork on GitHub, then
clone **your fork** to your computer. Do the exercises in your own copy, not in the shared repository.

Before class, check that Node.js `24.15+`, Git, GitHub CLI, and your chosen Copilot
surface are available. Copilot CLI is needed only if you choose it as your surface. Sign in with
`gh auth login` if needed, then select your learner repository with `gh repo set-default origin`.
See [coordination by surface](shared/docs/coordination-by-surface.md) for the available routes.

Enable Issues and GitHub Actions in your fork's settings. Then run this
command from the repository root to create the remaining issues or pull requests:

```bash
node training/scripts/training.mjs setup feature-delivery
```

On `main`, run the app verification commands from the manifest: `npm ci`, then `npm run lint`, then `npm run typecheck`, then `npm test`, then `npm run build`. Each command should
succeed before you start.

Complete the [Exercise 3 preflight](shared/docs/automation-preflight.md) before class. Provisioning
does not configure Copilot inference or enable restricted features. If you cannot configure an
approved credential or merge a workflow PR into this repository, use the reference-run fallback.

## Next: start Exercise 1

Open [Exercise 1](tracks/feature-delivery/exercises/01-approaches-to-agent-coordination.md) to begin. The guide tells you which
scenario issues to use and what to do with them. See the
[full exercise list](tracks/feature-delivery/README.md#exercises) for the
remaining guides. Run commands from the repository root.
