# 20261202 Idea: Shaft Stack — the MEP shaft and riser planner: shafts sized from the riser list, stacked through every floor, with slab openings, beam and column hits, fire collars and a "peel the tower" replay

## Entry 1

```
date-time:   2026-12-02 (scheduled run, UTC)
idea name:   Shaft Stack (one vertical shaft, checked on every floor, before the MEP and structure teams find the problem on site)
potential:   High for any team modelling towers, hospitals, hotels and podiums. Reasons:
             - A shaft is the one place where architecture, structure and every MEP trade must agree on the
               SAME rectangle on EVERY floor. It is usually drawn once on the typical plan and trusted. Then
               on floor 7 a beam comes through it, on floor 12 the architect shifts it 150 mm, and the soil
               stack and the duct no longer fit. The slab opening, the sleeve and the fire collar are
               found late (often at the pour or after it). This is a common coordination story; I did not
               measure how often or how many hours it costs. The first test should count shaft problems on
               two past projects.
             - Overlap check (2026-12-02, keyword search of the 180 files): no file is about shafts or
               risers as the main job. The words appear only in passing (Hush Map: duct shaft as a noise
               source; Window Warden: ventilation to a duct shaft; Park Pilot / Lift Lord: lift shaft).
               Nearest neighbours, and how this differs:
                 * Sleeve Punch (20261016): openings for pipes and ducts through slabs and walls, one
                   penetration at a time. Shaft Stack plans the whole vertical stack first, then
                   Sleeve Punch handles the small penetrations left over.
                 * Hanger Hero (20261023) and Plinth Pilot (20261130): supports and plinths. Different job.
                 * Fire Seal (20261126): firestop per penetration. Shaft Stack feeds it the shaft
                   collars and the shaft-wall ratings.
                 * Grid Lock (20261102): aligns models by grids. It does not check shaft stacking.
               Checked by keyword, not by reading every file.
             Market check (2026-12-02, two standard web searches; not exhaustive, so "I did not find one",
             not "none"):
               - Paid Revit add-ins make openings from linked MEP models: Auto Builder Work, MEP Opening,
                 Clicker MEP Opening, Stabiplan Openings for MEP, ConVoid Openings (Autodesk App Store).
                 They detect where a pipe or duct crosses a slab or wall and cut a void. The search did
                 not show any of them planning a shaft as a vertical stack: sizing it from the services
                 inside, checking it floor by floor, and flagging where the architect's shaft, the
                 structure and the risers disagree. I did not check each tool's documentation, prices or
                 current features.
               - An RWTH Aachen paper (publications.rwth-aachen.de, record 1021190) notes that MEP
                 engineers cannot directly create IfcOpeningElements, which limits automation in IFC
                 federated models. Shaft Stack writes openings into the structural IFC, which fits the gap.
               - 2026 articles on AI and MEP coordination (Nomic, PDP Spectra, Advenser, an e-architect
                 piece) talk about clash volume, grouping and review by people. Revizto notes that early
                 collaboration secures room for risers. Several of these are vendor pages, so their claims
                 are marketing-grade. One source says most costly coordination errors start in document
                 inconsistencies rather than visible clashes, which is exactly what a shaft that drifts
                 between floors is.
               - LinkedIn / Instagram: the search did not find posts on this. I cannot say it is trending.
                 The clip fits the common "AI catches what coordination missed" and building-cutaway reel
                 formats; interest is a guess, not measured.
               Sources: marketplace.autodesk.com (the five apps above), publications.rwth-aachen.de,
               revizto.com/en/bim-for-mep, nomic.ai/compare/best-ai-for-mep-coordination,
               pdpspectra.com/blog/ai-mep-clash-detection-2026.
Extends:     cad2bim IFC viewer and QA, the CAD/DXF reader (shaft rectangles and riser diagram), the
             IFC writer (slab openings, collars), BOQ, sheets. Pairs with Sleeve Punch, Fire Seal,
             Hanger Hero, Clash Sorter, Fix Queue, Number Proof and Grid Lock.
```

### Description

**The pain.**
- The architect draws shaft boxes on the typical plan. The MEP team has a riser list in Excel or a riser
  diagram. Nobody checks that the box is big enough for what must go inside, with room to work.
- Shafts drift between floors: the same box is 150 mm off on one level, shrinks at a refuge floor, or
  stops at the podium where the riser must turn.
