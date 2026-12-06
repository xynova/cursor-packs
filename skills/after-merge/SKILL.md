---
name: after-merge
description: >-
  After a merge request lands, verify the merge is clean, then prune local
  feature branches and sibling worktrees and sync submodules. Use when the
  user asks to merge, confirm a merge, clean up after merge, teardown
  worktrees, prune siblings, or remove trees whose work is merged and complete.
---

# After merge

Load only when the user asks to merge, confirms a merge landed, or wants
post-merge cleanup. Not an always-on rule.

**Related:** `sync-submodules-after-merge`, `resolve-pr-merge-conflicts`,
`manage-go-releases`, `install-repo-hooks` (sibling path convention),
`worktree-brief` (cold-read intent on inventory and KEEP rows).

This skill does **not** resolve open PR conflicts; it verifies a completed
merge and cleans local state.

**Note:** Aligning a consumer submodule gitlink to upstream `main` after an
upstream squash merge belongs in the **consumer pin bump**
(`manage-go-releases`, same PR before open), not a second hygiene MR triggered
from after-merge.

---

## When to load

- User asks to merge, confirm merge, or clean up after merge
- User says an MR/PR merged and wants branches or worktrees removed
- User asks to teardown, prune, or merge all sibling trees after work is complete

---

## Core constraints

**CONSTRAINT:** MUST verify the merge went in clean **before** deleting
branches or worktrees.

- MUST: MR/PR state is merged (or merge commit is on the base branch on the forge)
- MUST: CI/checks green or user explicitly accepted failures
- MUST: `git fetch`; base branch fast-forwards locally without conflict; no
  unmerged paths or `CONFLICT` markers
- MUST NOT: treat `git merge-base --is-ancestor` failure as "not merged" after
  a squash; forge `MERGED` (or the squash commit on the base) is the source of
  truth
- Enforcement: `git status`, forge CLI (`gh pr view`, `glab mr view`) as available
- Violation: STOP, report what failed; do not delete branches or worktrees

CORRECT:
```text
gh pr view 12 --json state → MERGED
git checkout main && git pull --ff-only
→ proceed to worktree teardown
```

PROHIBITED:
```text
MR still open or checks failing
→ git branch -D feat/foo anyway
```

PROHIBITED:
```text
squash merge on main; feat SHA is not an ancestor
→ leave the sibling because merge-base said NO
```

**CONSTRAINT:** After verify-clean, MUST inventory **every** local worktree and
local feature branch in that repository, not only the branch named in the last
chat turn.

- MUST: `git worktree list` from the repo root
- MUST: `git branch -vv` for local feat branches (including `[origin/feat/…: gone]`)
- MUST NOT: skip a sibling whose remote branch was already deleted on merge
- Enforcement: teardown list equals `git worktree list` plus local feat
  branches; each row has a completed gate below
- Violation: STOP, list the skipped path, run its gate

**CONSTRAINT:** After `git worktree list`, MUST Read each checkout's
`$(git -C <path> rev-parse --git-dir)/worktree-brief.md` for report context.

- MUST: use skill `worktree-brief` query read rules; quote intent body or
  `missing brief; last commit: …` from `git -C <path> log -1 --oneline`
- MUST NOT: invent intent; MUST NOT use brief presence as REMOVE or KEEP evidence
- Enforcement: KEEP report lines include quoted intent or missing-brief fallback
- Violation: STOP, Read missed paths before REMOVE or KEEP report

CORRECT:
```text
worktree list shows three siblings; two PRs MERGED, one still OPEN
→ gate all three; remove only the merged clean trees
```

PROHIBITED:
```text
this session merged feat/foo
→ remove only ../repo--foo; leave ../repo--bar whose PR merged last week
```

**CONSTRAINT:** Before acting on a listed worktree, MUST complete this gate in
working memory:

```text
Candidate: [worktree path] [branch]
Forge PR for this branch MERGED, or squash/merge commit is on the base: YES: [quote] / NO
Uncommitted tracked or untracked files in that tree: YES: [quote git status] / NO
Long-lived non-feat the host keeps (default, pages, preview, release, or user named keep): YES: [quote] / NO
Decision: REMOVE | KEEP
```

- MUST: REMOVE only when MERGED is YES, uncommitted is NO, and long-lived is NO
- MUST: KEEP when any of those REMOVE conditions fail; report the KEEP reason
- MUST NOT: remove a dirty tree; MUST list those paths (tracked vs untracked)
  and wait for an explicit yes (same as always-rules-0-ai delete gate)
- MUST NOT: merge leftover open PRs as part of this cleanup unless the user
  asked to merge those PRs
- MUST NOT: fold a preview or pages branch into the default branch as cleanup
- Enforcement: each `git worktree list` row has REMOVE or KEEP with quoted
  evidence; KEEP rows appear in the user-facing report
- Violation: STOP, restore if a KEEP tree was removed, report the gate miss

CORRECT:
```text
Candidate: ../app--feat-foo feat/foo
MERGED: YES: gh pr view 12 state MERGED
Uncommitted: NO
Long-lived: NO
Decision: REMOVE
```

CORRECT:
```text
Candidate: ../app--preview preview
MERGED: NO
Uncommitted: NO
Long-lived: YES: branch name preview
Decision: KEEP
```

