---
name: to-tickets
description: Split a plan too big for one agent into self-contained tracer-bullet tickets, one per fresh agent, each declaring its blocking edges, written as one local Markdown file per ticket under .scratch/<feature-slug>/issues/.
argument-hint: "[path to the plan]"
disable-model-invocation: true
---

# To Tickets

Break a plan into a set of **tickets**: tracer-bullet vertical slices, each **self-contained** for a fresh agent that starts with the ticket and none of this conversation, each declaring the tickets that **block** it.

## Process

### 1. Gather context

The plan is one of two things:

- **A file**: the path the user passes as an argument, or a plan file this conversation wrote or named. Read it in full.
- **The conversation**: with no plan file, the plan is what you and the user settled here.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's own vocabulary, and respect the decisions the plan settled.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Each slice is self-contained: it carries every plan decision its agent needs
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

Tickets with no edge between them run at the same time in separate agents. Where two such tickets would edit the same code, add an edge between them so they run in turn.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?
- Every decision the plan leaves open that a ticket depends on, each with your recommended answer: the ticket's agent will have nobody to ask.

Iterate until the user approves the breakdown.

### 5. Write the tickets to local files

Write one file per approved ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`.

- Number the files from `01` in dependency order: blockers first.
- One ticket per file. Never put more than one ticket in a file.
- Use the ticket file template below. Fill each `<...>`; copy every other line word for word, since the ticket's agent follows it.

Do NOT close or modify any parent issue or source document.

<ticket-file-template>

# <NN>: <Ticket title>

**Blocked by:** <the number and title of each ticket that gates this one, or "None (can start immediately)">

**Status:** ready-for-agent

Before you start, read the `Delivered` line of every ticket that blocks this one.

## Context

<The plan decisions and background this ticket depends on, written for a reader who never saw the plan. Where the plan is a file in the repository, name its path and write out only what this ticket needs beyond it.>

## What to build

<The end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.>

## Acceptance criteria

- [ ] <Criterion, with how to check it: a command, a test, a thing to click>
- [ ] <Criterion, with how to check it>

When every criterion holds: tick the criteria, set Status to `done`, and add a `**Delivered:**` line under Status naming what later tickets build on (the names you introduced, the gotchas you found).

</ticket-file-template>

Avoid specific code file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

### 6. Hand over the frontier

The **frontier** is every ticket whose blockers are all `done`. Tell the user which tickets are on it now, and that each goes to its own fresh agent with the prompt `Solve the ticket at <path>`. The frontier grows as tickets finish.
