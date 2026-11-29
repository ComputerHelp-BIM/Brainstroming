# 20261129 Idea: Behind the Wall — a 2-minute phone video before the slab, wall or ceiling closes becomes a photoreal 3D capture pinned to the model element, so hidden conduits, sleeves and bars can be "x-rayed" years later

## Entry 1

```
date-time:   2026-11-29 (scheduled run)
idea name:   Behind the Wall — "Film it before you close it." The site engineer walks the room with a phone for two
             minutes before the slab is poured, the block wall is plastered or the false ceiling goes up. The
             toolkit turns the video into a photoreal 3D capture (a Gaussian splat), aligns it to the IFC with three
             taps on known points (grid crossings, column corners), and pins it to the exact element or room as a
             dated "hidden works record". Later, anyone clicks the wall, slab or ceiling in the 3D model, drags a
             slider, and the surface fades to show what was behind it on the day it was closed: conduit runs,
             plumbing sleeves, junction boxes, bars, embeds, services above the ceiling.
potential:   High. Hidden works are the most expensive thing to get wrong and the most poorly recorded. Every
             renovation, fit-out, new AC point, core cutting or leak repair starts with "what is inside here?" and the
             answer today is a guess, an old WhatsApp photo nobody can find, or a chipping of the wall. The same
             record settles disputes ("the sleeve was there, the plumber cut the bar") and gives the client a
             real as-built, not only the as-designed model. Estimated by me, not measured: 30-60 minutes saved
             per "what is behind this" query, and one avoided wrong drill or cut per building is worth far more
             than the whole effort. To be measured in a pilot.
             Trending angle: Gaussian splatting is the hot 3D topic on LinkedIn and Instagram (phone video
             to photoreal 3D, "NeRF but fast"), and construction reality-capture (progress walks, "digital
             twin") is the visible AEC use. The 10-second reel: a finished plastered wall in the model, a slider
             moves, the wall dissolves and the conduit and box layout appears, in real light and colour, inside
             the same IFC that the team already uses. Instantly understandable, no jargon.
             Market (from my own knowledge; prices and features not re-checked today, to be verified before the
             build): phone splat apps (Scaniverse, Luma, Polycam) make the capture but know nothing about the IFC.
             Site capture products (Matterport, OpenSpace, Cupix, Buildots, Doxel) align captures to a model and
             to a timeline, but they are paid subscriptions, mostly 360 camera or hardware based, and none that I
             know pins a capture to a single element as a queryable hidden-works record in a browser tool with no upload.
```

### Description

**The pain (daily life of a BIM modeller, site engineer and facility team).**
- Before pour, conduits, sleeves, embeds and cable trays are checked once on paper, then buried. A year later
  the modeller is asked "can we put an AC point here?" and the model shows only the structure and some
  intent, not what was really laid.
- Photos exist, but they are in phones and chats, unlabelled, with no position. Finding the right one costs
  longer than the question deserves, and a photo cannot be looked at from another angle.
- Site changes (a conduit moved 300 mm, a sleeve added late) never reach the model. The model is then trusted
  more than it deserves.
- Drilling, coring and chasing decisions rely on memory. See Cut Check
  (`20261116-idea-cut-check-...`): it answers from the model; this idea records the reality the model lacks.

**The idea.** A **hidden-works record** with five parts.

1. **Film.** A phone video, slow walk, two minutes per room or bay. The person uses any free splat app they
   like and drops the resulting file into cad2bim (`.ply`, `.splat` or `.spz`). cad2bim does not train
   the splat and nothing is uploaded; it only reads the file the person already made on their device.
2. **Three-tap align.** Tap three points in the capture that are also in the model (a column corner, a grid
   crossing, a slab edge). cad2bim solves scale, rotation and position, because a splat has no true
   scale, and shows the residual in millimetres. The error is printed on the record, not hidden.
3. **Pin.** The capture is attached to the element(s) or the room it covers (wall, slab, ceiling bay), with date,
   time, who filmed it, the stage ("before pour", "before plaster", "before ceiling") and a free note.
   A room can have several records over time.
4. **X-ray slider.** Select an element in 3D. A slider fades the model surface (the IFC wall or slab face) to
   reveal the capture behind it, or swaps to the capture fully. Tap a spot to drop a measured note
   ("conduit 25 mm, 180 mm below the top"), which lands in the IFC as a note on the element.
5. **Answer later.** Ask "what is behind this wall?" and get the list of records for that element, sorted by
   date, and the notes in them. An AI agent can answer through the existing agent helper, citing the record
   and showing the picture.

