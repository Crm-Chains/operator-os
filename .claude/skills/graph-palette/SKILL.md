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
