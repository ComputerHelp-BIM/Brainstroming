# 20261130 Idea: Plinth Pilot — drop the MEP equipment schedule (Excel) and every pump, AHU, chiller, DG set, transformer and tank gets its RCC plinth, its load checked on the slab below, and its trench, opening and anchor-bolt needs listed; one sheet goes back to the MEP team

## Entry 1

```
date-time:   2026-11-30 (scheduled run, UTC)
idea name:   Plinth Pilot (MEP equipment schedule to structural plinths, slab load check and a coordination sheet, in the browser)
potential:   High. Every building has dozens to hundreds of heavy items that sit on the structure: pumps, AHUs,
             chillers, cooling towers, DG sets, transformers, panels, water tanks, lift machines, solar frames.
             Each needs a plinth or pad, a load path, and often a trench, sleeve or opening. Reasons:
             - It is a classic late-stage clash between MEP and structure. The MEP team issues the equipment
               schedule (weight, footprint, vendor) AFTER the slab is detailed or even poured. The modeller then
               adds plinths by hand, one by one, and chases weights by email. (Common experience of BIM teams;
               the size of the problem is NOT measured. The first test counts plinth changes on one past project.)
             - A plinth is a small element but it touches everything: slab reinforcement (extra bars under heavy
               loads), waterproofing (plinth on a terrace), beams (is the machine over a beam or mid-panel?),
               trenches for pipes and cables, and anti-vibration mounts. Missed ones become site RFIs.
             - A vendor changes the model, so the footprint or weight changes. Today nobody re-checks the slab.
             - It is data the team already has: an Excel equipment schedule. The tool reads it; nobody re-types it.
             - Clip for LinkedIn or Instagram: a plant-room plan, drag the MEP Excel onto the model, forty plinths
               grow under forty machines in three seconds, two glow red ("slab overloaded, move 600 mm onto the
               beam"), one click, green, and the "coordination sheet" opens. (Interest is a guess, not measured.)
             - Time saved (estimate, NOT measured): modelling and re-modelling 30 to 100 plinths with sizes, trenches
               and checks is roughly one to three days of mixed work per project and again at every vendor
               change; the first test times one real plant room by hand versus the tool before any figure is quoted.
             Market check (2026-11-30, two standard web searches; not exhaustive, so "I did not find one", not
             "none"):
               - I did not find a Revit plug-in, Dynamo package or web tool that generates structural plinths or
                 housekeeping pads from an MEP equipment schedule and checks the supporting slab. The search
                 returned only generic MEP schedule and elevation-parameter articles.
               - A Revit-focused source says Revit does not natively link mechanical and electrical equipment data
                 for coordination, and that uncoordinated equipment causes many preventable RFIs and change orders.
               - AEC Magazine's "Agentic BIM" piece says tools that generate MEP layouts and recalculate structure
                 are early; it is an editorial view, not proof of a shipping product for this task.
               - General structural software (RAM, ETABS, SAFE) can model equipment loads, but the modeller still
                 places and details each pad by hand. Verify before any "nothing like it" claim.
Extends:     Load Loader (wall and finish loads onto beams), Hanger Hero (MEP hangers), Sleeve Punch (openings),
             Cool Load (AHU/ODU plinths on the terrace), Rain Run (terrace slopes), Lift Lord (machine room),
             Sheet Sync (Excel to 3D), Fix Queue (one inbox), and cad2bim's QA checks, BBS and 3D viewer.
```

### Description

**The pain.**
- The MEP team sends a schedule: tag, name, weight (operating and dry), footprint L x W x H, level, grid location,
  vibration class, vendor.
- The modeller places a plinth per item, guesses a height (100 to 200 mm is common) and size (equipment footprint plus
  a margin), and forgets the trench or the sleeve.
- Nobody asks "can this slab carry a 2-tonne chiller here?" until the structural engineer reviews the sheet, if at all.
- Vendor swaps repeat all of this.

**What Plinth Pilot does.**
1. **Reads the schedule.** Excel or CSV from the MEP team. Columns are mapped once (tag, weight, footprint,
   level, grid or x/y) and the map is remembered. Missing weights are flagged amber, not guessed.
2. **Places the equipment footprint** in the 3D model: by x/y, by grid intersection plus offset, or by clicking
   the room. Items with no location go to a "waiting for a place" list.
