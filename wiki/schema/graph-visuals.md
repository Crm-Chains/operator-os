# Schema — Graph Visuals

Governs the Obsidian graph view: which categories get which colors, how orphans are
marked, and how the palette adapts to *any* vault's node structure. The graph is the
operator's cockpit — it answers "what's doing what, and what needs me right now?" at a
glance.

This file has two zones:
- **Universal zone** (principles, role→hue constant, derivation method) — never changes.
- **Project-palette zone** (entity→role bindings + canonical JSON) — regenerated per
  project by the `graph-palette` skill.

---

## Universal zone

### Principles

1. **Operating-view first.** Colors carry meaning, not decoration. Decide the question
   your graph answers before picking a hue.
2. **Figure-ground gravity.** Anchors pop, mass goes quiet, only live work burns. The
   *largest* cluster must not be the loudest color, or the graph reads as noise.
3. **Intake → digestion as two layers.** Raw incoming sources get a bright color so you
   can watch the brain eat; digested knowledge stays muted underneath.
4. **Orphans glow.** Any node with zero inbound links renders in an alarm color. This
   aligns with the `orphan` tag applied by `wiki-lint` Check 1.
5. **The config can't silently reset.** This file is the canonical spec;
   `.obsidian/graph.json` must match it. `wiki-lint` Check 11 flags drift. **Never click
   "Restore default"** in Obsidian's graph settings — it wipes `colorGroups: []`.

**Small-palette extension rule:** a new strong color is earned only when something becomes
a first-class *role*, not merely a new entity. New entities bind to existing roles.

### Connectivity rule

Every page must earn ≥1 incoming wikilink within one lint cycle of creation. Orphans get
the `orphan` tag auto-applied by `wiki-lint` Check 1 (this file does not duplicate that
check). Exempt: `type: hub` pages, `Hub - ` filename prefix, and vault-root admin files
(`index.md`, `log.md`, `CLAUDE.md`) (update this list if vault-root admin files change).

### Role → hue constant (the invariant)

This table never changes. It is what makes every operator's graph look like the same
family regardless of taxonomy. Decimal RGB = `R<<16 | G<<8 | B` (Obsidian's `graph.json`
storage format). Obsidian gives a page the color of the first group that matches it, so
specific groups come first and `orphan` is always last: it colors only the pages that no
other group claims.

| Visual role | Hue | Hex | Decimal RGB | Job |
|---|---|---|---|---|
| Anchor (gravity) | gold | `#facc15` | `16436245` | the thing everything orbits |
| Operating unit | rose-pink | `#ec4899` | `15485081` | org units you scan to first |
| Mass (recedes) | muted lavender | `#a78bfa` | `10980346` | biggest cluster — must go quiet |
| Tools | sky blue | `#38bdf8` | `3718648` | capabilities built on top |
| Endpoint / connector | deep rose | `#be185d` | `12458077` | external connections |
| Live work (burns) | red | `#ef4444` | `15680580` | in-flight work, HITL blockers |
| Pending (softer live) | salmon | `#fda4af` | `16622767` | not yet in flight |
| Intake stream | bright lime | `#bef264` | `12513892` | raw sources being eaten |
| Digested / learning | slate-blue | `#475569` | `4674921` | muted knowledge background |
| Orphan (always last) | alarm orange | `#f59e0b` | `16096779` | structural gaps |

Not every taxonomy fills every role — unfilled roles simply have no group.

### Derivation method

How to bind *your* vault's entities to the roles above. The `graph-palette` skill
automates this; you can also run it by hand.

1. **Inventory** first-class entities: read the prefixes in `wiki/schema/naming.md` and the
   top-level directories under `wiki/wiki/` (and any project roots).
2. **Classify** each entity into exactly one role. Heuristics:
   - *Mass* = the entity with the most pages (it must recede).
   - *Anchor* = the entity that most other pages reference (the gravity well).
   - *Intake* = raw/source material; *Digested* = concepts/syntheses/meta.
   - *Live* = in-flight work; *Pending* = drafted-but-not-started.
3. **Bind** each entity's query to its role's locked hue. Prefer `file:"Prefix - "`
   (Obsidian strips `.md`, so the prefix substring matches). Use `path:"dir/"` only for
   prefixless directories like `raw/`.
