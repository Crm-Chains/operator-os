# Spec — Portable, Taxonomy-Adaptive Graph Visuals for operator-os

**Date:** 2026-06-02 (revised 2026-06-04)
**Status:** approved (design phase)
**Repo:** `operator-os` (open-core chassis)

## Problem

When we help someone bootstrap their own agent-harness / operator environment, there is
no portable artifact that transmits *how to design the Obsidian knowledge graph* — the
reasoning behind anchor gravity, intake→digestion layering, orphan visibility, and config
durability.

The reasoning exists only in `ai-agency/wiki/schema/graph-visuals.md`, welded to that
workspace's taxonomy (`path:"agents-library/finance"`, the "172-agent mass," exact
client/swarm names, the `outlier` tag, hardcoded hex). It is a *spec for that vault*, not a
*handoff for someone designing their own*.

`operator-os` — the repo we hand to operators — has `wiki/schema/` files for `frontmatter`,
`governance`, `naming`, `page-types`, and `tags`, but **no graph schema at all**.

**Critically, different projects have entirely different node structures.** An algo-trading
system's vault has entities like `Strategy`, `Backtest`, `Signal`, `Indicator`, `Broker`,
`Position`, `DataFeed` — nothing like the agency's Client/Swarm/Agent structure. A static
palette mapped to one taxonomy paints nothing in another. The chassis must be able to
*derive* a color system from whatever structure exists, while keeping the **visual output
in the same family** as ours.

## Goal

Ship a **principle-based, taxonomy-adaptive** graph system into operator-os that:

1. Teaches the *reasoning* (principles) portable to any operator's entities.
2. Defines a fixed **role→hue constant** — the invariant that makes every operator's graph
   look like the same family regardless of taxonomy.
3. **Adapts to any node structure**: an automated skill scans the actual file/directory
   structure, binds the project's entities to the universal visual roles, and emits the
   palette + `graph.json` — so an algo-trading vault and an agency vault look like cousins
   despite sharing no entity names.
4. Is **enforced**, not advisory — wiki-lint diffs the live `graph.json` against the
   generated canonical block and flags drift.

## Core mechanic: roles carry color, entities bind to roles

The invariant is a fixed set of ~9 **visual roles**, each with a locked hue. What varies
per project is only the **entity→role binding**.

| Visual role | Locked hue | Hex | Decimal RGB | The job it does |
|---|---|---|---|---|
| Anchor (gravity) | bright gold | `#facc15` | `16436245` | the thing everything orbits |
| Operating unit | rose-pink | `#ec4899` | `15485081` | org units you scan to first |
| Mass (recedes) | muted lavender | `#a78bfa` | `10980346` | the biggest cluster — must go quiet |
| Tools | sky blue | `#38bdf8` | `3717112` | capabilities built on top |
| Endpoint / connector | deep rose | `#be185d` | `12458077` | external connections |
| Live work (burns) | red | `#ef4444` | `15680580` | in-flight work, HITL blockers |
| Pending (softer live) | salmon | `#fda4af` | `16622255` | things to consider, not yet in flight |
| Intake stream | bright lime | `#bef264` | `12513892` | raw sources being eaten |
| Digested / learning | slate-blue | `#475569` | `4674921` | the muted knowledge background |
| Orphan (always last) | alarm orange | `#f59e0b` | `16096779` | structural gaps |

