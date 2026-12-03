# 20261203 Idea: Bump Map — a clear-height heatmap of the whole building (under beams, ducts, pipes, trays), checked against minimum heights and vehicle routes, with a walk at head height

## Entry 1

```
date-time:   2026-12-03 (scheduled run, UTC)
idea name:   Bump Map (clear-height heatmap and vehicle-height route check, from the 3D model)
potential:   High, and daily. Clear height is where structure, MEP and finishes meet, and it is the number
             that is found wrong late: a duct under a beam in a basement, a pipe across a stair landing, a
             podium arch that a fire tender cannot pass. Approval authorities and clients ask for a
             "clear height drawing"; today it is made by hand from sections at a few chosen spots.
             Typical pain: sections show only where the modeller cut them; the worst spot is usually
             somewhere else. (Hours lost are my estimate, not measured. The first test is to time one
             basement's clear-height sheet, by hand and with the tool.)
             Why "wow": press one button and the floor turns into a colour map of clear height, red where
             a head would hit. Then "Walk" puts a 1.8 m person in the corridor and the view bobs and
             flashes at the low pipe. Pick "Fire tender" and a tall box drives the route and stops where it
             does not fit. A reel-friendly 20-second clip.
             Overlap check (2026-12-03, keyword search of the 184 files; searched, not every file read):
               * Ceiling Composer (RCP): checks beam-to-duct height only inside its ceiling grid.
               * Park Pilot: car-park layout and ramp swept path; clear height is a side check.
               * Flush Fit: architecture vs structure fit (column, beam vs door); not a whole-floor map.
               * Stair Smith: stair headroom only.
               * Air Lane: ventilation ducts in the basement; not a clearance map.
               * Shaft Stack, Hanger Hero: risers and hangers, not clear height.
               * No file has the clear-height map, vehicle route check or a clear-height sheet as its
                 main subject.
             Market check (one standard web search run today, so shallow):
               * A 2022 research paper describes a Revit API tool that makes a clear-height colour map
                 (Springer, https://link.springer.com/article/10.1186/s44147-022-00129-w). It reads as a
                 research prototype; I did not find it as a product.
               * Fuzor has a Height Clearance tool that lists violations by room
                 (https://fuzor-manual.atlassian.net/wiki/spaces/FM24/pages/162037805/Height+Clearance);
                 it is paid software.
               * Solibri has a Vertical Clearance rule
                 (https://help-inside.solibri.com/hc/en-us/articles/14983965396759-Vertical-Clearance);
                 it is paid software and a rule check, not a map.
               * A forum thread suggests a manual zone-and-crop workaround in ArchiCAD.
               * Not found: a free, browser-based, beam-and-duct-aware map with vehicle routes. I did not
                 search the Autodesk App Store or prices; do that before building.
             LinkedIn / Instagram: not measured. The "walk at head height" clip and the "fire tender stops
             here" clip are visual and short; whether they trend is a guess.
Extends:     cad2bim IFC viewer and QA engine (rules), the section/sheet engine, the phase and level model.
             Pairs with Ceiling Composer, Park Pilot, Flush Fit, Air Lane, Stair Smith, Drawing Autopilot.
```

### Description

**The pain.**
- Clear height is checked at a few sections. The worst spot is often not on a section.
- The number depends on layers from three disciplines (slab and beam soffit, ducts and pipes with their
  insulation and hangers, false ceiling) and on the finish above the slab. Nobody sees them added up.
- Minimum heights differ by use (habitable room, toilet, corridor, car park, stair, door, ramp, vehicle
  route). They sit in the modeller's head.
- Vehicle routes (fire tender, DG delivery, garbage truck, ambulance) are checked on paper late, when a
  change costs most.

**What Bump Map does.**
1. **Clear-height grid.** For each level it casts a vertical ray (on a fine grid, default 100 mm, adjustable)
   from the finished floor up to the first thing above: slab or beam underside, duct, pipe, tray, or the
   false ceiling if the person turns that on. Insulation and a hanger allowance are added from settings.
   Result: a height value per cell.
