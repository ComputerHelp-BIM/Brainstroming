# 20261202 Idea: Floor Pie — the ground-floor build-up nobody models: plinth beams, earth filling, sand, soling, PCC, DPC, anti-termite and slab-on-grade with joints, built from the 3D model with quantities, truck trips and a "peel the floor" x-ray

## Entry 1

```
date-time:   2026-12-02 (scheduled run, UTC)
idea name:   Floor Pie (the layers under the ground floor, modelled, counted and checked in one click)
potential:   High for low-rise, villas, schools, hospitals' ground floors, industrial sheds and every podium.
             - The structural model has footings, columns, beams and suspended slabs. The ground floor is
               a stack of layers under the finished floor: compacted earth fill to plinth level, sand,
               brick or stone soling, PCC, DPC, anti-termite treatment, then the slab-on-grade with its
               mesh, joints and curing. These layers are real money (filling alone is often thousands of m3)
               and are very often missing from the model, so the BOQ and the earthwork plan miss them.
               I did not measure how much they add; the first test should compare a past project's final
               account with its model quantities for these items.
             - Fill depth is not a guess: it follows the plinth level, the finished ground level and the
               floor build-up. Change the plinth height by 150 mm and the fill, the plinth beam depth and
               the wall height below DPC all change together. A tool that links them saves rework.
             Overlap check (2026-12-02, keyword search of the 181 files; not every file read):
               * Dig Deep (20261019): excavation, cut and fill for foundations, shoring and truck trips.
                 Floor Pie starts where it ends: the fill and layers INSIDE the plinth, after the footings.
               * Shed Shaper (20261129): a super-flat floor and joint layout for industrial sheds only.
                 Floor Pie does the layers and joints for any ground floor and hands off to it for sheds.
               * Odd Bits (20261128): minor RCC members (lintels, kerbs). Plinth beams are not its job.
               * Plinth Pilot (20261130): plinths for MEP equipment. A different "plinth".
               * Tile Tale / Wall Wizard / Leak Lens: finishes, walls and waterproofing above the slab.
               * Slab-on-grade, filling and soling are mentioned in one or two files only in passing.
             Market check (2026-12-02, two standard web searches; not exhaustive, so "I did not find one",
             not "none"):
               - I did not find a Revit add-in or web tool that models and counts the whole ground-floor
                 build-up (fill, soling, PCC, DPC, termite treatment) from the structure. Results were
                 formwork or concrete quantity add-ins, precast tools and manufacturer libraries.
               - Cemex's free BIM suite has a slab-on-grade calculator and a material take-off (Revit only).
                 It is concrete-focused, not the full build-up. Cordek's BIM library has ground-floor
                 products. NBS Source lists a ground-bearing floor with sub-base, blinding, membrane and
                 slab, which is a usable layer list. I did not check any tool's price or full features.
               - I found nothing on anti-termite or DPC in automated BIM take-off. Indian practice (soling,
                 PCC, DPC) is not covered by the UK/US sources, so rules must be the project's own.
               - LinkedIn / Instagram: the search did not show posts on this. I cannot say it is trending.
                 The "peel the floor" clip fits the common cutaway and "hidden layers" reel formats; interest
                 is a guess, not measured.
               Sources: cordek.com/BIM-library, cemex-uk slab-on-grade calculator and BIM pages,
               source.thenbs.com (ground-bearing floor), foundationhandbook.ornl.gov (section 4.4),
               marketplace.autodesk.com, agacad.com add-in reviews.
Extends:     cad2bim IFC viewer, the DXF pipeline (plinth line, GL and plinth levels), the IFC writer, BOQ,
             QA. Pairs with Dig Deep, Odd Bits, Shed Shaper, Level Lens, Wall Wizard, Rate Rocket,
             Number Proof and Order Clock.
```

### Description

**The pain.**
- The model stops at the footing and the suspended slab. The plinth beam, filling, PCC and DPC are done on
  site from a section note ("fill to plinth level, 75 PCC, DPC 40 thk") that nobody counted.
