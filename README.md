**Česky** | [English](README.en.md)

# Držák toaletního papíru 1541

Nástěnný držák toaletního papíru pro 3D tisk, inspirovaný disketovou mechanikou 1541 k počítači Commodore 64. Papír vyjíždí štěrbinou na disketu.

![Animace: vytažení papíru a výměna role](docs/animace.gif)

*Animace je ilustrace, ne záznam skutečného výrobku.*

**[▶ Interaktivní 3D náhled](https://zertechleba.github.io/drzak-toaletniho-papiru-1541/)**: otáčejte modelem, zatáhněte za papír, vyměňte roli nebo si přehrajte sestavení.

![Náhled držáku](docs/nahled.png)

> **Návrh zatím nikdo nevytiskl.** Pevnost je jen spočítaná. Před použitím ho nechte zkontrolovat někým, kdo tomu rozumí.

## Základní údaje

| | |
|---|---|
| Role | do průměru 120 mm a šířky 100 mm |
| Vnější rozměr | 180 × 145 mm, hloubka asi 147 mm i s páčkou |
| Největší díl na podložce | 180 × 145 mm, výška 134 mm |
| Materiál | PETG, celkem asi 565 g |
| Podpory | nejsou potřeba |
| Montáž | 4 vruty se zápustnou hlavou, rozteč 146 × 96 mm |

## Sestavení

![Animace sestavení krok za krokem](docs/sestaveni.gif)

**[Návod na tisk, sestavení a montáž](docs/NAVOD.md)** ([PDF](docs/navod.pdf))

## Co je v repozitáři

| Složka | Obsah |
|---|---|
| [`stl/`](stl) | díly otočené pro tisk, pro všechny tiskárny |
| [`3mf/`](3mf) | rozložení na podložku 256 × 256 mm (Bambu Lab P1S), jedna barva |
| [`step/`](step) | díly a celá sestava pro úpravy v CADu (Fusion, FreeCAD, Onshape…) |
| [`zdroj/`](zdroj) | parametrický zdroj modelu v textovém formátu Partdown |
| [`docs/`](docs) | návod, obrázky a interaktivní náhled (používá [three.js](https://threejs.org), licence MIT) |

Všechno najednou stáhnete přes **Code → Download ZIP**.

## Tiskárny

Rozložení pro Bambu Lab P1S je ověřené v souboru 3MF. Podle rozměrů podložky by se díly měly vejít i na Snapmaker U1, FLSUN S1 a Qidi X-Max 3, tam použijte STL.

## Pevnost

Výpočet pro PETG, bez vrutů, hmoždinek, lepených spojů, nárazů a opakovaného zatížení:

| Zatížení | Bezpečnostní koeficient | Cíl |
|---|---|---|
| Krátké opření dlaně o víko, 20 kg | 2,52 | 2 |
| Prudké zatažení za papír, asi 9 kg | 2,64 | 2,5 |

Výtisk se špatně spojenými vrstvami by podle odhadu praskl už při menší síle, než jakou uvádí tabulka. O držák se proto neopírejte a nic na něj nevěšte.

## Licence

[Creative Commons Uveďte původ 4.0 (CC BY 4.0)](LICENSE). Model můžete používat, upravovat, šířit i prodávat. Vždy ale musíte uvést autora, odkázat na licenci a napsat, jestli jste něco změnili. Například:

> Držák toaletního papíru 1541, autor [zertechleba](https://github.com/zertechleba/drzak-toaletniho-papiru-1541), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Upraveno: …

Projekt nijak nesouvisí s držiteli značky Commodore.
