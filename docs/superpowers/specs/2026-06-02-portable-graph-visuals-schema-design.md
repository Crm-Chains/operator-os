# Spec — Portable Graph Visuals Schema for operator-os

**Date:** 2026-06-02
**Status:** approved (design phase)
**Repo:** `operator-os` (open-core chassis)

## Problem

When we help someone bootstrap their own agent-harness / operator environment, there is
no portable artifact that transmits *how to design the Obsidian knowledge graph* — the
reasoning behind anchor gravity, intake→digestion layering, orphan visibility, and config
durability.

The reasoning exists, but only in `ai-agency/wiki/schema/graph-visuals.md`, where it is
welded to that workspace's specific taxonomy (`path:"agents-library/finance"`, the
"172-agent mass," exact client/swarm names, the `outlier` tag, hardcoded hex values). It
is a *spec for that vault*, not a *handoff for someone designing their own*.

`operator-os` — the repo we actually hand to operators — has `wiki/schema/` files for
`frontmatter`, `governance`, `naming`, `page-types`, and `tags`, but **no graph schema at
all**. So a new operator inherits the chassis with no guidance on the graph view, which is
the operator's cockpit.

## Goal

Ship a **principle-based, taxonomy-agnostic** `wiki/schema/graph-visuals.md` into
operator-os that:

1. Teaches the *reasoning* (principles), portable to any operator's own entities.
2. Provides an **adaptable starter palette** mapped to operator-os's own example naming
   schema, so a fresh clone has a working graph day one and can re-skin it.
3. Is **enforced**, not advisory — wiki-lint diffs the live `graph.json` against the
   canonical spec and flags drift (the "config can't silently reset" principle is only
   real if something enforces it).

## Decisions (locked during brainstorming)

| Decision | Choice | Rationale |
|---|---|---|
| Home + audience | operator-os schema (open-core) | This is the actual gap; every operator inherits it on clone |
| Abstraction level | Principles + adaptable starter palette | Working graph day one, then re-skin — matches "principles over prescriptions" |
| Enforcement scope | Doc + lint wiring (no generator port) | Durability principle requires enforcement; build-graph.mjs is out of scope for v1 |
| Structure | Principle-first, single doc, worked example (Approach A) | One file, one lint target; principle then concrete instance of it |
| Orphan vocabulary | Reuse operator-os's existing `orphan` tag | Do not fork vocabulary; ai-agency's `outlier` stays in ai-agency |
| Query style | `file:"Prefix - "` file-prefix queries | Matches operator-os's self-identifying node naming; cleaner than path queries |

## Deliverables

### Deliverable 1 — `operator-os/wiki/schema/graph-visuals.md`

A single principle-first document with these sections:

#### Section: Principles (the portable core)

Five universal reasoning rules, stated decoupled from any specific color, each immediately
illustrated by the starter palette in the next section:

1. **Operating-view first.** The graph answers one question at a glance — *"what's doing
   what, and what needs me right now?"* Colors carry meaning, not decoration. Decide the
   question before picking a hue.
2. **Figure-ground gravity.** Anchors pop, mass goes quiet, only live work burns. The
   *largest* cluster must not be the loudest color. One anchor (brightest), bulk recedes
   (muted), one hot color reserved exclusively for in-flight work.
3. **Intake → digestion as two layers.** Raw incoming sources get a distinct bright color
   so you can watch the brain eat; digested knowledge (concepts, syntheses, meta) stays
   muted underneath. Two layers = a visible metabolism.
4. **Orphans glow.** Any node with zero inbound links renders in an alarm color so
   structural gaps are visible the instant the graph opens. Aligns to the existing
   `orphan` tag and wiki-lint Check 1.
5. **The config can't silently reset.** One canonical spec (this file). `.obsidian/graph.json`
   must match it; lint diffs and flags drift. Never click "Restore default" — it wipes
   `colorGroups: []`.

Plus the **small-palette extension rule**: a new strong color is earned only when
something becomes a first-class operating entity (peer to Project / Swarm / Agent / Skill /
MCP / Task). Everything else falls into the muted "learning brain" default.

#### Section: Connectivity Rule

Every page must earn ≥1 incoming wikilink within one lint cycle of creation. Orphans get
the `orphan` tag auto-applied by lint (Check 1, already exists). Hub pages (`type: hub` or
`Hub - ` prefix) and vault-root admin files are exempt. Cross-reference Check 1 — do not
duplicate it.

#### Section: Starter Palette (the worked example)

A table mapping each principle to operator-os's own naming schema, with each row annotated
by *which principle it embodies* so a re-skinning operator understands each color's job:

| Role (principle embodied) | Query | Starter hue | Hex | Decimal RGB |
|---|---|---|---|---|
| Anchor — Project (gravity) | `file:"Project - "` | bright gold | `#facc15` | `16436245` |
| Operating unit — Swarm | `file:"Swarm - "` | rose-pink | `#ec4899` | `15485081` |
| Mass — Agent (recedes) | `file:"Agent - "` | muted lavender | `#a78bfa` | `10980346` |
| Tools — Skill | `file:"Skill - "` | sky blue | `#38bdf8` | `3717112` |
| Endpoint — MCP *(forward-compat)* | `file:"MCP - "` | deep rose | `#be185d` | `12458077` |
| Live work burns — Task | `file:"Task - "` | red | `#ef4444` | `15680580` |
| Idea (softer live) | `file:"Idea - "` | salmon | `#fda4af` | `16622255` |
| Intake stream — Source (brain eating) | `file:"Source - " OR path:"raw/"` | bright lime | `#bef264` | `12513892` |
| Learning brain (muted default) | `file:"Concept - " OR file:"Synthesis - " OR file:"Meta - "` | slate-blue | `#475569` | `4674921` |
| **Orphan (always last — wins precedence)** | `tag:#orphan` | alarm orange | `#f59e0b` | `16096779` |

Note: Obsidian title-matching strips `.md`, so `file:"Prefix - "` matches the prefix
substring correctly. Groups listed later win the color over earlier ones, so `orphan` is
always last. Decimal RGB = `R<<16 | G<<8 | B` (the format Obsidian stores in `graph.json`).

`MCP - ` paints nothing until an operator generates MCP pages — documented as
forward-compatible, same pattern as ai-agency.

#### Section: Canonical colorGroups Block

The exact JSON that must appear as `.obsidian/graph.json → colorGroups`, matching the
table above row-for-row. This is the structural-diff target for wiki-lint Check 11.

### Deliverable 1b — Seed `operator-os/.obsidian/graph.json`

operator-os currently ships **no `.obsidian/` directory**, so a fresh clone has nothing for
Check 11 to diff against and the operator sees an uncolored graph. To honor the "working
graph day one" decision, seed a minimal valid `.obsidian/graph.json` whose `colorGroups`
**is** the canonical block. The operator opens the vault and the palette is already live.
Keep the rest of the graph config at Obsidian defaults so we are not shipping opinionated
force/zoom settings. Confirm `.obsidian/` is not gitignored in operator-os (add a narrow
exception if it is — we want `graph.json` tracked, even if other `.obsidian/` workspace
files are ignored).

#### Section: Palette Selection Guidance

For the rare case a new strong color is justified: pick a hue that contrasts with all
existing groups on Obsidian's dark theme; avoid the reserved roles (alarm orange =
orphans, red = live work, muted slate = learning brain); compute decimal via `int(hex, 16)`
and add to both the table and the JSON in the same change.

#### Section: Footgun — "Restore" Wipes the Palette

The "Restore default" button sets `colorGroups: []`. Do not click it. Recovery: close
Obsidian, restore the canonical block into `graph.json`, reopen (or `Ctrl+G`).

### Deliverable 2 — wiki-lint wiring (`operator-os/.claude/skills/wiki-lint/SKILL.md`)

Add two checks to the existing lint skill (which currently runs Checks 1–10):

- **Check 11 — Graph Visuals Drift.** Parse `.obsidian/graph.json`, extract `colorGroups`,
  structurally diff against the canonical block in `graph-visuals.md`. Report missing,
  reordered, or extra entries. Report-only (operator decides whether their customization is
  intentional) — but the diff must surface. **If `.obsidian/graph.json` is absent**, do not
  error: report "no graph.json found — copy the canonical block from graph-visuals.md to
  enable the colored graph" (this path matters for operators who deleted or never opened the
  seeded vault).
- **Check 11a — Palette Coverage.** Any prefix in `wiki/schema/naming.md` with no matching
  color group is flagged, keeping the palette and naming schema in lockstep.

Update the "Before You Start" reads to include `wiki/schema/graph-visuals.md`. Update the
Auto-fix vs. Report table and Output Format section with the two new checks. Cross-reference
existing Check 1 for orphan handling rather than duplicating it.

### Deliverable 3 — Gateway wiring (`operator-os/wiki/CLAUDE.md`)

Add a `graph-visuals.md` row to the schema-dispatch table so the new file is discoverable
(e.g. "Graph colors / visual schema → `wiki/schema/graph-visuals.md`"), and add it to the
LINT operation's read list.

## Scope Guards (YAGNI)

- **No `build-graph.mjs` port.** Operator chose doc + lint, not the standalone HTML
  generator. The doc may note it as a possible future extension, but nothing is built.
- **No `outlier` tag.** Reuse operator-os's existing `orphan` vocabulary.
- **No path-based queries** except `path:"raw/"` for the intake stream (raw sources have no
  filename prefix). All entity queries use `file:"Prefix - "`.
- **No new tags** added to `tags.md` — `orphan` already exists there.

## Success Criteria

1. A new operator cloning operator-os opens the vault to a meaningful colored graph
   immediately (seeded `.obsidian/graph.json`), and finds `wiki/schema/graph-visuals.md`
   explaining why each color does what it does.
2. The five principles are stated portably enough that an operator with a *different*
   taxonomy can re-derive their own palette from them.
3. `/wiki-lint` reports graph drift (Check 11) and palette-coverage gaps (Check 11a).
4. No ai-agency-specific names, paths, or vocabulary leak into the open-core doc.

## Open Questions

None — scope, structure, abstraction level, and enforcement all resolved during
brainstorming.
