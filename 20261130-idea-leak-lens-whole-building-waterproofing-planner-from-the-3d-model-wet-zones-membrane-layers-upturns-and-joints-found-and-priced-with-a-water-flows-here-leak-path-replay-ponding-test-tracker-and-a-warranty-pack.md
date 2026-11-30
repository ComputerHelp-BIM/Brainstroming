# 20261130 Idea: Leak Lens — every wet zone in the 3D model (toilets, balconies, terraces, planters, basements, tanks) gets its waterproofing worked out: membrane layers, upturn heights, joints and penetrations found, quantities priced, a "where would water go" leak-path replay, a ponding-test tracker and a warranty pack

## Entry 1

```
date-time:   2026-11-30 (scheduled run, UTC)
idea name:   Leak Lens (whole-building waterproofing planner, leak-path replay and test tracker, in the browser)
potential:   High. Water seepage is the most common complaint after handover in new apartments, and it is almost
             never planned in the model. Waterproofing sits between the architect's finishes, the structure's
             sunk slabs and the MEP team's pipes, so nobody owns it. Reasons:
             - 2026 news shows the cost of getting it wrong: RERA and consumer-forum orders to redo terrace
               waterproofing at the builder's cost (Telangana, Goa, Maharashtra, Karnataka) and residents of a
               two-year-old Kochi apartment block threatening a protest over roof leaks. (Reports found by web
               search; some are secondary sources. No aggregate rate was found, so the size of the problem is
               NOT measured. The first test counts leak snags on one finished project.)
             - Waterproofing is decided on site, by the applicator's rule of thumb. The model has no wet-zone
               layer, so the BOQ has a lump sum or a guessed area, and nobody checks upturns, sunk-slab
               edges, pipe sleeves, expansion joints or the junction between two pours.
             - The data is mostly in the model already: rooms (IfcSpace) and their type, slabs and sunk-slab
               recesses, walls, sleeves and pipe penetrations, terrace and basement boundaries, joints.
             - Fixing it before the pour is cheap; fixing it after tiling is a demolition job.
             - Short clip for LinkedIn or Instagram: a tower in 3D, one click, every wet zone turns blue; press
               "rain", water runs over the terrace, finds the one un-sealed sleeve, drips into the flat below
               and a red pin appears; click "fix", the pin turns green. Visual, no engineering knowledge needed.
               (Interest is a guess, not measured.)
             - Time saved (estimate, NOT measured): measuring wet-zone areas, upturns and penetrations by hand
               for a 20-floor tower is roughly days of takeoff, repeated at every revision. The first test times
               one real floor by hand against the tool before any figure is quoted.
             Market check (2026-11-30, two standard web searches; not exhaustive, so "I did not find one", not
             "none"):
               - Manufacturers (ARDEX, Uzin, GCP, Litex) publish Revit/BIM product objects for membranes on
                 BIMobject, ARCAT and NBS Source. These are product placeholders, not tools that find wet zones
                 or work out quantities.
               - A 2026 DEV Community piece describes waterproofing takeoff done in Bluebeam, PlanSwift or STACK
                 with custom assemblies, and complex below-grade work outsourced. It is service-provider
                 marketing, so the claims are unverified; it still points to manual takeoff as the norm.
               - I did not find a plug-in or web tool that detects wet zones from an IFC, sizes upturns and
                 joint treatments, and replays where water would leak. Verify before any "nothing like it" claim.
Extends:     Rain Run (terrace slopes), Drain Line (toilet and kitchen drains), Tank Smith (tank waterproofing),
             Basement Box (basement waterproofing), Sleeve Punch (penetrations), Tile Tale (floor layers),
             Snag Sweep (handover snags), Submittal Scout (material approvals), Fix Queue (one inbox), and
             cad2bim's QA checks, BOQ, 3D viewer and BCF.
```

### Description

**The pain.**
- Waterproofing is a lump sum in the BOQ and a verbal instruction on site.
- Nobody lists which rooms need it, what system each needs, how high it turns up the wall, or where it is cut by
  a pipe, a door threshold or a joint.
- Leaks usually start at details: sunk-slab edges, pipe sleeves, wall-slab junctions, expansion joints, planter
  walls, the line between two pours. These are exactly the things a model can find.
- After handover the leak shows in the flat below; finding the source means opening finishes.

**What Leak Lens does.**
1. **Finds the wet zones.** From the model: toilets, kitchens and utility rooms by IfcSpace name or type; balconies
   and terraces by exposure; planters and podium gardens; basements and lift pits; water tanks; external wall
   faces below a set height. Anything wrongly tagged is fixed by a click and the rule is remembered.
2. **Assigns a system per zone** from an editable table (for example: toilet = coating plus screed plus
   membrane; terrace = membrane plus brickbat or insulation plus slope screed; basement = crystalline plus
   sheet). Starter rows are marked "example, set from your project's specification". No product or code is
   asserted as law.
