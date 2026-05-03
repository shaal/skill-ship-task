---
name: ship-task
description: >-
  Complete the next task end-to-end with a confidence gate before shipping.
  Runs four phases in strict order: (1) complete the next task from a doc or
  beads backlog, (2) self-report confidence 0-100% and iterate until ≥95%,
  optionally escalating to an external Grok second opinion (user relays the
  prompt + response) when confidence stalls, (3) update any documentation
  learned this session, (4) commit. Use when the user says "ship the next
  task", "/ship-task", "finish the next one", or asks to run their standard
  completion workflow.
---

# Ship Task

End-to-end workflow for completing a task with a quality gate before commit. The user invokes this deliberately — follow the phases in order, do not skip, do not reorder.

## Core principle

**The confidence gate is the whole point.** Do not let "this is a small change" collapse Phase 2 into a single self-congratulatory sentence. An honest 78% that leads to fixing three gaps is the value this skill delivers.

---

## Phase 1 — Complete the next task

Identify the task source. Ask the user if ambiguous:

- **Task document** — a markdown/spec file the user has referenced or has open
- **Beads backlog** — if the project uses beads (`br` / `beads_rust`), run `br ready` to see ready tasks, then `br show <id>` for details

If neither is obvious, ask: *"Which task should I work on — something from a doc, or the next ready item in beads?"*

Once the task is identified:
- Restate the task in one sentence so the user can confirm you've understood it
- Complete the work using your normal engineering discipline (read before editing, test where practical, follow existing patterns)
- Do **not** move to Phase 2 until you believe the task is functionally done

---

## Phase 2 — Confidence check (loop until ≥95%)

State your confidence explicitly, in this format:

> **Confidence: N%**
>
> What's driving this number:
> - [specific gap, risk, or uncertainty]
> - [specific gap, risk, or uncertainty]
>
> What I verified:
> - [what you actually tested / checked]

Honest numbers only. Calibration guide:

| Range | What it means |
|-------|---------------|
| 95–100% | Tested the change, edge cases considered, no known gaps |
| 80–94% | Works for the happy path, but untested branches or unclear requirements remain |
| 60–79% | Significant unknowns — likely missing test coverage or a skipped edge case |
| <60% | Don't report this — go fix the obvious gaps first, then re-assess |

**If below 95%:** Address the specific gaps you listed. Do not hand-wave. Then re-state confidence. Repeat until ≥95%.

### Optional escalation — Grok second opinion

If confidence stalls (e.g., you've iterated once or twice and can't honestly cross 95%) and the remaining gaps are the *kind* that benefit from an outside perspective, you may ask the user to relay a query to Grok.

**When to escalate to Grok (all should apply):**
- Confidence is stuck below 95% *not* because of missing tests or obvious gaps you can fix yourself, but because of genuine uncertainty about correctness, design, or edge cases
- The question is one another model could meaningfully weigh in on — e.g., "is this algorithm correct?", "is this API design sensible?", "am I missing a failure mode?", "is this migration safe under concurrent writes?"
- You have a **specific** question, not a vague "review this"

**When NOT to escalate:**
- You just need to write more tests or read more code — do that yourself
- The task is small or low-stakes — the paste-in/paste-out cost isn't worth it
- You've already consulted Grok once this session and incorporated the feedback — don't loop

**How to escalate:**

Tell the user: *"I'd like a second opinion from Grok on [specific concern]. Here's the prompt to paste — let me know what Grok says."*

Then output the prompt inside a fenced code block, formatted so the user can copy it verbatim:

````
```
I'm reviewing code written by another AI assistant and want an independent second opinion on a specific concern.

**Goal of the change:** <one-sentence description of what the task is trying to accomplish>

**What was built:** <concise summary — key functions, data flow, or decisions>

**Specific concern I want you to evaluate:** <the exact question — e.g., "Is the locking strategy in `acquire_lease()` safe under concurrent callers on the same key?">

**Relevant code:**
```<language>
<only the snippets directly relevant to the concern — trim aggressively>
```

**What I've already considered:** <the reasoning you've already done, so Grok doesn't re-tread it>

Please give me: (1) your verdict on the specific concern, (2) any failure modes or edge cases I haven't listed, (3) anything you'd change and why. Be direct — I want disagreement, not validation.
```
````

**After the user pastes Grok's response:**

1. Read it critically. Grok is fallible — don't capitulate to authority. For each point Grok raises:
   - If it identifies a real gap or failure mode → address it in the code, then note the fix
   - If it's misguided or based on a misreading → state your counter-argument explicitly (e.g., "Grok suggested X, but that doesn't apply here because Y — keeping the current approach")
2. Briefly tell the user what you incorporated vs. what you pushed back on, and why
3. Re-state confidence with the new information

If a second Grok round is genuinely needed, it's allowed — but if you're about to escalate a third time, stop and ask the user whether the requirement itself needs clarification instead.

---

**Do not proceed to Phase 3 until confidence is ≥95% and the user has seen the final number.**

If you can't credibly get to 95% (e.g., the requirement is genuinely ambiguous, or the test environment is unavailable), stop and tell the user exactly why — don't inflate the number to clear the gate.

---

## Phase 3 — Update documentation

Review what was learned or changed this session and update anything that's now stale or incomplete. Candidates:

- **README.md** — if user-facing behavior, setup, or commands changed
- **CLAUDE.md / AGENTS.md** — if conventions, gotchas, or workflows were clarified. Edit the *narrowest* file that covers the change (per-service / per-package over the repo root); only touch the root file if the lesson is genuinely cross-cutting policy. Nested CLAUDE.md/AGENTS.md auto-load when work touches their subtree, so root edits about service-specific details just rot.
- **Inline comments** — only where logic is non-obvious (do not add comments to self-evident code)
- **Beads task notes** — if using beads, `br update <id>` to reflect outcome/decisions
- **Spec or design doc** — if the task referenced one and the implementation diverged

**Rule:** only update docs where something genuinely changed or a non-obvious lesson was learned. Do not create new docs unless clearly warranted. No speculative documentation.

Briefly tell the user what you updated (or "nothing needed updating, because...").

---

## Phase 4 — Commit

Invoke the `/commit` skill (or the project's equivalent commit workflow). Let that skill handle staging, message format, and hook handling — do not reimplement it here.

If the project doesn't have a `/commit` skill configured, fall back to:
- `git status` and `git diff` to review
- Stage specific files (not `-A` / `.`)
- Write a concise message focused on the *why*
- Create the commit
- Verify with `git status`

Do **not** push unless the user explicitly asks.

---

## Anti-patterns to avoid

- Reporting "99% confident" on the first attempt for a non-trivial change — that's a tell that you didn't actually introspect
- Skipping Phase 2 because "the change is small" — small changes are where confidence checks catch the silly mistakes
- Updating docs in Phase 3 that weren't affected by this session — keep the diff tight
- Running Phase 4 before the user has acknowledged the confidence number
