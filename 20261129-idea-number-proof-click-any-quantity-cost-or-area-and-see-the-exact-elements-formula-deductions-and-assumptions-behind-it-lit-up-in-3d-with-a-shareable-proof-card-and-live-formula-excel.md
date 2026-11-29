# 20261129 Idea: Number Proof — click any quantity, cost or area in the toolkit and see the exact elements, formula, deductions and assumptions behind it, lit up in 3D, with a shareable proof card and a live-formula Excel

## Entry 1

```
date-time:   2026-11-29 (scheduled run)
idea name:   Number Proof — "Never again say 'the software says so'." Every number the toolkit shows (BOQ quantity,
             BBS weight, area statement, cost, QA count, steel kg/m3 ratio) becomes clickable. One click opens a
             proof card: the elements that make it up (highlighted in 3D), the formula per element, deductions
             and wastage applied, rates used, every assumption (shown amber), and "what would change it". The card
             exports as a one-page PDF and as an Excel with live formulas, so a QS, a client or a consultant can
             re-add it by hand and get the same figure.
potential:   High. The most common time sink after any quantity or area is issued is not computing it, it is
             DEFENDING it: "why is your concrete 431 m3 and mine 412?", "where does 18.4 t of steel come from?",
             "is the staircase in this area or not?". Today the modeller re-opens the model, filters, re-sums, and
             writes an email; it is 30-90 minutes per query and 3-6 such queries a week per project (my estimate,
             not measured; to be measured in a pilot). Trust is also the real blocker for AI and automation:
             site engineers and clients do not accept an automated number they cannot check. A number with a proof
             is accepted in minutes, not argued for days.
             Trending angle: "explainable AI / trust but verify" and agentic BIM are the live LinkedIn themes
             (agents now read and change models; teams ask how to audit them). "Click the number, see the
             proof" is a 10-second reel: a BOQ cell is clicked, 38 columns glow in 3D, a formula column fills
             in, a PDF card drops out. Easy to understand, easy to share, no jargon.
             Market (from my own knowledge; prices not re-checked today): Revit schedules can show which
             elements are in a row but not the formula, deduction or assumption; Navisworks Quantification, Bluebeam
             and CostX show take-off lines but are paid and 2D/3D-viewer specific; Solibri can list the elements
             behind a check but not a hand-checkable calculation. No tool I know produces a click-through proof
             for every number across quantity, cost, area and QA in one place, free and on the device
             (to be re-verified before the build starts).
```

### Description

**The pain (daily life of a BIM modeller and QS).**
- A number is issued (BOQ, BBS, area statement, steel ratio). A day later someone disagrees by 3-5 %. Nobody can
  see whether the cause is a missing element, a deduction rule, wastage, a unit, or a different grade.
- The contractor's QS, the client's PMC and the consultant each re-measure by hand. The modeller is asked to
  "send the working", and there is none: it is inside the software.
- Assumptions hide in the number: a default cover, a guessed slab thickness, a deduction for openings below 0.1 m2,
  a wastage of 3 %. They are correct, but invisible, so they look like errors.
- Automated or AI-made numbers are not trusted on site because they cannot be checked quickly.

**The idea.** A **Proof layer** under every number, with five parts.

1. **Click any number.** In the BOQ, BBS, area statement, rate summary, QA count or ratio tile, the number is a
   link. A side card opens. No setup; it works on whatever is already on screen.
2. **Elements behind it.** The card lists every element that contributes (mark, level, grid, size, quantity), sorted
   by share, and the same elements glow in the 3D view. Click a row to fly there. Elements that were *excluded*
   (and why: "area under the deduction limit", "different grade", "hidden by filter") are listed in a second
   tab, so "why is my column not counted" is answered in one look.
3. **The formula, in plain steps.** For each contributing element: `b x D x L = 0.30 x 0.60 x 4.20 = 0.756 m3`,
   then the total, then deductions and wastage, then the rate and cost. Steps use the same rules the tool used
   (taken from the code path, not written separately, so card and number can never disagree).
