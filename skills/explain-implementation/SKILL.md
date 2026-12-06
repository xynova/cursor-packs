---
name: explain-implementation
description: >-
  After finishing an implementation that changed files, give a short
  visual-friendly explain: past-tense Objective first, then past-tense
  Trajectory, past-tense Outcome, numbered Explanation steps, and optional
  Proposal. Prefer scanability over prose. Use when claiming work is done,
  summarizing an implementation, or when the user asks what you did / how it
  was built. A small change (two files or fewer, one change in what the code
  does, no open decision) gets two or three sentences instead of the channels.
---

# Explain implementation

**Moral:** After you change the product, a developer must skim what landed and
how the pieces connect without reading an essay. Prefer a tight visual layout
over paragraphs. Numbered steps MUST read like readable **pseudocode**
(behavior, decisions, skips), not like a narrative.

**Voice:** Still follow rule `always-rules-01-human-interaction`
for the rest of the turn. Channel headings (`Objective`, `Trajectory`,
`Outcome`, `Explanation`, `Proposal`) keep their names with no icons. For this
explain pass only, MUST prefer scannable structure over fluent multi-sentence
prose. If the reply asks a question, MUST put it last under `### Question`.

---

## Response channels

The explain pass MUST keep purpose, completed work, not-yet-done work, and code
behavior in separate response channels. This gives a cold reader the destination
first, then prevents a proposed change from reading as if it already happened,
and prevents an execution history from being mistaken for the code's design.

**CONSTRAINT:** Channel headings (`Objective`, `Trajectory`, `Outcome`,
`Explanation`, `Proposal`) MUST be readable as separate blocks. MUST put one
blank line after each channel heading before its body. MUST put one blank line
between the end of one channel's body and the next channel heading. MUST NOT
run a heading flush against the previous channel's last line, and MUST NOT run
the body flush against the heading.

- Enforcement: Before send, scan the draft for each channel label; confirm a
  blank line immediately after the heading and a blank line before the next
  heading (except after the final channel).
- Violation: STOP, insert the missing blank lines, then send.

CORRECT:

```text
Objective

The work needed to separate completed work from proposed changes so a cold
reader could tell what already happened from what was still open.

Trajectory

- Updated the renderer to emit labeled channels.
```

PROHIBITED (no blank line after heading / between channels):

```text
Objective
The work needed to separate completed work from proposed changes.
Trajectory
- Updated the renderer.
```

**CONSTRAINT:** An `Objective` channel MUST be first. It MUST state why the work
existed and what success meant for a cold reader. Every sentence in `Objective`
MUST use past tense. `Objective` MUST NOT list completed actions (that is
`Trajectory`), current code behavior, or proposed follow-up.

- Enforcement: Confirm `Objective` is the first labeled channel, that it names
  purpose and success criteria only, and that every verb is past tense.
- Violation: STOP, move history to `Trajectory`, behavior to `Explanation`, and
  unfinished work to `Proposal`, then rewrite `Objective` in past tense.

CORRECT:

```text
Objective

The work needed to separate completed work from proposed changes so a cold
reader could tell what already happened from what was still open.
```

PROHIBITED:

```text
Objective

Separate completed work from proposed changes so a cold reader can tell what
already happened from what is still open.
```

PROHIBITED:

```text
Objective

- Updated the renderer.
- Add a migration for older responses.
1. ON each response: the renderer writes three channels.
```

**CONSTRAINT:** A `Trajectory` channel MUST contain only the action log of what
we did: actions and observations that already happened during the current work.
Every action MUST use past tense (`inspected`, `added`, `changed`, `verified`,
`skipped`, or an equivalent past-tense verb). `Trajectory` MUST NOT contain a
recommendation, an instruction, a present-tense claim about code behavior, a
purpose statement (that is `Objective`), a landed-result summary (that is
`Outcome`), or a future-tense commitment.

