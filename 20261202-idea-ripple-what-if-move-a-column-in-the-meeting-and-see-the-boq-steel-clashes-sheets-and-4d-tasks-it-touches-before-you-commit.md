# 20261202 Idea: Ripple — "what if we move this column 450 mm?" Answered in the meeting, not next Tuesday: drag it in a sandbox and see the BOQ, steel, spans, clashes, sheets and 4D tasks it touches before you commit

## Entry 1

```
date-time:   2026-12-02 (scheduled run, UTC)
idea name:   Ripple (a what-if sandbox for any structural change: try it, see everything it touches, then
             Apply or Discard)
potential:   High, and daily. Every modeller hears this in every coordination meeting: "Can we shift this
             column to fit a car?", "Can this beam be 100 mm shallower?", "What if we drop this wall?"
             The honest answer today is "I will check and come back", because the check means editing the
             model, re-running the BOQ, looking for clashes, and then undoing it all. A typical what-if
             therefore costs half a day and a decision is delayed a week. (Time lost is my estimate from
             how coordination meetings usually go; it is not measured. The first test should time ten real
             what-ifs on one past project, by hand and with the tool.)
             Why it makes people say "wow": the model changes live in front of the client, and the numbers
             next to it move. Move the column and the car-park count goes from 41 to 42, the beam span
             goes from 6.1 m to 7.0 m, steel goes up 380 kg, one sleeve now hits the new beam and 3
             sheets need re-issue. Then press Discard and nothing happened.
             Overlap check (2026-12-02, keyword search of the 183 files; searched, not every file read):
               * Change Radar (20261014): compares two finished revisions AFTER the change was made.
                 Ripple is the BEFORE: a try-out you can throw away. Ripple reuses its delta engine.
               * Flush Fit (20261023): checks one thing (does the column fit the architecture). Ripple is
                 general: any edit, every effect.
               * Floor Face-Off (20261120): compares slab systems the person chooses. Ripple is for a
                 small edit to the existing model.
               * Same-Same (20261124): edit one flat, apply to all. Ripple can hand its result to it.
               * Quake Preview (20261113) and Sag Sense: one effect each (twist, deflection). Ripple
                 calls them as "effect rules" when they exist.
               * "what-if" appears in 29 files, almost always as a slider on one parameter inside one
                 idea (plinth level, tank size). None is a general edit sandbox. The word "ripple" and
                 "impact of a change" appear only in passing.
             Market check (2026-12-02, two standard web searches; not exhaustive, so "I did not find
             one", not "none"):
               - Revit add-ins and tools that I found compare saved states after the fact: Metamorphosis
                 (free, open source, compares two models and colours new, geometry-changed and
                 parameter-changed elements), snapshot-diff scripts, and Autodesk Model Analytics
                 Essentials (April 2026: what changed between syncs, when and by whom). None previews an
                 edit before it is committed.
               - Research, not products: a 2022 ISPRS paper (Dynamo scripts for clash, cost and change
                 detection, results sent to a separate estimating tool), BIM-ISICO (a change-order
                 impact system with colour-coded 3D), and a May 2026 preprint on BIM change orders with
                 4D/5D (not peer reviewed). A 2025 thesis prototype updates quantity and price after each
                 change. I found no published tool used live in a design meeting.
               - Commercial cost tools (Autodesk Assemble, RLB cost work) are reviewed from vendor pages
                 only; their claims are marketing-grade and I did not check prices or features.
               - LinkedIn / Instagram: I could not measure trends. The format (drag a column, numbers move,
                 Discard) suits a 20-second screen-recording reel; whether it trends is a guess.
               Sources: github.com/mattmas/Metamorphosis, autodesk.com/blogs/aec/2026/04/07/
               autodesk-model-analytics-essentials, isprs-archives.copernicus.org (XLVIII-4/W4-2022, p.67),
               preprints.org/manuscript/202605.1272.
Extends:     cad2bim native editing (Move, Align, locks, undo), datums and constraints, BOQ and BBS engines,
             QA engine, 4D sequence, sheets, project versions ("options"). Pairs with Change Radar,
             Number Proof, Fix Queue, Clash Sorter, Same-Same, Issue Desk and Model Capsule.
```

### Description

**The pain.**
- A change request arrives in a meeting, a call or a WhatsApp message. Nobody knows what it touches until
  someone edits the model and looks. Often the real cost shows only on site.
- The modeller's worry is "if I try it and it is bad, can I get back?" So they copy the file, edit, check by
  eye, and delete the copy. The check is the slow, error-prone part: BOQ, bar schedule, clash, spans,
  sheets, the schedule.
- The architect, the structural engineer and the client each see only their own side of the change. The
  effect on the others is learned later, as an RFI.

**What Ripple does.**
1. **Sandbox.** The person presses "Try" and picks any normal edit: Move, Align, change a section, change a
   level, delete, add a wall. The edit happens in a throw-away layer. Nothing in the saved model changes
   until "Apply". "Discard" removes it. (Same idea as a Git branch, for one edit.)
