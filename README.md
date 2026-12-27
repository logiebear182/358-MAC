# .358 MAC (Medium AR Cartridge) — Open Preliminary Cartridge Concept (v0.1)

**Original Concept:** Logan Matson  
**Date:** December 27, 2026  
**License:** Creative Commons Attribution 4.0 International (`CC BY 4.0`) — see [`LICENSE`](LICENSE)

> **Preliminary Engineering Concept — Not SAAMI Standardized / Not Published Load Data**  
> All dimensions are preliminary paper-design specifications for review and refinement with a qualified reamer maker (Manson / JGS / PTG) after measuring real formed brass. All velocities, charges, and pressures listed below are theoretical Gordon's Reloading Tool (GRT) simulations — **not** tested or published load data.

**Provenance:** The initial concept draft was recorded Dec 26, 2026 as `.358 Matson` and finalized Dec 27, 2026 as `.358 MAC` (*Medium AR Cartridge*). Original concept by Logan Matson.

---

## Why the .358 MAC (Medium AR Cartridge)?

The **.358 MAC** (**Medium AR Cartridge**) is an open wildcat concept designed to deliver **AR-10 `.358 Winchester` hunting energy out of a standard AR-15** — without the thin-lug `.473"` bolt face required by `.358 Yeti` — by necking factory **`.400 Legend`** brass down to **`.358"`** with a `30°` shoulder on a standard **`.422"` (`6.8 SPC`) bolt face**.

At a conservative **`45,000 psi` design MAP**, upper-bound bolt thrust (`~6,842 lbf`) matches `5.56 NATO` (`~6,925 lbf`), keeping AR-15 bolt lugs well inside their fatigue envelope while leaving headroom up to `50,000 psi` (`6.8 SPC` gas-gun class). A **`1:8"` twist** supports dual-purpose use: `175–180 gr` supersonic copper hunting bullets and `250–300 gr` heavy subsonics through a `.36`-cal suppressor.

---

## Preliminary Specifications (v0.1)

| Parameter | Preliminary Spec |
|---|---|
| Parent Case | `.400 Legend` (1-pass neck-down to `.358"`) |
| Rim / Bolt Face | `.422"` rebated rim (`6.8 SPC` bolt face) |
| Base Diameter | `.4400"` (`.4420"` min chamber) |
| Case Length | `1.550"` (`1.550"–1.560"` chamber) |
| Shoulder Angle | `30°` half-angle (`60°` included) |
| Neck Length | `0.285"` (`~0.3836"` est. loaded OD / `.387"` prelim. chamber) |
| Max COAL | `2.260"` (standard AR-15 magazine length) |
| Est. Case Capacity | `~40.7 gr H2O` (overflow) |
| Primer | Small Rifle Primer |
| Design MAP | `45,000 psi` (`50,000 psi` AR-15 gas-gun ceiling) |
| Rifling Twist | `1:8"` R.H. (dual-purpose supersonic + subsonic) |
| Throat (Preliminary) | `.3585"` freebore × `0.055"`, `1°30'` leade |

![.358 MAC (Medium AR Cartridge) Preliminary 2D Drawing](358-mac-drawing.png)

---

## Theoretical Performance Snapshot (GRT 45,000 psi, 150 yd Zero)

*Lead public reference uses Bear Creek Ballistics `175 gr` HV copper (published `0.295` G1 BC, `1,150 fps` min expansion). Hammer `178 gr` Stone Hammer (`0.315` G1 BC est.) shown as secondary projection. Expect ±50–100 fps real-world variance until pressure-tested.*

| Cartridge & Load | Platform / Bbl | MV (fps) | Muzzle (ft-lb) | 300 yd (ft-lb) | 300 yd Drop | 1,000 ft-lb Range | Free Recoil |
|---|---|---:|---:|---:|---:|---:|---:|
| **.358 MAC** (`175 gr` BCB, GRT) | AR-15 / `16"` | 2,337 | 2,122 | 954 | −18.8" | 283 yd | 11.3 ft-lb |
| **.358 MAC** (`175 gr` BCB, GRT) | AR-15 / `18"` | 2,388 | 2,215 | 1,002 | −17.8" | 301 yd | 11.2 ft-lb |
| **.358 MAC** (`175 gr` BCB, GRT) | AR-15 / `10"` | 2,116 | 1,740 | 765 | −23.9" | 204 yd | 11.1 ft-lb |
| **.358 MAC** (`178 gr` Hammer, GRT) | AR-15 / `18"` | 2,443 | 2,359 | 1,133 | −16.3" | 348 yd | 12.4 ft-lb |
| `.338 ARC` (`175 gr` HP Match, factory) | AR-15 / `16"` | 2,075 | 1,673 | 892 | −22.3" | 247 yd | 8.5 ft-lb |
| `.400 Legend` (`215 gr` Nosler, ref) | AR-15 / `20"` | 2,250 | 2,417 | 791 | −24.8" | 238 yd | 14.6 ft-lb |
| `.358 Win` (`200 gr` SP, est.) | AR-10 / `18"` | 2,310 | 2,369 | 1,031 | −19.7" | 310 yd | 16.0 ft-lb |

---

## Included Files

- [`358-MAC-Concept-Record-2026-12-27.pdf`](358-MAC-Concept-Record-2026-12-27.pdf) — Full 3-page dated specification, design notes, ballistics, and 2D drawing
- [`358-MAC-Market-Comparison-2026-12-27.pdf`](358-MAC-Market-Comparison-2026-12-27.pdf) — 2-page visual comparison tables and 4-panel charts vs. market cartridges
- [`358-mac-drawing.pdf`](358-mac-drawing.pdf) / [`358-mac-drawing.png`](358-mac-drawing.png) — Standalone SAAMI-style 2D concept drawing
- [`SHA256SUMS.txt`](SHA256SUMS.txt) — Cryptographic file fingerprints
- [`LICENSE`](LICENSE) — Creative Commons Attribution 4.0 International (`CC BY 4.0`)

---

## Open Refinement Checklist (Contributions Welcome)

Gunsmiths, reamer makers, barrel makers, and reloaders are welcome to test, refine, and submit improvements under `CC BY 4.0`:
1. **Formed neck wall thickness:** Size factory `.400 Legend` brass to `.358"`, measure loaded neck OD, and finalize chamber neck clearance (likely `.389"–.392"` if neck-turning is avoided).
2. **Magazine feeding:** Test dummy rounds with a `30°` shoulder at `1.225"` in `.400 Legend` and `6.8 SPC` AR-15 magazines.
3. **Freebore & throat tuning:** Finalize freebore for `175–180 gr` turned copper hunting bullets vs. `250–300 gr` subsonics at `2.260"` COAL.
4. **Pressure-tested load development:** Measure real transducer pressure and velocity with `H110`/`W296`, `Lil'Gun`, `CFE BLK`, and `1680`-class powders at `45,000`–`50,000 psi`.
5. **Gas-port sizing:** Tune pistol/carbine gas ports for reliable suppressed subsonic + unsuppressed supersonic cycling.