- Enforcement: Read every `Trajectory` item as a standalone sentence and
  check its verb tense and completion status.
- Violation: STOP, move unfinished work to `Proposal` or remove it, then
  re-read the channel.

CORRECT:

```text
Trajectory

- Inspected the response formatter.
- Added separate proposal and explanation sections.
- Verified the past-tense examples.
```

PROHIBITED:

```text
Trajectory

- Add a proposal section.
- The formatter routes explanations separately.
- We will verify the examples.
```

**CONSTRAINT:** An `Outcome` channel MUST state what landed after the completed
work. Every sentence in `Outcome` MUST use past tense. `Outcome` MUST NOT list
the step-by-step action log (that is `Trajectory`), current code behavior (that
is `Explanation`), or unfinished follow-up (that is `Proposal`).

- Enforcement: Read the outcome as a standalone sentence and check past tense
  plus “what landed” content.
- Violation: STOP, rewrite in past tense or move content to the correct channel.

CORRECT:

```text
Outcome

The response contract landed with separate past-tense history and current
behavior channels.
```

PROHIBITED:

```text
Outcome

The response is different now because channels are separated.
```

**CONSTRAINT:** A `Proposal` channel MUST contain only work that has not
finished. Proposed work MUST use future or imperative wording and MUST remain
outside `Trajectory`, even when it is the next obvious step.

- Enforcement: For each proposal, confirm that no corresponding completed
  change or verification appears in the current result.
- Violation: STOP, label the item as completed only when evidence exists;
  otherwise keep it under `Proposal`.

**CONSTRAINT:** An `Explanation` channel MUST describe the behavior of code
that exists after the completed work. It MUST NOT present a design suggestion
as an implemented fact or mix the execution history into the behavior
description.

- Enforcement: Check that each explanation names current behavior, data flow,
  or a real branch, and that completed work remains in `Trajectory`.
- Violation: STOP, rewrite the sentence as current behavior or move it to
  `Proposal`.

CORRECT:

```text
Objective

The work needed to separate completed work from proposed changes so a cold
reader could tell what already happened from what was still open.

Trajectory

- Updated the renderer to emit three labeled channels.

Outcome

The response contract landed with separate past-tense history and current
behavior channels.

Proposal

- Add a migration for older unlabeled responses.

Explanation

1. ON each response: the renderer writes `Trajectory`, `Proposal`, and
   `Explanation` independently.
2. IF an item describes unfinished work → IS that item under `Proposal`.
3. ELSE → IS the item under `Trajectory` or `Explanation` according to
   whether it records an event or describes behavior.
```

PROHIBITED:

```text
Trajectory

- The renderer separates future work from current behavior.
- Add a migration for older responses.
```

---

## When to load

Load and follow this skill before the final user-facing reply when **any** of:

- This turn edited, created, or deleted project files to implement or fix something
- The user asks what you did, how it was built, or to explain the change

MUST NOT skip because the turn also ran tests or opened a PR.

MUST NOT load this skill for pure Q&A with no file changes (unless the user
asks you to explain a prior implementation).

MUST NOT load this skill on a later turn after the implement/fix reply unless
the user again asks what changed / how it was built. A follow-up "y" to
commit, push, or run tests is ordinary chat, not a second explain pass.

MUST NOT print the answer type, "explain pass", or plan-then-execute stages.
The channels are the reply. They are not a preamble.

**CONSTRAINT:** The explain MUST be proportional to the change. A small change gets a short reply, not the channels.

Before drafting, complete this gate in working memory:

```text
Change: [what changed]
Files changed: [count]
Changes in what the code does: [count]
Needs a decision or follow-up from the human: YES: [what] / NO
Decision: short | channels
```

- IF at most two files and one change in what the code does, and no decision is needed → short: two or three sentences that say what changed, where, and how it was checked. MUST NOT print `Objective`, `Trajectory`, `Outcome`, `Explanation`, or `Proposal`.
- ELSE → the channels below.
- Enforcement: a one-file fix with no open decision has no channel headings.
- Violation: STOP, collapse to the short reply, then send.

