# 20261203 Idea: Rail Run — click the open edges and get every balcony, terrace, stair and window-grill railing laid out in 3D to NBC height and gap rules, anchors checked against the slab rebar, then a fabrication cut list, paint area and a "kid-climb" replay

## Entry 1

```
date-time:   2026-12-03 (scheduled run, UTC)
idea name:   Rail Run (code-checked railings, guards and grills from the open edges of the model)
potential:   High, and daily. Every residential and commercial project has hundreds of metres of railing
             (balconies, terraces, stair flights, ramps, lift-lobby edges, parapet grills, window grills),
             and it is the part of the model that is modelled last, by hand, differently by each modeller.
             Typical pain: Revit railings are path-based sketches that break when a slab edge changes;
             heights and gaps are not checked; the fabricator gets a PDF and re-measures on site; the
             base-plate anchor is drilled into the slab edge without knowing where the bars are.
             (Time and cost lost are my estimate from how projects usually run; not measured. The first
             test should time one real tower's railing set, by hand and with the tool.)
             Why "wow": click "Find open edges" and every unprotected edge in the building lights up red.
             One click and railings grow along them. Then a 100 mm ball rolls through the gaps and a small
             child figure tries to climb the horizontal bars. Safe edges go green, failed ones stay red
             with the reason.
             Overlap check (2026-12-03, keyword search of the 183 files; searched, not every file read):
               * Stair Smith (20261021): stair body, waist slab, rebar; railing is a passing mention.
               * Edge Guard (20261024): TEMPORARY construction guardrails and nets for site safety. Rail Run
                 is the PERMANENT railing of the finished building.
               * Window Wright (20261030): door and window joinery; grills are not its scope.
               * Access Pass (20261107): ramp handrail height for barrier-free rules only.
               * Rain Run (20261024), Odd Bits (20261128): parapet and kerb as concrete; not the railing.
               * No file covers guard height, gap rules, anchors vs rebar or a railing cut list as its main
                 subject.
             Market check: I did not run web searches in this run, so I cannot say what exists. What I know
             from general knowledge, unverified: Revit has railing families and path tools but does not
             check code or anchors; some fabricator software (for steel and glass) takes dimensions from
             drawings, usually paid. The first step of any build is a proper search and a price check.
             LinkedIn / Instagram: not measured. The "ball and child test" is a short, visual reel idea;
             whether it trends is a guess.
Extends:     cad2bim native editing, the QA engine (rules), the BOQ and BBS engines, the rebar model,
             Drawing Autopilot (sheets), Tag Tamer (marks). Pairs with Stair Smith, Access Pass,
             Cut Check and Number Proof.
```

### Description

**The pain.**
- Open edges are found by eye on drawings. One missed balcony edge or a 1.5 m gap is a safety and approval
  issue found late.
- Heights and gaps differ by place: guards at slab edges, stairs, ramps and where the drop is small.
  Modellers carry the numbers in their head or from an old email.
- A railing is drawn once as a symbol and counted by hand for the BOQ. A change in a slab edge means a
  re-draw.
- On site, the fabricator measures again because the drawing is not dimensioned along the real edge.

**What Rail Run does.**
1. **Open-edge finder.** It walks the floor-slab outlines, openings, stair flights and ramps, subtracts
   walls and parapets that already protect the edge, and lists every remaining drop as an edge with its
   length and drop height. Edges under a set drop height (default from the chosen code; the person can
   change it) are ignored.
2. **Rules as a pack, not hard-coded.** A small rule file says: guard height by use, maximum gap, whether
   horizontal bars that a child can climb are allowed, handrail height on stairs and ramps. The default
   pack is written from the National Building Code of India as I understand it and **must be checked by
   the person against the current code text before use**; I have not looked the numbers up in this run, so
   none are quoted here. Other countries and local bylaws are other packs.
3. **One click lays the railings** along the chosen edges from a type library: MS flat bar, MS pipe,
   SS pipe, glass with spigot, glass with handrail, concrete or brick parapet with a coping rail, window
   grill. Posts are spaced by the type's rule, corners and stair slopes are handled, and the railing
   follows the edge if the slab edge moves.
