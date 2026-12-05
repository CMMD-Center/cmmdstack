---
name: improve-codebase-architecture
description: "Find the places where the code is hardest to change and test, prove each one with git history and a traced request, and propose how to make those modules deep. In a CMMD repo it reviews Sidekick, Sidekick chat, connectors and Brain first. Use for /improve-codebase-architecture, 'review the architecture', 'where is the code fighting us', or before a refactor you can't yet aim."
---

# Improve codebase architecture

On Codex, read the [platform mapping](../cmmd-mode/references/codex-tools.md), including its per-skill notes, before following this skill.

On GitHub Copilot, read the [platform mapping](../cmmd-mode/references/copilot-tools.md), including its per-skill notes, before following this skill.

On Muse, read the [platform mapping](../cmmd-mode/references/muse-tools.md), including its per-skill notes, before following this skill.

Find where the code costs the most to change, and propose how to make those modules **deep**: more behavior behind a smaller interface, tested through that interface. The output is a short ranked list of candidates, each backed by evidence, in one HTML report. Then the user picks one and you settle its design with them.

An architecture review that only sounds right is worthless. Every candidate must carry numbers from git, a real `file:line` for each hop, and a deletion test result. A candidate you can't back with evidence doesn't go in the report.

Use the words in [`references/vocabulary.md`](references/vocabulary.md) exactly: module, interface, implementation, depth, deep, shallow, seam, adapter, leverage, locality. Use the repo's `CONTEXT.md` for domain words. Say "the Brain ingestion module", not "BrainIngestService" and not "the Brain service".

## Start

Open a todolist with one entry per step.

1. Sync
2. Read the record
3. Core review
4. Wider review
5. Rank
6. Report
7. Pick and settle

## 1. Sync

Review the code as it is on the remote default branch (usually `main`), never the user's checkout. A local CMMD clone can sit weeks behind, and a review of it proposes fixes for code that no longer exists.

```sh
git fetch --prune origin || { echo "fetch failed"; exit 1; }
git remote set-head origin --auto >/dev/null || { echo "could not read the remote default branch"; exit 1; }
REF=$(git symbolic-ref --short refs/remotes/origin/HEAD)
BASE=$(git rev-parse "$REF")
SHA=$(git rev-parse --short "$BASE")
REPO=$(git rev-parse --show-toplevel)
REVIEW=$(mktemp -d "${TMPDIR:-/tmp}/arch-review-$SHA.XXXXXX")
git worktree add --detach "$REVIEW" "$BASE"
```

`$BASE` is the full commit, not the branch, so every later git command reads the same code as `$REVIEW` even if someone fetches meanwhile. `$REF` is the branch name, kept for step 7. Every later step reads from `$REVIEW` and runs its git commands against `$BASE`. Many runtimes start each command in a fresh shell, so write down the five values and set `REF`, `BASE`, `SHA`, `REPO` and `REVIEW` again at the top of every later command, from the values you wrote down (for example `REVIEW=/tmp/arch-review-d157ab99b6.QHaV8j`). Never rerun the `mktemp` line, because it makes a new empty folder. An empty `$BASE` makes the path check report every path as gone. This never touches the user's branch, stash or working tree. Write down `$SHA` and its commit date for the report header.

When the report is written (end of step 6), remove it from the repo, not from inside it: `cd "$REPO" && git worktree remove "$REVIEW"`.

## 2. Read the record

In `$REVIEW`, read `CONTEXT.md` (or `CONTEXT-MAP.md` and the context it names) and the ADRs in `docs/adr/` that touch the areas you will review. An ADR's decision is a constraint, not a candidate. Note each ADR's status: a Proposed ADR shows where the code is heading, but it is not settled yet.

Read the repo's agent rules for anything that says where new code goes, such as a frozen package or a migration direction. Start at `AGENTS.md` and follow what it routes to. In CMMD that is `.agents/INDEX.md` and the surface indexes it names, and `CLAUDE.md` is only a mirror. A candidate that grows code the repo is moving away from goes against the plan.

## 3. Core review

**In a CMMD repo, review the core first, before anything else.** The core is Sidekick, Sidekick chat, connectors and Brain. Most of what a CMMD user does passes through them, so friction there costs the most. [`references/cmmd-core.md`](references/cmmd-core.md) maps where each one lives, the ADRs and rules that bind them, and the commands that refresh the map. Run its path check first. If a listed path is gone, find where it went with the discovery command and use the new path for this run. Edit `cmmd-core.md` itself only when you are working in the cmmdstack repo.

Outside CMMD, the core is whatever the user named. If they named nothing, it is the top 3 directories by churn from step 4's command.

For the core, do all three of these.

1. **Trace one real request.** In CMMD, pick one Sidekick chat turn that reads from Brain and calls a connector. Elsewhere, pick the request the core exists to serve. Follow it from where the user acts to the reply, through every process it really crosses. In CMMD the client calls agentic-api directly, and `server/` appears only where a tool calls back into it. List every module the request passes through, with `file:line` for each hop and what the hop does. Count the hops that only pass data along. The trace turns "bouncing between small modules" into a number.
2. **Run one explorer per core area, in parallel.** Spawn one `Agent` subagent per area in one message, with `subagent_type: "general-purpose"`, `readonly: true` and `run_in_background: true`, each built from [`references/explorer-prompt.md`](references/explorer-prompt.md). Explorers use the `how explorer` model line in `cmmdstack-models.md`, with the default in the **how** skill's Models section. Pick each one's reasoning level per the Subagents section of the **cmmd-mode** skill. Give each explorer `$REVIEW`, `$SHA` and the trace so far.
3. **Check the proof scripts.** List the repo's scripted proofs for each core area (in CMMD, the folders in `.agents/verify/`). A core area with heavy churn and no scripted proof is where testability hurts most. Say so in its candidate.

