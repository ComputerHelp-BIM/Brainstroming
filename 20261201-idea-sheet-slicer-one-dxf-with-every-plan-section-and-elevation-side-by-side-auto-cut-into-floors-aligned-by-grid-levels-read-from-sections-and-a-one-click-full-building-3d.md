# 20261201 Idea: Sheet Slicer — the architect's ONE DXF/DWG with every floor plan, section and elevation laid out side by side is cut into floors automatically, aligned by grid, levels read from the sections, and built into a full-building 3D in one click

## Entry 1

```
date-time:   2026-12-01 (scheduled run, second idea of the day, UTC)
idea name:   Sheet Slicer (multi-view drawing splitter: finds each plan/section/elevation frame in one
             model-space drawing, aligns floors by grid, reads floor levels from sections, feeds the pipeline)
potential:   High. Very common in real projects, especially small and mid-size buildings: the architect
             sends ONE file ("FINAL PLANS.dwg") with Ground, First, Second, Terrace plans, two sections and
             four elevations pasted next to each other in model space. The CH-template pipeline expects
             one floor per drawing. Today someone must, by hand:
             - copy each plan out into its own file or layer set, one at a time;
             - move each to the same origin, matching columns by eye;
             - type floor levels from a section they read on screen.
             That is the first hour (often more) of every such project and again on every revision.
             (Time is an estimate from how this usually runs, NOT measured. The first test times it on
             three real files.)
             Why it makes the toolkit more productive: it removes the manual step BEFORE the pipeline, so
             the 3D, BOQ, BBS and QA that already exist start from the architect's raw file.
             Wow effect (LinkedIn/Instagram trend: "drawing to 3D in seconds" reels, before/after clips):
             drop one messy sheet; coloured frames appear around each plan ("Ground Floor", "First
             Floor"...), the plans slide and stack on top of each other in 3D, snap by the grid, and the
             building rises floor by floor. About 15 seconds, no engineering words. (Interest is a guess.)
             Market check (2026-12-01, two standard web searches; not exhaustive, so "I did not find one",
             not "none"):
             - AutoCAD: EXPORTLAYOUT (one layout at a time) and free LISP routines (e.g. layouts to
               separate DWGs, split by layer) exist. They split by layout tab or layer, NOT by finding
               several views drawn in the same model space, and they do not align floors or read levels.
             - CAD Reader (commercial) advertises batch splitting of multi-view drawings into sheets in
               model space. It is paid and I did not find alignment, level reading or any 3D/IFC step.
             - CYPE IFC Builder makes walls/slabs from DXF/DWG but needs layers organised per floor and
               drawn at full scale (paid). BricsCAD BIMIFY needs 3D solids (paid).
             - DPR Model Slicer (free Revit plug-in) separates a 3D model by floor; it does not take 2D.
             - I did not find a free, in-browser tool that splits a multi-view 2D file, aligns the floors
               and builds the building. Verify before any "nothing like it" claim.
             Bank check: I searched the 177 existing ideas. Drop Zone sorts FILES; Tower Stacker repeats ONE
             typical floor; Scale Sense, Layer Whisperer, Trace Lens and RFI Forge check or clean ONE
             drawing. None cuts several views out of one drawing. Checked by search, not by reading every
             file.
Extends:     cad2bim's Rust DXF/DWG pipeline (packages/pipeline, CH template) and CAD core reading, the
             viewer, Drop Zone (intake), Scale Sense (units and origin), Layer Whisperer (layers), Tower
             Stacker (floor repeats), Trace Lens (what was skipped), RFI Forge (plan vs section conflicts).
```

### Description

**The pain.**
- One file, many drawings: plans, sections, elevations, notes and details share one coordinate space with
  gaps of arbitrary size. The pipeline would read them as one huge, wrong floor.
- Floors do not share an origin. Each plan was drawn where it fitted on the sheet, so columns do not line up
  until someone moves them by hand.
- Floor levels live in the sections (level marks like "+3.15", "FFL +0.45"), not in the plans.
- Every revision arrives as another one of these files.

**What Sheet Slicer does.**
1. **Finds the views.** Looks for clusters of geometry separated by empty space, plus title texts such as
   "FIRST FLOOR PLAN", "SECTION A-A", "NORTH ELEVATION", and sheet frames or viewport rectangles if present.
   It draws a coloured frame around each view and shows a list. Wrong guess? Drag a frame corner, split,
   merge, or rename. Nothing is changed in the source file.
2. **Classifies them.** Plan, section, elevation, detail, schedule, notes. Plans are matched to levels by
   title text first, then by content (a ground plan has a main gate and a stair going up only; a terrace has
   a parapet and a mumty).
