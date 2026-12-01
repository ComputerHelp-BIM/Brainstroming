# 20261201 Idea: Friday File — one click turns the week's model work into the status report your client and boss ask for: what changed (3D before/after), QA and clash burn-down, steel and concrete delta in rupees, 4D plan vs actual, and next week's look-ahead, as a PDF, a WhatsApp card and an Excel sheet

## Entry 1

```
date-time:   2026-12-01 (scheduled run, UTC)
idea name:   Friday File (weekly BIM status report built from the model's own history, in the browser)
potential:   High for every BIM lead, coordinator and project engineer. Reasons:
             - Every BIM team owes someone a weekly report (client, PMC, main contractor, own management).
               It is written by hand on Thursday night: screenshots pasted into Word, counts typed from
               a clash list, quantities copied from Excel. It saves the modeller no modelling time, but it
               eats the lead's time every single week, and it is the same job on every project.
               (Hours per week are NOT measured; the first test times it on two real projects.)
             - The bank has the parts but not this deliverable. I searched the 178 existing ideas by
               keyword: "weekly report" appears in none; Change Radar (revision diff and BOQ delta),
               Model Pulse (who built what), Fix Queue (one issue inbox), Delay Detective (4D plan vs
               actual), Ready Board (3-week look-ahead) and Cash Curve (cash flow) each give one number or
               one screen. Nobody joins them into the page that is actually sent. Checked by search of the
               folder, not by reading every file.
             - Trust is the real gain: a report made from the model's saved versions cannot drift from the
               model. A hand report says "columns done on L5"; this one shows the 41 columns, by id, and
               the three that changed after the last check.
             - Wow clip for LinkedIn/Instagram ("AI writes your weekly report" is a trending theme; the
               interest is a guess, not measured): press one button, a 10-second reel of the week plays in
               3D (green added, amber changed, red ghost deleted), then a one-page card with five numbers
               drops into a WhatsApp-sized image.
             Market check (2026-12-01, one standard web search; not exhaustive, so "I did not find one",
             not "none"):
               - Teams build weekly QA/QC reports by custom pipelines: one award write-up describes Dynamo
                 rules plus cloud models and a dashboard; Ideate BIMLink is used to copy summary values to
                 a reporting spreadsheet; Autodesk's own BIM View is an in-house macro and web dashboard.
                 Sources: buildingtransformations.org (EllisDon award), ideatesoftware.com (Evolve case
                 study), autodesk.com (BIM View, AU 2020). I did not check prices or current features.
               - I did not find a free tool that reads the saved model versions and writes the weekly
                 report itself, with 3D before/after and a quantity delta, without uploading the model.
                 Verify before any "nothing like it" claim.
Extends:     cad2bim Project versions (docs/design/project-versioning.md: history, compare, BOQ/BBS
             deltas), revision timeline, QA, BOQ/BBS, 4D, and the documents package (PDF, Word and Excel
             writers, SVG). Pairs with Change Radar, Fix Queue, Delay Detective, Ready Board, Model Pulse.
```

### Description

**The pain.**
- The lead rebuilds the same report each week from five places: the model, the clash tool, the issue list, the
  schedule and the BOQ sheet.
- Numbers go stale between Thursday night and the Monday meeting; nobody can say which version a number came
  from.
- A modeller who did a lot of invisible work (fixes, clean-up) gets no credit; a late change is noticed only when
  the client asks.

**What Friday File does.**
1. **One button, one week.** It compares the project's version at the start of the period with now (or any two
   saved versions; a week is the default). No new data entry: it reads what the project already keeps.
2. **What changed.** Added, changed and deleted elements by level, discipline and type, with 3D before/after
   thumbnails of the three biggest changes and a list the reader can click to fly to the element.
3. **Checks.** QA and clash/issue counts: opened, closed, still open, oldest open, and a burn-down over the
   last N weeks. Each open item keeps its link back to the element.
4. **Quantities and money.** Concrete, steel and formwork delta from BOQ/BBS between the two versions, in the
   unit and (if rates are set) in rupees, with a plain "why": "beams B12-B18 deepened".
