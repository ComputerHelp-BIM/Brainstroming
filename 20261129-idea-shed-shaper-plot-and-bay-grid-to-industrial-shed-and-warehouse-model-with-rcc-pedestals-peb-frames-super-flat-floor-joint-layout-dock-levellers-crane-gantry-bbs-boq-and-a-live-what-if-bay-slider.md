# 20261129 Idea: Shed Shaper — plot outline plus a bay grid becomes a whole industrial shed or warehouse in 3D (RCC pedestals and plinth beams, PEB frames, purlins and bracing, super-flat floor with a joint layout, dock levellers, crane gantry), with BBS, BOQ and a live bay-size slider that shows the cost of every choice

## Entry 1

```
date-time:   2026-11-29 (scheduled run, UTC)
idea name:   Shed Shaper — "A warehouse enquiry arrives on Monday. By Monday evening the client is looking at it
             in 3D, with a floor-joint plan and a steel-and-concrete quantity."
             Everything in this folder so far is aimed at multi-storey RC buildings. A large share of the work a
             BIM team is asked to quote now is the opposite shape: one big, repetitive, single-storey shed
             (warehouse, factory, cold store, logistics park), where the 3D model is built from a plot outline,
             a bay grid and a handful of numbers (clear height, column spacing, dock count, crane capacity).
             Shed Shaper takes those inputs and builds the RCC part (footings, pedestals, plinth beams, retaining
             edges, ground slab) with real rebar, and the steel part (portal frames, purlins, girts, bracing,
             sheeting) as IFC elements, then lays out the floor's saw-cut and construction joints, the dock
             pits and levellers, and the crane gantry. A bay slider (spacing, clear height, frame type) re-prices
             the shed live, so the client's "what if the columns were 2 m wider apart?" is answered on screen.
potential:   High for a team that quotes or models industrial work, medium otherwise. Reasons:
             - Industrial sheds are repetitive: one bay repeated 20 to 60 times. That is the case where a rule-based
               generator beats hand modelling by the largest factor, and where the first quote decides who gets
               the job.
             - The two things that go wrong on a shed are not the frame. They are (a) the ground slab, whose joint
               layout, flatness and cracks are the most common dispute on a warehouse, and (b) late changes to bay
               size, which move every footing, every frame and every purlin at once.
             - Time saved (estimate, NOT measured): an enquiry-stage model of a 25,000 m2 shed that takes a modeller
               3 to 5 days by hand could take under an hour once the inputs are typed. The first test (below)
               measures this on two past sheds before anything is built.
             - Market (my knowledge, no web search run, NOT verified): PEB makers have their own in-house design
               software that outputs steel only; Revit, Tekla and Advance Steel can model sheds but each element is
               placed by a person or a custom script; floor-joint layout is normally a drawing done by the flooring
               contractor in 2D. I do not know of a browser tool that makes the RCC, the steel and the floor-joint
               plan from one set of inputs and re-prices it live. Check before building.
             Trending: warehousing, logistics parks and manufacturing sheds are a steady LinkedIn and Instagram
             topic in India (PLI factories, cold chain, Grade A warehouses). A 20-second clip of a plot outline
             turning into a full warehouse and a slider moving the columns apart is a natural short video. This is a
             guess about interest, not a measured trend.
Extends:     Plot Pilot (massing from a plot and bylaws: this is the industrial counterpart), Bolt Up (steel
             connections from an analysis model), Raft Run (big-pour logic reused for the floor), Gap Guard
             (joint planning), Rain Run (roof and yard drainage), Crane Canvas (site cranes, not gantry cranes),
             Yard Smith (external development) and Tower Stacker (repeat one unit by a matrix).
```

### Description