PROHIBITED:
```text
cleanup
→ git worktree remove --force ../app--feat-foo
  (status showed untracked scripts; no list, no wait)
```

**CONSTRAINT:** MUST remove the sibling worktree **before** deleting the local
branch. MUST NOT `git checkout` the feature branch in the primary clone in
order to delete it.

When Decision is REMOVE:

1. `git worktree remove <path>`
2. IF that command fails with `working trees containing submodules cannot be
   moved or removed` → `git -C <path> submodule deinit -f --all`, then
   `git worktree remove --force <path>`
3. Then delete the local branch (next constraint)
4. `git worktree prune`

- MUST NOT: `rm -rf` the sibling
- MUST NOT: leave the tree after the submodule fatal; that fatal is the
  deinit-then-`--force` path, not a keep
- Enforcement: `git worktree list` no longer shows a REMOVE path; `git branch`
  no longer shows that feat name
- Violation: STOP, finish remove + prune, re-verify

CORRECT:
```text
git worktree remove ../app--feat-foo
→ fatal: working trees containing submodules cannot be moved or removed
→ git -C ../app--feat-foo submodule deinit -f --all
→ git worktree remove --force ../app--feat-foo
→ git branch -D feat/foo
```

PROHIBITED:
```text
git branch -d feat/foo
→ fails because feat/foo is checked out in the sibling
```

PROHIBITED:
```text
git worktree remove ../app--feat-foo
→ submodule fatal
→ leave the sibling
```

**CONSTRAINT:** After the worktree is gone, MUST complete this gate in working
memory before deleting a local feature branch:

```text
Candidate: [branch]
Worktree for this branch still listed: YES: [quote] / NO
Forge PR MERGED (or squash/merge commit on the base): YES: [quote] / NO
feat SHA is an ancestor of the base (`git merge-base --is-ancestor`): YES / NO
Decision: branch -d | branch -D | KEEP
```

- MUST: KEEP if the worktree is still listed (remove it first) or MERGED is NO
- MUST: `git branch -d` when ancestor is YES
- MUST: `git branch -D` when ancestor is NO and MERGED is YES (squash)
- MUST NOT: `git branch -D` when MERGED is NO
- MUST NOT: delete remote branches here if the forge already deletes the
  source branch on merge
- Enforcement: `-D` rows quote forge `MERGED`; KEEP rows quote the open PR or
  remaining worktree
- Violation: STOP, restore the branch from the MERGE commit if needed, report

CORRECT:
```text
Candidate: feat/foo
Worktree listed: NO
MERGED: YES: pr 12 MERGED
ancestor: NO
Decision: git branch -D feat/foo
```

PROHIBITED:
```text
squash; ancestor NO
→ git branch -d feat/foo
→ leave the branch because -d refused
```

**CONSTRAINT:** After verify-clean and teardown, MUST run local hygiene in
this order:

1. `git fetch --prune`
2. Checkout or fast-forward the base branch in the primary clone (usually `main`)
3. Inventory worktrees and local feat branches; complete both gates
4. REMOVE worktrees, then delete those local branches
5. Load `sync-submodules-after-merge` and run recursive
   `git submodule update --init` in the primary clone
6. Report KEEP trees (dirty, open PR, long-lived) and do not delete them; for
   each KEEP row quote the worktree brief intent or the missing-brief fallback

- Violation: STOP before destructive steps if verify-clean failed
- Enforcement: checklist below

CORRECT:
```text
Verify MR merged and main ff-clean
→ git fetch --prune
→ git checkout main && git pull --ff-only
→ gate every worktree
→ deinit + worktree remove --force ../app--feat-foo
→ git branch -D feat/foo
→ sync-submodules-after-merge
→ report ../app--preview KEEP
```

PROHIBITED:
```text
Verify MR merged
→ git branch -d feat/foo
→ git worktree remove ../app--feat-foo
```

---

## Pre-completion verification

- [ ] **Merge verified:** Forge state is merged and local base fast-forwards
      Method: `gh pr view` / `glab mr view` plus `git status` on the base
      Pass: MERGED (or merge commit on base); no CONFLICT; ff-only succeeded
      Fail: STOP, do not delete

- [ ] **Every worktree gated:** Each `git worktree list` row has REMOVE or KEEP
      with quoted evidence
      Method: Compare list output to the report
      Pass: no ungated path
      Fail: STOP, gate the missed path

- [ ] **Merged clean siblings removed:** REMOVE trees are gone
      Method: `git worktree list`; `git worktree prune`
      Pass: those paths absent
      Fail: STOP, finish deinit / `worktree remove --force`

- [ ] **Merged local branches removed:** Matching feat branches deleted (`-d` or
      squash `-D`)
      Method: `git branch -vv`
      Pass: those names absent, or KEEP quoted
      Fail: STOP, delete only MERGED names after the worktree is gone

- [ ] **KEEP trees retained:** Dirty, open-PR, and long-lived trees still exist
      Method: status on those paths; forge for open heads
      Pass: listed in the report; not deleted
      Fail: STOP, restore if possible

- [ ] **Submodule checkouts match gitlinks:** Primary clone has no
      `(new commits)` dirt from this sync
      Method: `git submodule status`; `git status`
      Pass: SHAs match gitlinks
      Fail: STOP, run `sync-submodules-after-merge`; do not commit a pin