CORRECT (short):

```text
The em dash check now skips fenced code blocks, in `hooks/check-em-dash.sh`. The hook tests pass, including a new case for a fenced dash.
```

PROHIBITED (channels for a one-line fix):

```text
### Objective

The work needed the em dash check to skip fenced code.

### Trajectory

- Edited one line.
```

---

## Core constraints

**CONSTRAINT:** The post-implementation explain MUST be visual-first and short:

1. **Objective**: a short past-tense `Objective` section stating why the work
   existed and what success meant.
2. **Trajectory**: a short past-tense `Trajectory` section containing only the
   action log of what we did.
3. **Outcome**: one past-tense line stating what landed.
4. **Explanation**: a short `Explanation` section with numbered
   pseudocode-style steps for current behavior (`ON` / `IF` / `ELSE` / `IS` /
   `DO`). A small mermaid (or compact table) MAY replace the list or sit beside
   it when the flow is branching.
5. **Proposal**: an optional `Proposal` section for not-yet-done follow-up.
6. **Authorship**: one line/bullet only if LLM vs mechanical could be
   confused; otherwise omit.
7. **Evidence**: optional short path list last.

- MUST: put purpose and success criteria in past-tense `Objective` before any
  other channel.
- MUST: put the actual work history in past-tense `Trajectory`, not in
  `Explanation` or `Proposal`.
- MUST: write `Outcome` in past tense as what landed, not as present-tense
  “what is different now.”
- MUST: default `Explanation` to numbered pseudocode steps; MUST include a
  diagram when the human asked about a flow or the path is muddy.
- MUST: IF that diagram is a fenced `text` ASCII flow → MUST apply rule
  `always-rules-01-human-interaction` flow-sketch comments (comments under
  unmarked nodes; `!!N` what-happened title, when, and cost on every fail,
  reject, or skip branch; `⬇️` next not a lone `v`; `+--` / `x--` replace `|`
  on the fork row). MUST NOT use a `;` gloss. MUST NOT leave an `x--`
  fail with no `!!` block.
- MUST: keep the explain scannable in a few seconds.
- MUST: keep each step concrete enough that a cold reader knows what happens without decoding jargon (split packed phrases into two steps when needed).
- MUST: use **`ON <moment>:`** for always-on wiring or when a call runs (construction, each request, each turn). That names *when*, not a branch.
- MUST: use **`IF` / `ELSE`** only for real branches (two different outcomes).
- MUST: mark a resulting fact with **`IS`** (what is true on that path, or what is true after the change). Hang it on the `IF` or `ELSE` after the arrow when it is that path's outcome.
- MUST: mark a non-branch action with **`DO`** (work you perform that is not a choice and not a moment).
- MUST NOT: leave a bare verb that can be read as either a fact or an action. `Leave`, `bind`, and `keep` without `IS` or `DO` look like another decision.
- MUST NOT: add `THEN` or `PROCESS`. The arrow already joins the branch to `IS` or `DO`. `PROCESS` reads as a thing that exists.
- MUST NOT: write paragraph essays, restated task fluff, or empty ceremonial headings.
- MUST NOT: replace the explain with only file names or SHAs.
- MUST NOT: pack several actions into one vague line (for example “open/restack PR base=default writing X”).
- MUST NOT: chain always-on and conditional work with arrows (`A → B → C if missing`) so a reader cannot tell statement from branch.
- MUST NOT: join nouns with `/` to mean “all of these” (reads as OR). Write `and`, a comma list, or separate steps.
- Enforcement: Lead is ≤2 short sentences; body is numbered steps and/or one small diagram, not prose blocks; each step states one clear action or decision; skim for `ON` vs `IF` vs `IS` vs `DO` and for `/`-joined noun lists.
- Violation: STOP, cut prose into lead + concrete steps (and/or tiny diagram), then send.

