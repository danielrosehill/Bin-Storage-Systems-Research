# Totes, pallets and bin sizes: the dimensional standards

Researched 2026-12-13 (research subagent; pallet arithmetic re-checked by hand). **V** = from a cited source; **I** = arithmetic or
inference; **U** = not found.

## Europe: the 600 x 400 module

The whole system rests on one module: **600 x 400 mm**, a quarter of the **EUR/EPAL pallet (1200 x 800 mm)**. Fractions and
multiples of it tile the same pallet and stack on each other. **KLT** means a box built to **VDA 4500**, the German automotive
standard for dimensions, tolerances, floor design and label areas.
"Eurobox" is the generic name for any box on the same footprint. Most Euroboxes are not built to VDA 4500.
([boxic24 KLT guide](https://boxic24.com/english/ratgeber/klt-container-guide), [Wikipedia: Euro container](https://en.wikipedia.org/wiki/Euro_container))

Outer sizes run slightly under nominal so the boxes tile with some play.

| Nominal (mm) | Outer (mm) | Inner (mm) | Per layer, EUR 1200x800 | Per layer, ISO 1200x1000 |
|---|---|---|---|---|
| 800 x 600 | 800 x 600 | 752 x 552 | 2 | 2 (with a 200 mm strip left over) |
| **600 x 400** | 594 x 396 | 544 x 364 | **4** | **5** (3 laid 400-wide across the 1200 edge, then 2 lengthwise in the remaining 400 mm strip) |
| 400 x 300 | 396 x 297 | 346 x 265 | 8 | 10 (2 rows of 3, plus 4 rotated in the last 400 mm) |
| 300 x 200 | 297 x 198 | 243 x 162 | 16 | 20 |
| 200 x 150 | n/a | n/a | 32 | 40 |

Box sizes are from Wikipedia. Per-layer counts are arithmetic (I) and assume a full area fit, which works for every row above.

**Heights.** Two separate height conventions exist:

- **VDA KLT grid.** Stacking increments are 132.5 mm (normal) and 265 mm (high), giving overall heights of 147.5 and 280 mm, with a 15 mm overlap
  where the foot seats in the lip below (V, Wikipedia). Listed KLT heights include 120, 147, 174, 213 and 280 mm (V, boxic24).
- **Generic Euroboxes** (Auer, Schoeller, and Huliot/Logistiplast in Israel) are sold by round outer height: 120, 170, 220/230, 270, 320, 340 and 420 mm (I; these
  are the common catalogue heights, not a published standard). Israeli shops name them by L-W-H in cm, e.g. **"604023" = 600 x 400 x 230**.

**Interlocking rule (I).** Any box on the module footprint sits square on another, but it only *locks* to boxes from the same
maker (or other VDA KLTs), because the foot and lip profiles differ. The same lesson came up with arkaliot from different moulds, which don't stack cleanly.

**Load.** A box typically carries 20-50 kg, depending on wall and floor. The maker sets the stacking load. A loaded pallet is commonly
kept to about 1.0-1.2 m of load height (I). No Israeli pallet standard was found (U); EUR and ISO 1200 x 1000 pallets are both in use (I).

## US: the imperial footprint

The US pallet is the **GMA pallet, 48 x 40 in (1219 x 1016 mm)** ([Mecalux](https://www.mecalux.com/blog/american-pallet)).
The standard tote footprint is **24 x 16 in**, and **five** fill a layer exactly: two side by side along the 48 in edge (24 x 16 each), then
three turned 16-wide across the remaining 48 x 24 in strip (I). The half size, 18 x 12 in, fits about 8 per layer with gaps (I). The
North American counterpart of the VDA KLT is the **AIAG** container standard; its dimension table was not found (U).

**Can US and Euro totes share a stack?** A 24 x 16 in tote is **609.6 x 406.4 mm**: +9.6 mm and +6.4 mm over the nominal 600 x 400,
and about +16 / +10 mm over a KLT's actual 594 x 396 (I). It will rest on the rim of a Euro box below it, but it won't seat or lock in
it. For a home system, don't mix the two lines in one stack.

**Stack, nest or ALC:**
- **Stacking box:** straight walls, stacks when full, never telescopes; separate lid.
- **Nesting box:** tapered walls, so empties drop inside each other (around 70% space saving on return). Many lose their interlock when full unless
  they have swivelling stacking bars.
- **Attached-lid container (ALC):** hinged lid; stacks when full and nests when empty. Euro-footprint ALCs exist, e.g. Schoeller Allibert
  600 x 400 x 291 ([listing](https://schoellerallibert.com/us/products/8679v02-attached-lid-euro-container-600x400x291-solid,-ch));
  see also [Akro-Mils ALC sheet](https://akro-mils.com/wp-content/uploads/dlm_uploads/2024/12/Akro-Mils_Attached_Lid.pdf).
  In Israel the "turtle" (צב) attached-lid boxes are this type.

## Open-front parts bins: size families

These follow **no shared standard**; each maker's sizes tile only with its own line.

**Akro-Mils AkroBins** (outer L x W x H; [Farnell datasheet](https://www.farnell.com/datasheets/165772.pdf),
[Akro catalogue](https://onlinecomponents.com/productfiles/mf-akr/consumer-catalog.pdf)):

| Model | Inches | mm |
|---|---|---|
| 30210 | 5-3/8 x 4-1/8 x 3 | 137 x 105 x 76 |
| 30220 | 7-3/8 x 4-1/8 x 3 | 187 x 105 x 76 |
| 30224 | 10-7/8 x 4-1/8 x 4 | 276 x 105 x 102 |
| 30230 | 10-7/8 x 5-1/2 x 5 | 276 x 140 x 127 |
| 30240 | 14-3/4 x 8-1/4 x 7 | 375 x 210 x 178 |
| 30250 | 14-3/4 x 16-1/2 x 7 | 375 x 419 x 178 |

The widths 4-1/8, 8-1/4 and 16-1/2 in are 1x, 2x and 4x one base width. All four widths divide 33 in (I), so mixed rows work out around
33 in plus panel margins. They do not divide 36 in or 1 m evenly.

**Huliot WORK (Israel):** sizes 1-4. See [`huliot-work-bins.md`](huliot-work-bins.md). No. 2 is 204 x 343 x 197 mm, and no. 3 is
144 x 237 x 130 mm. Their widths (306 / 204 / 144 / 100 mm) are roughly a halving series, but not exact.

**Schäfer LF (DE)**, e.g. LF 211 ≈ 170 x 102 x 78 mm, LF 532 500 x 312 x 200 mm, LF 743 715 x 470 x 300 mm.
The full chart was not found, and "size" numbers mean different things from maker to maker (U). bott, Fami, Raaco and Allit charts are not gathered yet (U).

**Shelf depth (I).** A bin overhangs if it is deeper than the shelf. For example, Huliot no. 2 (343 mm deep) needs a shelf about 35 cm deep or more.
A no. 3 (237 mm) fits a 26 cm IKEA LACK shelf.

## Terminology: parts bin vs hopper vs Magnum vs tote

| Term | What it means | Real distinction or vendor word? |
|---|---|---|
| Parts bin / picking bin / shelf bin | An open-front bin for loose small parts | Vendor words, used interchangeably |
| Hopper bin / hopper front | Front cut low or sloped so you can reach and scoop in ([example](https://www.globalindustrial.com/p/storage/bins-totes-containers/stacking-bins/hopper-bin-green)) | A real feature, shared by most of the above |
| Stack-and-hang bin | An open-front bin with a rear hanger lip for louvre panels and rails | A real feature (the lip) |
| **Magnum** | **Quantum Storage Systems' brand** of large heavy-duty hopper-front stacking bins, e.g. 19-3/4 x 12-3/8 x 7-7/8 in up to 29 x 18-3/8 x 11-7/8 in, 150 lb stack load ([Webstaurant](https://www.webstaurantstore.com/magnum-bin-19-3-4l-x-12-3-8w-x-7-7-8h-150-lbs-stack-capacity-yellow/748QMS2322YL.html), [Staples](https://www.staples.com/quantum-storage-systems-29-x-18-3-8-x-11-7-8-magnum-series-bins/product_688941)) | Brand name; whether they hang on louvres is unknown |
| Tote | A closed carrying box, usually lidded | Generic |
| Eurobox / KLT | A closed box on the 600 x 400 module; KLT = built to VDA 4500 | Eurobox is generic; KLT is a real standard |
| ארקלית / אחסונית (Israel) | An open-front stack-and-hang bin; "ארקלית" is the trade word | Generic |

**Conclusion.** Only one line is real: **closed modular boxes** (Eurobox, KLT, AIAG), which follow a written footprint standard,
versus **open-front bins**, which don't. Within the open-front bins, "hopper" (front shape) and "hang" (rear lip) are real features.
"Parts", "picking" and "shelf" bin are interchangeable vendor words, and "Magnum" is a brand. Size and load rating don't separate them.

Gaps: the VDA 4500 text itself, AIAG sizes, the Schäfer/bott/Fami/Raaco/Allit size charts, and any Israeli pallet norm.
