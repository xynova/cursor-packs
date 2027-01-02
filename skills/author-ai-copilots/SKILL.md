---
name: author-ai-copilots
description: >-
  Author and wire a library's own skills for AI agents (AGENTS.md, .agents/skills,
  BOOTSTRAP) for Cursor, Codex, Claude Code, and GitHub Copilot. Use when
  creating a library operator pack, moving an old ai-copilots/ or top-level
  skills/ folder to .agents/, or linking a Go module dependency's skills into a
  host project.
---

# Author a library's agent skills

**Moral:** Libraries that expect AI to operate them ship an in-module `.agents/` tree. Cursor and Codex read `.agents/skills` on their own; Claude Code reads one link per skill in `.claude/skills`, which each computer makes for itself. Hosts link a dependency's skills via BOOTSTRAP; they do not copy skill bodies. Go imports never expose markdown, so dependency consumers resolve the module Dir then symlink.

**Templates:** [reference.md](reference.md) (layout, `AGENTS.md` stub, portable `BOOTSTRAP.md`).

**Related:** skill bodies use [agent-smith](../agent-smith/SKILL.md). Pack-owned edits use [edit-cursor-packs](../edit-cursor-packs/SKILL.md).

---

## When to load

- Creating `.agents/` or `AGENTS.md` for a library or CLI module
- Moving a top-level `skills/` or an `ai-copilots/` folder into `.agents/`
- Linking a dependency's skills into a host's `.agents/skills/` and `.claude/skills/`
- Reviewing whether a Go library that agents must operate ships in-module skills

When the baseline is missing, load [ai-readiness](../ai-readiness/SKILL.md) first.

---

## Layout contract

**CONSTRAINT:** Canonical operator content MUST live under the library module root as `.agents/`.

- MUST include: `.agents/README.md`, `.agents/BOOTSTRAP.md`, `.agents/skills/<name>/SKILL.md`
- MAY include: `.agents/review-hooks.yaml` for staged review discovery (see [reference.md](reference.md) § review-hooks)
- MAY include: `.agents/agents/<name>.md` (subagent manifests), skill shards next to `SKILL.md`
- MUST ship inside the published Go module (not gitignored) so `go get` / module cache / vendor receive the tree
- MUST NOT commit links in `.claude/skills`. Each computer makes its own, named `octo_<name>` → `../../.agents/skills/<name>`, and keeps them out of git through `.git/info/exclude`
- MUST leave any other file someone committed under `.claude/` as it is, and MUST NOT add `.claude/` to `.gitignore`
- MUST NOT add a `CLAUDE.md`. Claude Code reads `AGENTS.md` by itself from version 2.1.277, and skips it while a `CLAUDE.md` is there
- MUST NOT use a top-level `skills/` alone, or the older `ai-copilots/` folder, as the canonical path; move it to `.agents/`

Enforcement: tree exists at module root; `go list -m -f '{{.Dir}}' <module>` contains `.agents/skills/`
Violation: STOP, create or move into `.agents/`, re-verify

CORRECT:
```text
<module-root>/
  AGENTS.md
  .agents/
    README.md
    BOOTSTRAP.md
    agents/optional-operator.md
    skills/
      my-lib-operator/SKILL.md
```

PROHIBITED:
```text
<module-root>/skills/only-here/SKILL.md
# no .agents/, no BOOTSTRAP, host copies bodies into .cursor/skills/
```

---

## AGENTS.md contract

**CONSTRAINT:** Root `AGENTS.md` MUST be the product-neutral entry that points agents into `.agents/`.

- MUST list load order (index → operator / journey skills)
- MUST stay portable (no host brand, no private host layout paths)
- MUST NOT embed full skill bodies; link to `.agents/skills/.../SKILL.md`
- MUST include a **Where agents find the skills** section: Cursor and Codex read `.agents/skills`, Claude Code reads links in `.claude/skills` that each computer makes for itself, and a project that depends on this module follows `.agents/BOOTSTRAP.md`.
- MUST keep two moments distinct:
  - **Operate:** read skills under `.agents/skills/` by path, even when a link is missing.
  - **Link:** run `.agents/BOOTSTRAP.md` in a host project when the dependency's skills are not in its `.agents/skills/` or `.claude/skills/`.
- MUST NOT tell agents that linking happens **only** before the first commit (that moment is `install-repo-hooks`).
- MUST NOT put the `ln` commands in `AGENTS.md`; BOOTSTRAP owns them.

Enforcement: open `AGENTS.md`; skill links resolve under `.agents/`; the section names all three facts
Violation: STOP, rewrite pointers and the section, re-verify

CORRECT:
```markdown
## Where agents find the skills

The skills live in `.agents/skills/`, which Cursor and Codex read. Claude Code finds them through links in `.claude/skills/` that each computer makes for itself. Git doesn't track those links.
A project that depends on this module links them with `.agents/BOOTSTRAP.md`.
```

PROHIBITED:
```markdown
5. Execute BOOTSTRAP before the first commit.
# no word on where the skills are, so an agent never finds them
```

## Portable CLI modules

When the library ships a command-line binary (not only a Go API):

- MUST: meet `.cursor/skills/cli-command-surface/SKILL.md` constraints 7–8 (agent operating guide on bare invoke, in-module harness).
- MUST: bare `<bin>` prints the agent guide; `--help` prints human flag syntax.
- MUST: operator skill under `.agents/skills/<cli-name>-operator/SKILL.md` documents inspect → dry-run → execute order.
- MUST NOT: rely on host repos to document the CLI; the module owns `AGENTS.md` and `.agents/`.

---

## Authoring checklist

When writing or reviewing skill bodies under `.agents/skills/`:

