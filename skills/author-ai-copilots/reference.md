# author-ai-copilots reference

LOAD-WHEN: scaffolding `.agents/`, writing portable `BOOTSTRAP.md` / `AGENTS.md`, or wiring a Go module dependency into a host IDE.

Replace `<module-path>`, `<LibName>`, and `<skill-name>` for the library.

---

## Target tree

```text
<module-root>/
  AGENTS.md
  .agents/
    README.md
    BOOTSTRAP.md
    agents/                 # optional
      <skill-name>.md
    skills/
      README.md             # optional index
      <skill-name>/
        SKILL.md
        # optional shards: troubleshooting.md, reference.md, …
```

---

## Example `AGENTS.md` stub

```markdown
# Agents

This module is a library and/or CLI. Humans read [README.md](README.md).

**Load these skills before you operate or extend this module:**

1. [.agents/skills/README.md](.agents/skills/README.md) (index)
2. [.agents/skills/<skill-name>/SKILL.md](.agents/skills/<skill-name>/SKILL.md)

## Where agents find the skills

The skills live in `.agents/skills/`, which Cursor and Codex read.
Claude Code finds them through links in `.claude/skills/` that each
computer makes for itself. Git doesn't track those links.

A project that depends on this module links them with
[.agents/BOOTSTRAP.md](.agents/BOOTSTRAP.md). Find the module there with
`go list -m -f '{{.Dir}}' <module-path>`.

MUST NOT copy skill bodies into the host unless links fail and the user approves.
```

---

## Example `.agents/README.md` stub

```markdown
# <LibName> skills for AI agents

Skills for agents that operate or extend this module.

To use them in a project that depends on this module, ask your agent:

> Link the <LibName> skills into this project using BOOTSTRAP.md
```

---

## Portable `BOOTSTRAP.md` template

Copy into `.agents/BOOTSTRAP.md`. Fill placeholders. Keep product-neutral.

````markdown
# Link the <LibName> skills into another project

For an AI agent working in a project that uses <LibName>. Inside the <LibName> repository there is nothing to do: Cursor and Codex read `.agents/skills`, and each computer makes its own links for Claude Code in `.claude/skills`, named `octo_<skill>`, and git doesn't track them.

MUST NOT copy a skill unless links do not work on this computer and the user approves the copy.

## 1. Find <LibName>

```bash
MOD="$(go list -m -f '{{.Dir}}' <module-path>)"
test -d "$MOD/.agents/skills" || echo "no .agents/skills under $MOD"
```

When `go list` is unavailable, use a checkout of <LibName> inside the project. MUST NOT guess a path.

## 2. Link each skill

Run from the project's root. `.agents/skills` serves Cursor and Codex, and `.claude/skills` serves Claude Code. The loop leaves anything that is already there and is not a link.

```bash
for skill in "$MOD"/.agents/skills/*/; do
  name="$(basename "$skill")"
  for folder in .agents/skills .claude/skills; do
    mkdir -p "$folder"
    if [ -e "$folder/$name" ] && [ ! -L "$folder/$name" ]; then
      echo "kept: $folder/$name is not a link"
    else
      ln -sfn "${skill%/}" "$folder/$name"
    fi
  done
done
```

On Windows, use a junction or a developer-mode link.

## 3. Keep the links out of git

When <LibName> comes from the Go module cache, the links hold a path from this computer. Add them to the project's `.gitignore`, and run step 2 again after each <LibName> upgrade. When <LibName> is a checkout inside the project, make the links relative and commit them.

## 4. Check

```bash
test -f .agents/skills/<skill-name>/SKILL.md && test -f .claude/skills/<skill-name>/SKILL.md && echo ok
```
````

---

## Resolve cheatsheet

```bash
# From engine/ or any consumer module that requires the library:
go list -m -f '{{.Dir}}' <module-path>

# Confirm harness:
MOD="$(go list -m -f '{{.Dir}}' <module-path>)"
ls "$MOD/.agents/skills"
```

`replace` directives and `go.work` make `.Dir` point at the local checkout.
Pure cache installs point at the module cache version directory.

---

## `review-hooks.yaml` (staged review integration)