4. **Emit** the `colorGroups` JSON with `orphan` last, and write it to both the
   project-palette zone below and `.obsidian/graph.json`.

### Palette-selection guidance (rare — only for a genuinely new role)

If a project truly needs a tenth+ role, pick a hue that contrasts with all existing groups
on Obsidian's dark theme. Avoid the reserved jobs: alarm orange = orphans, red = live work,
muted slate = digested. Compute the decimal with `parseInt("rrggbb", 16)` (e.g. `parseInt("facc15", 16)` → `16436245`) and add the row
to both the constant table and the JSON in the same change.

### Footgun — "Restore" wipes the palette

Obsidian's **Restore default** button sets `colorGroups: []` and you lose the entire
palette. Do not click it. Recovery: run `graph-palette apply` (re-asserts the canonical
block from this file — see the canonical colorGroups block in the Project-palette zone below — into `.obsidian/graph.json`), then reload the graph (close + reopen
Obsidian, or `Ctrl+G`). To clear a single group, delete it from the Groups panel — never
use Restore.

---

## Project-palette zone

> **Regenerated by `graph-palette derive`.** Edit via the skill, not by hand — Check 11
> diffs `.obsidian/graph.json` against the JSON block here.

### Current bindings — operator-os default

| Role | Entity → Query |
|---|---|
| Anchor | Project → `file:"Project - "` |
| Operating unit | Swarm → `file:"Swarm - "` |
| Mass | Agent → `file:"Agent - "` |
| Tools | Skill → `file:"Skill - "` |
| Endpoint / connector | MCP → `file:"MCP - "` *(forward-compat: paints once MCP pages exist)* |
| Live | Task → `file:"Task - "` |
| Pending | Idea → `file:"Idea - "` |
| Intake stream | Source → `file:"Source - " OR path:"raw/"` |
| Digested | Concept / Synthesis / Meta → `file:"Concept - " OR file:"Synthesis - " OR file:"Meta - "` |
| Orphan | `tag:#orphan` |

### Canonical colorGroups block

This is the exact `.obsidian/graph.json → colorGroups` value. `wiki-lint` Check 11 diffs
against it.

```json
[
  { "query": "file:\"Project - \"", "color": { "a": 1, "rgb": 16436245 } },
  { "query": "file:\"Swarm - \"", "color": { "a": 1, "rgb": 15485081 } },
  { "query": "file:\"Agent - \"", "color": { "a": 1, "rgb": 10980346 } },
  { "query": "file:\"Skill - \"", "color": { "a": 1, "rgb": 3718648 } },
  { "query": "file:\"MCP - \"", "color": { "a": 1, "rgb": 12458077 } },
  { "query": "file:\"Task - \"", "color": { "a": 1, "rgb": 15680580 } },
  { "query": "file:\"Idea - \"", "color": { "a": 1, "rgb": 16622767 } },
  { "query": "file:\"Source - \" OR path:\"raw/\"", "color": { "a": 1, "rgb": 12513892 } },
  { "query": "file:\"Concept - \" OR file:\"Synthesis - \" OR file:\"Meta - \"", "color": { "a": 1, "rgb": 4674921 } },
  { "query": "tag:#orphan", "color": { "a": 1, "rgb": 16096779 } }
]
```

---

## Appendix — Worked example: a different taxonomy

Proof the system adapts. An algo-trading vault shares no entity names with operator-os, yet
uses the **same roles and hues** — only the bindings differ:

| Role | Entity → Query |
|---|---|
| Anchor | Strategy → `file:"Strategy - "` |
| Operating unit | Portfolio → `file:"Portfolio - "` |
| Mass | Indicators + Signals → `file:"Indicator - " OR file:"Signal - "` |
| Tools | Skill → `file:"Skill - "` |
| Endpoint / connector | Broker + DataFeed → `file:"Broker - " OR file:"DataFeed - "` |
| Live | Open Position + Running Backtest → `file:"Position - " OR file:"Backtest - "` |
| Pending | Hypothesis → `file:"Hypothesis - "` |
| Intake stream | raw market data → `path:"raw/"` |
| Digested | Research + Postmortem → `file:"Research - " OR file:"Postmortem - "` |
| Orphan | `tag:#orphan` |

Same gold anchor, same receding lavender mass, same burning-red live work — a foreign
structure painted in the same visual language.
