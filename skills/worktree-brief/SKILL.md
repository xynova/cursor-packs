---
name: worktree-brief
description: >-
  Writes and reads a cold-read worktree brief in the git dir after implement
  turns and after git commit. Use for worktree brief, branch summary, what
  worktrees, what is this branch, after commit stamp, trajectory intent,
  after-merge inventory, or open-PR context.
---

# Worktree brief

**Moral:** Each checkout keeps one git-dir markdown file so a cold reader knows
what that tree is for without chat or a full `git log` replay.

**Related:** `explain-implementation` (write after explain), `always-rules-0-ai`
(stamp after commit), `after-merge` (read on inventory), `install-repo-hooks`
(sibling path convention).

**Out of scope:** Lefthook hooks, git notes, agent-store copies, committing the
brief, `git add` on the brief path.

---

## When to load

Load the matching procedure below:

- **Write:** This turn implemented or fixed project files and the explain pass
  finished (channels or short two-to-three sentence explain).
- **Stamp:** This turn ran `git commit` successfully.
- **Query:** The user asks what worktrees exist, what a branch or tree is for,
  branch summary, or you need cold-read context for after-merge KEEP reporting.

---

## Checkpoint path

**CONSTRAINT:** The brief MUST live only under the current checkout's git dir.

- MUST: `brief_path="$(git rev-parse --git-dir)/worktree-brief.md"`
- MUST NOT: write under the worktree root, `.cursor/`, agent store, or any
  path that `git add` would stage
- Enforcement: Resolve path with `git rev-parse --git-dir` before write
- Violation: STOP, delete the wrong file if created, rewrite under git dir

CORRECT:

```text
git rev-parse --git-dir → /path/to/repo/.git/worktrees/site--feat-foo
→ write .../worktree-brief.md
```

PROHIBITED:

```text
write ./worktree-brief.md at repo root → git add risk
```

**CONSTRAINT:** MUST NOT run write or stamp when HEAD is a default branch name
(`main`, `master`, `develop`, `trunk`).

- Enforcement: `git rev-parse --abbrev-ref HEAD` before write or stamp
- Violation: STOP, skip write or stamp

---

## File schema

Write this shape (YAML front matter plus intent body):

```markdown
---
repo: site
worktree: /absolute/path/to/checkout
branch: feat/slug
head: abcdef0
commit_subject: One line from git log -1 --pretty=%s
open_pr: ""
updated: 2026-12-06T12:00:00+11:00
---

One to three present-tense sentences. A reader with only this file knows what
job this checkout serves.
```

Field rules:

- `repo`: basename of `git rev-parse --show-toplevel` parent or repo folder name.
- `worktree`: absolute path to the checkout (`pwd` or `git rev-parse --show-toplevel`).
- `branch`: `git rev-parse --abbrev-ref HEAD`.
- `head`: full or short SHA of `HEAD` after stamp; MAY use short SHA on write.
- `commit_subject`: empty on first write if no commit yet; filled on stamp.
- `open_pr`: PR number as string, or `""`. Refresh on stamp; on query MAY run
  `gh pr list --head <branch> --state open` when forge context is already needed.
- `updated`: ISO 8601 timestamp with offset when the file last changed.
- Body: 1-3 sentences, present tense, cold-read. MUST NOT paste Trajectory bullets.
  MUST NOT use U+2014.

---

## Write gate (after explain)

Complete before writing intent:

```text
Candidate: this turn
Changed project files to implement or fix: YES: [paths] / NO
HEAD is default (main, master, develop, trunk): YES: [branch] / NO
Decision: write | skip
```

IF `write`:

1. Read skill `worktree-brief` write steps (this section).
2. Build intent from past-tense `Objective` plus `Outcome`, or from the short
   explain sentences when channels were skipped. MUST NOT paste `Trajectory`.
3. Resolve `brief_path` via `git rev-parse --git-dir`.
4. IF `head` / `commit_subject` unknown → leave `commit_subject` empty; set `head`
   from `git rev-parse HEAD`.
5. Write or replace the full file including updated intent body.
6. MUST NOT print the intent body inside `Objective` / `Trajectory` / `Outcome`.
   MAY list `brief_path` in optional evidence paths after the explain.

**CONSTRAINT:** IF the brief write fails, the user-facing explain MUST still send.

- MUST: report the write error in one sentence after the explain body
- Enforcement: Write tool or shell exit code
- Violation: STOP blocking the explain; report failure then send

CORRECT:

```text
Explain channels sent
→ write git-dir/worktree-brief.md
→ optional paths line includes brief_path only
```