Because **role→hue never changes**, two graphs read as the same family. Not every taxonomy
fills every role, and that is fine — unfilled roles simply have no group. Decimal RGB =
`R<<16 | G<<8 | B` (Obsidian's `graph.json` storage format). Groups listed later win the
color, so `orphan` is always last.

## Principles (the portable core)

Five universal reasoning rules, decoupled from any specific color:

1. **Operating-view first.** The graph answers one question at a glance — *"what's doing
   what, and what needs me right now?"* Colors carry meaning, not decoration.
2. **Figure-ground gravity.** Anchors pop, mass goes quiet, only live work burns. The
   *largest* cluster must not be the loudest color or the graph reads as noise.
3. **Intake → digestion as two layers.** Raw incoming sources get a distinct bright color
   so you can watch the brain eat; digested knowledge stays muted underneath.
4. **Orphans glow.** Any node with zero inbound links renders in an alarm color. Aligns to
   the existing `orphan` tag and wiki-lint Check 1.
5. **The config can't silently reset.** One canonical spec; `.obsidian/graph.json` must
   match it; lint flags drift. Never click "Restore default" — it wipes `colorGroups: []`.

Plus the **small-palette extension rule**: a new strong color is earned only when something
becomes a first-class *role*, not merely a new entity. New entities bind to existing roles.

## Decisions (locked during brainstorming)

| Decision | Choice | Rationale |
|---|---|---|
| Home + audience | operator-os schema (open-core) | The actual gap; inherited on clone |
| Abstraction level | Principles + adaptable palette | Working graph day one, then re-skin |
| Adaptivity | Automated derivation skill | Binds any structure's entities to roles; "inherently account for it" |
| Invariant | role→hue table (this spec) | Keeps visual output in the same family across taxonomies |
| Enforcement | Doc + lint wiring (no generator port) | Durability needs enforcement; build-graph.mjs out of scope |
| Structure | Principle-first single doc, two zones | Universal zone (constant) + project-palette zone (generated) |
| Orphan vocabulary | Reuse operator-os's `orphan` tag | No vocabulary fork |
| Query style | `file:"Prefix - "` prefix queries | Matches self-identifying node naming |
| New skill model pin | `sonnet` | Same class as `swarm-scaffolder` — maps structure to fixed role taxonomy |

## Deliverables

### Deliverable 1 — `operator-os/wiki/schema/graph-visuals.md`

Single principle-first document, split into two zones:

**Universal zone (never changes — the constant):**
- The five principles (above)
- The role→hue constant table (above)
- The connectivity rule (≥1 inbound link per lint cycle; cross-references wiki-lint Check 1;
  hubs and vault-root files exempt)
- **The derivation method** (the documented procedure the skill automates):
  1. *Inventory* first-class entities from `naming.md` prefixes and top-level vault
     directories.
  2. *Classify* each entity into one visual role (anchor / operating / mass / tools /
     endpoint / live / pending / intake / digested). The mass role goes to the *largest*
     cluster; the anchor goes to the entity everything else references.
  3. *Bind* each entity's query (`file:"Prefix - "`, or `path:"…"` for prefixless dirs like
     `raw/`) to its role's locked hue.
  4. *Emit* the `colorGroups` JSON, `orphan` last.
- Palette-selection guidance (only when a genuinely new role is justified)
- Footgun: "Restore" wipes the palette + recovery steps

**Project-palette zone (regenerated by the skill per project — the variable):**
- The current entity→role bindings table for *this* vault
- The canonical `colorGroups` JSON block (the diff target for wiki-lint Check 11)

The operator-os default ships this zone populated with the operator-os worked example
(below). Cloning for a different project and running the skill rewrites this zone.

**Two worked examples** (in the universal zone, to prove cross-taxonomy portability):

*Worked example A — operator-os default bindings:*

| Role | Entity → Query |
|---|---|
| Anchor | Project → `file:"Project - "` |
| Operating unit | Swarm → `file:"Swarm - "` |
| Mass | Agent → `file:"Agent - "` |
| Tools | Skill → `file:"Skill - "` |
| Endpoint | MCP → `file:"MCP - "` *(forward-compat)* |
| Live | Task → `file:"Task - "` |
| Pending | Idea → `file:"Idea - "` |
| Intake | Source → `file:"Source - " OR path:"raw/"` |
| Digested | Concept/Synthesis/Meta → `file:"Concept - " OR file:"Synthesis - " OR file:"Meta - "` |
| Orphan | `tag:#orphan` |

*Worked example B — algo-trading vault (same roles, different structure):*

| Role | Entity → Query |
|---|---|
| Anchor | Strategy → `file:"Strategy - "` |
| Operating unit | System/Portfolio → `file:"Portfolio - "` |
| Mass | Indicators + Signals → `file:"Indicator - " OR file:"Signal - "` |
| Tools | Scripts/Skills → `file:"Skill - "` |
| Endpoint | Broker + DataFeed → `file:"Broker - " OR file:"DataFeed - "` |
| Live | open Position + running Backtest → `file:"Position - " OR file:"Backtest - "` |
| Pending | Hypothesis → `file:"Hypothesis - "` |
| Intake | raw market data → `path:"raw/"` |
| Digested | Research/Postmortem → `file:"Research - " OR file:"Postmortem - "` |
| Orphan | `tag:#orphan` |

