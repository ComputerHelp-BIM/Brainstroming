# 20261129 Idea: Takt Train — the model is cut into work zones per floor, each trade becomes a "wagon" that moves zone to zone at one rhythm (takt), and a line-of-balance chart shows where trades collide or wait. Crew sizes come from the model's quantities. Drag one takt slider (say 5 days to 4) and the handover date, labour peak and 4D replay all move.

## Entry 1

```
date-time:   2026-11-29 (scheduled run, UTC; fourth idea of the day)
idea name:   Takt Train (zone-based takt plan and line-of-balance from the model, in the browser)
potential:   High for repetitive buildings (towers, hostels, hospitals, housing, hotels), which is most of
             what an Indian BIM team models. Reasons:
             - A normal bar-chart schedule says WHEN a task runs. It does not show that the carpenters and the
               bar benders both arrive at the same slab zone on day 12, or that masons wait three days for a
               zone that is not struck yet. Takt shows this as a picture: every trade is a diagonal line, and
               crossings are clashes in time.
             - The model already holds what takt planning needs and nobody types in: the zones (grid bays,
               pour strips, flats), the quantity per zone per trade, and the sequence rules (columns, then
               slab, then block work).
             - Takt and Last Planner are steady LinkedIn topics among lean-construction people. A short clip of
               a slider moving and the whole tower finishing two months earlier is a natural post. This is a
               guess about interest, not a measured trend.
             - Time saved (estimate, NOT measured): a first takt plan for one typical floor cycle is a workshop
               of several hours with sticky notes, then a day to turn it into a schedule. The first test
               (below) measures this against one past project before any figure is quoted.
             Market check (2026-11-29, one standard web search; not exhaustive, so "I did not find one", not
             "none"):
               - Touchplan and Tactplan are paid, quote-based or per-user subscriptions (one review lists
                 Tactplan at about EUR 99 per user per month; the page was a third-party listing, check the
                 vendor's own page). Vico is a paid 5D tool with location-based scheduling.
               - I did not find a free, browser-based tool that builds the zones and quantities from an IFC
                 and files nothing to a server. IFC import and line-of-balance support were not confirmed for
                 any of them by this search. Verify before any "nothing like it" claim.
Extends:     Schedule Spark (builds the whole-building schedule: Takt Train is its rhythm layer for repeated
             floors), Crew Curve (manpower histogram: takt makes it flat by design), Pour Planner (pour
             strips become zones), Tower Stacker (one unit repeated), Cube Clock (strike times set the
             minimum takt), Night Shift and Sky Slot (shift and weather effects), and cad2bim's own 4D
             timeline and 5D cost (docs/design/4d-simple.md, next-milestones.md).
```

### Description

**The pain.**
- The planner draws a bar chart. The site engineer says "the slab cycle is 7 days" because that is what the last
  site did. Nobody checks whether the trades behind the slab have a zone to work in on day 8.
- Hand takt planning means sticky notes on a wall and a day of re-typing. It is done once, at the start, and
  dies at the first change.
- The question every owner asks is "if I add one more shuttering set, when do I hand over?" Today that is an
  afternoon of rescheduling. It should be one slider.

**What Takt Train does.**
1. **Zones.** From the model: pour strips or grid bays per floor (Pour Planner's split), or flats and cores for
   housing. The user can drag a zone line; quantities follow.
2. **Wagons.** Each trade is one wagon: shuttering, rebar, MEP sleeves, pour, strike, block work, plaster,
   waterproofing, tiles, paint. Order rules are a short editable list ("rebar after shuttering, pour after
   rebar").
3. **Rhythm.** The takt is one number (days per zone). A wagon needs zone quantity divided by that trade's
   output per day divided by takt, giving a crew size per wagon. The output norms are the user's own table
   (a starter sheet is shown amber as an assumption, never a hidden default).
4. **Line-of-balance chart.** Floors or zones on the vertical axis, days on the horizontal, one line per trade.
   Lines that cross are red (two trades in one zone). Gaps between lines are yellow (a trade waits). A buffer
   per wagon is a draggable slack.
5. **Slider.** Drag the takt from 5 to 4 days: the chart, the end date, the crew peak and the 5D cash curve
   update at once. Add a second shuttering set: the takt for that wagon halves and the chart shows the next
   bottleneck.
6. **4D replay.** The plan plays on the 3D model, zone by zone, so the client sees the "train" moving up the
   building.
7. **Exports.** PNG and PDF of the chart, an Excel with live formulas (crew = quantity / (output x takt)), and
   an MS Project or P6-importable CSV so the planner can keep their own tool.

**Example.** A G+12 tower, 4 pour strips per floor, 6 trades. A 7-day slab cycle runs as 7 days x 13 floors.
Takt Train shows the rebar wagon idle for 2 days per zone and the carpenters crossing the bar benders in
strip 3; at a 5-day takt with one extra formwork set the frame finishes earlier. The numbers here are
illustrative; the real ones come from the first test.

### Implementation

Fits the existing stack: IFC read by web-ifc, the 4D timeline and 5D cost already in cad2bim.

1. **Zone builder** (TypeScript, in `packages/engine`): group elements by level and by strip or grid bay using
   the existing storey and grid data; per-zone quantities from the BOQ code (concrete m3, steel kg, shuttering
   m2, block m2).
2. **Takt solver:** a small pure function: wagons, zones, takt, norms, buffers in; start and finish per
   wagon-zone, crew per wagon, collisions and gaps out. It is a deterministic forward pass, no AI and no
   solver library, so it runs in a worker and re-solves in milliseconds on slider drag.
3. **Chart:** SVG in React with the design-system tokens (colours from tokens only); the same data feeds the
   existing 4D player by writing the Phase and Stage per element, as 4d-simple.md defines.
4. **Excel and CSV out:** formulas, not pasted values, so the QS can audit. A "Number Proof" style card
   (see that idea) can explain any crew number.
5. **Privacy:** everything runs on the device; no file leaves it unasked (the project rule).
6. **Agent helper (MCP):** `takt.solve(takt_days, extra_sets)` so an AI agent can answer "what if" questions.
7. **First test (before building):** take one finished project with an as-built schedule. Rebuild its floor
   cycle in a spreadsheet using the solver's rules, and compare the predicted crossings and waits with what the
   site actually recorded. Write down only the numbers; keep the drawings out of git.

### Future update

- **Actuals loop:** daily progress (Bill Painter, Chat to Model) is dropped onto the chart, so the planned and
  real lines show drift per zone, and a "recover takt" suggestion appears.
- **Weather and shifts:** rain days and night shifts (Sky Slot, Night Shift) bend the lines.
- **Procurement link:** each wagon's start gives the date by which steel, shuttering and tiles must be on site.
- **Cost of speed:** 5D adds the price of an extra set or shift against the finish-date gain, so the slider
  shows the break-even point.
- **Last Planner view:** the weekly look-ahead per zone as a printable sheet for the site meeting.
- **Library of takt templates:** typical cycles for tower, hostel, hospital and housing, saved as .c2t templates.

Sources: [Touchplan listings](https://www.getapp.com/all-software/a/touchplan-io/), [Tactplan listing](https://www.itechguides.com/products/tactplan-schedule/).
