# Gate commands (run and paste output; adjust to the project's stack)

## P3 implementation gate

```bash
# run all, paste all output before claiming done
<project test command>        # e.g. pnpm test / pytest / npm test
<project typecheck command>   # e.g. pnpm tsc --noEmit / mypy
<project lint command>        # e.g. eslint . / ruff check .
<project build command>       # e.g. pnpm build / cargo build --release
```

## P4 quality & security gate

```bash
# dependency audit — zero high/critical
npm audit --audit-level=high        # Node
uv run pip-audit                    # Python
cargo audit                         # Rust

# secrets scan — zero hits
gitleaks detect --source .          # or trufflehog filesystem .

# SAST — zero high/critical (Semgrep as a baseline)
semgrep scan --config=auto --severity=ERROR

# prompt-injection samples, when the product itself is an agent (test suite, not ad hoc)
<project injection tests>           # e.g. pnpm test injection
```

Thresholds: 0 high/critical findings. Anything lower than that is a warning
recorded in `docs/gate-log.md`, not a pass.

## P6 deployment gate

- Staging smoke test script passes against a production-like environment.
- Rollback drill: deploy, break, roll back, confirm recovery — record evidence.
- Secrets: verify zero plaintext credentials in repo/config (same P4 secrets scan).

## Recording

Append every gate run to `docs/gate-log.md`:

```
## 2026-11-26 P3 gate — feature/auth
- test: PASS (34 passed)
- typecheck: PASS
- lint: PASS
- build: PASS
- reviewer: no blocking findings
```
