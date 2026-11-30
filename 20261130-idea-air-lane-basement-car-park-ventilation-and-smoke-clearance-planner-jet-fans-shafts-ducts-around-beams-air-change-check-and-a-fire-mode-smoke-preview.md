# 20261130 Idea: Air Lane — draw the basement, get the car-park ventilation planned in 3D: supply and exhaust shafts, jet fans and ducts placed clear of beams, air changes checked for normal and fire mode, and a simple smoke-clearance preview that plays on the model. The MEP engineer starts from a clash-free layout, not a blank basement.

## Entry 1

```
date-time:   2026-11-30 (scheduled run, UTC)
idea name:   Air Lane (basement ventilation and smoke-clearance planner from the 3D model, in the browser)
potential:   High for any project with a basement or stilt car park, which is most Indian residential and
             commercial towers. Reasons:
             - Ventilation is the system that fights the structure for headroom. Ducts and jet fans must pass
               under or between beams, avoid sprinklers and cable trays, and still reach every dead corner.
               Today the MEP modeller drags fans around, finds a beam clash, drags again. Air Lane starts from
               the beam layout, so the first layout is already clash-free.
             - The inputs are already in the model: the basement outline, ramp, columns, beam soffit levels,
               car count (Park Pilot) and exits (Exit Map). Nobody retypes them.
             - It answers two questions people ask in every coordination meeting: "How many fans, where?" and
               "Does the smoke clear toward the exit and away from the stairs?"
             - Short clip for LinkedIn or Instagram: coloured air streams flow through the basement, a fire
               starts in one bay, the smoke is pushed to the shaft while the stair stays clear. Visual, easy
               to understand without engineering knowledge. (Interest is a guess, not measured.)
             - Time saved (estimate, NOT measured): a first ventilation layout for one basement floor is about
               half a day of MEP modelling plus rework after the structure changes. The first test (below)
               measures this on one finished project before any figure is quoted.
             Market check (2026-11-30, two standard web searches; not exhaustive, so "I did not find one", not
             "none"):
               - I found general CFD platforms (for example SimScale, which publishes a worked garage jet-fan
                 example) and open-source OpenFOAM studies. These need a CFD setup by a specialist and
                 compute time; they are not a one-click layout from an IFC.
               - I found vendor BIM families (Panasonic, AC Infinity) and sales pages that say 3D coordination
                 avoids clashes. These are product libraries, not layout automation.
               - I did not find a free, browser-based tool that places the fans and shafts from an IFC and
                 shows the result on the model. Pricing of the CFD platforms was not checked. Verify before
                 any "nothing like it" claim.
Extends:     Park Pilot (the parking layout and car count), Exit Map (egress and stair positions), Fire Line
             (sprinklers and risers to keep clear of), Hanger Hero (hanger and bracing for the fans and ducts),
             Sleeve Punch (shaft and duct openings through slabs and beams), Cool Load (the same
             "room to equipment" pattern), and cad2bim's own QA checks and 3D viewer.
```

### Description

**The pain.**
- The MEP modeller places jet fans by feel, then the structure changes (a beam gets deeper) and every fan
  under it has to move.
- The air-change rule is checked in a spreadsheet far from the model, so the model and the sheet drift.
- Nobody sees the smoke path until a specialist runs CFD, which is late and costs time. The usual question
  from the fire consultant, "will the smoke reach the stair?", gets an answer after the design is frozen.

**What Air Lane does.**
1. **Reads the basement.** Outline, ramps, columns, beams (soffit levels), slab openings and the car count come
   from the IFC. The user marks the intake and exhaust shaft candidates with two clicks, or accepts the
   proposed ones.
2. **Sizes the airflow.** Normal mode: air changes per hour (ACH) or litres per second per car, from the
   user's chosen code table. Fire mode: a higher ACH and a smoke-clearance rule. The table is shown and
   editable; the starter values are marked amber as an assumption, never a hidden default. A published
   source (a Malaysian academic note) quotes 6 ACH for a basement car park; the Indian value must come from
   the user's own code (NBC Part 4 and the local fire authority), which this idea does not assume.
