# Portable, Taxonomy-Adaptive Graph Visuals — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a principle-based, taxonomy-adaptive graph color system into operator-os so any operator's vault — whatever its node structure — gets a same-family colored knowledge graph, derived automatically and enforced by lint.

**Architecture:** A fixed **role→hue constant** is the invariant (9 roles, locked hues). Per project, entities are *bound* to roles. `wiki/schema/graph-visuals.md` holds the universal zone (principles + constant + derivation method) plus a regenerated project-palette zone. A new `graph-palette` skill scans the vault's file structure, proposes entity→role bindings (HITL), and writes `graph-visuals.md` + `.obsidian/graph.json` in lockstep. `wiki-lint` gains Check 11 (drift) and 11a (coverage).

**Tech Stack:** Markdown (schema docs, SKILL.md), JSON (`.obsidian/graph.json`), Node.js (verification one-liners only — no build tooling added).

**Spec:** [docs/superpowers/specs/2026-06-02-portable-graph-visuals-schema-design.md](../specs/2026-06-02-portable-graph-visuals-schema-design.md)

**Working directory:** All paths are relative to the operator-os repository root (a separate git repo from ai-agency). Run every git command from there. This repo has a `secret-scan` pre-commit hook — let it run, never bypass.

---

## File Structure

| File | Status | Responsibility |
|---|---|---|
| `wiki/schema/graph-visuals.md` | Create | The graph schema: principles, role→hue constant, derivation method, two worked examples, footgun, project-palette zone |
| `.obsidian/graph.json` | Create | Seeded vault graph config; `colorGroups` = operator-os worked-example palette |
| `.claude/skills/graph-palette/SKILL.md` | Create | The derivation skill (`derive` + `apply` modes) |
| `.claude/skills/wiki-lint/SKILL.md` | Modify | Add Check 11 (graph drift) + Check 11a (palette coverage) |
| `docs/conventions/skill-model-pins.md` | Modify | Register `graph-palette` → sonnet |
| `wiki/CLAUDE.md` | Modify | Dispatch-table rows for graph-visuals + graph-palette |

**The canonical palette (single source of truth for every task below).** Every task that writes colorGroups MUST use exactly these 10 entries in this order. Reuse this block verbatim — do not retype the numbers from memory.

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

Role → hue → hex → decimal reference (used in the doc tables):

| Role | Hue | Hex | Decimal |
|---|---|---|---|
| Anchor | gold | `#facc15` | `16436245` |
| Operating unit | rose-pink | `#ec4899` | `15485081` |
| Mass | muted lavender | `#a78bfa` | `10980346` |
| Tools | sky blue | `#38bdf8` | `3718648` |
| Endpoint | deep rose | `#be185d` | `12458077` |
| Live | red | `#ef4444` | `15680580` |
| Pending | salmon | `#fda4af` | `16622767` |
| Intake | bright lime | `#bef264` | `12513892` |
| Digested | slate-blue | `#475569` | `4674921` |
| Orphan | alarm orange | `#f59e0b` | `16096779` |

---

## Task 1: Verify the canonical palette numbers are internally correct

This is the foundational invariant — every other task copies these decimals. Lock correctness first.

**Files:**
- Create (temporary): `verify-palette.mjs` (deleted at end of task — not committed)

- [ ] **Step 1: Write the verification script**

Create `verify-palette.mjs` at the repo root:

```js
// Asserts each canonical colorGroup's decimal rgb == int(hex). The doc/table
// lead with hex names; graph.json stores the decimal. A mismatch paints the
// wrong color, so this guards the single most error-prone part of the palette.
const expected = [
  ["#facc15", 16436245], ["#ec4899", 15485081], ["#a78bfa", 10980346],
  ["#38bdf8", 3718648],  ["#be185d", 12458077], ["#ef4444", 15680580],
  ["#fda4af", 16622767], ["#bef264", 12513892], ["#475569", 4674921],
  ["#f59e0b", 16096779],
];
let ok = true;
for (const [hex, dec] of expected) {
  const got = parseInt(hex.slice(1), 16);
  if (got !== dec) { ok = false; console.error(`FAIL ${hex}: doc=${dec} computed=${got}`); }
}
console.log(ok ? "PASS: all 10 hex/decimal pairs consistent" : "FAILED");
process.exit(ok ? 0 : 1);
```

