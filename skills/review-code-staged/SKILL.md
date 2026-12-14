---
name: review-code-staged
description: >-
  Staged Go code review with mechanical (1–5) vs consultant (A–C) stage groups,
  a group menu, Makefile and go.mod tool slots (go tool golangci-lint,
  gofumpt, gocognit via golangci), and a tmp/review plan file. Use when the
  user asks to review, audit, rate quality, check code, or check production
  readiness of Go changes.
---

# Staged Code Review (Go)

Menu-driven review. Do **not** dump every checklist into chat before the user picks stages.

**Load:** [methodology.md](methodology.md) for stage checklists, plan file, and report format. Load [appendix.md](appendix.md) for this repo's unique bug patterns (LLM-in-transaction, silent persistence, named-return shadowing, gateway-only LLM tracing).

**Related:** skill `golang-quality` (write-time gates; **Stage 5** applies the same constraints at review). When a CLI entrypoint is in scope, **Stage 5** also applies skill `cli-command-surface` (bare invoke, `version`, root help, explicit start) and golang-quality **C27** (Go binaries use Cobra; no new hand-rolled argv dispatch). When outbound HTTP or process-exec network hops are in scope, **Stage 5** also applies rule `go-outbound-resilience` (failsafe-go / C22). When durable or test-sensitive timestamp writes are in scope, **Stage 5** / **Stage C** also apply rule `go-injectable-clock` (C25). When `go.mod` or embedded SQLite (`sql.Open`, sqlite store open paths) are in scope, **Stage 5** also applies golang-quality **C26** (modernc.org/sqlite; no mattn/CGO for SQLite). When LLM prefetch or resume inference caches are in scope, **Stage 5** also applies rule `go-inference-checkpoints` (C28 / appendix pattern 23). When `cmd/` HTTP `ListenAndServe` or other process-owned start/open paths are in scope, **Stage 5** also applies rule `go-http-shutdown` (C29 / appendix pattern 24). When generator instructions, locked output, or retry `previous_feedback` are in scope, **Stage 5** also applies skill `dspy-prompt-engineering` (required repair vs locked prose / appendix pattern 25). When release CI is in scope (`.github/workflows/*release*`, `.gitlab/ci/*release*`, `**/auto-patch-release.yml`, `.goreleaser.yaml`, `scripts/auto-patch-decide.sh`, `scripts/auto-patch-path-predicates.sh`), **Stage 5** also applies **CI Quality**: skill `manage-go-releases` and rule `go-releases` (checklist in manage-go-releases `reference.md`). External Go taste (Go Code Review Comments, Uber Go Style Guide) is cited there as baseline only; review scores house Core constraints, not those guides as a second checklist. Structured report strings: rule `go-structured-strings` (Stage 5). Exports: skill `review-member-visibility`. If the project has them: architecture reviews via project `pipelines-x-review-architecture` (if present); smells via skill `review-code-smells`.

---

## When to load

User asks to "review", "audit", "rate quality", "check code", or "production readiness" for Go.

---

## Steps

1. **Ask for target** — file, package, or directory. Default: changed files in the current work.
2. **Present the group menu** (from methodology) and wait. MUST offer `mechanical`, `consultant`, and `both` as first-class choices, plus optional stage IDs. MUST NOT start a stage until the user picks a group, IDs, a range, or `all`/`both`. `mechanical` = `1, 2, 3, 4, 5`. `consultant` = `A, B, C`. `both`/`all` = `1`–`5` then `A`–`C`.
3. **Create** `tmp/review-<slug>-<YYYY-MM-DD>.md` before the first selected stage (`tmp/` is gitignored). If it does not exist, create it.
4. **Discover library hooks** per methodology (Read linked `ai-copilots/review-hooks.yaml` when in scope).
5. **Expand aliases**, then run selected stages in order `1`–`5`, then in-scope library `*-M*`, then `A`–`C` (skip unselected).
   - **Mechanical (`1`–`5`):** run the whole selected mechanical batch in one go. After each mechanical stage, write findings and print the per-stage chat summary, then continue immediately to the next mechanical stage. MUST NOT ask "Continue?" and MUST NOT wait between mechanical stages.
   - **Handoff to consultant:** when any of `A`–`C` is still selected after the mechanical batch (or when starting consultant-only), print a short note that consultant dialogue begins, then start the first consultant stage.
   - **Consultant (`A`–`C`):** these are the only stages that pause for the user (one question at a time; see step 6).
