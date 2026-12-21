# Eureka Mignon Manuale Case (Community Design)

A third-party case for fitting the Smart Grind-by-Weight mod to a **Eureka Mignon Manuale**, which has no stock screen to replace. It provides a screen housing, a load cell slider and portafilter forks.

**Source:** [Eureka Mignon Manuale smart grinder case on MakerWorld](https://makerworld.com/en/models/2157431-eureka-mignon-manuale-smart-grinder-case#profileId-2338828)

This design is not part of the original project. All credit goes to its designer. The downloaded files carry no licence information, so check the licence on the MakerWorld page before redistributing or remixing them.

## Files

| File | Contents |
|------|----------|
| `Mignon Manuale case.step` | STEP export of the whole design |
| `Mignon Manuale case - T70 - slider.3mf` | Print project for the T70 load cell |
| `Mignon Manuale case - YZC131 - slider.3mf` | Print project for the YZC131 load cell |

The file names were tidied after download; the contents are unchanged.

### Plain STLs (`stl-t70/`)

The `.3mf` files are Bambu Studio projects and may not open in other slicers. `stl-t70/` holds the four T70 parts exported from that project as plain STLs, already turned to the designer's print orientation:

| File | Part |
|------|------|
| `main_body.stl` | Main body |
| `slider_holder.stl` | Slider holder |
| `fork_2_lug.stl` | 2-lug fork |
| `fork_3_lug_30deg.stl` | 3-lug fork (30°) |

### Main body split for support-free printing (`stl-t70/main_body_split/`)

The main body as designed needs supports across its whole front face. This folder holds the same body cut into four pieces from the STEP, each already in print orientation on a flat cut face, to be glued together:

| File | Piece | Size (mm) | Supports |
|------|-------|-----------|----------|
| `1_back_plate.stl` | Back plate with crossbar, lugs, ribs and hooks | 120 × 206.5 × 18 | Inside the two hook slots only |
| `2_front_pad.stl` | Front pad with load cell frame | 70 × 114 × 10 | None |
| `3_housing_rear.stl` | Screen housing rear | 47 × 78 × 50 | None (one 30 mm bridge on a hidden face) |
| `4_housing_bezel.stl` | Screen bezel ring | 45 × 76 × 10 | None |

- `with_pin_holes/` has the same four pieces with 2.1 mm holes, so offcuts of 1.75 mm filament act as locating pins.
- `alt_3_piece/` has the screen housing as one piece (replacing pieces 3 and 4). It avoids the seam around the housing but needs a support block in the display recess.
- The back plate is 206.5 mm long, so on a 220 mm bed turn the skirt off or pull it in.
- The front pad to back plate joint carries the load cell. Sand both faces, then use a two-part methacrylate adhesive or slow epoxy; plain superglue holds PETG poorly. Keep glue clear of the cable groove, frame opening and screw holes.

The split has not been sliced or printed yet.

## Parts (T70 project)

| Part | Size (mm) | Notes |
|------|-----------|-------|
| Main body | 120 × 185 × 124 | Prints tilted; needs supports and a bed of about 220 mm or more |
| Slider holder | 110 × 98 × 65 | No supports needed; some 1.0 mm walls |
| 2-lug fork | 103 × 86 × 10 | Prints flat |
| 3-lug fork (30°) | 79 × 86 × 73 | Small footprint; use a wide brim |

The YZC131 project also includes a Gaggia Classic fork. Print only the fork that matches your portafilter.

## Print Settings

The projects are set up for PETG at 0.2 mm layer height with tree supports enabled. The T70 set uses about 225 cm³ of material before supports.

## Not Verified

Fit against the Manuale body, the Waveshare display and the load cell has not been checked on a real build. The Manuale also needs a 5 V buck converter; see [Grinder Compatibility](../../docs/GRINDER_COMPATIBILITY.md).