- [ ] **Step 2: Run it and confirm PASS**

Run: `node verify-palette.mjs`
Expected: `PASS: all 10 hex/decimal pairs consistent` and exit code 0.

If any line FAILs, stop — the spec's table is wrong; fix the spec before continuing.

- [ ] **Step 3: Delete the temp script (do not commit it)**

Run: `rm verify-palette.mjs`

No commit for this task — it is a gate, not a deliverable.

---

## Task 2: Create `wiki/schema/graph-visuals.md`

The schema document. Universal zone (constant) + project-palette zone (operator-os worked example).

**Files:**
- Create: `wiki/schema/graph-visuals.md`

- [ ] **Step 1: Write the file**

Create `wiki/schema/graph-visuals.md` with exactly this content:

````markdown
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
(`index.md`, `log.md`, `CLAUDE.md`).

### Role → hue constant (the invariant)

This table never changes. It is what makes every operator's graph look like the same
family regardless of taxonomy. Decimal RGB = `R<<16 | G<<8 | B` (Obsidian's `graph.json`
storage format). Groups listed later win the color, so `orphan` is always last.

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
muted slate = digested. Compute the decimal with `parseInt("rrggbb", 16)` and add the row
to both the constant table and the JSON in the same change.

### Footgun — "Restore" wipes the palette