CORRECT:
```markdown
Digest can promote a drifted confirmed typology catalog onto default via a product PR.

1. ON context digest finish: proposal stays on `majordomo-context/…`.
2. IF survey mode ≠ reuse → skip.
3. IF refined catalog == confirmed `.typology/typology.yaml` (normalized) → skip.
4. ELSE → IS refined YAML in `.typology/typology.yaml` on branch `majordomo-typology/<repo>-update`.
5. DO push that branch.
6. DO open (or update) a product PR whose base is the default branch.
7. IS that product PR left unmerged.

- Mechanical Go only (no new LLM); PR body reuses existing findings markdown.
```

CORRECT (wiring with `ON` and one real deadline branch):
```markdown
Host chat adapter builds a portable runtime; product policy stays on the host.

1. ON `NewFacade`: build runtime (store, model, clock, and host system prompt).
2. ON each owner-scoped call: map host principal → runtime owner.
3. ON each turn into the runtime: IF `ctx` has a deadline → keep it; ELSE wrap with a fixed timeout.
4. ON turn: IF intent gate requires lock and stage is not locked → fail; ELSE run the turn.
```

PROHIBITED (vague packed step):
```markdown
4. ELSE push `majordomo-typology/…-update` and open/restack PR base=default with `.typology/typology.yaml`.
```

PROHIBITED (arrow chain hides whether a step is always or conditional):
```markdown
3. Host Facade → builds Runtime → maps Principal to Owner → injects deadline if missing.
```

PROHIBITED (`/` between nouns reads as OR, not the portable bundle):
```markdown
1. IF the work is portable turn / store / assemble / harness → put it under the library.
```
Use instead: `IF the work is the portable turn, store, assemble, and harness bundle → …` (all of them).
CORRECT (flow diagram when steps alone are muddy):
```markdown
Promote runs after the context PR:

```mermaid
flowchart LR
  ctxPR[context PR] --> compare{reuse and drifted?}
  compare -->|yes| writeCatalog[write .typology on typology branch]
  writeCatalog --> productPR[open PR against default]
  compare -->|no| skip[skip]
```

- No new LLM calls
```

PROHIBITED (prose wall):
```markdown
Digest can now open a product PR that promotes the refined typology catalog onto default when the confirmed catalog drifted. Usual digest still builds the proposal on the context branch. After that PR is opened, Go checks survey mode was reuse, compares confirmed vs refined YAML, and on drift force-pushes…
```

PROHIBITED (file dump):
```markdown
Changed typology_promote.go, run.go, poll.go.
Tests pass.
```

**CONSTRAINT:** MUST NOT use icon-prefixed headings (`✅`, `🔍`, `🧭`, `➡️`, `❓`).

- Enforcement: Scan before send.
- Violation: Rewrite without icons.

**CONSTRAINT:** Steps MUST name one concrete behavior each (compare, write, skip, push, open). Paths and branch names MAY appear, but the action MUST stay obvious. MUST NOT crush write + push + open into one opaque phrase.

- Enforcement: Read each step; ask whether a new teammate would know what git/forge action just happened.
- Violation: STOP, split or reword the step.

**CONSTRAINT:** `ON`, `IF`, `IS`, and `DO` must stay distinct.

- `ON <moment>:` = this always runs at that moment (constructor, each call, each turn).
- `IF` / `ELSE` = choose one path; two different outcomes.
- `IS` = a fact: what is true on that path, or what is true after the change. Not a choice.
- `DO` = an action that is not a choice and not a moment.
- MUST NOT: use `THEN` (the arrow is the join) or `PROCESS` (reads as a fact).
- Enforcement: Re-read steps; if a line mixes always wiring with a maybe, split into `ON` plus nested `IF`. If a bare verb could be either a fact or an action, mark `IS` or `DO`.
- Violation: STOP, rewrite with `ON`, `IF`, `IS`, and `DO` separate.

