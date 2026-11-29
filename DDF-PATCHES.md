# DDF patches — inventory and quarterly sync

This repo is a **curated fork of [mattpocock/skills](https://github.com/mattpocock/skills)**
adapted for the Supervised AI Development Framework (DDF). Two kinds of divergence:

1. **Removed skills** — everything not used by the DDF workflow was deleted
   (ask-matt, grill-with-docs, implement-spec, prototype, research, retro,
   setup-matt-pocock-skills, triage, wayfinder, wizard, the whole `misc/` and
   `in-progress/` trees, and most of `productivity/`). Keep them deleted on sync.
2. **Marked patches** — every edit to an upstream skill is wrapped in:

   ```
   <!-- DDF:BEGIN <id> — re-apply after upstream sync -->
   ...
   <!-- DDF:END -->
   ```

   plus a few **replacements** of upstream lines (tracker references, publish
   step) which the markers also delimit.

## Prerequisites the skills assume

- MCP server **`team-brain`** (Gortex code knowledge graph) registered at user
  level in VS Code / Copilot — see the DDF onboarding one-pager.
- Enterprise **Atlassian MCP** for Jira.
- Conventions: ticket files in `tickets/`, branch name = Jira ID (`DDF-1234`),
  one branch = one ticket.

## Patch inventory

| Skill | Marker id(s) | What it changes |
|---|---|---|
| `engineering/graph-lookup` | (new skill) | team-brain as primary knowledge source; question→tool map; graph-first rule; absence ≠ absent; visible grep fallback |
| `engineering/implement` | `graph-first`, `ticket-context` | blast radius before touching modules; `preview_edit`/`simulate_chain` before risky edits; ticket file = spec |
| `engineering/to-spec` | `tracker`, `graph-first`, `publish-draft`, `impact-section` | drafts go to `tickets/` not a tracker; graph-informed exploration; mandatory Impact section in the spec template |
| `engineering/to-tickets` | `tracker`, `ticket-flow` | full Jira-ID-as-origin flow: draft → agreement → Atlassian MCP create → branch = Jira ID in all `repos:` → file rename+commit; ticket template with front-matter; one-way file→Jira copy |
| `engineering/code-review` | `impact-axis`, `spec-source`, `impact-subagent`, `aggregate-impact` | third axis **Impact** via team-brain; spec source = ticket file in MR; three-heading aggregation |
| `engineering/diagnosing-bugs` | `graph-bounded` | Phase 3 hypotheses bounded by graph neighbourhood; cross-repo edges checked before theorising |
| `engineering/improve-codebase-architecture` | `graph-coupling` | coupling evidence (fan-in/out, clusters, cross-repo edges) feeds exploration and cards |
| `engineering/pr` | `blast-from-graph` | Blast Radius field filled from graph queries, scope-labelled |
| `productivity/grilling` | `graph-facts` | structural fact-finding sub-agents must query team-brain first |

## Quarterly upstream sync

1. `git remote add upstream https://github.com/mattpocock/skills` (once), then
   `git fetch upstream`.
2. Branch `sync/YYYY-QN` from `upstream/main`.
3. Merge `origin/main` (the fork). Conflicts will be exactly the patched
   regions — resolve by taking upstream's body, then **re-applying the DDF
   block** for that marker (the inventory above + `grep -rn "DDF:BEGIN"` is the
   checklist).
4. Re-apply deletions: any skill re-added by upstream that is in the removed
   list stays removed.
5. Update `.claude-plugin/plugin.json` skills list if upstream added/renamed
   skills (keep the DDF additions).
6. `npm ci && npm run check-frontmatter` must pass.
7. Open an MR against the enterprise GitLab fork; review by the skills-fork
   owner; merge. Developers re-install the plugin (auto-update is off by
   design; rollouts are announced).

## Ground rules for editing this fork

- Skill changes go through MR review (CODEOWNERS), never direct pushes.
- New DDF behaviour = new marker block; never edit upstream prose in place —
  future syncs must stay mechanical.
- The review-prompt used by CI (`ci/review-prompt.md` in consuming repos) is
  sourced from `engineering/code-review` — keep the three axes aligned.
