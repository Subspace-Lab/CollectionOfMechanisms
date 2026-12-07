# Li_Juan_2004 — H2/O2 mechanism (8 species / 19 reactions)

Hydrogen–oxygen mechanism from Li, Zhao, Kazakov & Dryer (2004), distributed here in
CHEMKIN (`.inp`), Cantera CTI (`.cti`) and Chemkin-XML (`.xml`) form.

## Source

- **Paper**: Li, J.; Zhao, Z.; Kazakov, A.; Dryer, F. L.
  "An updated comprehensive kinetic model of hydrogen combustion",
  *International Journal of Chemical Kinetics* **2004**, 36(10), 566–575.
  DOI: [10.1002/kin.20026](https://doi.org/10.1002/kin.20026)
- **Files**: `h2_li_19.inp` / `.cti` / `.xml` as originally contributed to this repository.

## Contents

| File | Notes |
|---|---|
| `h2_li_19.inp` | CHEMKIN format, **self-contained**: ELEMENTS / SPECIES / THERMO / REACTIONS / TRANSPORT in one file |
| `thermo.dat` | THERMO section extracted from `h2_li_19.inp` (9 species, NASA-7) |
| `tran.dat` | TRANSPORT section extracted from `h2_li_19.inp` (see caveat below) |
| `h2_li_19.cti` | Cantera CTI format — **only works with Cantera 2.x**; CTI support was removed in Cantera 3.0 |
| `h2_li_19.xml` | Chemkin XML format |

- Species: `H2 O2 O OH H2O H HO2 H2O2 N2` — 8 H/O species plus N2 as diluent
- Reactions: 19 reversible elementary reactions
  (21 rate-parameter lines in `h2_li_19.inp`, because two pairs are marked `DUPLICATE`)

## Converting to Cantera YAML (required for Cantera 3.x)

```bash
ck2yaml --input=h2_li_19.inp --output=h2_li_19.yaml
```

`h2_li_19.inp` is self-contained, so `--thermo` / `--transport` are not needed.
If your Cantera version insists on separate files, use:

```bash
ck2yaml --input=h2_li_19.inp --thermo=thermo.dat --transport=tran.dat --output=h2_li_19.yaml
```

## ⚠ Known issue: `tran.dat` contains 4 extra species

The TRANSPORT section of `h2_li_19.inp` still carries four entries that are **not** species of
this mechanism — leftovers from the CO/H2 parent mechanism it was derived from:
`CO`, `CO2`, `AR`, `HE`.

`tran.dat` is a **verbatim extraction**, so these four lines are still present. Consequences:

- Most tools (Cantera `ck2yaml` and friends) simply ignore them with a warning;
- Strict CHEMKIN preprocessors may complain.

**If your tool complains, delete these four lines from `tran.dat`:**

```
CO                 1    98.100     3.650     0.000     1.950     1.800
CO2                1   244.000     3.763     0.000     2.650     2.100
AR                 0   136.500     3.330     0.000     0.000     0.000
HE                 0    10.200     2.576     0.000     0.000     0.000 ! *
```

`thermo.dat` does not have this problem — it contains exactly the 9 species above.

## Provenance note

The header of `h2_li_19.inp` reads:

```
! Modified from Dryer's mechanism
!   By Ramanan Sankaran - 02/08/05
! chem.inp for CO/H2 combustion
! Authors: J. Li, Z. Zhao, A. Kazakov, F.L. Dryer,
!  modified by evatt - started from CO, and ripped out all carbon
```

That is, this file is the **carbon-free H2 subset** of a CO/H2 mechanism, consistent with the
H2/O2 sub-model of Li et al. (2004), but not a file independently released by the authors.
Keep this in mind if exact bit-for-bit reproduction of the original publication matters.

## Validated range (from Li et al. 2004)

Approximately **0.3–87 atm, 298–3000 K, equivalence ratio 0.25–5.0**.

The mechanism has been applied well outside this range in the literature — for example
Huo, Wang & Yang, *Combustion and Flame* **2014**, 161(12), 3040–3050
(DOI: [10.1016/j.combustflame.2014.06.005](https://doi.org/10.1016/j.combustflame.2014.06.005))
used it for O2/H2 counterflow diffusion flames up to **200 atm and >3000 K**, while noting that
"an improved kinetics scheme is warranted for higher pressures and temperatures".

**Use 1–50 atm as a reproduction baseline; treat >87 atm as trend-level only.**