**Honest limits (kept on the screen).** A splat is a picture, not a survey. After three-tap align it is good for
"is there a conduit, roughly where, which way" and not for a 5 mm clash decision. The record says so, with the residual.
Where a decision needs millimetres (coring through a slab), the card says "needs scan or detector", and
links to Scan Check (`20261016-idea-scan-check-...`) or Cut Check.

**Why it makes a "wow".** A real, photoreal, dated record living inside the same model, opened with one
slider. It turns a phone into a hidden-works recorder, free for the site engineer, and is something a client
actually values at handover.

### Implementation

How it can be built from what the repo already has. Read before writing: `docs/design/next-milestones.md`
(PLY point clouds are read today, never written; "More to import"), `docs/architecture.md`,
`docs/agent/protocol.md`. I did not read the viewer's renderer line by line; everything below is to be verified
against it before starting.

- **New package, small and separate.** `@cad2bim/capture` (own version, starting 0.1.0), layered above `engine`
  and below `apps/web`, per the dependency rule. It owns: splat file reading, the three-point similarity
  transform, the record model, and the render pass. The IFC engine is not changed.
- **Reading.** `.ply` (the renderer already reads PLY point clouds, so reuse that parser's header handling),
  `.splat` (a flat binary of centres, scales, colours, rotations) and `.spz` (compressed; check its licence
  before using any decoder). Large files are read in chunks and stay on the device. Decode in a worker.
- **Rendering.** Draw the splats inside the existing three.js viewer, depth-sorted, as a custom pass beside the
  IFC meshes. An MIT-licensed splat renderer exists for three.js; evaluate it, and if its licence is not on the
  list in `CLAUDE.md` (MIT, Apache-2.0, BSD, ISC, MPL-2.0, Unicode-3.0), write a small renderer ourselves: a
  sorted point-sprite pass is enough for a first version. No GPL code, not even in a worker.
- **X-ray.** Clip the splats to the selected element's bounding box plus a margin, and fade the IFC face with
  an opacity uniform driven by the slider. Reuse the viewer's selection and section-box calls.
- **Three-tap align.** Closed-form similarity transform (Umeyama) from three point pairs; show residual per
  pair. Pure function with unit tests on synthetic point sets (known transform in, same transform out, noise
  case reports the right residual). Optional fourth tap to refine.
- **Record storage.** A record is a small JSON (element ids, transform, residual, date, stage, notes, hash of the
  splat file) plus the splat file itself. Inside a `.c2b` project the splat is referenced by relative path and
  hash, so the project stays small; "Pack with captures" bundles them. Notes on elements are written to the IFC
  as a property set (`Pset_cad2bim_HiddenWorks`), following the writer rules in `docs/design/ifc-writer-parameters.md`.
- **Agent surface (MCP).** Two operations in `packages/mcp/src/tools.ts`: `list_records(element)` and
  `get_record(id)` (JSON, the notes, a rendered still). The app's catalogue test checks that each is answered.
  Good for developer and agent experience at once.
- **Rules to respect.** Nothing leaves the device and no outside CDN for code: the renderer is bundled and
  served by cad2bim. People's captures stay out of git; tests use a synthetic splat of a box with a "conduit"
  line. Design rule: no helper text on the screen, a slider and three taps are the whole interface. Colours and
  spacing from tokens only (`npm run lint:css`). Windows: record file names must not differ only by case.
- **First version (smallest useful).** Read one `.ply` splat, three-tap align to the open IFC, pin to one room or
  element, slider to fade the wall. No notes in IFC, no timeline, no agent surface. Pilot on one real fit-out room
  and one slab before pour; record, as measured values only: the align residual, the minutes from phone to pinned
  record, and whether a second person could find the conduit using only the record. State what is estimated.

### Future update

- **Timeline.** Several records of the same room (before pour, before plaster, before ceiling, after handover)
  on a date slider, with changes flagged between them. Links to Cash Curve and 4D for stage evidence.
- **Auto-align by grids.** Detect the grid lines and column faces in the capture and propose the three points
  itself, so the person only confirms (shares ideas with Photo Placer, `20261119-idea-photo-placer-...`).
- **Conduit tracing.** Mark a conduit run with a few taps and get it as a real 3D line in the model with a
  length and size, ready for the Live Wire electrical BOQ (`20261021-idea-live-wire-...`) and the Cut Check answer.
- **Pre-pour compare.** Overlay the 3D rebar cage on the capture before the pour, to catch spacing and cover
  problems; this joins with Cage Ghost (`20261117-idea-cage-ghost-...`) when the person has no AR device.
- **Handover pack.** The records become a "what is inside your walls" section of Handover Hub
  (`20261025-idea-handover-hub-...`), shown to the facility team and the owner as a browser page.
- **Capture check.** A quick quality score before pinning (blur, coverage gaps, lighting), so a bad capture is
  redone on site the same day and not discovered when the slab is already closed.