**The pain (a modeller's day).**
- The client sends a plot DXF, a one-page sketch ("12 m clear height, 12 x 24 m bays, 40 dock doors, 5 t crane in
  one bay") and asks for a model, a quantity and a layout this week.
- The modeller places 300 footings, 300 pedestals, 40 portal frames, hundreds of purlins and girts, and the
  floor, one family at a time. Changing the bay from 24 m to 30 m means starting again.
- The floor needs a joint plan (saw cuts, construction joints, dowelled and armoured joints, isolation joints
  around columns and pits). Today it is a separate 2D drawing from the flooring contractor, so the floor slab in
  the model and the joint plan on paper never agree, and cracking disputes begin there.
- The steel is quoted by a PEB vendor in tonnes per m2, with no link to the model.

**What Shed Shaper does.**

1. **Inputs, in one panel.** Drop the plot outline (DXF/DWG or draw it) and fill about ten fields: building
   footprint (or let it fit the plot with setbacks), bay width and length, clear height at eaves, roof slope,
   frame type (clear span, multi-span, with mezzanine), dock side and count, crane capacity and bay, floor
   spec (thickness, grade, fibre or mesh, flatness class), plinth height, sheeting type. Every field has a
   default and a one-line reason for it.
2. **RCC part, built.** Isolated footings, pedestals with anchor-bolt groups, plinth and tie beams, dock pits and
   retaining edges, the ground slab, the apron and the dock ramps, all with rebar using the same rebar and BBS
   machinery as the rest of the toolkit. Footing sizes come from a column-reaction table the person types or
   imports (from the PEB vendor), never invented.
3. **Steel part, built.** Portal frames (rafter, column, haunch, base plate) from a section table, purlins, girts,
   eave struts, bracing (X, portal and rod), crane brackets and gantry girders where a crane is asked for,
   roof sheeting and wall cladding as sheets with count and area. Sections come from a table the vendor supplies;
   without one the tool uses a clearly labelled "indicative" table and marks the quantity as indicative.
4. **Floor-joint plan, drawn.** Saw-cut and construction-joint lines from the bay grid and the pour strips, with the
   usual rule set (maximum panel size, panel aspect ratio, joints at column lines, isolation around columns and
   pits, dowels at construction joints, joint-sealant length). Every rule is data and cited. Joint lines are
   shown in 3D as a coloured pattern on the slab and exported as a DXF sheet.
5. **Dock side, built.** Dock pits, levellers, shelters and bollards at the spacing the person asks for, with the
   apron slope and the drainage fall checked.
6. **The bay slider.** Move bay width, bay length, eaves height or frame type; the model, the joint plan and the
   quantities update in under a second per step, and a small chart shows steel tonnes, concrete m3, floor area per
   joint metre and a rough cost per m2. A second slider group compares "A" and "B" side by side.
7. **Hand-over.** The model saves as IFC; a one-page summary lists inputs, quantities and open questions; the
   floor-joint sheet is a DXF; the BBS and BOQ go to Excel.

**What it is not.** It does not design frames or footings. Sections, column reactions and the floor-slab thickness
come from the vendor or the engineer; Shed Shaper builds, places, counts and checks them. Every figure it had to
assume is labelled "assumed", so an enquiry-stage model cannot be mistaken for a design model.

### Implementation

**Reuse what exists.** (Read for this run: `CLAUDE.md`, `docs/roadmap.md` and the folder list of
`docs/design/` in the cad2bim repository, and the existing idea files in this folder. The code was not built or run,
and I did not read the rebar, BBS or create-API code.)
- The create API for columns, beams, slabs, walls and footings, with fast many-at-once creation, already puts
  repeated elements into the model in one update. Pedestals, plinth beams and ground slabs are the same element
  types; a shed is a few hundred identical bays of them.
- The rebar and BBS machinery and `docs/design/legged-shapes.md` cover footing mats, pedestal cages, stirrups and
  tie-beam bars. Anchor-bolt groups are new, but small.
- The roadmap's "Families and templates" (.c2f families and .c2t templates) and `docs/design/parametric-families.md`
  are the natural home for the shed's repeated bay: one parametric bay family, repeated by a count along each
  axis, which is also what makes the slider cheap.
- Datums and constraints (`docs/design/datums-and-constraints.md`) let columns follow grid lines; moving the bay
  width is moving grid lines, and what is locked to them follows.
- Revision (0.101.0) rebuilds only what changed and keeps IFC ids, so a slider step that moves 40 frames
  does not rebuild the floor.
- The BOQ window and QA already exist; "pedestal with no anchor group" and "floor panel over the maximum
  size" become QA checks.
- The agent helper (MCP) can expose `shed_build(inputs)` and `shed_whatif(changes)`, so an agent can fill the
  panel from a client's email and report the deltas.

**New pieces.**
1. **Input panel and defaults table** (one JSON file per project type: warehouse, factory, cold store), each field
   with a unit, a default and the reason for it.
2. **Bay generator**: a pure function from inputs to a list of elements (grid lines, footings, pedestals, frames,
   purlins, girts, bracing, sheets). Pure and tested like the other builders.
3. **Floor-joint planner**: panel and joint rules as data, with a rule id and source on every joint; output is a
   set of lines, a count, a sealant length and a DXF.
4. **Section and reaction tables**: import from the vendor's Excel (column, rafter sections, reactions per
   gridline); fall back to an indicative table, marked as such on every element.
5. **Compare panel**: two input sets side by side, with the quantity and rough-cost difference.
6. **Source tag** on every element: `Shed.Source` = vendor table, indicative, assumed, plus the rule id, so the
   BOQ can show how much of the quote rests on which.

**Privacy.** Everything runs on the device. The plot, the vendor's table and the client's sketch are not uploaded.

**Test plan (what must be true before it is trusted).**
- *First, before building anything:* take 2 past sheds the team modelled by hand. Record the hours per phase
  (footings, frames, floor, docks) and the quantities. The idea is worth building only if the hours for the
  repetitive phases are more than 40 percent of the total; if not, stop.
- Rebuild the same 2 sheds from their inputs. Compare concrete m3, rebar kg, steel tonnes and sheet area with the
  hand model and, where available, the final bills. Record the error per item; this is measured, not estimated.
- Hand the floor-joint sheet to a flooring contractor and a QS. Ask only: "would you build to this, and what
  would you change?". Keep the negative answers.
- A 30,000 m2 shed (about 80 bays, 1,500 elements) must build in under a minute and a slider step must finish in
  under a second on a normal laptop; measure and record.
- Check that moving a bay width by one slider step keeps the IFC ids of the floor and the dock side.

### Future update

- **Mezzanine and racking:** a mezzanine floor, pallet-racking footprints and aisle widths (very narrow aisle,
  reach truck) checked against column spacing, so the layout is judged on pallet positions per m2.
- **Fire and ventilation:** hooks to the fire-line and exit-map ideas for hydrant ring, sprinkler zone and travel
  distance, and roof vents and skylight area as a percent of floor.
- **Cold store variant:** insulated panels, sub-floor heating, vapour barrier and the floor-edge detail.
- **Solar-ready roof:** load check of the purlins against Sun Roof's PV layout.
- **4D:** the shed is a natural flowline (footings, pedestals, erection, sheeting, floor); a link to Schedule
  Spark gives a baseline in one click.
- **Learn from the vendor:** the indicative table improves from the team's own past vendor tables, shown as a
  suggestion with its source projects, never changed silently.
- **Other regions:** the rule and section tables are data, so a team elsewhere supplies its own.

*References read for this run: the cad2bim repository's `CLAUDE.md`, `docs/roadmap.md` and the `docs/design/`
file list, and the existing idea files in this folder (to avoid repeating them; Plot Pilot, Bolt Up, Gap Guard,
Raft Run, Rain Run and Tower Stacker were the nearest). No web search was run, so the market and trend lines above
are my own knowledge and guesses, not checked. Nothing in the source repository was changed.*