2. **Ripple panel.** Within seconds a short list shows, for each effect, before and after, with a plain
   sentence:
   - **Quantities:** concrete m3, formwork m2, steel kg (from the BBS), cost at the project's rates.
   - **Structure:** spans and depths of the beams and slabs that now carry load differently; columns that
     lose or gain tributary area; the span-to-depth screen (Sag Sense) and the twist screen (Quake Preview)
     if those rules are on. Marked as screens, never as a design check.
   - **Fit:** parking count, door swing, clear width of a corridor, headroom (if rules are defined).
   - **Clashes:** new clashes with services, sleeves and openings; clashes the edit removes.
   - **Documents:** which sheets, schedule rows and marks now differ, i.e. what must be re-issued.
   - **Programme:** which 4D tasks hold the changed elements and whether any is already poured or started.
   - **People:** who must be told (the owners of the touched elements, if the project lists them).
3. **Ripple map in 3D.** Touched elements glow in rings: red for the edit, amber for direct neighbours,
   yellow for second-order effects. A "distance" slider shows how far the effect reaches.
4. **Compare tries.** Keep up to four tries side by side ("move 450 east", "move 300 east and deepen the
   beam"). One table shows each try's cost, steel, fit and clashes. The person picks one and applies it.
5. **Change note.** "Apply" writes a short change note: what was done, why (typed or spoken), the numbers,
   the date and who asked. It goes in the project history and can be exported for the consultant as an
   Excel or PDF page, or as a BCF issue.

**What it does not do.** It does not design or approve anything. Structural effects are screens and say so.
Every number can be clicked to the elements behind it (Number Proof). If a rule is missing, the line shows
"not checked" instead of a green tick.

### Implementation

- **The sandbox is a copy-on-write layer.** The edit commands already exist as pure functions with undo
  (Move, Align, Delete, section change). Ripple runs them on a second, light overlay of the model: only
  the changed and affected elements are copied. Saved bytes do not change until Apply, which replays the
  same commands as one undo step.
- **Effects run as small rules, each with a "before" and an "after".** Quantities (BOQ, BBS) already
  exist; a rule is a function (model) → numbers, so running it twice and subtracting gives the delta. Reuse
  Change Radar's delta engine and Number Proof's element links. Rules that are slow (clash, 4D) run on the
  touched elements and a margin around them, not the whole model.
- **Which elements are "touched".** A graph built once on open: what rests on what (beams on columns, slabs
  on beams), what is hosted in what (doors in walls), what is tied to what (Align locks, grid and level
  attachments). A change walks the graph outward; the walk depth is the ripple distance.
- **Speed.** Target: first answer under 3 seconds on a floor of a typical building, the rest filling in
  after. Not measured yet; the first spike should measure it on a 100,000-element model before any promise.
- **Interface.** A "Try" toggle in the top bar turns the screen amber so nobody forgets they are in a
  sandbox. The Ripple panel docks like the QA panel. Files stay on the device; no model leaves the browser.
- **Revit side.** For Revit users, the Bridge can run the same try as a Revit transaction group that is
  rolled back, and send only the numbers to the panel. That is a second phase and needs a test on real
  Revit models, because rollback of some edits is not clean.
- **Phases.** (1) Quantities and cost delta for Move and section change, report only. (2) Ripple map and the
  touched-element graph. (3) Clash, sheet and 4D effects. (4) Compare tries, change note and BCF export.
  (5) Revit rollback mode.
- **Trial first.** Take one finished project and ten past change requests with known outcomes. Replay
  them: do the numbers match what was found later? Time the hand method against Ripple. Do not claim
  hours saved before that.
- **Risks.** Users may treat a screen as a design check (mitigation: every structural line is labelled a
  screen and cites the rule); rules out of date with a changed model (mitigation: effects recompute on
  every edit and show their time stamp); effects that cascade a long way (mitigation: a distance limit
  and a "show more" button); trust (mitigation: Discard is always one click, and the saved model is never
  touched until Apply).

### Future update

- **Voice in the meeting:** say "move column C7 half a metre east" and the try appears; "keep" or "drop it".
- **Auto-suggest:** after a try, the tool offers one repair for the worst effect ("deepen B14 by 50 mm to
  keep the span-to-depth screen green"), shown as another try.
- **Reverse what-if:** "I need one more car here, what are the cheapest changes?" Ripple searches small
  moves and ranks them by cost and number of effects.
- **Client mode:** a read-only link in Model Capsule where the client can try two or three limited moves
  and see only cost and fit, with the engineer's rules locked.
- **Learning:** keep every applied change note, so the team can search "last time we moved a column near
  the lift core, what did it cost?" (links to Deja Model and Repeat Offender).
- **Batch ripple:** run a list of requested changes from a revision email (Chit Edit) as one combined try
  and show the total effect before any is applied.