3. **Builds the plinth.** Footprint plus an editable margin, height by equipment class, chamfer, dowel bars into the
   slab, and a rebar mesh from an editable rule table (no code asserted as law; starter rows are marked "example,
   set from your project's design basis"). Writes an IFC element with the tag, weight and class as properties.
4. **Checks the support.** Where does the load land: on a beam, on a slab panel, near a column, at a slab edge or
   cantilever? Computes a screening line load or UDL for the slab panel from the weight and footprint, compares it
   with the slab design load in the model's properties (or a value the engineer types), and shows green, amber or
   red. This is a screen, not a design; the report says so and lists the assumptions.
5. **Proposes the least-disturbance fix.** Move the item onto the nearest beam line, enlarge the plinth to spread
   the load, or flag "needs a beam or a thickened slab here" for the engineer. One click applies a draft (ghost).
6. **Lists the trenches, sleeves and bolts.** From the schedule's connection side (pipes, cable entry, drain),
   adds a trench or opening request, an anchor-bolt template, and a "keep clear" box for service access.
7. **Outputs.** The **Coordination Sheet** (Excel and PDF) back to the MEP team: item, plinth size, level,
   load check status, and what changed; a plinth and trench schedule for the BOQ (concrete, rebar, formwork); a DXF
   plan with plinth tags; red items as BCF issues.
8. **Change tracking.** Drop the next schedule revision: only changed rows update, the report lists "AHU-04 moved 400 mm,
   weight +18 percent, slab check now amber".

**Example.** A terrace plant room has 12 items. Chiller CH-02 is 2.4 t on a 2.0 x 1.2 m footprint in the middle of a
150 mm slab panel: red against the typed slab allowance. Plinth Pilot shows that sliding it 700 mm puts its long side
over beam B14: green. Its trench for two pipes crosses beam B15, so a sleeve request goes to the structural list.
(Numbers are illustrative. Real values come from the project.)

### Implementation

Fits the existing stack: Excel import (as Sheet Sync), IFC read and write, the 3D viewer, QA checks, BBS and BOQ,
DXF and BCF writers.

1. **Schedule import** (TypeScript, `packages/engine` plus the web app): SheetJS-style reader already used for BBS; a
   column-mapping dialog saved per project.
2. **Locator**: x/y, grid plus offset (reads IfcGrid), or room pick (IfcSpace). Level from the schedule or the
   nearest slab below.
3. **Plinth builder**: extruded IfcBuildingElementProxy or IfcFooting-like plinth with a Pset (equipment tag,
   operating weight, class); rebar through the existing rebar writer. Rules in a JSON table.
4. **Support finder**: ray down from the footprint to find the slab and beams (IFC geometry already in memory),
   classify "on beam / mid-panel / edge", and compute the screening load. Slab allowance from the QA data or user input.
5. **Fix search**: bounded search over x/y shifts and plinth sizes, rejecting collisions with columns, openings and
   other plinths; ranks by smallest move.
6. **Trench and opening requests**: written as IFC openings in draft, sent to the Sleeve Punch list when that tool exists.
7. **Outputs**: Excel (existing exporter), PDF, DXF, BCF, BOQ lines.
8. **Test plan** (before any claim): take one finished plant room and its real schedule; compare the tool's plinths and
   flags with the hand-built model and the engineer's review; record agreement, misses and time for both. Only then
   publish a saving.
9. **Privacy**: runs in the browser; the schedule and model never leave the device.

Effort (estimate, not measured): the import and the plinth placement are small; the support finder and the revision
diff are the larger part. Order: import and place, plinth and BOQ, load screen, fixes, revision diff.

### Future update

- **Vibration screen:** equipment class and slab span give a simple natural frequency flag for rotating machines.
- **Dynamic and seismic:** add anchorage and overturning checks per equipment class, marked as screening.
- **Vendor drawing read:** a vendor data sheet PDF supplies footprint, weight and anchor points (with Family Forge).
- **Live in Revit:** the add-in shows the traffic light and updates plinths as the MEP team moves equipment.
- **Shared plant-room board:** MEP and structure see the same 3D list and comments (with Fix Queue).
- **Crane and delivery path:** check the equipment can reach its place through openings and over slabs (with Crane Canvas).
- **Library:** save finished plinth rules per equipment type so the next project starts at 90 percent.

Sources: [Revit schedule elevation parameters (Arkance)](https://ukcommunity.arkance.world/hc/en-us/articles/21566362256786-Revit-Elevation-Parameters-for-Schedules-in-Revit-MEP) ·
[Agentic BIM (AEC Magazine)](https://aecmag.com/bim/the-agentic-future-of-bim/) ·
[BIM Trends 2026 (BDC Network)](https://www.bdcnetwork.com/sponsored/article/55343350/the-bim-trends-that-will-define-aec-project-delivery-in-2026)