4. **Sphere and climb test.** A 100 mm ball (value from the rule pack) is dropped through the railing in a
   physics-light replay; any gap it passes through is marked. A child figure checks whether horizontal
   members form a ladder. Failed spots stay red with a one-line reason, and a "fix" button changes the
   spacing or adds a bar.
5. **Anchor vs rebar check.** For each post base plate or core-drilled anchor, the tool reads the slab-edge
   and parapet rebar from the model and shows whether the anchor hits a bar. It then offers the nearest
   position that clears the bars, or flags "needs engineer" where there is no room. If the model has no
   rebar there, the line says "not checked" instead of a green tick.
6. **Fabrication pack.** One sheet per railing type with: cut list (posts, rails, infill, plates, lengths
   in mm), weight, paint or galvanising area, glass sizes and thickness, anchor count and size, and a
   numbered plan with a mark on every run. The same data goes to the BOQ as running metres, kg and m2,
   and to Excel for the fabricator's quote.
7. **Site dimension check.** After the slab is cast, the person (or a phone scan, later) enters or imports
   the as-built edge lengths. Rail Run compares them with the model and marks runs that must be cut to site
   size, before the fabricator makes them.

**What it does not do.** It does not design the railing for load or approve the code; the person owns the
rule pack and the engineer owns the load. Each line says what was checked, by which rule and which value.

### Implementation

- **Open edges.** From the IFC slabs, openings, stairs and walls in the model: a 2D boolean per level on
  the slab outline minus the wall footprints, then a drop check from the level below (or ground). A good
  first spike: one floor of a real project and a count of edges found against a by-eye count.
- **Railing as parametric data, not a drawing.** A railing is "path + type + rule values". Geometry is
  generated from that, so a changed slab edge regenerates the railing. It exports as IFC railing entities
  with a property set, so Revit and others read it.
- **Rules and tests.** A rule is a function (railing, edge) → pass, fail and reason. The sphere test is
  geometry: can a sphere of the given size pass between members? The climb test checks horizontal member
  heights against a ladder window. Both run per run, in the browser, in a worker. Their speed is not
  measured yet.
- **Anchor check.** Reuse the rebar model and the Cut Check ray test: a cylinder (the anchor) against the
  bars near the slab edge. Only valid where the model has rebar; otherwise "not checked".
- **Fabrication pack.** Reuse the BOQ engine for quantities, the Drawing Autopilot for the sheet, and the
  workbook writer for Excel.
- **Phases.** (1) Open-edge finder and a report of lengths. (2) Railing types, auto-lay and BOQ.
  (3) Rule pack, sphere and climb tests. (4) Anchor vs rebar. (5) Fabrication sheets and the site check.
- **Trial first.** Take one finished tower. Count open edges by hand and compare. Check ten railing runs
  against the site. Time the hand work against the tool. Do not claim hours saved before that.
- **Risks.** Code numbers wrong or out of date (mitigation: rules live in a pack that the person reviews;
  none is hard-coded; the pack shows its source and date); open edges missed where slabs are modelled
  coarsely (mitigation: the finder lists what it could not read); anchors trusted where rebar is not
  modelled (mitigation: "not checked" is its own state, never green).

### Future update

- **Phone as-built scan:** walk the balcony edges with a phone, and Rail Run updates the cut list to site
  dimensions.
- **Glass and aluminium vendors:** import a vendor's section and hardware library, so the cut list uses real
  part codes and the quote comes straight from the model.
- **Wind and crowd load screen:** a light screen of post spacing against a design load from the pack, marked
  as a screen, not a design.
- **Look and cost options:** swap MS flat bar for glass or SS and see the cost and weight change (links to
  Mood Swap and Carbon Lens).
- **Handover:** paint and maintenance cycle per railing run, as an asset list (links to Handover Hub).
- **Same-Same:** edit one typical balcony railing and apply it to all matching flats.
