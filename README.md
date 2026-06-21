# Dillon XL750 — Caliber Conversion Tool

An interactive, self-contained HTML reference tool for identifying shared components across Dillon XL750 caliber conversion kits. Built to minimize purchase overhead when expanding a caliber lineup by surfacing part-number overlap across all 88 calibers listed in the official XL750 conversion chart.

> **Unofficial Reference** — Always verify part numbers and pricing at [dillonprecision.com](https://www.dillonprecision.com) before ordering. Pricing is not embedded in this tool.

---

## Background

This tool was developed through an iterative conversation with Claude (Anthropic) using the Dillon XL750 caliber conversion chart (pages 34–35 of the XL750 owner's manual) as the source document. The PDF was uploaded directly and parsed into a structured JavaScript dataset. Several rounds of bug-fixing were required to resolve rendering failures caused by nested template literals in the HTML generation functions — ultimately resolved by refactoring all HTML builders to use plain string concatenation.

---

## What It Does

### Caliber Detail View
Select any caliber from the left panel to see all 7 conversion components with their Dillon part numbers:

| Component | Description |
|---|---|
| Casefeed Adapter | Feeds cases from the case feeder into the press |
| Arm Bushing | Mounts the case feeder arm to the press |
| Body Bushing | Fits the case into the toolhead |
| Sta 1 Locator | Station 1 sizing locator |
| Shellplate | Indexes cases through the stations |
| Powder Funnel | Flares case mouth for bullet seating |
| Buttons | Toolhead buttons for station setup |

Components highlighted in green are shared with at least one other caliber — meaning you may already own them.

### Component Sharing Analysis
For each component in the selected caliber, the tool shows every other caliber that uses the **exact same part number**. This tells you which calibers you can partially set up with parts already in hand.

### Expansion Efficiency Ranking
Every other caliber is scored by how many of its 7 components match the selected caliber's components. Sorted from most- to least-compatible. Expanding the row shows a full **Component Delta** — green checkmarks for parts you already own, red marks for parts you'd need to purchase, with specific part numbers for each.

The total purchase count for adding any caliber is:
```
1 (conversion kit, always unique) + number of non-matching components
```

### Build List
Add multiple calibers to a build list and get a consolidated purchase summary:
- All required conversion kits listed by part number
- All components deduplicated — shared parts are listed once with a `×N` multiplier showing how many calibers in your list use them
- All applicable notes/required accessories flagged

### Share Link
The Build List view includes a **Copy Share Link** button. This encodes your selected caliber IDs into the URL hash (`#wl=9,14,20`), so someone with the same HTML file can open your exact configuration by clicking the link.

---

## Covered Calibers

**88 calibers total** — 27 pistol, 61 rifle — sourced from XL750 conversion chart pages 34–35.

<details>
<summary>Pistol calibers (27)</summary>

22 Remington Jet · 256 Winchester Mag · 25-20 Winchester · 30 Luger / 7.62x25mm Tokarev · 32 ACP / 7.65MM / 32 Short Colt · 32 S&W Long / 32 H&R / 327 Fed · 32-20 Winchester · 7mm TCU · 9mm / 38 Super / 9x21 · 9x18 Makarov · 9x25 Dillon / 357 Sig · 380 ACP · 38 Super Comp · 38 Special / 357 Mag · 38-40 Winchester · 40 S&W / 10mm · 41 Magnum · 44-40 Winchester · 44 Special / 44 Magnum · 45 ACP / .45 GAP · 45 Auto Rim · 45 Colt / 454 Casull · 45 Winchester Magnum · 460 S&W · 475 Linebaugh / 480 Ruger · 500 S&W · 50 AE

</details>

<details>
<summary>Rifle calibers (61)</summary>

17 Remington · 204 Ruger · .218 Bee · .22 Hornet · .22 Remington Jet · .221 Rem Fireball · 222 Rem / 222 Rem Mag · 224 Valkyrie · 223 Rem / 5.56 / 22 Nosler · 22-250 Remington · .220 Swift · 223 WSSM · 224 Weatherby · 6mm PPC · 6.0 Creedmoor · 243 Win / 6mm Rem · 243 WSSM · .25-20 Winchester · 25-06 / 257 Roberts / 257 AI · 25 WSSM · 256 Win Mag · 6.5 Creedmoor · 6.5 Grendel · 6.5x55 Mauser / 260 Rem · 264 Win Mag / 6.5 Rem Mag · 26 Nosler · 6.8 SPC · 270 Win / 280 Rem / 7mm Expr · 270 Wby / 7mm Rem Mag · 7mm RUM · .270/7mm WSM / 7mm RSAUM · 28 Nosler · 7.62x39mm · 7.62x54r · 30AR · 30 M1 Carbine · 300 Blackout · 30-30 Winchester · 308 Marlin Express · 308 / 30-06 / .30TC · 300 Wby/Win/H&H / 308 Norm · 300 WSM / 300 RSAUM · 30 Nosler · 300 Rem Ultra Mag · 303 British · 8x57mm Mauser · 32-20 Winchester · 325 WSM · 33 Nosler · 338 Win Mag / 340 Weatherby · 338 Rem Ultra Mag · 38-40 Winchester · 350 Remington Magnum · 375 H&H Mag · 375 Rem Ultra Mag · 44-40 Winchester · 444 Marlin · 450 Bushmaster · 458 SOCOM · 458 Win Mag · 45-70 Government

</details>

---

## Notes Legend

The following notes from the original chart are embedded and displayed per caliber:

| # | Note |
|---|---|
| 1 | Requires Extra Large powder bar for Standard powder measure (charges up to 85 gr) — Part #21353 |
| 2 | Requires Casefeed Plate spacer washer — Part #13703 |
| 3 | Requires Magnum rifle casefeed conversion kit — Part #11069 |
| 4 | Requires Extra Large powder die — Part #21253 |
| 5 | Cases can be Large or Small primer |
| 6 | Requires Magnum Powder Measure system for charges over 85 grains — Part #97126 |
| 7 | Requires Extra Small powder bar for standard powder measure (charges under 4 gr) — Part #20780 |

---

## Technical Notes

- **Single file, zero dependencies** — all CSS and JavaScript are inline. No CDN, no web fonts, no server required. Opens directly from the filesystem in any modern browser.
- **All HTML generation uses string concatenation** — template literals caused silent rendering failures when nested inside `.map()` callbacks assigned to `innerHTML`. Every builder function (`bGrid`, `bNotes`, `bShare`, `bDelta`, `bExp`) uses explicit string concatenation only.
- **Component comparison is by part number** — two calibers share a component if and only if their part numbers match exactly. `See Notes` entries are excluded from sharing comparisons since they depend on external accessories.
- **"See Notes" calibers** — arm bushing and body bushing are listed as "See Notes" for certain magnum calibers (WSSM, WSM, RUM, Tall Mag variants). These require the magnum casefeed conversion kit (#11069) and are flagged accordingly.

---

## Development History

| Iteration | Change |
|---|---|
| v1 | Initial tool — full dataset, component sharing, expansion ranking, build list |
| v2 | Bug fix attempt — identified nested template literal issue, applied str_replace patches |
| v3 | **Current** — complete rewrite as single self-contained file; all HTML builders refactored to string concatenation; URL hash-based build list sharing added |

---

## Disclaimer

This tool is an unofficial reference derived from the Dillon XL750 owner's manual conversion chart. Part numbers and kit configurations may change. Always cross-reference against the current Dillon documentation and verify pricing at [dillonprecision.com](https://www.dillonprecision.com) before placing orders.
