# Beach Block — one-shot build

Build an original printable beach kit for a Bambu Lab P2S with a 0.4 mm nozzle. Use PETG as the default for the rigid parts. Design for a 256 × 256 × 256 mm build volume and leave room for plate restrictions and any brim or supports.

FreeCAD is installed. Use it to build the editable models and export the STLs. Before designing the full kit, verify that you can run FreeCAD

## Start with the tools

Model one shovel and the rake first. Inspect the exported geometry from above and from the side. Fix any missed checks below before making the second shovel or the case. Simple CAD shapes are fine. Use supports if needed.

**Shovels.** Make two 180–200 mm tools with the same rounded handle design. Make one blade about 65–75 mm wide for scooping and the other about 45–55 mm wide for digging. Use a recognizable shovel shape: a distinct grip and neck, then a broad blade with a rounded, blunt front.

- Make the blade a shallow, open-front scoop. Halfway along the blade, aim for the inside floor at the center to sit 5–8 mm below the inside edges. Blend the raised sides down toward the front so sand can slide out.
- Aim for a 2.5–3 mm blade wall and a 1.5–2 mm front lip with a rounded edge. Keep the underside close to the shape of the inside so the blade stays thin. Blend a small reinforcement into the back of the blade where it meets the handle.
- Check one cross-section across each blade. Measure the inside depth and wall thickness in the exported part so you can tell whether the blade is actually a scoop.

**Rake.** Make a handheld pull rake, roughly 150–175 mm long and 65–80 mm wide. Give it a crossbar and five separate, blunt-ended teeth that bend down toward the sand.

- Leave about 6–9 mm of open space between neighboring teeth. At the tips, aim for 12–18 mm of drop below the lowest part of the crossbar in the working position.
- Check the side view with the handle held at a comfortable upward angle. Put a line representing the sand just above the tips. The tips should reach into the sand while the crossbar stays clear. From the front, check that all five tips reach the same depth and can leave five separate grooves.

The ranges above are starting targets. If you change one, explain the reason and check that the tool can still do the intended job.

## Finish the kit

Make a shoulder-carry case with two strap attachment points and a lid that stays closed while carried. Add four removable legs so it can serve as a low table for a drink and a plate. Add a rectangular water bucket with a separate printable handle strap, a handheld sifter, and four recognizable beach-themed sand molds that lift straight off damp sand. Fit the tools, legs, and toys inside with the lid closed. Use a packing sketch or a CAD view to show where everything goes. Skip decorative extras for this run.

## Deliver

- Editable parametric CAD and named STL files for the printable parts. Check that each exported part is a closed mesh and fits the target plate in its intended orientation.
- A short `INSTRUCTIONS.md` with print orientations, supports where needed, assembly and packing, supplies, estimated filament use, and a brief PETG vs. ASA comparison for sun, heat, water, and print difficulty. If you choose a flexible filament for the strap, say how to feed it. Include a small table of the measured shovel and rake checks. Report what you could verify and what needs a physical test.
- A combined Bambu Studio 3MF only if you can reopen it and verify the plates and settings in Bambu Studio. If unavailable, deliver the STLs with plate and orientation notes.