- The plinth level is set once. When it changes (flood level, road level, architect's request) the fill, the
  plinth beam depth, the brickwork below DPC and the ground slab are all edited by hand, or missed.
- The BOQ has the slab concrete but not the 300 m3 of earth fill, the sand, the soling or the termite
  treatment, so the contractor's rate analysis and the client's budget differ later.

**What Floor Pie does.**
1. **Reads the levels.** Ground level, plinth level, FFL and the build-up come from the section or notes in
   the DXF, from the IFC storeys, or from a small form the person fills in. Each value shows its source;
   anything assumed is grey, never silent.
2. **Builds the pie.** A layer stack is modelled on every ground-floor bay: earth fill (compacted layers),
   sand, soling, PCC, DPC, termite treatment, mesh and the slab. Thicknesses come from an editable
   build-up sheet saved with the project. Plinth beams are placed on the column grid and walls below
   DPC are cut to the plinth level.
3. **Joints and slab-on-grade.** Saw-cut and construction joints are laid on the column grid with a spacing
   the project sets; isolation joints at columns; slab panels get a number for the pour. The sheet says
   which spacing it used and why. It does not claim a code check without the project's rule.
4. **Counts it.** Quantities per layer, bay and pour: fill m3 (loose and compacted), sand, soling, PCC,
   DPC area, termite treatment area, mesh kg, slab m3, joint metres. The earth balance with Dig Deep:
   how much dug soil can be reused as fill and how many truck trips are left over or short.
5. **Checks.** Plinth level against GL (clearance rule), fill that is deeper than a set limit (needs layered
   compaction note), a column footing that sits inside the fill, plinth beams that do not close a loop,
   a door threshold that no longer clears the FFL. Each is a pin in 3D.
6. **Peel the floor.** A short clip: the floor lifts layer by layer (finish, slab, mesh, PCC, DPC, soling,
   sand, fill) with each layer's m3 and rupees appearing. A slider moves the plinth level by 150 mm and
   the layers, plinth beams and totals update live.

### Implementation

- **Layer model.** A ground-floor bay is a polygon (from the plinth beam loop) with an ordered list of
  layers and thicknesses. Written to IFC as slab elements with layer sets (IfcMaterialLayerSet) and a
  property set for the source of each number. Files stay on the device.
- **Plinth beams.** Generated along the column grid from the structure already read; the section size and
  reinforcement come from the project's rule sheet, then flow to the BBS as for any beam.
- **Levels.** One level table (GL, plinth, FFL, DPC) as the single source; every element reads it, so a
  change updates everything. Reuses Level Lens work where it exists.
- **Quantities.** The existing BOQ engine, with new items and the earth-balance link to Dig Deep. Every
  figure is clickable to its elements (Number Proof).
- **Checks.** Simple geometry and level rules in the QA engine; rules are visible and editable.
- **Phases.** (1) Level table, layer stack and quantities, report only. (2) Plinth beams, slab panels and
  joints in 3D. (3) Checks and the earth balance. (4) IFC write-back, the peel clip and the sheets.
- **Trial first.** Take two finished low-rise projects. Compare the model's ground-floor quantities with the
  final account, and time a hand take-off against the tool. Do not claim savings before this is measured.
- **Risks.** Local build-up practice differs by region and soil (mitigation: editable sheet, no built-in
  claims); section notes are free text and can be wrong (mitigation: show the source, ask when unsure);
  filling is highly site-dependent (mitigation: show as an estimate with the assumption written).

### Future update

- Basement and raft floors: the same layer idea for blinding, waterproofing and protection board.
- Soil test link: use the borehole data (Pile Pilot) for the bearing check of the filled ground.
- Pour card and cube test links (Cube Clock, Pour Proof) for each ground-floor panel.
- Compare the contractor's actual fill and PCC from challans against the model (Steel Ledger style).
- A client-friendly "what is under my floor" page in the Model Capsule file.
- Learn the team's own build-ups from past projects so the defaults get better with every job.