3. **Aligns the plans.** Finds the grid (bubbles and lines, or the column layer) in every plan, then
   matches them to the biggest plan. Where the grids are missing it falls back to matching column
   positions. The result is shown as a ghost overlay with a score per floor, and the worst-matching columns
   are marked so you can check them. A rotation or scale difference is reported, not silently fixed
   (Scale Sense gives the evidence view).
4. **Reads the levels.** From the sections: level marks, floor-to-floor heights, slab thickness hints,
   plinth and parapet heights. If the sections disagree with each other, or with a plan note, the conflict
   goes to an RFI list (RFI Forge) instead of being guessed.
5. **Builds.** Each aligned plan goes through the existing pipeline at its own level, stacked into one IFC
   storey model. Repeated floors ("1st to 6th typical") are built once and linked (Tower Stacker).
6. **Reports.** A one-page intake report: views found, floors built, alignment score per floor, levels
   read and where from, things skipped (Trace Lens), questions for the architect.
7. **Revision mode.** The next file is sliced the same way, matched to the previous frames by title and
   position, so only changed plans are rebuilt and the report says which floors changed.

**Example (illustrative).** A 5-floor residential file holds 5 plans, 2 sections, 4 elevations and a door
schedule. The slicer finds 12 views, ignores the schedule, aligns the 5 plans on the grid within a few
millimetres, reads 3.0 m floor-to-floor from Section A-A, flags that Section B-B shows 3.15 m, and builds the
model once the user picks which is right.

### Implementation

1. **View detection (Rust, in the CAD core / `packages/pipeline`).** Cluster entities by bounding box with a
   grid-hash and a gap threshold relative to the drawing's median entity size; merge clusters that are
   joined by a frame or a title text. Output: a list of view rectangles with entities. Tests on real files
   kept outside git (people's drawings never go in git).
2. **Classification.** Rules first (title keywords, level marks, presence of stair, grid bubbles, dimension
   style), with the rules in an editable JSON file. No outside service; runs in the browser.
3. **Alignment.** Detect grid lines (long parallel lines with circles and labels at the ends) and the column
   layer; compute a 2D rigid transform per plan by matching grid intersections, with a robust fit that
   ignores outliers. Falls back to column-centroid matching. Report residual error per floor. Reuse Scale
   Sense for unit and rotation checks.
4. **Level reading.** Parse level marks and dimensions on section views (text such as `+3.15`, `FFL`,
   `SLAB TOP`, dimension values) and map them to plan levels by order and by label. Conflicts go to the RFI
   list.
5. **Hand-off to the pipeline.** Each view becomes a virtual input (entities plus a transform), so the
   pipeline code is not forked: the existing reader gets a sub-set, as `v2::Input` already takes a prepared
   input. Legacy output must stay as it is for single-floor drawings.
6. **UI.** A "Slice" step in the CAD viewer after opening the file: frames over the drawing, a list, an
   alignment ghost, then Build. Uses the design system's panels and tokens only.
7. **Privacy and licences.** Everything runs on the device. No GPL code; any new crate checked first.
8. **Test plan before any claim.** Three real multi-view files (a villa, a G+4 block, a school). Compare
   the views found with a human's count, the alignment with hand-picked column pairs, the levels with the
   architect's own list. Time the manual method and the slicer on the same file. Only then publish a time
   figure.

Effort (estimate, not measured): view clustering and the list UI are the smaller part; alignment and level
reading are the core; revision matching comes last.

### Future update

- **Elevations to façade data:** read window and door heights and the roof line from elevations to check or
  set sill, lintel and parapet levels (Window Wright, Roof Rider).
- **PDF input:** the same slicer for vector PDFs from Plan Tracer, with a confidence colour per view.
- **Detail views:** pick out typical details (stair, toilet, lift core) and send them to the matching tools
  (Stair Smith, Lift Lord).
- **Learned profiles:** remember how one architect lays out sheets (view order, title style) so the next
  file is sliced with fewer corrections (Layer Whisperer profiles).
- **Back to sheets:** after modelling, export a clean one-view-per-file DXF set with matching origins for
  the consultant (Plan Passer, Drawing Autopilot).
- **Revit add-in:** pull the sliced plans in as linked CAD views at the right levels.

Sources: [AutoCAD forum: converting multiple-layout drawing to separate files](https://forums.autodesk.com/t5/autocad-forum/converting-multiple-layout-drawing-file-to-separate-individual/td-p/5366067), [CAD Reader: split and export multiple CAD sheets](https://club.fastcadreader.com/question/detail/530/split-export-multiple-cad-sheets-in-seconds), [CYPE IFC Builder: automatic generation from DXF/DWG](https://info.cype.com/en/subject/cype-architecture-ifc-builder-automatic-generation-from-dxf-dwg-files/), [BricsCAD BIMIFY](https://help.bricsys.com/document/_commandreference--CMD_bimify/V22/EN_US), [DPR Model Slicer](https://modelslicer.dpr.com).
