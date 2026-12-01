# 20261201 Idea: Once Only — find every cubic metre of concrete counted twice where columns, beams, slabs and walls overlap; light it up in 3D with the m³ and ₹ at stake, apply the IS 1200 net-volume rules, and fix it in one click so the IFC, the BOQ and the BBS agree

## Entry 1

```
date-time:   2026-12-01 (scheduled run, UTC)
idea name:   Once Only (overlap finder and net-volume fixer for concrete quantities, in the browser)
potential:   High. Every BOQ, 4D and 5D number for RCC rests on the volume of each element. Where a beam runs into a
             column, a slab sits on a beam or a wall meets a slab, the two solids share space. If both keep their full
             volume, that space is paid for twice. Reasons:
             - The error is silent. Totals look normal; nobody opens the model to look for shared space. It shows up
               later as "the model gives more concrete than the pour record" (see Pour Proof, Steel Ledger) or as a
               tender the client calls padded. Every other check in the bank (Ratio Radar, Number Proof, Measure
               Right, Bid Mirror) takes the element volumes as given; none finds the shared space itself.
               I searched the 176 ideas in this folder (before this one) by keyword (overlap, join, double count): no idea builds the
               overlap check. Checked by search, not by reading every file.
             - It hits more models than Revit-only teams expect. Revit's own joins cut one element by another when
               the user has joined them (and only then); IFC from other tools, from ETABS-derived models and from
               cad2bim's own DXF pipeline (columns floor to floor, beams face to face) carry full solids by design.
               How much a given model overcounts is NOT measured here; the first test measures three real models
               (the share of volume in overlaps, and the effect on the BOQ total) before any figure is quoted.
             - Practical, daily and checkable: one number a modeller, estimator and site engineer all argue about
               ("is that volume gross or net?"), and the answer is a picture.
             - Wow clip for LinkedIn/Instagram: the whole frame fades to glass and every shared joint glows red, a
               counter on top reads "412 m³ counted twice, ₹ 31 lakh", one click and the glow drains out while the
               BOQ total drops live. Ten seconds. (Interest is a guess, not measured.)
             - Time saved (estimate, NOT measured): finding double counting by hand means joining geometry element by
               element in Revit, or comparing against a second take-off. For a mid-size tower that is easily days,
               and it is rarely done. Here it is minutes. The first test times a hand check on one model to compare.
             Market check (2026-12-01, two standard web searches; not exhaustive, so "I did not find one", not "none"):
               - Papers and guides say overlapping compound elements and unjoined structure overstate quantities, and
                 advise a clash check for "missing or duplicated elements" (a 2025 Osaka dissertation, a Sparkel guide,
                 an RICS guide). They give advice, not a tool.
               - BIMvision's free take-offs count the volume of what you select; I found nothing saying it deducts
                 overlaps. Bonsai (BlenderBIM) calculates IFC quantities; its overlap handling I did not confirm.
                 ifcreport.app is a proprietary browser take-off; I did not confirm it deducts overlaps.
               - Clash tools (Navisworks, Solibri, Revizto) are paid and find hard clashes between elements, but a
                 clash list is not a net-volume ledger and does not write the result back. I did not confirm each
                 product's quantity features.
               - I did not find a free browser tool that finds the shared volume, applies a stated deduction rule, and
                 writes net quantities into the IFC. Verify before any "nothing like it" claim.
Extends:     cad2bim's IFC reader and viewer (packages/engine), the BOQ (packages/engine/src/model/boq.ts and the BOQ
             window), the IFC writer, Number Proof (click a number, see its elements), Measure Right (IS 1200
             deductions), Ratio Radar (benchmarks), Pour Proof and Steel Ledger (site reconciliation), Fix Queue (one
             inbox for fixes), Sheet Sync (Excel round trip), the Revit bridge (join geometry through the add-in).
```

### Description

**The pain.**
- A column, the beams meeting it and the slab over it share the same space at every joint. A tall frame has
  thousands of joints.
- The BOQ adds each element's full volume. The overlap is in the total twice (or three times at a column-beam-slab
  corner).
- Nobody sees it: the viewer shows solids, the schedule shows volumes, and neither shows shared space.
- When it is found late (a pour reconciliation, a client's own take-off), the tender or the bill has to be reopened.

**What Once Only does.**
1. **Finds shared space.** Every pair of concrete solids whose volumes intersect is found (broad phase on
   bounding boxes, exact intersection volume on the few that touch). The result is a list of overlaps, each with
   the two elements, the shared m³, the level and the grid cell.
2. **Shows it.** The model fades to glass (the existing section and visual-style tools); every overlap glows by
   size. A top counter reads gross m³, shared m³ and net m³, and in rupees at the project's rates (the BOQ's own).
   Click an overlap: both elements highlight, the shared piece is drawn solid, a card names the rule that applies.
