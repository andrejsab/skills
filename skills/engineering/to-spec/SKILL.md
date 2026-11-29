---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

<!-- DDF:BEGIN tracker — re-apply after upstream sync -->
In this organisation, specs and tickets live **in the repo** under `tickets/` as
draft markdown files (untracked until a ticket is agreed and gets a Jira ID).
Jira is created later, by the to-tickets flow, via the Atlassian MCP. Do not
publish to any issue tracker from this skill.
<!-- DDF:END -->

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

<!-- DDF:BEGIN graph-first — re-apply after upstream sync -->
   Exploration goes through the graph first (graph-lookup skill, team-brain):
   blast radius of the area being touched, cross-repo consumers of any interface
   the feature touches, existing implementations to reuse. A feature that
   crosses a repo boundary must say so in the spec — the graph is what tells
   you, before you guess from folder names.
<!-- DDF:END -->

2. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user that these seams match their expectations.

<!-- DDF:BEGIN publish-draft — re-apply after upstream sync -->
3. Write the spec using the template below, then save it as a **draft** in
   `tickets/` (e.g. `tickets/DRAFT-<slug>-spec.md`). Drafts stay untracked until
   the to-tickets flow turns an agreed ticket into a Jira issue. No triage
   labels, no tracker publish from here.
<!-- DDF:END -->

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

<!-- DDF:BEGIN impact-section — re-apply after upstream sync -->
## Impact (blast radius)

From team-brain: the symbols/modules this change touches, their dependents
(depth-1..3), cross-repo consumers (contracts), and which tests cover the
affected surface. State the workspace/freshness the numbers came from. An empty
blast radius must be justified ("leaf module, no external callers per
`blast_radius`"), not assumed.
<!-- DDF:END -->

## Further Notes

Any further notes about the feature.

</spec-template>
