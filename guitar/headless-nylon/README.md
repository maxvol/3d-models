# Headless nylon-string guitar, thinline resonator (all printed except strings)

Regenerate everything: `freecadcmd build_guitar.py` (parameters at the top). `build_guitar_v1_no_resonator.py` is the earlier wing-frame version.
All parts fit a 256 x 256 mm bed (largest: Top_rear 224 x 239, Back_rear 144 x 239, Tail_tunerhouse 217 x 90).

| Parts | Filament | Notes |
|---|---|---|
| Neck1_head, Neck2, Neck3_heel, Tail_tunerhouse, Fretboard1/2, Spar_*, Dowel_x6, Axle | PET-CF, annealed | 6+ walls, layers along the neck. Optional: 8x6 mm carbon tubes instead of printed spars. |
| Top_front, Top_rear, Back_front, Back_rear, Rim_front, Rim_rear_A/B, Top_seam_batten, Back_seam_strip | PET-CF (PETG-CF acceptable for rim/back) | Top plates are exported flipped (ribs up). Bond seams with CA or epoxy. Seam_batten goes under the top seam, strip on the outside of the back seam. |
| WheelDrum_x6, Worm_x6 (print standing up), Bushing_x6, Knob_x6 | PET-CF, or dried PA12-CF/PA6-CF for the gear pairs only (untested) | Worm and wheel mesh verified in CAD only. PTFE grease. |
| Nut, Saddle | PET-CF or any hard filament | Saddle sits in the bridge-pad slot of Top_rear. |

Checks run by the script: no part overlaps, strings clear everything, bridge bar + pad deflect ~0.9 mm at 125 N (1.8 mm clearance above the spine). Nothing has been built or listened to yet.

## v3 changes: short tuner block, one row of knobs, flat tail
- Worms are vertical; six knobs (11 mm thumbwheels) sit in one row on top of the tail block, all at the same height.
- Drums at x = 710 mm; the tail face (x = 736 mm) is one flat plane: housing, 12 mm solid rim end block, top and back plates all flush. Nothing protrudes past it.
- Total length 768 mm (head end to tail face), was about 843 mm.
- Break angle at the saddle is now about 28 deg; bridge bar + pad deflect about 1.5 mm at 190 N (1.8 mm clearance above the spine).
- Previous rear-worm version: build_guitar_v2_rear_worms.py

## v4 - shortened tail (734 mm total)
- Total length 734.0 mm (x -22 to 712), scale 650 mm kept. v3 (768 mm) kept as build_guitar_v3_top_knobs.py.
- Head shortened to 22 mm; tuner wheels moved forward (AX_X=686); tail end flat at x=712 with 12 mm rim end block for standing.
- Printed ridge at x~668 (5 mm tall) takes the steep string drop (~277 N per string group); saddle break ~11 deg, ~78 N on the plate, bridge deflection 0.67 mm vs 1.8 mm stop gap.
- Knobs stay on top of the tail (not on the rim). Worms vertical, knobs same level.
- Checks: no overlaps, no invalid solids, all parts fit 256x256. String/tail-housing hits are ignored below 0.8 mm3 (numerical slivers) - verify in the slicer that the string path is clear.

## v5 - 24 frets, cutaway, rounded body, strap buttons, knee rest (total length still 734 mm)
- **Frets / fretboard:** 24 frets (fret 24 at x = 487.5), fretboard ends at x = 500. Fretboard1 + Fretboard2 are still split at x = 250.
- **String order:** now a right-handed layout. Treble E on the +y side (upper edge in FreeCAD top view, neck pointing left), bass E on the -y side. The tuners and ridge grooves follow the same order.
- **Cutaway:** on the treble (+y) side. The body stays about 42 mm either side of the centreline from the neck to x = 535 (past fret 24), then sweeps out in a rounded horn to full width by x = 600. The bass (-y) side is a fully rounded shoulder. The front edge where the body meets the neck is short and has rounded corners.
- **Tail:** rounded corners. Only the flat end plane at x = 712 (46 mm half-width, under the tuning block, with a 12 mm solid end block) touches the floor.
- **Soundhole:** moved to x = 600, diameter 60 (it was under the fretboard at x = 506). Seam positions unchanged.
- **Knee rest:** tried a wedge shelf and a lobe, then removed both again (not in the model). `Rim_rear_B` is back to 74 mm wide.
- **Fix:** the front rim used to be exported as one half only (the other half was dropped by the script), so one side wall was missing in all earlier versions. It is now exported as `Rim_front_A` (bass side) and `Rim_front_B` (treble side). Reprint/replace any old `Rim_front.stl`.
- **Strap buttons:** `Strap_button_heel` goes into a 6.3 mm hole in the underside of the heel (x = 435, centreline). `Strap_button_tail` goes into a boss on the inside of the rim on the bass side, outside the tuning block (x about 690, y about -118). Print the buttons head-down (the STLs are oriented that way), glue the posts into the holes with epoxy, and loop the strap around the post. The tail boss is part of `Rim_rear_A`.
- **Checks (all clean):** no overlaps, no invalid solids, no string collisions, nothing past the end plane, all parts fit 256x256 mm.
- **Not tested:** the strap buttons and knee rest are not load-tested; the posts are 6 mm printed plastic, so print them in PET-CF and use epoxy.

## v5b - rounder body
- No straight edges on the outline except the 92 mm flat end under the tuning block (x = 712, +-46 mm). The front of the body is a rounded nose (no flat front edge), the bass side is one big round shoulder, and the tail corners are rounded.
- Treble-side cutaway still holds the body about 42 mm either side of the centreline until x = 535.
- Checks all clean; total length 734 mm.

## v5c - oval body
- Body outline is now an ellipse (nose at x = 448, 196 mm max width, centre x = 591) cut off by the flat tail plane at x = 712, which is 104 mm wide. That flat end under the tuning block is the only straight edge besides the cutaway.
- The treble-side (+y) cutaway still holds the body to about 42 mm half-width until x = 535, then blends into the ellipse by x = 600.
- Lower strap button moved with the outline: x about 690, y about -70 (outside the tuning block). Checks all clean, total length 734 mm.

## v5d - shorter cutaway
- Cutaway now holds the 42 mm half-width only to x = 500 (just past fret 24 at 487.5 and the fretboard end) and blends back into the oval by x = 565.