3. **Places the equipment.** Shafts at the walls or core; jet fans in rows along the drive aisles, pushing
   toward the exhaust; ducts or none, as the user prefers. Every item avoids beams, columns, sprinkler lines
   and cable trays in the model, and stays above the vehicle clearance height.
4. **Checks.** Each bay gets a state: covered, thin, or dead zone (no air path). Each fan gets a throw
   length and a clearance check. A summary shows ACH achieved against the target, fan count and total
   power.
5. **Smoke preview (screening only).** A fast, simplified plume on the 3D model: the user picks a fire bay,
   presses play, and a coloured volume spreads and drains toward the exhaust. It shows direction and rough
   time, not a certified result. The screen says so in plain words ("screening, not CFD").
6. **Outputs.** A fan and shaft schedule (Excel), a plan with fan tags (DXF), and IFC elements
   (IfcFan, IfcDuctSegment, IfcDuctFitting) so the MEP team continues in Revit or in any IFC tool.

**Example.** A two-level basement, 180 cars. The first layout proposes two exhaust shafts, one supply ramp
intake and 14 jet fans in four rows; two fans moved automatically because a deep transfer beam sat in the
way; one corner next to the lift pit shows as a dead zone and a fan is added. The numbers here are
illustrative; the real ones come from the first test.

### Implementation

Fits the existing stack: IFC read by web-ifc, the 3D viewer, QA checks and IFC writer.

1. **Geometry read** (TypeScript, `packages/engine`): basement floor polygon, clear height map (storey height
   minus the lowest beam or slab soffit over each grid cell), obstacles (columns, beams, existing MEP) as a
   2D grid with heights. This is the same grid Park Pilot needs.
2. **Placement solver:** a deterministic pass: shafts, then aisle centre-lines, then fans at spacing from
   the user's throw length, skipping cells where height or obstacles fail; a repair step moves a fan along its
   aisle. No AI and no solver library; it runs in a worker and re-solves in milliseconds when a beam changes.
3. **Air-path check:** a flood-fill from the supply points through the aisle grid, with each fan adding a
   direction. Cells never reached are dead zones. This is a graph check, not fluid simulation.
4. **Smoke preview:** a simple advection on the same 2D grid (cells move by the fan directions, slow by
   distance, ceiling layer thickness from the clear height). Rendered as a transparent volume with the
   design-system tokens. Labelled "screening".
5. **IFC out:** IfcFan with a type and Pset (flow, power, throw), ducts as IfcDuctSegment; reuse the IFC
   writer and the family types from Family Forge when available.
6. **Agent helper (MCP):** `air.plan(basement, ach_normal, ach_fire)` and `air.dead_zones()`, so an AI agent
   can answer "how many fans for this basement?".
7. **Privacy:** everything runs on the device; no file leaves it unasked (the project rule).
8. **First test (before building):** take one finished basement with an as-built fan layout. Run only the
   air-path check and the clearance check on it, in a script, and compare with the real layout (fans moved
   on site, clashes found). Write down only the numbers; keep the drawings out of git. Then compare the
   screening preview with one published CFD result (for example the SimScale garage case) for direction of
   flow only, and say so.

### Future update

- **Real CFD export:** write the geometry, fans and fire source as an OpenFOAM or FDS case, so a specialist
  starts from the model (open-source solvers; licences to be checked before any inclusion).
- **CO sensor placement:** sensors at breathing height per zone, with a control schedule.
- **Stair pressurisation:** the same method for stair and lift-lobby pressure, with a leakage check from
  Fire Seal.
- **Energy view:** fan power and run hours from a daily use profile, so the owner sees running cost.
- **Vendor families:** fan models from a maker's catalogue (with their permission), so the schedule carries a
  real model number and curve.
- **Link to the as-built:** Handover Hub carries the fan list into the O&M manual and AMC tracker.

Sources: [SimScale jet-fan garage example](https://www.simscale.com/blog/garage-ventilation-system-jet-fan/), [AMCA: parking-garage ventilation](https://www.amca.org/educate/articles-and-technical-papers/amca-inmotion-articles/design-of-parking-garage-ventilation-for-pollutant-and-smoke-control.html), [Applied Sciences 2023, OpenFOAM car-park smoke study](https://mdpi.com/2076-3417/13/18/10190).
