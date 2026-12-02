# 20261202 Idea: Mat Mapper — the raft or flat slab's analysis results (strip tables or required-steel contour DXF) become the 3D top and bottom mats, extra bars over columns, punching-shear stirrups, BBS and a live steel-per-m2 slider

## Entry 1

```
date-time:   2026-12-02 (scheduled run, UTC)
idea name:   Mat Mapper (analysis results for a raft, flat slab or transfer slab → real bars in 3D, in the browser)
potential:   High for any team that models rebar for rafts, flat slabs and podium/transfer slabs. Reasons:
             - These are the slabs where rebar is NOT a standard panel pattern. The required steel changes
               across the plate: a column strip needs more than a middle strip, a raft needs extra top bars
               over each column and extra bottom bars at mid-span, and every column needs a punching check.
               Slab Sketch (20261028) handles panels designed by IS 456 coefficients; Basement Box
               (20261027) and Pad Packer (20261104) design from rules. None of them reads the *analysis
               result*, so the raft and flat-slab mats are still drawn by hand from contour plots.
               I searched the 179 files by keyword: "punching" appears only in six files, and in none as the
               main job of turning analysis output into bars; "contour" and "As required" do not describe
               such a tool. Checked by keyword search, not by reading every file.
             - The manual job is long and error-prone: print the contour, decide zones by eye, draw the
               mats and the extra-bar zones as lines, count bars by hand for the BBS. When the consultant
               re-runs the analysis, the zones move and the drawing is redone. (Hours per raft are NOT
               measured; the first test times a hand job against the tool on two real rafts.)
             - It is the same kind of daily work the toolkit already speaks: rebar in IFC, BBS, BOQ,
               and a DXF reader. The new part is the analysis input and the zone-to-bars logic.
             - Wow clip for LinkedIn/Instagram ("analysis result turns into rebar by itself" fits the
               AI-agents-in-structural-detailing theme; sources below; interest in a clip is a guess, not
               measured): a heat map of required steel melts into coloured bar zones, then the bars grow
               in 3D mat by mat, the top mat lifts off to show the extra bars over the columns, and a
               "steel kg per m2" slider re-packs the bars live.
             Market check (2026-12-02, two standard web searches; not exhaustive, so "I did not find one",
             not "none"):
               - The big analysis programs have their own detailing: CSI's SAFE has a detailing layer and
                 the companion CSiDETAILER, which outputs DXF/DWG; Dlubal RFEM exports a 2D reinforcement
                 layout to CAD; Autodesk Robot can save reinforcement-zone maps to DWG/DXF; ideCAD and Tekla
                 Structural Designer produce raft drawings. These are paid products tied to one analysis
                 package, and what they write is 2D drawings, not IFC rebar that joins the project's BBS,
                 BOQ, QA and 4D. I did not check prices or current features.
               - A 2024 Eng-Tips thread says SAFE's API does not appear to expose contour results such as
                 rebar density, and suggests exporting 1 ft design strips instead. This is one forum post and
                 may be out of date: it is why the first version reads strip tables, not contours.
               - Trend: Allplan (AI trends 2026) expects repeated detailing work such as rebar to run with
                 little human effort; VIKTOR AI showed an agent re-running a footing's sizing and rebar after
                 reactions changed; Bentley and Allplan both insist the engineer must check. Mat Mapper is
                 built that way: it proposes, the engineer signs.
               - I did not find a free, browser-based tool that turns analysis strip results into IFC rebar
                 with a BBS. Verify before any "nothing like it" claim.
               Sources: csiamerica.com (SAFE, CSiDETAILER), eng-tips.com (thread 518189, SAFE contour
               export), dlubal.com (RFEM 2D reinforcement export), allplan.com (AI trends in AEC 2026),
               viktor.ai (AI structural engineering demo).
Extends:     cad2bim rebar design (docs/design/rebar), BBS and BOQ, the CAD/DXF reader, the IFC writer,
             QA. Pairs with Slab Sketch (panel slabs), Pad Packer (footings), Detail Drop (ETABS frame),
             Core Cage (walls), Raft Run (pour planning), Hold Up (chairs), Joint Congestion Doctor,
             Bend Bridge (CNC files) and Number Proof (click a quantity, see why).
```

### Description

**The pain.**
- The consultant sends the analysis result for a raft or flat slab: strip results as tables, a contour
  picture of required steel, a drawing with a few notes. The modeller must read it and draw every mat.
- A column strip, a middle strip, a raft's edge zone and the area around a lift pit all differ; the
  boundaries are judged by eye from a coloured picture.
- Extra bars and punching-shear stirrups are the part most often missed in the model, and the part that site
  teams ask about on pour day.
- A re-run of the analysis (a column moved, a load changed) means the zones are redrawn and the BBS recounted.

**What Mat Mapper does.**
1. **Read the results the team already has.** Three inputs, in this order of effort:
   (a) strip tables from the analysis program as Excel or CSV (strip name, station, required area of steel
   top and bottom), matched to the slab by strip lines drawn in the model or read from the DXF;
   (b) a required-steel contour DXF or PDF, where the program can give one: the zones are read as closed
   polylines on layers named by value, or as a calibrated picture (the PDF calibration the app already has);
   (c) no result at all: the user paints zones on the slab by hand and types the required steel per zone.
2. **Zones from the numbers.** Required steel is snapped to bar choices the team allows (e.g. 16 and 20 mm
   at 100, 125, 150, 200), merged into the fewest zones that cover the requirement, with a minimum-steel
   floor from the code and a bar-spacing limit. Output: a mat of bars for the whole plate, plus extra bars
   only where the requirement is higher.
