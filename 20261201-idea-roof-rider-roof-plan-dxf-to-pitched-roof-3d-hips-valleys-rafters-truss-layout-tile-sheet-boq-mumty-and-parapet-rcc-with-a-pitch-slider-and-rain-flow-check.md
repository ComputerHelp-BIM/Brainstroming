# 20261201 Idea: Roof Rider — the architect's roof plan (DXF/DWG outline plus ridge, slope and eave notes) becomes a true 3D pitched roof in the browser: hips, valleys, ridges and gables solved for you, a pitch slider, rafter/purlin/truss layout, tile or sheet count, mumty and parapet RCC with rebar, and a rain-flow check, all written to IFC

## Entry 1

```
date-time:   2026-12-01 (scheduled run, UTC)
idea name:   Roof Rider (roof plan to pitched roof 3D, framing, finish BOQ and RCC roof members, in the browser)
potential:   High for villas, bungalows, schools, hostels, farmhouses, warehouses, mumty/lift-machine-room
             roofs and every "terrace with a sloping cap". Reasons:
             - Roofs are where modelling time disappears. Hip and valley roofs on an L or T plan with different
               slopes per side, overhangs and a mumty are slow and fragile in Revit (roof by footprint, edge
               slope flags, join roof, fix the broken plane). A change of one wall breaks it. (Common BIM-team
               experience; the time lost is NOT measured. The first test times it on three real roofs.)
             - The bank is empty here. I searched the 175 existing ideas: terraces (Rain Run), solar on a roof
               (Sun Roof) and sheds (Shed Shaper, which is portal frames) exist, but no idea builds the roof
               itself: no hip, valley, ridge, truss, tile or sheet, and no mumty. Checked by search of the folder,
               not by reading every file.
             - Quantities are the pain after the model: roof area on the slope (not plan area), ridge, hip and
               valley length, eave length, gable cut, tiles or sheets with laps and wastage, battens, purlins,
               ridge caps, flashing. Everyone does this by hand from a plan area times a guess factor.
             - Slope-aware RCC is also missed: sloping RCC slabs, sloped beams, mumty roofs, chajja edges and
               parapets (see Odd Bits) have different bar lengths. A pitch change should update the bars.
             - Wow clip for LinkedIn/Instagram (villa renders and "before/after" reels trend): a flat outline,
               one drag of the pitch slider and the roof rises, ridges and hips snap in, tiles fill, rain drops run
               to the gutter. Ten seconds, no engineering words. (Interest is a guess, not measured.)
             - Time saved (estimate, NOT measured): a hand roof model plus take-off for a mid-size villa is
               roughly half a day to a day; a revision after the architect moves a wall repeats part of it.
             Market check (2026-12-01, two standard web searches; not exhaustive, so "I did not find one",
             not "none"):
               - Revit has roof by footprint (geometry only: no framing, no tile count) and Agacad Roof+/Truss+
                 add rafters and trusses inside Revit; I did not confirm prices. BuildEdge Roof is a Revit
                 add-in for slope and overhang edits. Archicad RoofMaker is in a commercial package.
               - Roof Builder (Blender add-on, paid tiers) makes a hip roof from an outline with edges labelled
                 ridge, hip, valley, eave, gable; I found no IFC output or rafter layout.
               - I did not find a free browser tool that reads a DXF roof plan and gives an IFC roof with
                 framing and a finish BOQ. StairSmith shows IFC-in-the-browser is workable (Pyodide plus
                 IfcOpenShell). Verify before any "nothing like it" claim.
Extends:     cad2bim's DXF/DWG-to-3D pipeline (packages/pipeline, CH template), IFC writer and viewer, BOQ
             and BBS; Rain Run (terrace slope and drainage), Sun Roof (PV on the new roof plane), Odd Bits
             (parapets, copings), Wall Wizard (gable-end blockwork), Window Warden (dormer lights), Order
             Clock (tile and sheet lead times), Shed Shaper (frame roofs).
```

### Description

**The pain.**
- The roof plan is a 2D outline with notes ("slope 1:3", "ridge at +12.45", "overhang 600"). Turning it into
  planes by hand means choosing which edge slopes, where hips meet, and what happens at an L-shaped valley.
- Every revision (a wall moved, a bay added) means redoing the roof.
- Take-off is a separate, late job with a "plan area x 1.2" factor that is wrong for steep or mixed pitches.

**What Roof Rider does.**
1. **Reads the roof plan.** From a CH-template layer (a new "ROOF" layer group) or a picked closed polyline:
   outline, optional ridge lines, per-edge slope or ridge height from text, overhang, gable edges marked by a
   layer or a tag. No tags: every eave edge gets the default pitch and the solver finds the ridge.
2. **Solves the roof.** Planes from the outline by the standard rule (every sloped eave edge moves inward at
   its pitch until planes meet), giving hips, valleys, ridges and flat tops. Gable edges rise vertically to
   the ridge. Mixed pitches are handled; impossible inputs (a ridge higher than the planes allow) are reported
   with the reason instead of silently bending.
