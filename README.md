# DDF Skills

Enterprise fork of [mattpocock/skills](https://github.com/mattpocock/skills) for
our **Supervised AI Development Framework**: engineering skills patched to use
**team-brain** — our central code knowledge graph (Gortex) — as the primary
source of codebase knowledge, plus a **Jira-ID ticket flow** and a **three-axis
code review**. Only the skills our workflow uses are kept.

```
grilling → to-spec → to-tickets → implement (tdd) → code-review → pr
   │graph       │graph        │Jira flow      │graph+preview   │graph Impact
```

## Prerequisites (once per machine)

**1. team-brain MCP** — VS Code, user scope (Command Palette → *MCP: Add
Server*, or the user `mcp.json`):

```json
{
  "servers": {
    "team-brain": {
      "type": "http",
      "url": "http://<brain-host>:8765/mcp",
      "headers": { "Authorization": "Bearer <shared-token>" }
    }
  }
}
```

Host + token come from the team-brain onboarding one-pager. User-level
registration: the graph is central and cross-repo, so it works in every repo.

**2. Atlassian MCP** — already provided enterprise-wide; the ticket flow uses
it to create/read Jira issues.

**3. Install this plugin** (from the enterprise GitLab copy):

```bash
copilot plugin marketplace add <gitlab-url>/team/agent-skills.git
copilot plugin install ddf-skills@ddf
```

Auto-update is **off** by design: updates roll out by re-install, announced
quarterly after the upstream sync.

## What's new vs upstream

### Graph-first: `graph-lookup`

Every skill that would grep the codebase now queries **team-brain first**:
blast radius before edits, cross-repo consumers before interface changes,
covering tests before claiming safety. Rules: graph first → read what it
cites → *absence = unknown, not absent* → grep fallback only visibly. The
question→tool map in the skill is a starter routing table; the live tool list
is the full surface.

### Ticket flow: the Jira ID is the origin

`to-tickets` drafts tickets as files in `tickets/` (untracked). On agreement:

1. Jira issue created via Atlassian MCP — **full ticket text as description**
2. Branch **`DDF-1234`** created from main in **every involved repo**
3. File renamed `tickets/DDF-1234-<slug>.md`, committed on that branch

Branch = Jira ID = feature-workspace slug = MR source branch. One branch, one
ticket, no ticketless lane. The file is the canonical spec (frozen at
agreement); Jira owns status. One-way file→Jira copy, never two-way sync.

### Branch-scoped queries: working against siblings' branches, not main

The central graph indexes **main**. When you work a cross-repo feature, main is
the wrong reference point — you want the *other repos' feature branches*.
That's what a **feature workspace** is:

```
workspace DDF-1234
├── user-svc    @ branch DDF-1234   (worktree instance)
├── billing-svc @ branch DDF-1234
└── admin-ui    @ branch DDF-1234
```

Querying with `workspace: DDF-1234` makes blast radius and contract checks
match the siblings' **new implementations** — e.g. "who consumes
`user.phone`" answers against billing-svc's *renamed* field on its branch,
not the stale main. This is what makes pre-merge cross-repo review truthful.

How it behaves in practice (the skills do this automatically):

- **Branch name is a Jira ID** → the skill tries the matching workspace scope.
  If it exists, all queries for the feature run through it.
- **No workspace (yet)** → answers come from main and are **labelled**
  "main-relative; sibling branch state not indexed" — never silently.
- **Uncommitted local work** is never in the graph. CI covers candidate states
  with **overlays** (shadow graphs of MR files, commit-accurate); from your
  editor, treat your diff as the delta on top of the queried state.

Who creates the workspace: normally the CI provision job on first push of a
`DDF-*` branch (M3). Until that ships, an operator creates it on the brain
host:

```bash
git worktree add /data/gortex/worktrees/DDF-1234/<repo> DDF-1234   # per involved repo
gortex track /data/gortex/worktrees/DDF-1234/<repo> --as-worktree  # into workspace DDF-1234
```

Teardown after merge. (`ref:` query tags also exist upstream but are
experimental — don't build on them yet.)

### Three-axis code review

`code-review` runs three parallel sub-agents: **Standards** (repo rules + smell
baseline), **Spec** (vs the ticket file in the MR), and **Impact** — blast
radius via team-brain, through the feature workspace when one exists. Axes are
reported separately, never reranked against each other; Impact findings carry
the evidence label (workspace + freshness).

## Skills reference

See [skills/engineering/README.md](skills/engineering/README.md) and
[skills/productivity/README.md](skills/productivity/README.md) — short list
with invocation mode per skill.

## Maintaining this fork

All divergence from upstream is marked (`<!-- DDF:BEGIN/END -->`) and inventoried
in [DDF-PATCHES.md](DDF-PATCHES.md), including the quarterly upstream-sync
procedure. Changes go through MR review; never edit upstream prose in place —
keep syncs mechanical.

## License

MIT, same as upstream. Credits: Matt Pocock's
[skills](https://github.com/mattpocock/skills) — the base of every skill here.