3. **Builds the quantities.** Floor area, upturn length times height (editable per zone), sunk-slab sides, corner
   and pipe-collar counts, joint lengths, overlaps. Written as BOQ lines with a reason per line, so any number can
   be clicked to see what it covers.
4. **Finds the weak points.** Penetrations without a collar or sleeve, door thresholds with no upturn, sunk slabs
   with no recess depth, expansion joints with no cover, terrace edges with no parapet upturn, pour joints through
   a wet zone, planters with no drainage layer. Each is a QA issue with a picture.
5. **Leak-path replay (the wow).** Press "rain" or "fill": water is poured over the wet zone and runs along the
   modelled slopes. Where it can cross an edge or reach an un-sealed penetration, the path is drawn down through
   the slab to the room below. It is a screening replay of modelled geometry, not a hydraulic simulation, and the
   report says so.
6. **Ponding-test tracker.** Each zone gets a test card (flood date, depth, hours, photos, pass or fail, who
   signed). Tiling for that zone stays "blocked" in the 4D schedule until the card is passed.
7. **Outputs.** A waterproofing BOQ and applicator work order per zone (Excel and PDF), a DXF layer plan, red
   weak points as BCF issues, and a **warranty pack**: what was applied where, products, test cards and photos,
   as one file for the client.
8. **Revision proof.** When the architect moves a wall or the structure lowers a sunk slab, only the changed zones
   update, and the sheet lists "Toilet T-12: sunk depth 200 to 150 mm, new weak point at the shower threshold".

**Example.** A podium terrace has a planter, two drain outlets and eleven pipe sleeves. Leak Lens finds 482 m2 of
membrane, 96 m of upturn, and one sleeve with no collar near a column. In the replay, water from the planter edge
runs under the upturn gap and reaches the sleeve. One click adds the collar and a 150 mm upturn; the path stops.
(Numbers are illustrative. Real values come from the project.)

### Implementation

Fits the existing stack: IFC read and write, the 3D viewer, QA checks, BOQ, DXF and BCF writers, the 4D sheet.

1. **Zone finder** (TypeScript, `packages/engine`): classify IfcSpace by name and type, slab exposure by "nothing
   above" and "air below" tests, basement by level below grade. Rules in a JSON table; user corrections stored.
2. **System table**: layers and upturn defaults per zone type, editable per project and saved as a team preset.
3. **Quantity builder**: the existing geometry in memory gives areas, edges and openings; upturns are extruded
   strips along zone edges; counts come from sleeves and IfcOpeningElement penetrations.
4. **Weak-point rules**: written as QA checks (like the existing IDS and QA flow) with a fix suggestion each.
5. **Leak-path replay**: a height-field over the zone slab (slopes from Rain Run data or the slab geometry),
   particles or a flow graph to the lowest edge or opening, then a ray down through the slab to the room below.
   Drawn in three.js; no server.
6. **Test cards and gating**: stored in the project file; a card status feeds a "can tile" flag into the 4D tasks.
7. **Outputs**: Excel and PDF (existing writers), DXF layer plan, BCF issues, warranty pack as one PDF and a folder.
8. **Test plan** (before any claim): take one finished floor with its real waterproofing takeoff and site snag
   list. Compare the tool's areas, upturns and weak points with the hand takeoff and with the leaks that actually
   appeared; record agreement, misses and time for both. Only then publish a saving.
9. **Privacy**: runs in the browser; the model never leaves the device.

Effort (estimate, not measured): zone finder and BOQ are small; weak-point rules are medium; the leak-path replay
and the test-card gating are the larger part. Order: zones and BOQ, weak points, test cards, replay, revision diff.

### Future update

- **Site photo proof:** drop a photo of the applied membrane; it pins to the zone (with Photo Placer).
- **Moisture and sensor data:** a wet-spot reading from a handheld meter marks the zone; the replay suggests the
  likely source.
- **Product library:** manufacturers' system data and warranties, loaded from their own sheets.
- **Snag link:** a leak snag from handover (Snag Sweep) shows the replay path back to the probable cause.
- **Live in Revit:** the add-in shows weak points while the architect edits the toilet layout.
- **Facade and window sealing:** extend from slabs to window-wall junctions and sealant joints.
- **Defect-period tracker:** a monsoon-season checklist for the first year after handover, per flat.

Sources: [BIM objects for wet-area membranes (BIMobject, ARDEX)](https://www.bimobject.com/en-us/ardex/product/wet-area-waterproofing) ·
[Waterproofing takeoff in 2026 (DEV Community)](https://dev.to/designestimationllc/waterproofing-takeoff-services-precision-data-extraction-for-building-envelope-systems-in-2026-52al) ·
[Kochi apartment leaks, May 2026 (Onmanorama)](https://www.onmanorama.com/news/kerala/2026/05/19/residents-of-kochi-rehab-apartment-warn-of-gcda-office-siege-over-leaks-structural-safety-fears.html) ·
[Seepage orders, RERA (Free Press Journal)](https://www.freepressjournal.in/amp/mumbai/maharera-directs-borivali-developer-to-fix-structural-defects-in-flats-within-30-days)