PROHIBITED:

```text
Paste Trajectory into chat as the brief
→ duplicate noise for the human
```

---

## Stamp gate (after commit)

Complete before updating metadata:

```text
Candidate: this turn
git commit succeeded: YES: [SHA] / NO
HEAD is default: YES: [branch] / NO
Decision: stamp | skip
```

IF `stamp`:

1. Read `brief_path`. IF missing → create file with empty intent body and front
   matter only; intent MAY stay empty until the next implement write.
2. Update `head`, `commit_subject` (`git log -1 --pretty=%s`), `updated`, `branch`.
3. Refresh `open_pr` when `gh` is available: `gh pr list --head "$(git rev-parse --abbrev-ref HEAD)" --state open --json number -q '.[0].number'`.
4. MUST NOT replace the intent body unless this same turn also ran the write gate
   with `Decision: write`.

**CONSTRAINT:** A later "yes, commit" turn is ordinary chat. It MUST stamp only.
It MUST NOT rerun explain channels solely to refresh the brief.

- Enforcement: answer type 1 or 4 in `always-rules-01-human-interaction`
- Violation: STOP, stamp metadata only

---

## Query gate

Complete before answering from briefs:

```text
Candidate: user ask
Named worktrees, branches, what this tree is for, after-merge inventory, or open-PR continue-or-merge: YES: [quote] / NO
Decision: query | skip
```

IF `query`:

1. From repo root (or user-named repo): `git worktree list --porcelain`.
2. For each `worktree` line, `git -C <path> rev-parse --git-dir` and Read
   `<git-dir>/worktree-brief.md`.
3. For each tree, print one short paragraph: path, branch, `head`, intent body
   (or fallback below). Compare `head` in file to `git -C <path> rev-parse --short HEAD`
   when staleness matters.
4. MUST NOT dump Trajectory from chat. MUST NOT invent intent.

**CONSTRAINT:** IF the brief file is missing, MUST say `missing brief` and MAY
quote `git -C <path> log -1 --oneline` only. MUST NOT invent a job story.

- Enforcement: Every intent sentence must quote the file body or the fallback line
- Violation: STOP, rewrite without invented intent

CORRECT:

```text
../site--feat-foo [feat/foo] missing brief; last commit: abc1234 Fix timeout
```

PROHIBITED:

```text
../site--feat-foo is probably still working on timeouts
→ no file evidence
```

---

## After-merge inventory read

When skill `after-merge` inventories worktrees, after `git worktree list` MUST
Read each git-dir brief for KEEP report context.

- MUST: quote the intent paragraph or the missing-brief fallback on each KEEP row
- MUST NOT: use brief presence or absence as REMOVE or KEEP evidence
- MUST NOT: invent intent

---

## Data flow

```text
implement turn
 explain pass (Objective and Outcome or short explain)
 |
 ⬇️ next
 write intent to git-dir/worktree-brief.md
 |
 ⬇️ next
 later turn: git commit succeeds
 |
 ⬇️ next
 stamp head and commit_subject
 |
 ⬇️ next
 query or after-merge KEEP
 read each worktree brief

Key: down the page is time. One checkout, one file.
 | spine
 ⬇️ next
```

---

## Pre-completion checklist

- [ ] **Path is git dir:** Brief is only under `$(git rev-parse --git-dir)/worktree-brief.md`
      Method: Path resolution before write
      Pass: Not under repo root or index
      Fail: STOP, move file

- [ ] **Write gate:** Implement turn ran write when Decision was write
      Method: Gate log; file mtime or content
      Pass: Intent body matches Objective plus Outcome (not Trajectory paste)
      Fail: STOP, rewrite intent

- [ ] **Stamp gate:** Successful commit updated head and commit_subject without replacing intent unless same-turn write
      Method: Read file after commit
      Pass: Metadata matches `git log -1`
      Fail: STOP, stamp only

- [ ] **Query gate:** Answers quote file body or missing-brief fallback
      Method: Each tree paragraph has a source
      Pass: No invented job story
      Fail: STOP, remove invention

- [ ] **Default branch skip:** No write or stamp on main, master, develop, trunk
      Method: `git rev-parse --abbrev-ref HEAD`
      Pass: skip when default
      Fail: STOP, delete brief if wrongly written

- [ ] **Not staged:** Brief never appears in `git status` as staged or untracked under repo root
      Method: `git status` after write
      Pass: clean regarding brief path in worktree
      Fail: STOP, unstage and move to git dir