Read every explorer report yourself and check its key claims against the code. An explorer's mistake reads exactly as confidently as its findings.

## 4. Wider review

After the core, scan the rest. Spend effort where the code changes most, because a deep module pays off on the next change, not on code nobody touches. This counts file changes per directory over 90 days:

```sh
git log "$BASE" --since=90.days --no-renames --name-only --format= \
  | grep / | grep -vE '^(\.|docs/)|(^|/)(tests?|__tests__|migrations|fixtures)(/|$)' \
  | sed 's#/[^/]*$##' | cut -d/ -f1-4 | sort | uniq -c | sort -rn | head -25
```

If the user named an area, take it and skip the churn ranking. If the churn is spread thin with no clear hot spot, widen the window to 180 days.

In each hot area, look for:

- One idea that takes many small modules to understand.
- **Shallow** modules, where the interface is nearly as large as the implementation.
- Pure functions pulled out for testing while the bugs live in how they get called, so there is no **locality**.
- Modules that reach past each other's seam: a caller that reads another module's tables, or knows its internal state.
- Code that has no tests, or can only be tested by mocking past its interface.

Run the **deletion test** on anything that looks shallow. If deleting it would spread its complexity across its callers, it earns its place. If the complexity would simply move one level up, it was a pass-through, and that is the signal you want.

## 5. Rank

Collect each candidate's evidence before you rank it.

| Evidence | How to get it |
|---|---|
| Churn | commits in the last 90 days, from the first command below |
| Fixes | commits in the last 180 days whose subject names a fix, from the second command below, listed |
| Callers | how many call sites reach the module's interface, from a search, with the count |
| Hops | from the trace, for core candidates |
| Deletion test | one line: "concentrates" or "only moves", and where to |
| Proof | the scripted proofs and tests that cover it, or "none" |

```sh
git log "$BASE" --since=90.days --oneline -- <paths> | wc -l
git log "$BASE" --since=180.days --format='%h %s' -- <paths> | grep -iE '\bfix|\bbug|regress'
```

Rank by evidence: fixes and churn first, then hops and callers. Keep 5 candidates at most. Core candidates go first when the evidence is close. Give each one a strength: **Strong** (the evidence is clear and the fix is clear), **Worth exploring** (the evidence is clear but the fix has open questions), or **Speculative** (one weak signal; include it only when it is in the core).

Drop a candidate that an ADR forbids, unless the friction is real enough to reopen the ADR. If you keep one, its card says which ADR it goes against and why it is worth reopening.

Do not propose interfaces yet. A candidate names the modules that would merge or hide, where the seam would sit, and which dependency category from the vocabulary applies. The interface comes in step 7.

## 6. Report

Write one HTML file to the temp directory as `${TMPDIR:-/tmp}/architecture-review-<repo>-<timestamp>.html`, so nothing lands in the repo. Build it from [`references/report.md`](references/report.md) in CMMD's look from the **cmmd-visual-style** skill. Open it (`open` on macOS, `xdg-open` on Linux) and give the user the absolute path. The report describes internal code, so publish it as a page only when the user asks.

The report puts the core first, with the request trace drawn as one diagram, then the ranked candidates, then a top recommendation. Each candidate has a before and after diagram, its evidence row, the problem in one sentence, the change in one sentence, and the wins in terms of locality, leverage and tests.

Remove the review worktree, then ask the user: "Which of these do you want to explore?"

## 7. Pick and settle

When the user picks a candidate, run the **debrief** skill on it. Walk the decisions in order: what the deep module hides, where its seam sits, what sits behind the seam, which dependency category applies, which tests survive, and which old tests get deleted.

Debrief writes to `CONTEXT.md` and `docs/adr/`. Make those writes on a new branch from the remote default branch, created with the **worktree-main-sync** skill's `create-worktree-from-origin-main.sh --base "${REF#origin/}"`, never in the user's current checkout.

- To compare interface shapes, run the **architect** skill with checkpoint. It designs at least two shapes and compares them on depth.
- When a term settles that `CONTEXT.md` doesn't have, add it in the debrief skill's `CONTEXT-FORMAT.md` format. CMMD's glossary has no entries yet for Sidekick, Brain or connector, so the first candidate in the core will likely add them.
- When the user rejects a candidate for a reason a future review would need, offer an ADR: "Want me to record this as an ADR so later reviews don't suggest it again?" Skip it for reasons like "not now".
- When a settled rule can be checked by a machine (a banned import across the new seam, a required entry point), hand it to the **correct** skill so a lint or test enforces it.

Write every reply and the report through **unslop**, with sentence case headings and no em dashes. Before you send, ask what makes it read as AI-written, and fix that.

**Reply:** the reviewed SHA, the report path, the ranked list in one line each, and the question.