6. **Consultant stages (A–C):** ask one question at a time, with a short Why this matters in the same turn (see methodology consultant protocol). Do not verdict before the user replies. User says `explain` → expand in the same agent; do not spawn an explain subagent. Unanswered → open question, move on. MUST wait for the user’s reply before the next consultant question or stage.
7. **Stage 5 (Generation Gates):** MUST Read `golang-quality` Core constraints and apply them; for multi-section builders also apply `go-structured-strings.mdc` (see methodology Stage 5). When a CLI / daemon entrypoint is in scope, MUST also Read and apply `cli-command-surface` binary checks. When outbound HTTP `Do`, forge CLI exec, or network `git`/SCM hops are in scope, MUST also Read and apply rule `go-outbound-resilience` (C22 / appendix pattern 19). When durable or test-sensitive timestamp writes are in scope, MUST also Read and apply rule `go-injectable-clock` (C25 / appendix pattern 21). When embedded SQLite or sqlite-related `go.mod` deps are in scope, MUST score golang-quality **C26** (modernc driver; grep mattn / `sqlite3` open). When LLM prefetch or resume inference caches are in scope, MUST Read and apply rule `go-inference-checkpoints` (C28 / appendix pattern 23). When `cmd/` HTTP `ListenAndServe` or other process-owned start/open paths are in scope, MUST Read and apply rule `go-http-shutdown` (C29 / appendix pattern 24). When release workflows or GoReleaser config are in scope, MUST also Read and apply `manage-go-releases` and score the **CI Quality** checklist in its `reference.md` (findings category `CI Quality`). When generator instructions, locked output, or retry `previous_feedback` are in scope, MUST also Read skill `dspy-prompt-engineering` and score **Prompt lock** (appendix pattern 25). MUST NOT score raw Uber / Code Review Comments items unless they map to a Core constraint.
8. **When all selected stages are done:** completion handoff (fix with agent / fix here / stop). Wait for the user. Open questions are NEVER auto-fixed. Fixable Low findings MUST NOT be skipped when fixing.

Resume: if the user says "continue" / "resume" / "next stage" without context, list `tmp/review-*.md`, pick the file, and run from the first unchecked stage. If that stage is mechanical, finish the remaining mechanical batch without further confirmation; if it is consultant, resume the dialogue protocol. Map legacy IDs via methodology if needed.

---

## Tool slots

Do **not** stop because a standalone `gosec` or `gocyclo` binary is missing. Do **not** require `.gosec.yaml`.

Classify git root per golang-quality **operator runner resolution** (workspace umbrella vs user program vs library).

On Go 1.24+ modules under golang-quality **C11**: IF root `Taskfile.yml` (user program with `cmd/`) → Stage 1 MUST use `go tool task vet` and `go tool task lint`. IF missing `Taskfile.yml` on a user program → **C11** finding (High). IF workspace umbrella (`go.work`, no root `go.mod`) → Stage 1 uses `task check-layout` / `task test` when in scope; MUST NOT require root `make vet` / `make lint`. IF library (no operator `cmd/`) with `Makefile` → `make vet` / `make lint`. IF neither runner → C11 High; MAY run `go tool` diagnostics.

| Slot | Workspace umbrella (`task`) | User program (`go tool task`) | Library (`Makefile`) | Fallback |
|------|-----------------------------|-------------------------------|----------------------|----------|
| Layout / workspace test | `task check-layout`, `task test` | — | — | — |
| Static analysis | — | `go tool task vet` | `make vet` | `go vet ./...` |
| Lint + security | — | `go tool task lint` | `make lint` | `go tool golangci-lint run --timeout 5m` |
| Format check | — | `go tool task format` or `go tool gofumpt -l` | `make format` or `go tool gofumpt -l` | `gofmt -l` |
| Complexity | — | gocognit via `go tool task lint` | gocognit via `make lint` | `go tool gocognit` if pinned |

**CONSTRAINT:** Stage 1 MUST run vet and lint through the correct runner. MUST NOT treat a missing PATH `golangci-lint` as a Stage 1 stop when `go.mod` lists the tool. MUST record gocognit, gosec, goconst, exhaustive, and errorlint from golangci when C11 enables them. MUST NOT require `gocyclo`.
- Enforcement: Pre-flight records runner and exit codes; missing `Taskfile.yml` on `cmd/` CLI is C11.
- Violation: STOP on user programs without `Taskfile.yml` + `go tool task lint`; do not skip lint solely because Homebrew golangci-lint is missing.

CORRECT:
```text
go tool task vet
go tool task lint
```

PROHIBITED:
```text
golangci-lint: command not found → skip Stage 1
go tool golangci-lint run   # default on user program that should use Taskfile
```

---

## Rules