5. **Progress.** If a 4D schedule exists: planned vs actual for the week, the tasks behind, the model elements
   they point to. If not, the section says "no schedule" instead of being left out silently.
6. **Look-ahead.** The next two weeks of tasks from the schedule and what each still needs (drawing, BBS, an
   unresolved issue), taken from the same readiness data as Ready Board.
7. **Honest footer.** What was NOT checked: rules that were off, models not loaded, issues from tools not
   connected. A report that hides gaps is worse than none.
8. **Written in plain English.** A short summary ("12 columns added on L6, steel up 2.1 t, 4 clashes closed,
   2 new, schedule 3 days behind on L5 slab") built from the numbers. No claim without a number behind it.
   Every sentence can be clicked to open the elements.
9. **Outputs.** A branded PDF (one-page summary, details after), a 1080-wide image card for WhatsApp or
   LinkedIn, an Excel sheet with the same numbers, a Word version for clients who edit, and a 10-second
   3D "week replay" video (the camera-moves-and-video item on the roadmap).

**Example (illustrative, not a real project).** On Friday the lead opens the project, picks "this week", and
gets: 58 elements added (L6 columns and beams), 14 changed, 3 deleted; steel +2.1 t, concrete +38 m3; open
issues 21 (down from 30); schedule 3 days behind on the L5 slab, the cause linked to a late drawing. The PDF
is sent in two minutes instead of two hours (the two hours is a guess, to be measured).

### Implementation

Fits the existing stack, and runs in the browser: the project never leaves the device.

1. **Data.** Use project versions (Git-style history in `project-versioning.md`) and diff by GlobalId; do not
   invent a second history. Until versions ship, a lighter path: a "mark this as week start" button that saves
   a snapshot of ids, hashes and quantities (small JSON) in the project file.
2. **Diff and quantities.** Reuse the revision timeline rules and the BOQ/BBS delta; the report is a view of
   data that already exists. New work is the weekly grouping and the burn-down series, kept as one line per
   week in the project (so history survives).
3. **Issues and QA.** Read from the same list the QA panel and BCF import use; a burn-down needs only
   open/closed dates, which BCF carries.
4. **4D.** Read plan and actual from the 4D window; where actuals are missing the section says so.
5. **Summary text.** Built from templates filled with the numbers (deterministic, testable). An optional AI
   polish through the existing chat feature uses the user's own key and is off by default; only the numbers
   are passed, never the model.
6. **Rendering.** Build one neutral report in `packages/documents`: the Word `Report` object, the sheet for
   PDF and SVG, `XlsxBook` for Excel, and a card drawn with the SVG writer. 3D thumbnails come from the
   viewer's own snapshot call.
7. **Settings.** A small JSON per project: period, which sections, logo and colours from the design system,
   rupee rates, who receives it (an email draft only; nothing is sent by the tool).
8. **Test plan before any claim.** Run it on two real projects for four weeks; compare its counts with the
   lead's hand report (clashes, elements, quantity); record the differences and the time of each method. Only
   then publish a time-saved figure.
9. **Privacy.** No upload; no data leaves unasked. Names of people appear only if the team switches that on
   (Model Pulse rules).

Effort (estimate, not measured): the weekly grouping, report layout and card are the core; the video and the
polish text come last. No new engine is needed.

### Future update

- **Client portal page:** the same report as a shareable single file (Model Capsule), with the 3D inside.
- **Multi-project roll-up:** a portfolio page for a BIM manager with many sites: red/amber/green per project.
- **Trend watch:** warn when the issue burn-down stops falling or steel rises three weeks in a row.
- **Meeting mode:** the report becomes the agenda; each item opens in 3D, and decisions are written back as
  issues (Meeting Mind).
- **Revit add-in:** one button in Revit saves the weekly snapshot and sends the report.
- **Regional templates:** formats asked for by PMCs and public clients, each with its source, filled in the
  user's own words.
