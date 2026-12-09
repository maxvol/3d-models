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