- MUST run Stage 1 via `go tool task vet` / `go tool task lint` on user programs or `make vet` / `make lint` on libraries (golang-quality C11); MUST NOT skip lint solely because PATH `golangci-lint` is missing when recipes use `go tool`.
- MUST wait for stage or group selection (`mechanical`, `consultant`, `both`/`all`, `1`–`5`, `A`–`C`, or ranges).
- MUST expand group aliases before running stages.
- MUST run selected mechanical stages (`1`–`5`) back-to-back without "Continue?" or other mid-batch waits.
- MUST pause for user input only during consultant stages (`A`–`C`) and at the final completion handoff.
- MUST write findings to the plan file (code pairs live there, not in the chat summary).
- MUST use [appendix.md](appendix.md) on stages 3, A, B, and 5 (pattern 14 when LLM paths are in scope).
- MUST load `golang-quality` when running Stage 5; MUST score **C11** (`Taskfile.yml` or `Makefile`, `go.mod` tool pins, `.golangci.yml` gocognit/gosec/godot) when in scope; MUST NOT treat Stage 4 as a substitute for generation gates.
- MUST, when Stage 5 is selected and root `Taskfile.yml` or `Makefile` exists, Read that file and score **C20** operator instructions (`desc` / `summary` / `default` footer or Make `##` / footer). MUST NOT treat `go tool task lint` or `make lint` exit 0 as proof that help text is correct. In scope even if the Git diff is only `.go`.
- MUST load `cli-command-surface` during Stage 5 when a CLI / daemon entrypoint is in scope; MUST NOT treat missing `version` / bare-start as Stage 4 clarity only.
- MUST score golang-quality **C27** during Stage 5 when changed paths include Go `cmd/`, `internal/cli/`, or daemon `main`; MUST NOT approve new `switch args` / custom CLI routers or extensions to legacy hand-rolled dispatch.
- MUST load rule `go-outbound-resilience` (and golang-quality C22 / appendix pattern 19) during Stage 5 when changed code performs outbound HTTP `Do`, forge CLI exec, or network `git`/SCM hops; MUST NOT treat homemade sleep-retry as compliant.
- MUST load rule `go-injectable-clock` (and golang-quality C25 / appendix pattern 21) during Stage 5 / Stage C when changed code stamps durable or test-sensitive time; MUST NOT treat leaf `time.Now()` on `CreatedAt` / manifests / cache stores as compliant.
- MUST score golang-quality **C26** during Stage 5 when changed paths include embedded SQLite (`modernc.org/sqlite`, `sql.Open("sqlite", …)`); MUST NOT treat new `mattn/go-sqlite3` or CGO-for-SQLite build hooks as compliant.
- MUST load rule `go-inference-checkpoints` (and golang-quality C28 / appendix pattern 23) during Stage 5 when changed code prefetches or batches inference into maps consumed by a later loop or rerun; MUST NOT treat process-map-only caches or C16 dumps as the skip store.
- MUST load rule `go-http-shutdown` (and golang-quality C29 / appendix pattern 24) during Stage 5 when changed `cmd/` paths call `http.ListenAndServe` or `ListenAndServeTLS`, or start other process-owned resources (`sql.Open`, `grpc.NewServer`, `net.Listen`, workers); MUST NOT treat package-level ListenAndServe or kernel reap as dispose.
- MUST load `manage-go-releases` / `go-releases.mdc` during Stage 5 **CI Quality** when changed paths include `.github/workflows/*release*`, `.gitlab/ci/*release*`, `**/auto-patch-release.yml`, `.goreleaser.yaml`, or `scripts/auto-patch-decide.sh` / `auto-patch-path-predicates.sh`; MUST NOT approve subject-only auto-patch or tag-wake-only Docker after auto-patch.
- MUST score Stage 5 Go gates against `golang-quality` Core constraints only (plus `cli-command-surface` when in scope, plus outbound resilience when in scope, plus injectable clocks when in scope, plus embedded SQLite C26 when in scope, plus inference checkpoints C28 when in scope, plus owned-resource dispose C29 when in scope, plus manage-go-releases when release CI is in scope); MUST NOT treat Go Code Review Comments or Uber Go Style Guide as a parallel scored checklist. MUST score **C5** domain `code` arguments as exported `Code*` constants, not string literals or `http.Status*`.
- MUST NOT bypass, omit, or deprioritize **Low** findings when they are fixable. Prefer fixing them with the rest of the findings (see methodology completion handoff).
- If the project has `/review-architecture` or `/review-code-smells`, point the user there when that is the whole ask — do not replace those commands.
