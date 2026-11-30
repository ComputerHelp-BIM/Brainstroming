# 20261130 Idea: Window Warden — every habitable room checked for natural light and ventilation straight from the 3D model: required vs provided opening area per room, red rooms fixed with one click (widen a window, add a ventilator), and the bye-law sheet filled in for the approval file

## Entry 1

```
date-time:   2026-11-30 (scheduled run, UTC)
idea name:   Window Warden (room-by-room natural light and ventilation compliance from the IFC, in the browser)
potential:   High. Every residential, hostel, hospital or office project must show that each habitable room has
             enough window area for light and for ventilation. The check is simple arithmetic, but it is done
             by hand today, room by room, after the plan is "final". Reasons:
             - It is a rejection reason. Authorities and RERA/PMC reviewers return plans for "ventilation
               not shown", "window less than the required fraction of floor area", or "toilet has no
               ventilator". Each return costs days. (Common experience of BIM and approval teams; the rate is
               NOT measured. The first test records it on past projects.)
             - Every other change breaks it. Moving a wall, shrinking a room for a column, or swapping a
               window family silently changes the ratio. A live check turns this from a late surprise into a
               traffic light that stays on while the team models.
             - The data is already in the model: rooms (IfcSpace), their floor area, windows and doors with
               width and height, the wall each sits in, and what is outside (open air, shaft, or another
               room). Nobody retypes it.
             - Fixing is the slow part. Window Warden does not only say "red": it proposes the smallest
               change that turns the room green, and shows it in 3D for the architect to accept.
             - Short clip for LinkedIn or Instagram: a floor plan with rooms in red and green, one click on a
               red bedroom, the window grows 300 mm, the room turns green, the approval table updates, all in
               ten seconds. Visual, no engineering knowledge needed. (Interest is a guess, not measured.)
             - Time saved (estimate, NOT measured): a hand check of a typical residential floor is roughly an
               hour or two of measuring, tabulating and re-checking after each revision; across a 20-floor
               tower with typical floors repeated it is a day or more of rework. The first test measures
               this on one finished project before any figure is quoted.
             Market check (2026-11-30, two standard web searches; not exhaustive, so "I did not find one", not
             "none"):
               - Naviate Daylight and Xinaps Daylight Ratio Evaluator are Revit plug-ins that check a
                 window-to-floor (daylight) ratio per room. They are daylight only, run inside Revit, and I
                 did not confirm their prices or whether they cover ventilation or Indian codes.
               - An Autodesk Community feature request says Revit has no built-in way to compare required and
                 provided natural light and ventilation in one schedule; a third-party plug-in was mentioned
                 but I could not find its documentation.
               - Research papers (an Austrian habitable-room light check, a 2025 arXiv study using LLM-written
                 Revit scripts for ventilation and area rules) show the check is feasible, but they are
                 prototypes, not tools.
               - I did not find a free, browser-based tool that reads an IFC and checks light AND ventilation
                 per room against an editable local bye-law table, with a proposed fix. SunForm (browser,
                 IFC) does solar exposure only. Verify before any "nothing like it" claim.
Extends:     Plot Pilot (bye-law rules per plot), Area Statement Pro (areas for the approval sheet), Plan
             Passer (authority submission pack), Sun Compass (orientation and daylight), Drain Line (toilet
             ventilation shafts), Flush Fit (architecture vs structure), Warning Doctor (live model health),
             and cad2bim's own QA checks and 3D viewer.
```

### Description

**The pain.**
- The architect or modeller measures each window, divides by the floor area, and types the result in an Excel
  or on the drawing. One revision later the numbers are stale.
- Toilets, kitchens and staircases have their own rules (a ventilator, a shaft, an openable part). They are
  the usual miss.
- The fix is trial and error: widen a window, check again, find the wall has a column behind it.

**What Window Warden does.**
1. **Reads the rooms.** Each IfcSpace gets its type (bedroom, living, kitchen, toilet, store, staircase) from
   its name or a one-click mapping, its floor area, and its external walls.
2. **Finds the openings that count.** Windows and doors in a wall that faces open air, a courtyard or a
   ventilation shaft, with the openable part and the glazed part measured separately. A window that opens
   onto another room, a lift lobby or a closed shaft does not count, and the report says why.
3. **Applies an editable rule table.** Required light area and required ventilation area as a fraction of
   floor area, minimum ventilator size for toilets, minimum distance to open air, per room type. The table
   ships EMPTY of authority claims: starter rows are marked amber "example, set from your bye-laws (NBC or
   state/local rules)" and the user saves the table per city. The tool never asserts a legal value.
