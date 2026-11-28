---
name: professional-delivery
description: Use when building, changing, or shipping production software — new features, bug fixes, architecture, security, UX, or deployment work — before writing any code and at every phase gate from requirements (P0) to operations (P7). NOT for throwaway prototypes, scratch notes, or questions that do not touch a codebase.
---

# Professional Software Delivery (P0–P7)

## Overview

Spec first. Verify by machine. Humans approve only what machines can't check.
Every phase gate must pass before the next phase starts; record gate results in
`docs/gate-log.md` so the audit trail is a file, not a memory.

## Iron Law

```
NO CODE WITHOUT A VERIFIABLE ACCEPTANCE CRITERION.
NO CLAIM OF "DONE" WITHOUT PASTED VERIFICATION OUTPUT.
```

Write code before the criterion exists? Stop. Write `docs/PRD.md` first.

## Phase Gates

| Phase | Name | Produce | Exit gate |
|---|---|---|---|
| P0 | Requirements | PRD, NFR list, risk register, UI spec | User confirms PRD |
| P1 | Architecture | Architecture doc, ADRs, threat model draft | Human review passes |
| P2 | Specification | API contracts, data model, test plan | Spec review passes |
| P3 | Implementation | Code + tests + docs, small commits | Test/typecheck/lint/build all green, output pasted |
| P4 | Quality & security | Scans, dependency audit, review records | No high/critical findings |
| P5 | UX acceptance | Visual regression, usability walkthrough, a11y | Human testing done, no blocking issues |
| P6 | Deployment | CI/CD, IaC, secrets, rollback plan | Staging smoke test + rollback drill pass |
| P7 | Operations | Monitoring, runbooks, backups, review | 24h post-launch without P0/P1 incidents |

## Execution rules (every phase)

1. Start each task from the written spec, never from the conversation alone.
2. Write the failing test first (FAIL_TO_PASS), then the minimal implementation.
3. Run the exact verification commands and paste their output; "should be
   fine" is a red flag, not evidence.
4. Small commits with semantic messages; one logical change per commit.
5. Use a fresh reviewer (subagent) for every diff — it must not have seen the
   implementation reasoning.
6. Human checkpoints: architecture decisions, new dependencies, credentials or
   permissions, production deploys, and data migrations — ask first, act after
   approval.

## When the software is a DSH plugin (bundle, preset, or skill)

DSH-specific additions to the same P0-P7 gates (facts verified on the
0.2.2-rc.3 installation):

1. Load the `dsh-doc` skill first: answer from the installed documentation and
   source, not from memory.
2. P1 mechanism choice: skill (filesystem, rank 100 project root) vs preset
   bundle (new preset declaration) vs host plugin (code). Patch rules: `config`
   is replaced wholesale - restate every field of a row you target; a row with
   `id` and no `insert` overrides the existing row; never override shipped rows
   unless a full restatement is reviewed.
3. P4 additions: bundle metadata checklist (locale title/description, icon,
   files list); preset copy drift note when mirroring a shipped preset.
4. P6 additions: install only through `plugin_manager install_bundle`; verify
   with cordis_inspect Config.listConfigs and list_bundles; validate behavior
   in a NEW session - existing sessions keep the plugin revision they started
   with.
5. Human checkpoint: installing or changing a profile plugin requires the
   user's explicit request; do not mutate the profile otherwise.

## Red Flags - STOP

- "应该没问题" / claiming done without pasted command output
- Skipping a gate "just this once" → record it in docs/gate-violations.md and require the user to sign off
- Vibe coding: implementation without a spec
- Direct production changes without staged rollout and rollback plan
- Citing APIs, versions, or papers that were not actually verified

## Verification commands per phase

See [references/gates.md](references/gates.md). The minimal set for P3/P4:
tests, typecheck, lint, build, dependency audit, secrets scan — run all, paste
all, then commit.

## References

- Gate commands and thresholds: [references/gates.md](references/gates.md)