3. **Mats in 3D.** Bottom mat, top mat, extra top bars over each column and extra bottom bars at mid-span,
   edge and corner bars, starter and U-bars at the edge, laps staggered, cover from the exposure (reuse Cover
   Cop). Every bar is a real IFC rebar element with mark, diameter and length, laid on the real slab shape
   with its openings and drop panels.
4. **Punching shear.** For each column, the program's punching ratio (a number in the results) or the tool's
   own simple code check from the column load and size. Over the limit: first try a bigger drop panel or
   column head (a model change shown in 3D), then shear stirrups or studs laid out in rings with the
   spacing and the count written to the BBS. Under the limit: shown green.
5. **Live slider.** "Steel kg per m2" and "bar types" sliders: fewer diameters and spacings (a bar bender's
   dream), more waste of steel. The bar count, kg and rupees change as the slider moves; the structural limit
   is never passed (below the required steel the zone turns red and stops).
6. **Re-run safe.** When a new results file arrives, the zones are compared with the last ones: a "what moved"
   view, with bars added, removed and lengthened, and an updated BBS delta (Change Radar rules).
7. **Honest numbers.** Every zone keeps a link to the result row or the contour value that set it. Click any
   bar: "this top bar B-117 is 16 at 125 because strip C4 needed 2,010 mm2/m at station 3.0 m". Nothing is
   a silent guess; zones with no matching result are listed, not filled.
8. **Outputs.** IFC rebar, BBS (schedule and shape codes), BOQ steel in kg per bay and per pour, a plan and
   two sections as DXF/PDF with the zones drawn and noted, an Excel reconciliation (required vs provided per
   strip, which must never be less), and a one-page "Mat check" sheet for the consultant to sign.

**Example (illustrative, not a real project).** A 1,200 mm raft under a G+14 tower: 46 columns, 3 lift cores.
The consultant sends 12 strip tables (X and Y) and a drawing note. The modeller drops the Excel files and the
slab outline; Mat Mapper shows 5 bottom zones, 7 top zones, 46 column-top extra-bar groups and 9 punching
ring sets; the modeller moves the Y-strip line of grid 5 once, accepts, and gets the 3D mats, 38 bar marks and
a BBS in one pass (the minutes are a guess, to be timed). Two days later the consultant re-runs the analysis;
"what moved" shows 6 zones changed and +4.8 t of steel, ready to answer the cost question the same hour.

### Implementation

Fits the existing stack and runs in the browser: the results never leave the device.

1. **Input readers.** Excel and CSV through the documents package workbook reader; DXF zones through the CAD
   engine (closed polylines, layer names and text values); PDF contour through the PDF-as-drawing path and its
   calibration. Strip lines can be drawn in the 3D view or read from named layers. Column names are mapped
   once per analysis program and saved as a profile (SAFE, ETABS, STAAD, RFEM, Robot first; each profile is a
   small text file the team can edit).
2. **Zone solver.** A deterministic function: required area per strip and station → allowed bar choices →
   merged zones, minimum steel, maximum spacing, anchorage and lap lengths from the code tables the repo's
   rebar design note already holds. Pure TypeScript with unit tests; no AI in the numbers.
3. **Bars.** Reuse the rebar generator that makes beam and column cages: mats are straight bars with hooks
   or U-bars at edges, laid in two directions with the real cover; extra bars are rows with their own
   marks. Openings and drop panels cut or add bars by rule, as Slab Sketch does for panel slabs.
4. **Punching.** Version one reads the ratio from the results file when present; otherwise it runs the
   code check from the column load and perimeter (the code clause set is a configuration, not hard-coded,
   and each project states which code it uses). The engineer's stamp is required before the stirrup
   rings are marked as "for construction".
5. **Slider.** The solver is cheap, so it runs on every move of the slider; the viewer shows an instanced
   preview and writes the IFC only on accept.
6. **Diff.** Zones, marks and bars are keyed by strip name, station and direction so that a re-run matches the
   old result; Change Radar's diff and BOQ delta show what moved.
7. **Writers.** BBS and BOQ through the existing writers; the Excel reconciliation and the sign-off sheet
   through `packages/documents`; the section drawings through Drawing Autopilot's DXF set.
8. **Test plan before any claim.** Take two real finished rafts and one flat slab with their analysis files
   and the as-issued rebar drawings (no drawings go in git; test in a scratch folder). Compare provided vs
   required steel per strip, total tonnage with the issued BBS, and the minutes by hand vs tool. A wrong
   answer here is a structural risk, so the first release ships as "draft for engineer review" only, with the
   required-vs-provided table always on top.
9. **Safety line.** The tool never lowers a requirement and never designs the slab: it provides what the
   consultant's analysis requires and shows where it cannot. The engineer of record signs.

Effort (estimate, not measured): the strip-table reader and zone solver are the core; contours from DXF come
second; PDF contours and punching rings last. The bar generator already exists for beams and columns.

### Future update

- **Direct links:** a small helper that reads results from SAFE, ETABS or RFEM through their own export, so
  no files are passed around (each needs its own check of what the program exposes).
- **Mat to machine:** send the mats to Bend Bridge for CNC bending files and to Hold Up for chairs and
  spacers under the top mat.
- **Congestion check:** run Joint Congestion Doctor over the column-top zone, where extra bars, column
  starters and punching rings meet.
- **Pour plan:** pass the bay layout to Raft Run so the bar bundles and the pour sequence agree.
- **Cheaper-steel search:** try several bar-spacing sets and show the cheapest that stays above the
  requirement, with the bar count and the fixing time per option (labour from Gang Pay).
- **Post-tensioned and ribbed slabs:** the same results-to-model idea with Tendon Tracer for PT slabs.
- **Site check:** the phone cover check (Cage Ghost) compares the as-fixed mats with the zones.
- **Client-safe card:** a one-image "steel per m2" card for the comparison of alternatives
  (Floor Face-Off).