CORRECT (fact on the branch, action after it):
```markdown
Slice-free packages are a technical library; packages that still import a slice stay put.

1. IF the package imports a slice-owned package → IS on the product slice: handlers and pipelines.
2. ELSE → IS on the technical library: activity, config, and leaf adapters.
3. DO bind that library to the foundation library, and bind each slice that imports it.
```

PROHIBITED (bare verbs hide fact vs action, so both look like decisions):
```markdown
3. Bind the library to the foundation library.
4. Leave handlers and pipelines on the product slice.
```

---

## Loop diagrams

**CONSTRAINT:** When a mermaid (or similar) diagram includes one or more loops, it MUST show **what is inside each loop** versus what runs once outside.

- MUST: draw each loop as a `subgraph` whose interior lists the repeated steps and the retry edge.
- MUST: place once-only steps outside every loop subgraph.
- MUST NOT: use a lone box labeled `Loop A` / `Loop B` on a straight line.
- Library-specific stage names belong in that library's `ai-copilots/`, not in this skill.
- Enforcement: Every loop node has a subgraph + retry edge; once-only neighbors sit outside.
- Violation: STOP, redraw, then send.

CORRECT (boundaries clear: once-only step sits between two loops):
```mermaid
flowchart TD
  draft[draft input]
  draft --> loopA
  subgraph loopA [Propose attempts]
    propose[propose]
    audit[audit]
    propose --> audit
    audit -->|reject under max| propose
  end
  loopA --> once[once-only middle step]
  once --> loopB
  subgraph loopB [Assemble attempts]
    write[write]
    gates[gates]
    write --> gates
    gates -->|fail under max| write
  end
  loopB -->|pass| out[output]
```

PROHIBITED (ambiguous membership):
```mermaid
flowchart TD
  draft --> loopA[Loop A]
  loopA --> middle[middle]
  middle --> loopB[Loop B]
```

---

## Agent procedure

1. **Detect**: File-changing implement/fix, or user asked what you did.
2. **Objective**: Past-tense purpose and success criteria only (blank line after the heading).
3. **Trajectory**: Past-tense action log of what we did (blank line after the heading; blank line before this channel).
4. **Outcome**: One past-tense line stating what landed (same spacing).
5. **Explanation**: How it fits now; `ON` for when, `IF`/`ELSE` for branches, `IS` for facts, `DO` for non-branch actions; add or swap in a small diagram when the flow is clearer that way; cut anything that does not help scanning. Code jumps follow rule `always-rules-01-human-interaction` (one-line Cursor citation, diagram in chat, no function dump).
6. **If diagram has loops**: Subgraphs + in-loop retry; once-only steps outside.
7. **Proposal**: Optional unfinished follow-up (same spacing).
8. **One authorship bullet**: Only if confusable.
9. **Optional paths**: Last, short.
10. **Worktree brief write**: IF this turn changed project files, MUST Read skill
    `worktree-brief` and complete the write gate after the explain draft is ready.
    Write `$(git rev-parse --git-dir)/worktree-brief.md` before sending the
    user-facing reply. Applies to the short two-to-three sentence explain path too.
    MUST NOT paste the brief intent into explain channels.
11. **Stop**: No essay. End on the outcome. Ask a question only when it passes the question gate in rule `always-rules-01-human-interaction`; never ask permission for a reversible step that continues the work, such as watching checks or running tests.

---

## Pre-completion checklist

- [ ] **This turn only:** Channels are for this implement/fix reply or an explicit "what changed" ask
      Method: Confirm this turn changed files, or the user asked what changed / how it was built
      Pass: Not a follow-up Q&A or a later "y" to commit wearing `Objective` / `Trajectory`
      Fail: STOP, drop channels; ordinary sentences per human-interaction