3. **Pitch slider.** Drag the pitch (or ridge height) and the whole roof updates live, with the resulting
   height, headroom in the attic and the area change shown beside it. This is the wow moment and also the
   quick design tool for a client meeting.
4. **Framing.** Pick a system and it is laid out: RCC sloping slab; timber or steel rafters with ridge
   board, hip and valley rafters, purlins and trimmers at stated spacing; or trusses at a bay spacing with
   the standard types (king-post, fink). Spans and spacing are inputs; the tool states clearly that member
   sizes are a starting point for the engineer, not a design.
5. **Finish and BOQ.** Clay or concrete tiles, metal or fibre sheets, shingles: true sloped area, tile or
   sheet count with side and head lap and wastage from a rate table, battens, ridge and hip caps, valley
   flashing, gutters and downpipes. Output to Excel and the existing BOQ window.
6. **RCC roof members.** Mumty (stair headroom) roof, lift machine room slab, chajja edges, sloped beams,
   parapets and coping beams are generated, with rebar and BBS where cad2bim already does bars. A pitch
   change updates cut lengths.
7. **Rain flow check.** Water runs down each plane to the eave, valley or gutter: dry valleys, flat
   pockets (ponding), and a gutter overloaded by a big plane are flagged, with a short replay.
8. **Outputs.** IFC (IfcRoof with slab children for planes and members, or IfcBuildingElementProxy where the
   viewer needs), DXF roof plan with ridge, hip, valley, slope arrows and levels, section, and the BOQ.

**Example (illustrative).** An L-shaped villa roof at 30 degrees: the tool finds one hip, one valley and two
ridges, the sloped area comes out larger than the plan area by the pitch factor, and tiles are counted with
the chosen lap. Raising the pitch to 35 degrees raises ridge height, tile count and attic headroom at once.
The mumty box gets its own RCC roof with a chajja and a parapet.

### Implementation

Fits the existing stack: the Rust DXF/DWG pipeline, the IFC writer, web-ifc viewer, BOQ and BBS.

1. **Geometry core (Rust, in `packages/pipeline`).** A weighted straight-skeleton solver for the roof
   planes (each edge with its own slope), producing planes, ridges, hips, valleys and gables as a small data
   structure. Implement it in cad2bim's own code (licence rule: no GPL; check any crate's licence before
   use). Test it against hand-drawn roofs: rectangle, L, T, U, with mixed pitches and a gable.
2. **Input.** A new layer group in the CH template for roof outline, ridge, gable and notes; reading text
   such as `1:3`, `30 deg` or `RL +12.45` the way existing notes are read. Picking a polyline in the viewer is
   the fallback.
3. **Planes to IFC.** Each plane an IfcSlab (ROOF) with correct normal and thickness, hips and valleys as
   joins; framing members as IfcMember with profile and length; finish layers as IfcCovering. Names and
   classes follow the existing QA rules.
4. **Slider.** The solver runs in the WebAssembly engine on every drag step; solving is cheap, so the
   viewer redraws without a round trip.
5. **Framing and BOQ.** A small rule table per system (spacing, lap, wastage, member sizes) stored as JSON and
   shared by file, like other rule tables in the toolkit. All values are editable and unmarked defaults are
   labelled "example".
6. **RCC part.** Reuse the slab, beam and parapet builders and the BBS shape engine; add slope to cut lengths.
7. **Rain flow.** Steepest-descent on the planes; ponding where a plane has no downhill edge.
8. **Test plan before any claim.** Three real roofs (hip, L-valley, mumty plus parapet). Compare tool
   areas and edge lengths with the architect's hand take-off and with Revit's own roof area; record
   differences and why. Time the hand method and the tool on the same roof. Only then publish a time figure.
9. **Privacy.** Runs in the browser; the drawing never leaves the device.

Effort (estimate, not measured): the solver and IFC planes are the core build; framing and BOQ tables are
smaller; the rain replay and mumty RCC come last.

### Future update

- **Dormers, skylights and chimneys:** cut openings in planes, with flashing and a window check (Window Warden).
- **Solar fit:** place PV on the exact planes by pitch and azimuth, with shading from hips (Sun Roof).
- **Curved and mansard roofs:** extra plane types, barrel vaults and domes.
- **Truss design handoff:** send the layout and loads to a truss maker as a cut list or a standard exchange file.
- **Wind uplift note:** feed the roof plane angles to the wind tool for sheeting and fixing zones (Gust Guard).
- **Live in Revit:** the add-in shows the same pitch slider and pushes accepted roofs back as native roofs.
- **Regional libraries:** tile, sheet and flashing catalogues per region, each with its source.

Sources: [Agacad Roof+ and Truss+](https://agacad.com/?p=1769), [BuildEdge Roof article](https://augi.com/articles/detail/roof-design-simplified-with-buildedge), [Archicad RoofMaker](https://helpcenter.Graphisoft.com/?p=77419), [Roof Builder (Blender add-on)](https://superhivemarket.com/products/roof-builder), [Autodesk: create a hip roof](https://www.autodesk.com/learn/ondemand/tutorial/create-a-hip-roof), [StairSmith (browser IFC example)](https://sourceforge.net/projects/stairsmith/files/).