3. **Applies a stated rule.** Who keeps the space is a rule, not a guess. Defaults follow the usual order of
   measurement for RCC (a column keeps its full height through a beam or slab; a beam keeps its depth through a
   slab only below the slab; the slab is measured net of both; a wall is measured net of the columns in it), with a
   switch for IS 1200's wording and one for the firm's own order. The rule used is written on the card and in the
   report. (The exact clauses are read from the standard and checked in the first test; this note does not quote them.)
4. **Fixes in one click, and says what it did.** Two ways, chosen by the person:
   - **Quantity only:** the model is left as drawn; each element gets a net-volume quantity (a Pset
     `Cad2bim_NetVolume`, with the rule and the date) and the BOQ and 4D/5D use it. Safest, nothing in the geometry moves.
   - **Geometry:** the lower-priority solid is cut by the higher (a Boolean difference), written to the IFC. The
     original is kept as a revision so the cut can be undone.
5. **Keeps itself true.** On a new revision, only the overlaps near changed elements are recomputed (as Revision
   does for drawings); a new overlap pops up in Fix Queue; an old one that vanished is closed with its volume.
6. **Proof sheet.** One page: gross, shared, net by element type and by level; the rule; the ten biggest overlaps with
   a 3D picture each. Opens in Number Proof so the estimator and the site engineer see the same thing.

**Who uses it.** The BIM modeller before a quantity issue; the estimator who asks "is this net?"; the site engineer
reconciling pours; the client's QS who wants proof the number is not padded.

### Implementation

1. **Reader and geometry (packages/engine).**
   - Take the concrete elements and their meshes as the viewer already holds them; do not re-read the IFC.
   - Broad phase: a bounding-volume tree over element boxes; candidate pairs only where boxes intersect by more than a
     tolerance (default 1 mm; setting).
   - Narrow phase: exact intersection volume of two closed meshes. Most RCC members are extruded prisms, so first try
     the fast path (axis-aligned or extruded profile against profile, using polygon booleans as the pipeline already
     does: i_overlay, MIT OR Apache-2.0); fall back to a mesh Boolean (a permissive-licence library compiled to
     WebAssembly, chosen in the first test; **no GPL**: CLAUDE.md) for slanted or curved members.
   - Triple overlaps (column-beam-slab) are resolved in the rule's order so the same space is never taken twice.
2. **Rules.** A small JSON rule table (element type A over type B keeps/loses the shared space, with a note and a
   clause reference); defaults shipped, user copy per project. The same table drives the card text.
3. **Write-back.** Quantity mode writes a Pset through the IFC writer (ifc-writer-parameters.md). Geometry mode
   writes an `IfcBooleanResult` difference or a new representation, only on the person's click, with the original kept.
   Revit side, through the bridge: an optional "Join Geometry" batch for the pairs listed (Revit decides the cut), so
   Revit-first teams fix the source model.
4. **BOQ and 4D/5D.** `boq.ts` takes net volume when present, else gross, and shows both columns (never silently
   switched). Formwork area is also recomputed from net faces where a face is buried in another solid.
5. **UI.** One **Overlaps** panel in the Quantities group of the ribbon; the glow is a viewer overlay layer; a counter
   and the two fix buttons; the rule table behind a small link. Design rule: no helper text on the screen; the card
   says only what the pair is and what applies.
6. **Privacy and speed.** All on the device; no upload. Work runs in a worker with a progress bar and Cancel; the
   result is cached per revision so reopening costs nothing. Target (not yet measured): a 50,000-element model in
   under a minute on a laptop; the first test measures it.
7. **Tests.** A synthetic model with known overlaps (a column through a slab, a beam into a column, three-way
   corners) where the shared volume is computed by hand; the same in a second model with round columns; a round-trip
   test that net + shared = gross within a stated tolerance; a test that quantity mode leaves geometry bytes unchanged.
8. **Scope of first build.** Concrete (columns, beams, slabs, walls, footings) in IFC4/2x3, quantity mode only, default
   rule table, proof sheet. Geometry mode, Revit join batch and masonry/finishes come after.

### Future update

- **Beyond concrete:** masonry over RCC, plaster over both, screed on slab; the same finder on finishes and walls (Wall
  Wizard, Tile Tale).
- **Rebar and embedments:** subtract rebar volume from concrete where a client's contract asks for it (an option, off by
  default); embed volumes of pipes and sleeves (Sleeve Punch).
- **Sleeves and openings:** one shared-space ledger for openings too, merging with Measure Right's deductions.
- **Two models:** overlaps between the architect's and the structure's elements (a brick wall inside a column) as a
  second list, pushed to Flush Fit.
- **Rate-aware ranking:** sort overlaps by rupees, not volume (M40 columns vs M25 slabs).
- **Compare:** "what changed in quantities" between two revisions, counting net only (Change Radar).
- **Batch across projects:** the share of volume in overlaps for every project of the firm, as a benchmark in Ratio Radar.
- **Report on the contractor's side:** feed the net numbers to Bid Mirror so a bidder's quantities are checked against
  the same net figure.
- **Other solids:** steel members and precast panels (Kit Cutter) with their own joint rules.