Libraries that want **review-code-staged** to load extra gates, tools, and consultant briefs MUST ship:

```text
<module-root>/.agents/review-hooks.yaml
```

A library version from before the move keeps it at `ai-copilots/review-hooks.yaml`; read it there when `.agents/` is missing.

Product-neutral YAML. cursor-packs MUST NOT vendor copies; hosts discover via soft-linked skills.

Suggested fields:

| Field | Purpose |
| --- | --- |
| `library` | Go module path |
| `in_scope.import_prefixes` | Activate when review target imports these prefixes |
| `in_scope.path_globs` | Activate when paths match (orchestration, digest, etc.) |
| `stage5_skills` | Skill dir names under `.cursor/skills/` to Read after golang-quality |
| `mechanical_stages[]` | `{ id, title, skill, tool_slots[] }` with **prefixed** ids (`strop-M1`, never `1`–`5`) |
| `tool_slots[]` | `{ name, prefer, fallback }` merged into Stage 1 when active |
| `consultant_briefs[]` | `{ stage: A|B|C, skill, when }` injected during pack consultant stages |

**CONSTRAINT:** Library mechanical stage IDs MUST NOT collide with pack `1`–`5` or `A`–`C`.

**CONSTRAINT:** BOOTSTRAP `ln` MUST fail closed when the destination is a real file or a symlink into cursor-packs (`packs/shared`). Use prefixed skill names; never replace pack-owned skills.

CORRECT:

```bash
link_lib_skill inference-pace .agents/skills/inference-pace
# refuses if .cursor/skills/golang-quality points at packs/shared
```

PROHIBITED:

```text
rm .cursor/skills/golang-quality
ln -snf $MOD/.agents/skills/foo .cursor/skills/golang-quality
```

---

## Host workspace: three Cursor skill sources (consumers)

Hosts that use **cursor-packs** plus their own **`.agents/skills`** plus **Go module** operator
skills MUST treat each source differently in git. Untracked `.cursor/skills/*`
after wire is often normal, not pin drift.

| Source | Example path | Git |
|--------|----------------|-----|
| Pack shared skills | `.cursor/skills/golang-quality` → `.cursor/packs/shared/...` | Symlink from `link-into-project.sh`; **pack pin** is `.cursor/packs/shared` gitlink only |
| Host operator skill | `.agents/skills/<host-operator>/` | **Commit** it. Each computer makes its own Claude Code link, `.claude/skills/octo_<host-operator>`, and git doesn't track it. Cursor reads `.agents/skills`, so a new skill needs no `.cursor/skills` link |
| Go dependency skills | `.cursor/skills/export-env-operator`, `operatorconfig-lib`, … | **Do not commit**; `ln -snf "$(go list -m -f '{{.Dir}}' <module>)/.agents/skills/..."` in BOOTSTRAP / `make wire-cursor-skills`; **gitignore** those link names so `git status` stays clean |

**CONSTRAINT:** When auditing pins or `git status`, MUST NOT treat gitignored
or intentionally unwired module-cache symlinks as missing pack pins. MUST
distinguish submodule gitlink bumps from local wire.

**CONSTRAINT:** Host BOOTSTRAP or `Makefile` MUST document wire targets. Fire-and-forget paths MUST be listed in `.cursor/wired-gitignore.manifest` (see `templates/wired-gitignore.manifest.example` in cursor-packs). MUST run `.cursor/packs/shared/scripts/sync-wired-cursor-gitignore.sh --project .` after manifest edits or new wires. Re-run wire after `go.mod` bumps the dependency module.

CORRECT (host manifest + sync):

```text
# .cursor/wired-gitignore.manifest
.cursor/skills/export-env-operator
.cursor/skills/operatorconfig-lib
.cursor/rules/openai-compat-gateway.mdc

.cursor/packs/shared/scripts/sync-wired-cursor-gitignore.sh --project .
```

PROHIBITED:

```bash
# Treat ?? .cursor/skills/operatorconfig-lib as "pin drift" and git add it
git add .cursor/skills/operatorconfig-lib

# Hand-edit only the BEGIN/END block in .gitignore without updating the manifest
```