4. **Assumptions in amber.** Every default or guess that touched the figure ("cover 25 mm: default", "slab
   thickness read from DXF note, not drawn", "rate: city factor 1.08") is listed with where it came from and a
   one-click "set it here" for the person to confirm. Shows the effect: "if cover were 40 mm, steel +1.2 %".
5. **Take it with you.** One-page **proof card** (PDF, with model name, date and software version) and an **Excel
   with live formulas** (not pasted values), so a QS can change one rate or one deduction and see the total move.
   A QR on the card opens the same proof in the browser (the file is shared by the person; nothing is uploaded
   by the tool).

**Reconcile mode (the wow).** Drop the other party's figure or Excel next to a number: "Contractor says 431 m3".
Number Proof lines the two element lists up and gives the gap in reasons, largest first: "+9.4 m3 beams counted
twice at column joints in their sheet; +6.1 m3 kicker not in the model; +3.5 m3 wastage 1 %". The modeller
answers the query with one card instead of an afternoon.

**Why it makes a "wow".** It turns the usual argument ("the software says so") into a two-minute, checkable
answer. It makes every other tool in this repo (BOQ, BBS, area statements, rate rockets, carbon, ratios) more
credible without changing them. And it gives AI agents a way to *cite* what they report.

### Implementation

How it can be built from what the repo already has. Read before writing: `docs/design/boq-window.md`,
`docs/api.md` and `docs/agent/protocol.md` (the 41 operations). I did not read the engine's BOQ/BBS code
line by line; everything below is to be verified against it before starting.

- **Core idea: results carry their working.** In `packages/engine` the BOQ, BBS, area and QA functions already
  sum per element. Change them to return, beside each total, a small **trace**: a list of
  `{ id, elementRef, inputs, steps, excluded? , assumptionIds[] }`. Pure data, no UI. The old totals stay the
  same byte for byte (a test compares totals with and without trace on the existing sample models).
- **Assumption registry.** One small module that every default registers into when used
  (`assume('cover', 25, 'default: IS 456 mild exposure')`), so the card can list them and the model can
  say where they came from. This also feeds the "Guess Gauge" idea
  (`20261117-idea-guess-gauge-...`): build the registry once, both use it.
- **Card (React, design system).** A dock panel using `packages/ui` components and tokens only; no helper text,
  per the design rule. 3D highlight reuses the viewer's selection/colour-by-set call that BOQ "By element"
  already uses. Numbers get one shared `<Provable>` wrapper, so adding a new tile later is one line.
- **Excel with live formulas.** Write the trace as rows (one per element) with real `=B2*C2*D2`-style formulas
  and named cells for rates and deductions. The BOQ Excel export already exists, so extend that writer; the
  proof workbook is "BOQ workbook + one sheet per proven number". Checked by opening in a spreadsheet engine and
  comparing the recalculated total with the tool's total (must match to the last digit shown).
- **PDF card.** The documents core (Rust, `packages/documents core` per `CLAUDE.md`) or the existing report
  print path; one page, tokens only. Version and model hash printed so a card cannot be mistaken for another
  model's.
- **Reconcile.** Reuse element matching by id from Change Radar (`20261014-idea-change-radar-...`) and the
  sheet-to-model matching from Bid Mirror (`20261106-idea-bid-mirror-...`): the "other figure" is just a
  second trace imported from Excel. Reasons are rules, tried in order: duplicate counting, missing element,
  different deduction rule, different wastage, rounding, unit. Anything left over is shown as "unexplained", never
  forced to zero.
- **Agent surface (MCP).** Add one read operation, `explain(number)`, to the catalogue in `packages/mcp/src/tools.ts`.
  An agent that reports "steel is 18.4 t" must be able to attach the proof id; the app's catalogue test then
  checks the operation is answered. Good for developer and agent experience at once.
- **Rules to respect.** Nothing leaves the device: proof cards and workbooks are files the person saves.
  No new dependencies unless MIT / Apache-2.0 / BSD / ISC / MPL-2.0; spreadsheet formulas are written by the
  existing writer, no GPL spreadsheet engine even for tests (check with the licence list). Windows: card file names
  must not differ only by case. People's drawings stay out of git; tests use synthetic models.
- **First version (smallest useful).** Concrete volume and steel weight in the BOQ By-element view only: click a
  number, list elements, show the formula and amber assumptions, 3D highlight. No PDF, no Excel, no reconcile.
  Pilot on two real projects; record: seconds to answer a "why this number" query with and without the card,
  and how many card figures matched a QS's hand check (report only measured values; state what is estimated).

### Future update

- **Every number.** Extend to area statement, carbon, ratio radar, rate analysis and the QA counts, one at a
  time, each behind the same `<Provable>` wrapper.
- **Signed proofs.** A hash of the trace stored in the proof card, so "this card matches this model version"
  can be checked later; useful for RA bills and authority submissions (links to Measure Right, Stage Stamp).
- **Proof diff between revisions.** "Concrete changed by +6.2 m3: these 14 elements, this deduction rule."
  Links the card to Change Radar's revision diff.
- **Client mode.** A read-only share link of one proof inside a model capsule (Model Capsule idea) so a client
  can check a number themselves.
- **Teach the juniors.** The card doubles as a learning aid: the same trace is the answer key for Dojo Drill
  exercises (`20261114-idea-dojo-drill-...`).
- **Reconcile templates.** Remember the reasons that explain the gap with a given contractor or QS, so the next
  query is answered in seconds (links to Repeat Offender).