4. **Shows a traffic light.** Green, amber (within 10 percent of the limit) and red per room, on the 3D
   model and in a table. Click a room: required vs provided, which opening counts, which does not, and why.
5. **Proposes the smallest fix.** Candidates in order of least disturbance: widen or heighten an existing
   window within wall and structure limits (it reads columns and beams so it does not suggest a window
   through a column), add a ventilator, add a window to another external wall, or flag "needs a shaft".
   One click applies it as a draft (a ghost in 3D) the architect accepts or rejects.
6. **Repeats for typical floors.** Check one typical floor, apply to all floors with the same plan, flag any
   floor that differs.
7. **Outputs.** The authority sheet (rooms, required, provided, pass) as Excel and PDF; a DXF of the plan with
   room tags and ratios; the red-room list as BCF issues for the architect.

**Example.** A 3-bedroom flat: bedroom 2 is 11.2 m² with a 1.0 m² window. The rule table in use needs a larger
area, so the room is red. Window Warden shows that widening the window by 300 mm clears the limit and a
column sits 450 mm away, so the change is allowed; the room turns green. The attached toilet shows red because
its only opening goes to the lift lobby; the fix offered is a ventilator to the duct shaft on the other
side. (Numbers are illustrative. Real values come from the user's table.)

### Implementation

Fits the existing stack: IFC read by web-ifc, the 3D viewer, QA checks, IFC writer, DXF writer.

1. **Room and opening read** (TypeScript, `packages/engine`): IfcSpace boundaries (IfcRelSpaceBoundary when
   present, else a geometric test: the wall segment inside the space outline), IfcWindow and IfcDoor
   dimensions (OverallWidth, OverallHeight, with IfcWindowLiningProperties and panel openings for the
   glazed and openable parts where the family writes them; otherwise the whole opening, flagged amber).
2. **Outside test**: ray from the wall's outer face; open air if it escapes the building footprint before a
   solid, shaft if it lands in a space tagged shaft or void, room if it lands in another space. Balconies
   and chajjas are read as "semi-open" and handled by a rule row the user can switch.
3. **Rule engine** (a small JSON table, no code per city): `{roomType, lightFraction, ventFraction,
   minOpening, mustFaceOpenAir}`. The same table drives QA and the sheet. Tables export and import, so a team
   shares one per authority.
4. **Fix search**: a bounded search over window width and height steps and sill height, checking collision with
   columns, beams, lintels, and the wall's own length, and re-running the rule. It ranks by the smallest area
   added. No AI model is needed.
5. **Draft edits**: written as an IFC change set the web app shows as a ghost; accept writes the new
   IfcWindow size or a new IfcWindow. The Revit bridge (existing) can push the accepted sizes back as
   parameter edits.
6. **Outputs**: Excel (existing exporter), PDF sheet, DXF, BCF.
7. **Test plan** (before any claim): take three finished plans and compare the tool's per-room numbers
   against the architect's hand sheet; record agreement, mismatches and why; time the hand method and the
   tool on the same floor. Only then publish a time-saving figure.
8. **Privacy**: runs in the browser; the model never leaves the device.

Effort (estimate, not measured): the read and the check is a small build; the fix search and the typical
floor logic is the larger part. Order: read and traffic light, rule table, sheet, then fixes.

### Future update

- **Daylight depth:** add an average daylight factor screening (room depth, window head height, outside
  obstruction angle) on top of the area rule, clearly marked as screening.
- **Orientation and glare:** combine with Sun Compass to flag west-facing glazing and suggest chajja depth.
- **Cross ventilation:** check that a flat has openings on two sides, and draw the airflow path through it.
- **Toilet and kitchen shafts:** size the shaft from the number of rooms it serves (with Drain Line).
- **Live while modelling:** the Revit add-in shows the traffic light in a dock panel as walls and windows move.
- **Authority packs:** rule tables for common Indian cities and other countries, each marked with its source
  and date and reviewed by a local professional before it is shared.
- **Hospital and school modes:** different room types and rules loaded from the same table format.

Sources: [Autodesk Community: integrated natural light and ventilation calculator request](https://forums.autodesk.com/t5/revit-architecture-forum/feature-request-integrated-natural-light-amp-ventilation/m-p/12458698), [Xinaps Daylight Ratio Evaluator](https://www.ibpsa.us/best-directory/xinaps-daylight-ratio-evaluator-2/), [Naviate Daylight](https://revitaddons.blogspot.com/2018/09/naviate-daylight.html), [arXiv 2506.20551: LLM-driven code compliance checking in BIM](https://arxiv.org/html/2506.20551v1), [AECB daylight guidance](https://aecb.net/aecb-daylight-guidance/).