2. **Colour map in 3D and plan.** Cells are coloured against the minimum for the space use (read from
   the room or space type; otherwise the person picks a zone). Red is below, amber is within a margin,
   green is clear. Click a cell: it names the element that sets the height ("beam B14, 2.31 m").
3. **Rule pack, not hard-coded.** A small file lists minimum heights by use. The default pack is written
   from the National Building Code of India as I understand it and **must be checked against the current
   code and local bylaws before use**; I did not look up numbers in this run, so none are quoted here.
4. **Vehicle route check.** The person picks a vehicle from a library (its height, width, turning
   radius; values entered by the person from the authority's requirement) and draws or picks a route.
   A swept box moves along it and stops red where something is in the way, with the element named.
   The same ray data gives the answer, so it is fast.
5. **Walk at head height.** A first-person walk through the browser viewer with a person of chosen
   height; the camera shakes and the spot flashes when the head would touch something. One click records it
   as a short clip.
6. **Fix hints.** For each red patch the tool lists what sets the height and what could change it: raise
   the duct, route around the beam, lower the floor finish, notch or re-size by the engineer. It does not
   change the model on its own. Items go to the issue list (BCF) with a 3D pin.
7. **Clear-height sheet.** One plan per level with the colour map, the minimum bands, spot heights at the
   low points (lowest N), and a table of the low spots with the cause. Exports as PDF and DXF.

**What it does not do.** It does not decide what is acceptable; the person owns the rule pack. Where a
service is not modelled, the tool says "clear height above services not checked", never a green tick.

### Implementation

- **Data.** From the IFC: slabs, beams, ducts, pipes, trays, ceilings and their bounding geometry per
  level. Meshes are already loaded for the viewer.
- **Ray cast.** A grid of upward rays per level against a spatial index (a BVH over the meshes). Run in a
  worker in the browser so nothing leaves the device. The cost for a large basement is not measured; a
  first spike should time one real floor. A coarse-to-fine pass (coarse grid, then refine near the red
  cells) is the fallback if it is slow.
- **Which floor to measure from.** The finished floor level: use the top of the slab plus the floor build-up
  from the model, or a value the person enters. This is the most common source of error and the tool shows
  the number it used.
- **Rule pack.** Same pack format as the QA engine: use → minimum, margin, source and date shown on screen.
- **Vehicle check.** A swept box (height and width) along a polyline; test against the same ray and a
  horizontal slice. First version: height only; width and turning later.
- **Walk.** The existing viewer camera at a set eye height with a head sphere; the bump test reuses the grid.
- **Sheet.** Reuse the section/sheet engine and the DXF/PDF writers for the plan and table.
- **Phases.** (1) Ray grid and a red/green map for one level. (2) Rule pack, click-to-cause, BCF export.
  (3) Clear-height sheet. (4) Vehicle route. (5) Walk replay and clip.
- **Trial first.** Take one finished basement. Pick ten points by hand with a tape (or from a survey) and
  compare with the map. Count the low spots found by hand sections against the tool. Time both. Do not
  claim hours saved before that.
- **Risks.** Services modelled coarsely or at the wrong level of detail give false greens (mitigation:
  state what was included; "not checked" state); floor finish assumed wrong (mitigation: show and edit
  the value); code numbers wrong or out of date (mitigation: reviewed rule pack with source and date).

### Future update

- **Live while modelling:** the map updates when a duct is moved, so the MEP modeller sees the clearance
  change as they drag (pairs with the live QA).
- **Auto-fix proposals:** for each red patch, offer a ranked list of changes with the effect on cost and
  steel (links to Ripple and Number Proof).
- **Phone as-built check:** measure the real clear height at a few points with a phone and compare to the
  model (links to Scan Check).
- **Equipment moves:** check the route of a lift machine, a chiller or a DG set from the delivery gate to
  the plinth, including doors and ramps (links to Plinth Pilot).
- **Same-Same:** run the check once on a typical floor and apply it to all matching floors, listing only
  the differences.