Same hues, same visual language; only the bindings differ. This is the proof that the
system "inherently accounts for" a different node structure.

### Deliverable 1b — Seed `operator-os/.obsidian/graph.json`

operator-os ships no `.obsidian/` directory, so a fresh clone has no diff target for Check
11 and shows an uncolored graph. Seed a minimal valid `.obsidian/graph.json` whose
`colorGroups` is the operator-os worked-example block, so the vault opens to a live colored
graph. Keep all other graph settings at Obsidian defaults. Confirm `.obsidian/graph.json`
is tracked (add a narrow `.gitignore` exception if needed).

### Deliverable 2 — `operator-os/.claude/skills/graph-palette/SKILL.md` (new skill)

Automates the derivation method. Model pin: **`sonnet`**.

**Mode `derive` (default):**
1. Scan the vault: collect `naming.md` prefixes + top-level directories under `wiki/wiki/`
   and any project roots; count nodes per candidate entity to identify the "mass."
2. Propose an entity→role binding using the derivation method, with a confidence note per
   binding (anchor/mass inference is the judgment-heavy part).
3. **HITL** — present the proposed bindings table for operator approval/adjustment before
   writing anything (operators know their own anchor better than a heuristic does).
4. On approval, write: the project-palette zone of `graph-visuals.md` (bindings table +
   canonical JSON) **and** `.obsidian/graph.json → colorGroups`, in lockstep.

**Mode `apply`:** re-assert the canonical block from `graph-visuals.md` into `graph.json`
(recovery after a Restore-button wipe) without re-deriving.

The role→hue constant in `graph-visuals.md` is the skill's source of truth — the skill
never invents hues, only binds entities to existing roles. Register the skill in
`docs/conventions/skill-model-pins.md` (catalog row, sonnet) in the same change.

### Deliverable 3 — wiki-lint wiring (`.claude/skills/wiki-lint/SKILL.md`)

Add to the existing Checks 1–10:
- **Check 11 — Graph Visuals Drift.** Parse `.obsidian/graph.json`, diff `colorGroups`
  against the canonical block in `graph-visuals.md`; report missing/reordered/extra.
  Report-only. If `graph.json` is absent, report "run `graph-palette apply`" rather than
  error.
- **Check 11a — Palette Coverage.** Any prefix in `naming.md` with no color group is
  flagged (suggests running `graph-palette derive`). Keeps palette and naming in lockstep.

Add `graph-visuals.md` to the "Before You Start" reads; update the Auto-fix/Report table and
Output Format. Cross-reference existing Check 1 for orphans — do not duplicate.

### Deliverable 4 — Gateway + convention wiring

- Add `graph-visuals.md` and the `graph-palette` skill to `wiki/CLAUDE.md`'s schema-dispatch
  table; add `graph-visuals.md` to the LINT read list.
- Add the `graph-palette` row to `docs/conventions/skill-model-pins.md` (covered in
  Deliverable 2, listed here for completeness).

## Scope Guards (YAGNI)

- **No `build-graph.mjs` port.** Doc + lint + derivation skill only; no standalone HTML
  renderer. Doc may note it as a future extension.
- **No `outlier` tag.** Reuse `orphan`.
- **No path queries** except `path:"raw/"` (prefixless raw sources).
- **No new tags** in `tags.md` — `orphan` already exists.
- **No backport to ai-agency** in this deliverable. ai-agency keeps its static, hand-tuned
  `graph-visuals.md`; adopting the skill there is a separate follow-on.
- **Algo-trading vault is illustrative only** — a worked example in the doc, not a wired
  target.

## Success Criteria

1. A new operator cloning operator-os opens the vault to a meaningful colored graph
   (seeded `graph.json`) and finds `graph-visuals.md` explaining why each color does its job.
2. Running `graph-palette derive` on a **different** structure (e.g. the algo-trading
   taxonomy) produces a palette that paints that vault's real entities while looking like
   the same visual family as operator-os's.
3. The five principles + role→hue constant are stated portably enough that an operator can
   re-derive their own bindings by hand if they never run the skill.
4. `/wiki-lint` reports graph drift (Check 11) and palette-coverage gaps (Check 11a).
5. No ai-agency-specific names, paths, or vocabulary leak into the open-core doc.

## Open Questions

None — scope, structure, abstraction, adaptivity mechanism, and enforcement resolved during
brainstorming.
