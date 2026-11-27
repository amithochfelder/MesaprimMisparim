# Pita Animation Production Pack v1

## Identity lock
Use only the *approved* golden-orange, blue-eyed Pita with blue collar and mathematically correct right-triangle pendant. **No white coat patches**. Existing talk/blink source assets are reused; do not regenerate character.

## Integration rules
1. Store this folder under the existing game's static assets. Do not alter the existing voice lines, math challenges, or logic.
2. First, replace one scene's static full-body Pita with `orientation/facing_child_front_3q.png`; check visually.
3. Add a small sprite-frame player that swaps PNGs at the times in `manifest.json`. Frame indices are zero-based, all tail/excited/curious frames are uniform 768×768 RGBA. Maintain the same CSS/image dimensions and anchor; never resize per frame.
4. For successful answer: run `excited` once; then go back to `facing_child_front_3q`. For thinking: run `curious` once. For ongoing happy state: loop `tail_wag`.
5. In scenes where Pita faces the **CHILD**, select `facing_child_front_3q.png`. When he addresses or watches the **MACHINE** with his back toward the child, select `facing_machine_back.png`. Do NOT use horizontal CSS flip to mean front/back. The game needs explicit orientation state (`towards_child`, `towards_machine`, and optionally `left`, `right`).
6. `talk_existing` and `blink_existing` are close-up portrait/bust images in a different size, for dialogue UI. Do not substitute them blindly for the full-body sprite in world scenes; to fully lip-sync a full-body Pita would require a separate aligned head-only/mouth-layer rig.
7. Validate 3 places: Joseph's pit, time machine, and mission 2. Capture side-by-side screenshots. Test mobile screen, refresh, missing assets (404), and legacy renderer being removed only after successful comparison.

## Notes about precision
- The unchanged body-and-fur pixels are sourced from the *original approved Pita artwork*, cut out and combined programmatically.
- Tail frames rotate only a cutout region of his actual golden tail; face, collar and pendant are unchanged across those frames.
- Curious reaction uses a small rotation of the original sprite. Excited reaction adds small bobbing, and approved tail movement.
- Facing-machine uses the rear view directly from the approved sheet, not a newly invented Pita; that source is lower-resolution than the large front source.
- Source sheets were illustrations, not clean transparent masters. Transparent mattes may require edge QA when rendered on very dark backgrounds.

## Instructions for Claude
“Read manifest.json and inspect the running game's render system first. Use the supplied PNG files as actual sprite assets. Do NOT redraw the dog. Update one Pita renderer in an existing scene, not a mockup. Implement an explicit facing enum: `child`, `machine`, `left`, `right`. Ensure `machine` shows the BACK pose when the machine is in front of Pita. Use a fixed anchor and uniform image size for all full-body animations. Hook `excited` to success and `curious` to question events. Preserve all current gameplay and audio. The approved talk/blink frames are portrait-only until a synchronized full-body rig exists. Show running-game before/after screenshots and the asset paths loaded by the browser.”