- [ ] **Objective first (past tense):** Purpose and success criteria appear before trajectory, written in past tense
      Method: Confirm the first labeled channel is `Objective` and skim every verb
      Pass: Cold reader knows why the work existed before reading history; no present/imperative objective
      Fail: STOP, add or move purpose into past-tense `Objective`
- [ ] **Channel spacing:** Blank line after each channel heading; blank line between channels
      Method: Scan for `Objective` / `Trajectory` / `Outcome` / `Explanation` / `Proposal`
      Pass: Heading, blank line, body; blank line before the next heading
      Fail: STOP, insert the missing blank lines
- [ ] **Visual-first:** Objective + trajectory + numbered explanation steps (diagram optional); not a prose wall
      Method: Count long paragraphs in the explain
      Pass: At most one short objective and one short outcome; body is steps and/or one small diagram
      Fail: STOP, convert to numbered steps (and/or tiny diagram)
- [ ] **ASCII flow comments:** If Explanation includes a fenced `text` flow, fail branches use `!!N`
      Method: Scan the fence for `x--` / fail / skip; confirm `!!1` blocks, `⬇️` not `v`, no `|  +--` double spine, and comments under unmarked nodes
      Pass: No `;` gloss; every fail branch has title, when, and cost; Key names the numbers
      Fail: STOP, apply always-rules-01 flow-sketch comments, then send
- [ ] **Enough:** Cold reader gets why it mattered, what changed, and how it fits
      Method: Skim-only test (~5 seconds)
      Pass: All three clear
      Fail: STOP, add the missing beat as a step
- [ ] **Not a file dump:** Behavior verbs present
      Method: Read steps
      Pass: System behavior first
      Fail: STOP, rewrite
- [ ] **Concrete steps:** No packed vague lines; each step is one clear action/decision
      Method: Teammate test on each step
      Pass: Action is obvious without decoding jargon
      Fail: STOP, split or reword
- [ ] **ON vs IF vs IS vs DO:** Moments use `ON`; only real branches use `IF`/`ELSE`; facts use `IS`; non-branch actions use `DO`
      Method: Skim for bare verbs and for arrow chains that pack “if missing” into a statement
      Pass: When, branch, fact, and action are obvious
      Fail: STOP, mark `ON`, `IF`, `IS`, or `DO`
- [ ] **No `/` as AND:** Noun lists use `and` or commas, not slash joins that read as OR
      Method: Grep steps for ` / `
      Pass: Bundle membership is unambiguous
      Fail: STOP, reword
- [ ] **Loop diagram clarity:** If the diagram names loops, each has a subgraph + retry edge; once-only steps sit outside
      Method: Inspect mermaid for subgraphs and feedback arrows
      Pass: Membership of each node is obvious
      Fail: STOP, redraw
- [ ] **No icon template / no fluff**
      Method: Scan
      Pass: Clean and short
      Fail: STOP, cut
- [ ] **Past-tense trajectory:** Every `Trajectory` action uses past tense and is completed action-log only
      Method: Read each trajectory verb; confirm no purpose, outcome, or behavior claims
      Pass: No imperative, present-behavior, purpose, or future commitments in `Trajectory`
      Fail: STOP, move unfinished items to `Proposal`; move purpose to `Objective` and landed result to `Outcome`
- [ ] **Past-tense outcome:** `Outcome` states what landed in past tense
      Method: Read the outcome verb
      Pass: Past-tense landed result; not present “is different now” or unfinished follow-up
      Fail: STOP, rewrite `Outcome` in past tense or move unfinished work to `Proposal`
- [ ] **Worktree brief:** Implement or fix turn ran `worktree-brief` write when HEAD is not default
      Method: Write gate; file at `$(git rev-parse --git-dir)/worktree-brief.md` or reported write failure after explain
      Pass: Intent from Objective plus Outcome (or short explain), not Trajectory paste
      Fail: STOP, write or report failure before send