1. Load [agent-smith](../agent-smith/SKILL.md) and apply its skill checklist.
2. Keep commands runnable from the library repo (or documented consumer CLI).
3. MUST NOT spill one host product's brand, private paths, or workflows into the library harness ([repository-boundaries](../../rules/repository-boundaries.mdc)).

- [ ] **Frontmatter:** each `SKILL.md` has `name` and `description`
      Method: YAML parse
      Pass: keys present
      Fail: STOP, add keys
- [ ] **In-module:** `.agents/` is not gitignored and is present in module Dir
      Method: `go list -m -f '{{.Dir}}' <module>` + `test -d .../.agents/skills`
      Pass: directory exists
      Fail: STOP, un-ignore or move tree
- [ ] **Entry:** `AGENTS.md` points at `.agents/`
      Method: Read links
      Pass: all skill links under `.agents/`
      Fail: STOP, fix links

---

## Consumer wire modes

**CONSTRAINT:** Before creating host discovery links, MUST resolve the library module root in this order:

1. `go list -m -f '{{.Dir}}' <module-path>` from a module that requires the library (honors `replace`, `go.work`, cache, vendor)
2. Known nested checkout path only when `go list` is unavailable and the path clearly contains `.agents/`
3. Fail closed with a clear message (MUST NOT invent a path)

Enforcement: print resolved Dir; confirm `.agents/BOOTSTRAP.md` exists
Violation: STOP, fix module require/`replace`, re-resolve

**CONSTRAINT:** Host discovery paths MUST prefer symlink (macOS/Linux) or junction (Windows) to the canonical `.agents/` tree. MUST NOT copy skill bodies unless links fail and the user approves copy fallback.

**CONSTRAINT:** After a module version bump that changes the cache Dir, MUST re-run BOOTSTRAP wire (old symlinks go stale).

### Where each agent looks

| Agent | Skills | What to do |
|-------|--------|------------|
| Cursor | `.agents/skills/**/SKILL.md` | Nothing. Existing `.cursor/skills` links keep working |
| Codex | `.agents/skills/**/SKILL.md` | Nothing |
| Claude Code | `.claude/skills/<name>/SKILL.md` | One link per skill, `octo_<name>`, made on each computer and never committed |
| GitHub Copilot | `.github/skills/<name>/SKILL.md` | One link per skill, only when the project uses Copilot |

Subagent manifests have no shared folder: link `.agents/agents/<name>.md` into `.cursor/agents/` or `.claude/agents/` when the library ships one.

No shared folder holds rules. Text that applies to every task goes in `AGENTS.md`, text for one folder in that folder's own `AGENTS.md`, and text for one job in a skill.

Full procedure: [reference.md](reference.md) § BOOTSTRAP template.

CORRECT:
```bash
MOD="$(go list -m -f '{{.Dir}}' github.com/example/lib)"
ln -sfn "$MOD/.agents/skills/lib-operator" .agents/skills/lib-operator
ln -sfn "$MOD/.agents/skills/lib-operator" .claude/skills/lib-operator
```

PROHIBITED:
```bash
cp -R "$(go env GOMODCACHE)/.../skills/" .cursor/skills/lib-operator
# no go list; guessed cache path; duplicated bodies
```

---

## Dependency vs nested checkout

| Mode | How code arrives | How agents get skills |
|------|------------------|------------------------|
| Nested checkout / submodule | `replace` or path under `providers/` | Resolve Dir (or known path) → BOOTSTRAP symlink |
| Pure Go dependency | `go get` → module cache / vendor | `go list -m -f '{{.Dir}}'` → BOOTSTRAP symlink |
| Skills only in cursor-packs | N/A for library-specific ops | Wrong place for a single library's operator pack; move into that library's `.agents/` |

Cross-product shared skills (for example generic Go quality) MAY stay in cursor-packs. Library-specific operate/author skills and domain vocabulary MUST live in that library's `.agents/` and reach the host by **link** (BOOTSTRAP), never by adding them to cursor-packs.

**CONSTRAINT:** MUST NOT create or expand cursor-packs skills/rules/personas for a single library's operator content. Load `edit-cursor-packs` membership gate; if question (2) is yes, write under `.agents/` only.

- Enforcement: Proposed path is under `<module>/.agents/` or fails the pack gate
- Violation: STOP, move out of cursor-packs, wire via BOOTSTRAP

---

## Workflow

1. Confirm ownership: library repo vs host vs cursor-packs.
2. Run [ai-readiness](../ai-readiness/SKILL.md) audit first. If the baseline is
   missing, scaffold with that skill (or continue here using the same layout).
3. Create or migrate `.agents/` using [reference.md](reference.md) layout.
4. Write `AGENTS.md` entry + skill bodies (agent-smith).
5. Add `BOOTSTRAP.md` from the portable template (fill module path and skill names).
6. Check that git tracks no link in `.claude/skills`. Link a dependency's skills into a host when the user asks.
7. Verify: `ls -la` links resolve; `go list -m` Dir contains `.agents/`;
   ai-readiness checklist passes.

---

## Pre-completion verification

- [ ] **Layout:** `.agents/README.md`, `BOOTSTRAP.md`, and at least one `skills/*/SKILL.md` exist
- [ ] **AGENTS.md:** points into `.agents/` only for skill load order
- [ ] **Claude Code:** `git ls-files -s .claude/skills` lists no link (mode `120000`), and there is no `CLAUDE.md`
- [ ] **Resolve:** documented `go list -m` recipe uses the real module path
- [ ] **No spill:** pack template and library harness have no single-host private paths
- [ ] **Agent-smith:** skill bodies pass Agent Smith skill checklist when newly authored
