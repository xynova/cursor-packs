# AI readiness reference

LOAD-WHEN: auditing or scaffolding `AGENTS.md` / `.agents/` for any repo.

## Audit checklist (binary)

Run from the repository git root.

| # | Check | Method | Pass | Fail |
|---|--------|--------|------|------|
| 1 | Git root resolved | `git rev-parse --show-toplevel` | Prints expected path | Wrong tree or not a git repo |
| 2 | `AGENTS.md` present | `test -f AGENTS.md` | File exists | Missing |
| 3 | AGENTS points into `.agents/` | Open `AGENTS.md`; skill links under `.agents/` | All skill links resolve under `.agents/` | Links missing or point elsewhere |
| 3b | AGENTS says where skills are | Open `AGENTS.md`; names `.agents/skills`, `.claude/skills` and BOOTSTRAP for host projects; first-commit hooks separate | All named | Sole instruction is "BOOTSTRAP before first commit" |
| 4 | `.agents/README.md` | `test -f .agents/README.md` | Exists | Missing |
| 5 | `.agents/BOOTSTRAP.md` | `test -f .agents/BOOTSTRAP.md` | Exists | Missing |
| 6 | At least one skill | `ls .agents/skills/*/SKILL.md` | One or more files | None |
| 7 | No committed secrets | Scan harness for tokens, passwords, DB URLs | Clean | Secret found |
| 8 | Linking documented | BOOTSTRAP says how a host project links the skills | Present | Missing |
| 9 | Nothing in the way of Claude Code | `git ls-files -s .claude/skills` shows no mode `120000`; `test ! -e CLAUDE.md` | No tracked link, and no `CLAUDE.md` | A link in git, or a `CLAUDE.md` that hides `AGENTS.md` |

Optional (report, do not block baseline claim if files pass):

| # | Check | Method |
|---|--------|--------|
| 10 | GitHub Copilot links | `test -f .github/skills/<name>/SKILL.md` after wire |
| 11 | Wire-only skills gitignored | BOOTSTRAP lists Go-module link names; those paths appear in `.gitignore`; `git status` clean after wire | Module-cache symlinks committed or mistaken for pin drift |

## Scaffold sequence

1. `mkdir -p .agents/skills/<operator-name>`
2. Copy stubs from `author-ai-copilots` reference (`AGENTS.md`, README, BOOTSTRAP, skill).
3. Fill module path, operator skill name, and load order.
4. Author skill body with agent-smith (MUST/NEVER, enforcement, examples).
5. Do not commit links in `.claude/skills/`, and do not add a `CLAUDE.md`.
6. Re-run checklist items 2–9.

## Default recommendation

Prefer a **minimal portable operator skill** plus AGENTS load order plus BOOTSTRAP
wire. Expand into multiple domain skills only after the baseline passes.

## Related

- `author-ai-copilots` for layout templates
- `edit-cursor-packs` when changing pack-owned readiness artifacts
- Library domain skills stay under that library's `.agents/skills/`