Obsidian's **Restore default** button sets `colorGroups: []` and you lose the entire
palette. Do not click it. Recovery: run `graph-palette apply` (re-asserts the canonical
block from this file into `.obsidian/graph.json`), then reload the graph (close + reopen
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
| Endpoint | MCP → `file:"MCP - "` *(forward-compat: paints once MCP pages exist)* |
| Live | Task → `file:"Task - "` |
| Pending | Idea → `file:"Idea - "` |
| Intake | Source → `file:"Source - " OR path:"raw/"` |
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
| Endpoint | Broker + DataFeed → `file:"Broker - " OR file:"DataFeed - "` |
| Live | open Position + running Backtest → `file:"Position - " OR file:"Backtest - "` |
| Pending | Hypothesis → `file:"Hypothesis - "` |
| Intake | raw market data → `path:"raw/"` |
| Digested | Research + Postmortem → `file:"Research - " OR file:"Postmortem - "` |
| Orphan | `tag:#orphan` |

Same gold anchor, same receding lavender mass, same burning-red live work — a foreign
structure painted in the same visual language.
````

- [ ] **Step 2: Verify the embedded JSON parses and matches the canonical block**

Run (from repo root):
```bash
node -e "const fs=require('fs');const t=fs.readFileSync('wiki/schema/graph-visuals.md','utf8');const blocks=[...t.matchAll(/\x60\x60\x60json\n([\s\S]*?)\n\x60\x60\x60/g)].map(m=>m[1]);if(blocks.length!==1){console.error('expected exactly 1 json block, got',blocks.length);process.exit(1);}const g=JSON.parse(blocks[0]);if(g.length!==10){console.error('expected 10 groups, got',g.length);process.exit(1);}if(g[9].query!=='tag:#orphan'){console.error('orphan must be last');process.exit(1);}console.log('PASS: 1 json block, 10 groups, orphan last');"
```
Expected: `PASS: 1 json block, 10 groups, orphan last`

- [ ] **Step 3: Commit**

```bash
git add wiki/schema/graph-visuals.md
git commit -m "feat(wiki): add taxonomy-adaptive graph-visuals schema"
```

---

## Task 3: Seed `.obsidian/graph.json`

So a fresh clone opens to a live colored graph and Check 11 has a diff target.

**Files:**
- Create: `.obsidian/graph.json`

- [ ] **Step 1: Create the file**

Create `.obsidian/graph.json` with this content (Obsidian defaults for everything except
`colorGroups`, which is the canonical block):

```json
{
  "collapse-filter": true,
  "search": "",
  "showTags": false,
  "showAttachments": false,
  "hideUnresolved": false,
  "showOrphans": true,
  "collapse-color-groups": false,
  "colorGroups": [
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
  ],
  "collapse-display": true,
  "showArrow": false,
  "textFadeMultiplier": 0,
  "nodeSizeMultiplier": 1,
  "lineSizeMultiplier": 1,
  "collapse-forces": true,
  "centerStrength": 0.5,
  "repelStrength": 10,
  "linkStrength": 1,
  "linkDistance": 250,
  "scale": 1,
  "close": false
}
```

- [ ] **Step 2: Verify it parses and its colorGroups equals the schema's canonical block**

Run (from repo root):
```bash
node -e "const fs=require('fs');const j=JSON.parse(fs.readFileSync('.obsidian/graph.json','utf8'));const md=fs.readFileSync('wiki/schema/graph-visuals.md','utf8');const block=JSON.parse([...md.matchAll(/\x60\x60\x60json\n([\s\S]*?)\n\x60\x60\x60/g)][0][1]);if(JSON.stringify(j.colorGroups)!==JSON.stringify(block)){console.error('DRIFT: graph.json colorGroups != schema canonical block');process.exit(1);}console.log('PASS: graph.json matches schema canonical block');"
```
Expected: `PASS: graph.json matches schema canonical block`

- [ ] **Step 3: Confirm the file is tracked (not gitignored)**

Run: `git check-ignore .obsidian/graph.json; echo "exit=$?"`
Expected: `exit=1` (nothing printed — meaning NOT ignored). If it prints the path, add `!.obsidian/graph.json` to `.gitignore` and re-check.

- [ ] **Step 4: Commit**

```bash
git add .obsidian/graph.json
git commit -m "feat(obsidian): seed graph.json with canonical palette"
```

---

## Task 4: Create the `graph-palette` skill

**Files:**
- Create: `.claude/skills/graph-palette/SKILL.md`

- [ ] **Step 1: Write the SKILL.md**

Create `.claude/skills/graph-palette/SKILL.md` with exactly this content:

````markdown
---
name: graph-palette
description: >
  Derives and applies the Obsidian graph color palette for any vault by binding the
  project's own entities to the fixed visual roles defined in wiki/schema/graph-visuals.md.
  Use this skill when setting up the graph for a new operator vault, when the node structure
  changes (new entity prefixes added to naming.md), when wiki-lint Check 11/11a reports
  drift or missing coverage, or to recover the palette after Obsidian's "Restore default"
  button wipes colorGroups. Two modes: "derive" scans the vault structure, proposes
  entity-to-role bindings for operator approval, then writes graph-visuals.md and graph.json;
  "apply" re-asserts the existing canonical block into graph.json without re-deriving.
model: sonnet
argument-hint: "[derive|apply]"
---

# Graph Palette

Binds a vault's entities to the fixed visual roles so its Obsidian graph looks like the
operator-os family regardless of taxonomy. The role→hue constant in
`wiki/schema/graph-visuals.md` is the single source of truth — this skill never invents
hues, it only binds entities to existing roles.

Read `wiki/schema/graph-visuals.md` first — it defines the roles, the constant, and the
derivation method this skill executes.

## Mode: derive (default)

Run when the structure is new or has changed.

1. **Scan the vault structure** (spawn a subagent for the recursive scan — never scan the
   full vault in main context):
   - Read prefixes from `wiki/schema/naming.md`.
   - List top-level directories under `wiki/wiki/` and any project roots.
   - Count pages per candidate entity to find the "mass" (largest cluster).
2. **Propose bindings.** Apply the derivation method from `graph-visuals.md`:
   - Mass → the largest entity. Anchor → the most-referenced entity.
   - Intake → raw/source material. Digested → concepts/syntheses/meta.
   - Live → in-flight work. Pending → drafted-not-started.
   - Leave a role unbound if no entity fits — do not force it.
   Note a confidence level for the anchor and mass picks (these are the judgment calls).
3. **HITL — present the proposed bindings table and STOP for operator approval.** The
   operator knows their anchor better than a heuristic. Do not write any file until they
   approve or adjust. Use this block:

   ```
   ## HITL — Confirm graph palette bindings
   Proposed entity→role bindings for <vault>:
   <table>
   Reply "approve" to write, or edit any row.
   ```
4. **On approval, write both targets in lockstep:**
   - Replace the **Project-palette zone** of `wiki/schema/graph-visuals.md` (bindings table
     + canonical `colorGroups` JSON block). Leave the universal zone untouched.
   - Write the same `colorGroups` array into `.obsidian/graph.json` (preserve all other
     keys; if the file does not exist, create it from the seed template in the spec).
   - Order groups so `tag:#orphan` is always last.
5. **Verify** the two `colorGroups` are byte-identical (parse both, compare). Report
   bindings written and any unbound roles.

## Mode: apply

Run to recover after a "Restore default" wipe, or to force `graph.json` back into agreement
with the schema without re-deriving.

1. Parse the canonical `colorGroups` block from `wiki/schema/graph-visuals.md`
   (project-palette zone).
2. Write it into `.obsidian/graph.json → colorGroups`, preserving all other keys.
3. Report: "applied N color groups; reload the graph (Ctrl+G or reopen Obsidian)."

## Guardrails

- Never invent a hue. If a role genuinely needs adding, that is a `graph-visuals.md` change
  reviewed against the palette-selection guidance — out of scope for this skill.
- Never edit the universal zone of `graph-visuals.md`.
- `derive` never writes without operator approval at the HITL step.
- Decimal RGB is `R<<16 | G<<8 | B`; reuse the constant table's values, do not recompute by
  hand.
````

- [ ] **Step 2: Verify frontmatter validity (name matches folder, model present, third-person description)**

Run (from repo root):
```bash
node -e "const fs=require('fs');const t=fs.readFileSync('.claude/skills/graph-palette/SKILL.md','utf8');const fm=t.split('---')[1];if(!/name:\s*graph-palette/.test(fm)){console.error('name mismatch');process.exit(1);}if(!/model:\s*sonnet/.test(fm)){console.error('missing model pin');process.exit(1);}if(/\bI can help|you can use\b/i.test(fm)){console.error('first-person description');process.exit(1);}console.log('PASS: frontmatter valid (name=graph-palette, model=sonnet, third-person)');"
```
Expected: `PASS: frontmatter valid (name=graph-palette, model=sonnet, third-person)`

- [ ] **Step 3: Verify body length ≤ 500 lines**

Run: `awk 'END{print NR}' .claude/skills/graph-palette/SKILL.md`
Expected: a number ≤ 500.

- [ ] **Step 4: Commit (skill only — model-pin catalog row is Task 5, but they must land together; do NOT push between them)**

```bash
git add .claude/skills/graph-palette/SKILL.md
git commit -m "feat(skill): add graph-palette derivation skill"
```

---

## Task 5: Register the skill in the model-pin catalog

The convention requires the catalog row in the same change-set as the skill (Tasks 4+5 are
one logical change; keep them adjacent and unpushed until both are done).

**Files:**
- Modify: `docs/conventions/skill-model-pins.md`

- [ ] **Step 1: Add the catalog row**

In `docs/conventions/skill-model-pins.md`, in the `## Catalog` table, add this row
immediately after the `swarm-scaffolder` row:

```markdown
| `graph-palette` | sonnet | Judgment-bearing — maps a vault's arbitrary node structure to the fixed visual-role taxonomy and infers anchor/mass; structural errors mis-paint every node, the same risk class as `swarm-scaffolder`. |
```

- [ ] **Step 2: Verify pin and catalog agree**

Run (from repo root):
```bash
node -e "const fs=require('fs');const pin=/model:\s*sonnet/.test(fs.readFileSync('.claude/skills/graph-palette/SKILL.md','utf8'));const cat=/\x60graph-palette\x60\s*\|\s*sonnet/.test(fs.readFileSync('docs/conventions/skill-model-pins.md','utf8'));if(!(pin&&cat)){console.error('pin/catalog mismatch',{pin,cat});process.exit(1);}console.log('PASS: frontmatter pin and catalog row both sonnet');"
```
Expected: `PASS: frontmatter pin and catalog row both sonnet`

- [ ] **Step 3: Commit**

```bash
git add docs/conventions/skill-model-pins.md
git commit -m "docs(pins): register graph-palette skill (sonnet)"
```

---

## Task 6: Add wiki-lint Check 11 and Check 11a

**Files:**
- Modify: `.claude/skills/wiki-lint/SKILL.md`

- [ ] **Step 1: Add the two checks after "### Check 10 — Filename Conventions"**

In `.claude/skills/wiki-lint/SKILL.md`, immediately after the Check 10 block (before
`## Auto-fix vs. Report`), insert:

```markdown
### Check 11 — Graph Visuals Drift

`.obsidian/graph.json → colorGroups` must match the canonical block in
`wiki/schema/graph-visuals.md` (project-palette zone).

**How to check:** parse both. Extract the JSON block under "Canonical colorGroups block"
from `graph-visuals.md`; parse `.obsidian/graph.json` and read its `colorGroups`. Compare
structurally (same entries, same order). Report missing, reordered, or extra groups.

**If `.obsidian/graph.json` is absent:** do not error — report "no graph.json found; run
`graph-palette apply` to generate it."

**Report only** — an operator's intentional customization is their call; the diff just has
to surface. To re-sync, the operator runs `graph-palette apply`.

### Check 11a — Palette Coverage

Every entity prefix in `wiki/schema/naming.md` should map to a color group, so new entities
are never left unpainted.

**How to check:** extract the prefixes from the `naming.md` prefix table; for each, confirm
it appears in some `colorGroups` query in `graph-visuals.md`. Flag any prefix with no
coverage.

**Offer to fix:** suggest running `graph-palette derive` to rebind the structure (it folds
new prefixes into the appropriate role).
```

- [ ] **Step 2: Add graph-visuals.md to the "Before You Start" reads**

In `.claude/skills/wiki-lint/SKILL.md`, in the `## Before You Start` numbered list, add:

```markdown
5. Read `wiki/schema/graph-visuals.md` — canonical palette and the role→hue constant for Checks 11/11a.
```

- [ ] **Step 3: Add both checks to the "Auto-fix vs. Report" table**

In the `## Auto-fix vs. Report` table, after the `#10 Filename conventions` row, add:

```markdown
| #11 Graph visuals drift | Report only — re-sync via `graph-palette apply` |
| #11a Palette coverage | Offer to fix — run `graph-palette derive` |
```

- [ ] **Step 4: Add both checks to the Output Format block**

In the `## Output Format` fenced example, after the "Filename Convention Issues" section,
add:

```markdown
### Graph Visuals Drift (N found)
- `.obsidian/graph.json` — 2 groups reordered vs. canonical block

### Palette Coverage Gaps (N found)
- `naming.md` prefix `Report -` has no color group — run `graph-palette derive`
```

- [ ] **Step 5: Verify all four insertions landed**

Run (from repo root):
```bash
node -e "const t=require('fs').readFileSync('.claude/skills/wiki-lint/SKILL.md','utf8');const need=['### Check 11 — Graph Visuals Drift','### Check 11a — Palette Coverage','graph-palette apply','#11a Palette coverage','Read \x60wiki/schema/graph-visuals.md\x60'];const miss=need.filter(s=>!t.includes(s));if(miss.length){console.error('MISSING:',miss);process.exit(1);}console.log('PASS: all Check 11/11a insertions present');"
```
Expected: `PASS: all Check 11/11a insertions present`

- [ ] **Step 6: Commit**

```bash
git add .claude/skills/wiki-lint/SKILL.md
git commit -m "feat(wiki-lint): add Check 11 graph drift + 11a palette coverage"
```

---

## Task 7: Wire the gateway dispatch table

**Files:**
- Modify: `wiki/CLAUDE.md`

- [ ] **Step 1: Add dispatch-table rows**

In `wiki/CLAUDE.md`, in the `## Dispatch table`, after the `Full vault rebuild` row, add
these two rows:

```markdown
| Graph colors / visual schema | `schema/graph-visuals.md` | — |
| Graph palette derive/apply | `schema/graph-visuals.md` | `/graph-palette` |
```

- [ ] **Step 2: Add graph-visuals to the LINT dispatch line**

In `wiki/CLAUDE.md`, in the `### LINT` section, change the "Schema dispatch" line from:

```markdown
Schema dispatch: `schema/governance.md` + `schema/frontmatter.md`
```

to:

```markdown
Schema dispatch: `schema/governance.md` + `schema/frontmatter.md` + `schema/graph-visuals.md`
```

- [ ] **Step 3: Verify both edits landed**

Run (from repo root):
```bash
node -e "const t=require('fs').readFileSync('wiki/CLAUDE.md','utf8');const need=['Graph colors / visual schema','/graph-palette','governance.md\x60 + \x60schema/frontmatter.md\x60 + \x60schema/graph-visuals.md'];const miss=need.filter(s=>!t.includes(s));if(miss.length){console.error('MISSING:',miss);process.exit(1);}console.log('PASS: gateway rows + LINT dispatch updated');"
```
Expected: `PASS: gateway rows + LINT dispatch updated`

- [ ] **Step 4: Commit**

```bash
git add wiki/CLAUDE.md
git commit -m "docs(wiki): route graph-visuals + graph-palette in gateway"
```

---

## Task 8: End-to-end validation

Confirm the whole system is internally consistent before declaring done.

**Files:** none (read-only validation)

- [ ] **Step 1: Run the full consistency check**

Run (from repo root):
```bash
node -e "
const fs=require('fs');
const md=fs.readFileSync('wiki/schema/graph-visuals.md','utf8');
const block=JSON.parse([...md.matchAll(/\x60\x60\x60json\n([\s\S]*?)\n\x60\x60\x60/g)][0][1]);
const gj=JSON.parse(fs.readFileSync('.obsidian/graph.json','utf8'));
const checks=[];
checks.push(['schema==graph.json', JSON.stringify(block)===JSON.stringify(gj.colorGroups)]);
checks.push(['orphan last', block[block.length-1].query==='tag:#orphan']);
checks.push(['10 groups', block.length===10]);
checks.push(['skill exists', fs.existsSync('.claude/skills/graph-palette/SKILL.md')]);
checks.push(['pin registered', /\x60graph-palette\x60\s*\|\s*sonnet/.test(fs.readFileSync('docs/conventions/skill-model-pins.md','utf8'))]);
checks.push(['lint check11', fs.readFileSync('.claude/skills/wiki-lint/SKILL.md','utf8').includes('### Check 11 — Graph Visuals Drift')]);
checks.push(['gateway routed', fs.readFileSync('wiki/CLAUDE.md','utf8').includes('/graph-palette')]);
let ok=true; for(const [n,p] of checks){ console.log((p?'PASS':'FAIL')+' '+n); if(!p) ok=false; }
process.exit(ok?0:1);
"
```
Expected: seven `PASS` lines and exit code 0.

- [ ] **Step 2: Run secret-scan / repo lint sanity (the pre-commit hook already gates each commit; this is a final sweep)**

Run: `git status --short`
Expected: clean working tree (everything committed across Tasks 2–7).

- [ ] **Step 3: Final confirmation**

Confirm `git log --oneline -7` shows the seven feature commits (Tasks 2,3,4,5,6,7 + this is read-only). No commit needed for Task 8.

---

## Self-Review (completed by plan author)

**Spec coverage:**
- Deliverable 1 (graph-visuals.md universal + project zones, 2 worked examples) → Task 2 ✓
- Deliverable 1b (seed .obsidian/graph.json) → Task 3 ✓
- Deliverable 2 (graph-palette skill, derive+apply, HITL, sonnet) → Tasks 4, 5 ✓
- Deliverable 3 (wiki-lint Check 11 + 11a, reads, tables, output) → Task 6 ✓
- Deliverable 4 (gateway + model-pin wiring) → Tasks 5, 7 ✓
- Role→hue invariant correctness → Task 1 ✓

**Placeholder scan:** no TBD/TODO; every file's full content is inline; every verification
has an exact command + expected output.

**Type/name consistency:** skill name `graph-palette` consistent across SKILL.md frontmatter,
catalog row, gateway row, and lint references. Decimal values consistent across canonical
block, role table, graph.json, and Task 1 verifier (sky=3718648, salmon=16622767). Modes
`derive`/`apply` named identically in skill, lint, and footgun recovery.
````
