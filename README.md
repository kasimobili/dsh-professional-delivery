# dsh-professional-delivery

**P0–P7 professional software delivery workflow for DeepSeek Harness.**
Spec first. Verify by machine. Humans approve only what machines can't check.

[![version](https://img.shields.io/badge/version-1.0.0-blue)]()
[![dsh](https://img.shields.io/badge/DSH-0.2.2--rc.3%20tested-green)]()
[![license](https://img.shields.io/badge/license-MIT-orange)]()

> 中文简介：这是 DeepSeek Harness 的"专业软件交付工作流"插件——把"规格先行、机器验证、门禁制、人审节点"固化为三层：常驻规则（AGENTS.md）、按需技能（professional-delivery）、全局预设（persona 注入）。安装后，代理编写软件不再 vibe coding，而是走 P0 需求 → P7 运营的八道门禁，每道门禁都有可执行的验证命令与落盘记录。

---

## Why

Vibe coding produces demos. Production software needs three things the
research consistently shows AI agents skip without prompting (45-source
evidence base: see [REFERENCES.md](REFERENCES.md)):

1. **A verifiable definition of done** — tests/typecheck/lint/scan output, not "should be fine".
2. **Gate-based progression** — requirements → architecture → spec → implementation → quality/security → UX → deployment → operations, each gate recorded to a file.
3. **Human checkpoints** — architecture, dependencies, credentials, production deploys, and data migrations need human approval.

This bundle injects those rules into every session, ships the full workflow
as an on-demand skill, and provides a preset that carries the rules in the
agent's persona.

## What it enforces

```
NO CODE WITHOUT A VERIFIABLE ACCEPTANCE CRITERION.
NO CLAIM OF "DONE" WITHOUT PASTED VERIFICATION OUTPUT.
```

The six iron laws: spec first · verification as done · gate-based phases ·
human checkpoints · no fabricated evidence · small reviewed commits.

**Enforcement tiers (honest):**

| Tier | Mechanism | Strength |
|---|---|---|
| ① Always-on rules | `AGENTS.md` loaded by `@deepseek-ai/dsh-agent-instructions` | Advisory — the model sees the rules every turn |
| ② On-demand skill | `SKILL.md` discovered by `@deepseek-ai/dsh-skill-filesystem`, loaded by the `skill` tool | Advisory — full P0–P7 detail when triggered |
| ③ Preset persona | `@deepseek-ai/dsh-agent-preset` declaration with a persona prefix | Advisory — same rules injected per-turn for sessions using the preset |
| ④ CI gates | Commands in `skill/references/gates.md` wired into CI | **Machine-enforced** — the only tier that blocks |

DSH has no stop-hook equivalent; tiers ①–③ are instruction-layer enforcement.
Wire ④ into your CI to make the gates hard.

## Architecture

```
workspace/
├── AGENTS.md                    ← ① loaded every session (workspace-scoped)
├── .dsh/skills/professional-delivery/
│   ├── SKILL.md                 ← ② full workflow, discovered hot (no restart)
│   └── references/gates.md      ←    exact gate commands and thresholds
└── bundle/                      ← ③ installable DSH bundle
    ├── package.json             ←    declares dsh.bundle.patch
    ├── cordis.patch.yml         ←    declares the professional-delivery preset
    ├── locale/en.json, zh.json  ←    Plugin Manager metadata
    └── icon.svg
```

- ① rides the standard `dsh-agent-instructions` plugin (maxBytes 65536) that
  reads `AGENTS.md`/`CLAUDE.md` from the workspace.
- ② rides `dsh-skill-filesystem`, which scans `.dsh/skills` at project-root
  rank 100, parses frontmatter into the session catalog, and hot-reloads.
- ③ is a new preset declaration: the shipped `standard` composition of DSH
  0.2.2-rc.3 with the persona prefix extended by the workflow rules. It never
  overrides shipped rows; it inserts one new row.

## Install

### 1. Install the bundle

```
plugin_manager install_bundle "<path-to-bundle-dir>"
```

Or use the Plugins panel in the Web GUI. Installing a bundle runs plugin code
in the Host process and requires Full access or approval.

### 2. Select the preset (optional but recommended)

Open the composition editor (agent preset settings) and select
**Professional delivery** as the default for later sessions. Existing
sessions keep the plugin revision they started with — validate in a new
session.

### 3. Adopt the workspace rules

Copy `AGENTS.example.md` to `AGENTS.md` in your workspace root. The
`dsh-agent-instructions` plugin loads it into every session of that
workspace.

### 4. Install the skill

Copy the `skill/` directory to `<project>/.dsh/skills/professional-delivery/`
(project-scoped) or `~/.dsh/skills/professional-delivery/` (global). It
appears in the session catalog without a restart.

**Adopt only what you need:** any single layer works alone. ① + ② are
sufficient for most teams; ③ adds the persona-level amplification.

## Usage

Start a session and ask for software. The agent should begin at P0 with
`docs/PRD.md` instead of code. The starter prompt:

```
Build <your product>. Follow the professional-delivery workflow:
P0 spec first, FAIL_TO_PASS tests, paste verification output,
record every gate in docs/gate-log.md, ask me before architecture
decisions, new dependencies, credentials, or production deploys.
```

The P0–P7 gates:

| Phase | Produce | Exit gate |
|---|---|---|
| P0 Requirements | PRD, NFR, risks, UI spec | user confirms PRD |
| P1 Architecture | architecture doc, ADRs, threat model | human review |
| P2 Specification | contracts, data model, test plan | spec review |
| P3 Implementation | code + tests + docs, small commits | test/typecheck/lint/build green, output pasted |
| P4 Quality & security | scans, dependency audit, review records | no high/critical findings |
| P5 UX | visual regression, usability, a11y | human testing, no blockers |
| P6 Deployment | CI/CD, IaC, secrets, rollback plan | staging smoke + rollback drill |
| P7 Operations | monitoring, runbooks, backups, review | 24h post-launch clean |

## Evidence

The workflow was behaviorally tested with a control/treatment experiment:
two agents built the same CLI app; both complied (the always-on layer
triggers compliance even without instruction; explicit skill loading deepens
it — 12 vs 8 acceptance criteria, real tsc/eslint/npm-audit runs, 5 semantic
commits). Both documented sandbox failures instead of fabricating success.
The complete 45-source survey behind the workflow is cataloged in
[REFERENCES.md](REFERENCES.md) (collected and link-verified 2026-11).

## Compatibility & limitations

- Tested on DeepSeek Harness **0.2.2-rc.3** (Desktop profile, Windows).
- The preset mirrors the shipped `standard` plugin list of 0.2.2-rc.3. When
  DSH upgrades `standard`, regenerate the preset from
  `packages/bundle/web-app/presets/standard.patch.yml`.
- On Windows sandbox, `pwsh` may hit workspace-ACL errors; prefer the DSH
  file tools. Sandbox blocks piping child-process stdio (documented
  `spawn EPERM`); the skill's gates adapt.
- Does not conflict with Creator mode: the bundle only inserts a new preset
  row; no shipped row (including `system-prompt`) is modified.
- The workflow rules are generic and language-agnostic; the gate commands in
  `skill/references/gates.md` are Node/Python defaults — adjust per project.

## Customization

- **Per-project gates**: edit the workspace `AGENTS.md` and
  `.dsh/skills/professional-delivery/references/gates.md`.
- **Different rules for a team**: fork the preset declaration in
  `cordis.patch.yml` (config is replaced wholesale — restate every field).
- **DSH plugin development**: the skill includes a dedicated branch —
  load `dsh-doc` first, follow patch-dialect gates, install only via
  `plugin_manager`, verify with cordis_inspect and a new session.

## Roadmap

- [ ] Creator-compatible preset variant (keeps Creator persona, appends rules)
- [ ] CI templates (GitHub Actions) implementing tier ④
- [ ] README.zh.md and full zh locale docs
- [ ] A `delivery-gate` tool definition for machine-checkable gate runs

## License

MIT. The workflow text and templates in this repository are original; the
evidence documents cite external research listed in [REFERENCES.md](REFERENCES.md),
which is not part of this package.