- A beam, a column or a shear-wall return cuts into the shaft on some floor; the slab opening is missing or
  the wrong size; the fire collar and firestop are forgotten.
- The changes arrive in pieces, from three consultants, over many revisions.

**What Shaft Stack does.**
1. **Reads the shafts and the services.** Shaft rectangles come from the architect's DXF/DWG (a shaft layer
   or a hatch) or from the IFC (spaces and shaft voids). The riser list comes from Excel (riser tag,
   service, size, insulation, floors served, fire rating) or from the riser diagram in a DXF. Both read on
   the device; nothing is uploaded.
2. **Sizes each shaft from what is inside.** It lays the risers in the box (pipes with insulation, ducts, cable trays, busduct),
   keeps service clearance and a working side, and answers: "fits", "fits if the duct goes 100 mm
   narrower", or "too small by X mm". Rules are shown, editable, and the project's own clearances win over
   the defaults. (Defaults come from the engineer's rules; the first build asks for them, it does not
   invent code values.)
3. **Stacks it through every floor.** One shaft is followed from the lowest level to the roof:
   - same footprint on every floor, with the drifted level named and the offset in mm;
   - where the shaft starts, stops, steps or turns, and whether the riser has a place to turn;
   - the slab opening on each floor present in the structure, with a missing or undersized opening listed.
4. **Finds what hits it.** Beams, columns, walls, drops and slab steps that cut the shaft box, level by
   level, each lit up in 3D with the overlap in mm and a suggested move (shift the shaft, trim the beam
   with a note for the structural engineer, or re-route the riser). It only suggests; the person decides.
5. **Writes the result back.** Slab openings with a trim margin and an upstand note as IFC openings in the
   structural model; fire collars and firestop points as a list for Fire Seal; shaft schedule and
   per-floor sheet (Excel and PDF) with the checks; one issue per root cause (a drifted shaft is one issue,
   not twelve).
6. **Peel the tower.** The replay: the building fades to a cutaway, the shaft lights from basement to roof,
   the pipes and ducts drop through the floors, and the problem floors flash red. One click moves the
   shaft 150 mm and the red disappears. It plays as a short clip.

### Implementation

- **Shaft model.** A shaft is an object with a footprint polygon per level, the services inside, and the
  list of floors it serves. Built from the DXF through the pipeline (a new layer role) or picked in the
  IFC by clicking a space or a void. Files stay on the device.
- **Fit check.** 2D packing of the service cross-sections in the polygon with clearances. A simple
  rectangle pack first, with an honest "cannot tell" for odd shapes. No claim of a code check without the
  rules written in the project.
- **Stack check.** Compare footprints level by level, with a tolerance set by the user. Intersection
  tests of the footprint against columns, beams, walls and slabs from the engine's IFC geometry.
- **Write-back.** IfcOpeningElement with the voids and a reason note; the existing IFC writer's change
  tracking so an undo works. Collars go to the Fire Seal list.
- **Revisions.** On a new architect revision the shaft is re-read, the diff is shown (which floor moved,
  by how much), and the open issues update, not duplicate. Reuses the pipeline's revision logic.
- **Phases.** (1) Read shafts and riser list, stack check and report, no write-back. (2) Fit check and
  clash finder in 3D. (3) Slab openings and collars written back. (4) The peel clip and the sheets.
- **Trial first.** Run it on three past towers. Count the shaft problems it finds against the ones the
  team already knew about, and say how many were new. Time a hand check against the tool. Do not claim
  hours saved before this is measured.
- **Risks.** Shaft rectangles drawn inconsistently in DXF (mitigation: let the user click a box to
  confirm); riser lists that are incomplete (mitigation: show "unknown" in grey, never assume); trade
  rules that differ by project (mitigation: editable rule sheet saved with the project).

### Future update

- Shafts for risers that serve only some floors (a "zone" shaft) and refuge-floor transfers.
- Garbage chute and lift-machine-room openings through the same stack check.
- Add Sleeve Punch for the leftover small penetrations and Hanger Hero for riser clamps.
- A "shaft budget" view: how much floor area the shafts take on each level, and what a shaft cut by
  100 mm would give the sales area.
- Learn the team's own shaft clearances from past projects so the defaults improve.
- A one-page "shaft sign-off" sheet for architect, MEP and structure to initial together.
