# Engineering

DDF workflow skills, forked from mattpocock/skills and patched graph-first via
**team-brain** (see [../../DDF-PATCHES.md](../../DDF-PATCHES.md)).

## User-invoked

Reachable only when you type them (`disable-model-invocation: true`).

- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities — with coupling evidence from team-brain — present them as a visual HTML report, then grill through whichever one you pick.
- **[to-spec](./to-spec/SKILL.md)**: Turn the current conversation into a spec with a graph-backed Impact section; drafts land in `tickets/`.
- **[to-tickets](./to-tickets/SKILL.md)**: Break a plan into tracer-bullet tickets; the Jira-ID-as-origin flow (draft → agreement → Atlassian MCP → branch = Jira ID).
- **[implement](./implement/SKILL.md)**: Build the work described by a spec or ticket — blast radius first, `preview_edit` before risky edits, `/tdd` at seams, `/code-review` before committing.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[graph-lookup](./graph-lookup/SKILL.md)**: The team-brain (Gortex) knowledge graph as the primary source of codebase knowledge: question→tool map, graph-first rule, absence ≠ absent, visible grep fallback.
- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop: feedback loop → minimise → hypothesise (bounded by the graph neighbourhood) → instrument → fix → regression-test.
- **[tdd](./tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop.
- **[domain-modeling](./domain-modeling/SKILL.md)**: Build and sharpen the project's domain model, updating `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules.
- **[code-review](./code-review/SKILL.md)**: Three-axis review since a fixed point: **Standards**, **Spec** (ticket file in the MR), and **Impact** (blast radius via team-brain), as parallel sub-agents.
- **[pr](./pr/SKILL.md)**: PR body shape with the Blast Radius field filled from graph queries.
