[Česky](README.md) | **English**

# 1541 toilet paper holder

A 3D-printable, wall-mounted toilet paper holder inspired by the 1541 floppy disk drive for the Commodore 64. The paper feeds out of the disk slot.

![Animation: pulling paper and changing the roll](docs/animation.gif)

*The animation is an illustration, not footage of a real print.*

**[▶ Interactive 3D view](https://zertechleba.github.io/drzak-toaletniho-papiru-1541/?lang=en)**: rotate the model, pull the paper, change the roll or play the assembly.

![Preview of the holder](docs/nahled.png)

> **Nobody has printed this design yet.** Its strength has only been calculated. Have someone qualified check it before you use it.

## Specifications

| | |
|---|---|
| Roll | up to 120 mm in diameter and 100 mm wide |
| Overall size | 180 × 145 mm, about 147 mm deep including the lever |
| Largest part on the bed | 180 × 145 mm, 134 mm tall |
| Material | PETG, about 565 g in total |
| Supports | none needed |
| Mounting | 4 countersunk screws, holes 146 × 96 mm apart |

## Assembly

![Step-by-step assembly animation](docs/assembly.gif)

**[Printing, assembly and mounting guide](docs/GUIDE.md)** ([PDF](docs/guide.pdf))

## What's in the repository

| Folder | Contents |
|---|---|
| [`stl/`](stl) | parts already oriented for printing, for any printer |
| [`3mf/`](3mf) | plates laid out for a 256 × 256 mm bed (Bambu Lab P1S), single color |
| [`step/`](step) | parts and the full assembly for editing in CAD (Fusion, FreeCAD, Onshape…) |
| [`zdroj/`](zdroj) | parametric source of the model, in the Partdown text format |
| [`docs/`](docs) | guides, images and the interactive view (uses [three.js](https://threejs.org), MIT license) |

To get everything at once, use **Code → Download ZIP**.

File names are in Czech:

| File | Part |
|---|---|
| `00-sestava` | full assembly (STEP only) |
| `01-skrin` | case |
| `02-celo` | front |
| `03-mechanika` | drive panel |
| `04-packa` | lever |
| `05-stitek` | badge |
| `06-led_zelena` | green light |
| `07-led_cervena` | red light |
| `08-hridel` | spindle |

## Printers

The layout for the Bambu Lab P1S has been checked in the 3MF files. Going by bed size, the parts should also fit the Snapmaker U1, FLSUN S1 and Qidi X-Max 3. Use the STL files for those.

## Strength

Calculated for PETG, without the screws, wall plugs, glued joints, impacts or repeated loads:

| Load | Safety factor | Target |
|---|---|---|
| Briefly leaning a hand on the lid, 20 kg | 2.52 | 2 |
| A hard yank on the paper, about 9 kg | 2.64 | 2.5 |

A print with poorly bonded layers is estimated to break at less than the loads in the table. Don't lean on the holder or hang anything from it.

## License

[Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). You may use, modify, share and sell the model, but you must always credit the author, link to the license and say if you changed anything. For example:

> 1541 toilet paper holder by [zertechleba](https://github.com/zertechleba/drzak-toaletniho-papiru-1541), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: …

This project is not affiliated with the owners of the Commodore brand.
