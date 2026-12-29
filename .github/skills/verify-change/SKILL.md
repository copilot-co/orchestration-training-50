---
name: verify-change
description: Run and report MonaSupply's relevant verification commands with evidence.
---

# Verify a MonaSupply change

1. From the repository root, run `npm run lint`, `npm run typecheck`, and `npm test`.
2. Run `npm run build` before delivery or when build output could be affected.
3. Report each command and whether it passed. Name failing tests and quote the relevant failure.
4. If a command cannot run, say why and distinguish that from a pass.
5. Do not edit code while acting as verifier. Do not turn missing output into a success claim.
