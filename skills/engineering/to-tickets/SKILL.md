---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

<!-- DDF:BEGIN tracker — re-apply after upstream sync -->
In this organisation the tracker is **Jira**, reached through the enterprise
**Atlassian MCP**, and every repo keeps its ticket files under `tickets/`. The
**Jira ID is the origin and the universal join key**: ticket file name = branch
name = feature workspace slug = MR source branch. One branch = one ticket.
There is no ticketless lane: even a hotfix creates the Jira issue first
(seconds via the Atlassian MCP), then branches.
<!-- DDF:END -->

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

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

Iterate until the user approves the breakdown.

### 5. Publish: draft → Jira → branch (the DDF ticket flow)

<!-- DDF:BEGIN ticket-flow — re-apply after upstream sync -->

**Phase A — draft (on main, untracked).** Write one file per approved ticket to
`tickets/DRAFT-<NN>-<slug>.md` in the repo it primarily belongs to, numbered in
dependency order. Cross-repo features produce **one ticket per involved repo**,
each listing the others as `siblings`. Drafts are not committed.

<ticket-template>

```markdown
---
id: DRAFT                # becomes the Jira ID at creation
jira:                    # Jira URL, filled at creation
repos: [user-svc]        # every repo this ticket touches
siblings: []             # ticket IDs in other repos for the same feature
status: draft            # draft | agreed
---
## What to build
<end-to-end behaviour, user's perspective — not a layer-by-layer list>

## Impact (from team-brain)
<blast radius, cross-repo consumers, covering tests — with scope/freshness>

## Acceptance criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by
<blocking ticket IDs, or "None (can start immediately)">
```

</ticket-template>

**Phase B — agreement.** The developer agrees a ticket (`status: agreed`). Only
agreed tickets proceed. One ticket = one unit of work = one branch.

**Phase C — creation (the Jira ID becomes the origin).** For each agreed ticket:

1. Create the Jira issue via the **Atlassian MCP**, with the **full ticket file
   text as the description** (not a link). Record the returned ID (e.g.
   `DDF-1234`) and URL.
2. Create branch **`DDF-1234`** from `main` in **every repo listed in
   `repos:`** (via the local git client or forge tools).
3. Rename the draft to `tickets/DDF-1234-<slug>.md`, fill `id`/`jira`
   front-matter, and commit it **on that branch** (first commit on the branch).

**Source of truth:** the ticket file is the canonical spec, frozen at agreement.
Jira holds a one-way full-text copy (update the Jira description if the file
changes before merge); Jira owns status, assignment, comments. No two-way sync,
ever. Ticket files reach `main` only via merged MRs.

**Sibling awareness:** agents pull sibling tickets from Jira by ID via the
Atlassian MCP on demand — never restate a sibling's content, reference its ID.

**Branch naming:** branch = Jira ID exactly (`DDF-1234`), same name in every
involved repo. CI derives ticket, workspace and siblings from it.
<!-- DDF:END -->

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
