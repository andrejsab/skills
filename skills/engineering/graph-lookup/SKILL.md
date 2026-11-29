---
name: graph-lookup
description: "Query the team-brain code knowledge graph (Gortex MCP) as the primary source of codebase knowledge: symbol lookup, callers/usages, blast radius, cross-repo contracts, test targets, refactor preview. Use before grep/file-reading whenever the question is structural (who calls X, what breaks if I change Y, which repo consumes this API)."
---

# Graph Lookup

**team-brain is the primary source of codebase knowledge.** It is a central code
knowledge graph (Gortex) indexing **all company repos** into one cross-repo
workspace: symbols, call edges, imports, cross-repo contracts (HTTP / gRPC /
GraphQL / Kafka / env vars), blast radius. It answers from the whole estate,
including repos that are not open in your editor.

Query it through the MCP server named **`team-brain`**. Exact tool names come
from the server's tool list; the map below names the canonical ones.

## The rule

1. **Graph first.** For any structural question, query team-brain before grepping
   or reading files.
2. **Then read what it cites.** Graph results carry file paths and symbols —
   open those to confirm details. The graph points; files confirm.
3. **Graph absence = unknown, not absent.** A symbol missing from the graph may
   mean the repo is unindexed or the indexer is stale — never conclude "no
   callers exist". Say which it is when it matters.
4. **Grep fallback is allowed, but visible.** When you fall back to grep/ripgrep
   (graph down, stale, or a literal-text question), say so in your answer:
   _"graph unavailable/stale — searched text instead, cross-repo callers not
   checked."_ A silent grep answer to a cross-repo question is the failure mode
   this skill exists to prevent.

## Question → tool map

**A starter routing table, not an exhaustive list.** The server publishes its
live tool surface at runtime (the compact preset is ~21 tools; the full surface
is far larger — `analyze` alone dispatches ~59 kinds: dead code, cycles, SAST,
race writes, health score, clusters, routes, env-var users, SQL call sites, and
more). When a question doesn't fit the map, browse the tool list for a better
match rather than forcing a mapped tool or falling back to grep.

| Question | Tool (via team-brain) |
|---|---|
| Where is X defined? | `search_symbols` / `find_declaration` |
| Who calls X? | `get_callers`, `find_usages` (per-usage context: param/call/field) |
| What does X call? | `get_callees` / `get_call_chain` |
| What breaks if I change/remove X? (**blast radius**) | `explain_change_impact`, `blast_radius`, `safe_to_change` |
| Who implements this interface? | `find_implementations` |
| Which repo consumes this API / topic / route? (**cross-repo**) | `contracts` (provider/consumer matching), `analyze kind=cross_repo` |
| Which tests cover X? | `get_test_targets` |
| Will this rename/cut miss anything? | `preview_edit`, `simulate_chain` **before** applying risky edits |
| Give me a working set for task T | `smart_context` / `context_closure` (token-budgeted) |
| Is the graph healthy / fresh? | `graph_stats`, health resource |

## Scoping & branch state

The central graph indexes **main** (the canonical clones). Your local feature
branch — and anything you haven't pushed — is **not in the graph**. Every
graph answer is therefore relative to some branch state, and you must know
which one you're querying:

1. **Feature workspace exists** (slug = Jira ID, e.g. `DDF-1234`): a set of
   worktree instances — one per involved repo, each checked out on its
   `DDF-1234` branch — tracked into their own workspace. Scope every query for
   this feature to it (`workspace: DDF-1234`): blast radius and contracts then
   match the **siblings' new implementations**, not stale main. This is what
   makes cross-repo review meaningful before anything is merged.
2. **No feature workspace**: you get main-relative answers. That is still
   useful — but label it. "3 consumers on main; sibling branch state not
   indexed" is honest; a bare "3 consumers" during a cross-repo feature is
   misleading.

**Detecting a workspace:** the branch name is the Jira ID — try the scope, or
list workspaces (`workspace list` / the health+stats surfaces). Unknown scope
→ fall back to main and say so.

**Who creates it:** normally the CI feature-workspace job on first push of a
`DDF-*` branch (M3). Until CI provisioning exists, it is created on the
contextbox by an operator: `git worktree add` per involved repo on the ticket
branch + `gortex track <path> --as-worktree` into workspace `<JIRA-ID>`
(exact flags: `docs/multi-repo.md` in the Gortex repo). Teardown after merge.

**Uncommitted local work** never reaches the graph — CI covers candidate
states via **overlays** (shadow graphs of MR files, commit-accurate). From
your editor, don't try to fake it: query main/feature-workspace and treat your
own diff as the delta on top.

Other scoping knobs:

- Reach questions default to the whole workspace — cross-repo callers surface
  automatically.
- Scope down with `repo:` / `project:` params for a one-repo view.
- `ref:` query tags exist (per-reference-tag indexing) — experimental; don't
  build workflow assumptions on it yet.

## Honesty contract

Every graph-derived claim you state should carry: **which tool**, **which
workspace/scope**, and **freshness** if the answer is load-bearing (the graph
tracks main branches on a pull loop; a just-pushed commit may not be indexed —
for candidate-state accuracy, CI uses overlays). When the graph and the files
disagree, trust the files and report the discrepancy — that is a graph-health
finding, not noise.
