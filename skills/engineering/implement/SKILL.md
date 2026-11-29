---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

<!-- DDF:BEGIN graph-first — re-apply after upstream sync -->
**Graph first (team-brain).** Before touching any module, use the graph-lookup
skill and establish the **blast radius** of what you're about to change:
`explain_change_impact` / `blast_radius` on the target symbols, `get_callers`
on anything you'll rename or cut, and `contracts` when a changed symbol crosses
a repo boundary (HTTP route, gRPC method, topic, shared type). Record the
neighbours the graph surfaces — they are part of the work, not surprises for
review. If the branch name matches a Jira ID (`DDF-1234`), a feature workspace
may exist: query through it to see sibling repos' branch states.

**Preview before risky edits.** Before a wide rename, symbol move, or deletion,
run `preview_edit` / `simulate_chain` through team-brain and act on what it
reports as missed. `safe_delete_symbol`'s gate is not a substitute for your own
blast-radius check.
<!-- DDF:END -->

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

<!-- DDF:BEGIN ticket-context — re-apply after upstream sync -->
The ticket is the spec: its file lives at `tickets/<JIRA-ID>-*.md` on the branch
(branch name = Jira ID). Deviating from it is a spec change — surface it to the
user, don't silently reinterpret.
<!-- DDF:END -->

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "code-review" to review the work.

Commit your work to the current branch.
