# San Diego Mechanism (2016-12-14)

The mechanism of the Combustion Research Group at UC San Diego, in CHEMKIN format.

- **Source**: <https://web.eng.ucsd.edu/mae/groups/combustion/mechanism.html>
  (release dated 2016-12-14; thermo and transport files dated 2016-08-15)
- **Reference**: "Chemical-Kinetic Mechanisms for Combustion Applications", San Diego Mechanism
  web page, Mechanical and Aerospace Engineering (Combustion Research), University of California
  at San Diego (<http://combustion.ucsd.edu>)

## Contents

| File | Upstream name | Notes |
|---|---|---|
| `chem.inp` | `sandiego20161214_mechCK.txt` | 59 species, 271 reactions |
| `thermo.dat` | `sandiego20160815_therm.txt` | NASA-7 polynomials |
| `tran.dat` | `sandiego20160815_trans.txt` | transport data |

- Elements: `N AR HE H O C`
- Species: 59 (including `N2`, `AR`, `HE`)
- Reactions: 271 entries (6 marked `DUPLICATE`)

## Scope

This is the **complete** San Diego mechanism, covering H2 / CO / C1–C4 chemistry.
Sub-mechanisms for nitrogen (NOx), JP-10, heptane and DME are distributed separately upstream
and are **not** included here.

Note that `Hydrogen_H2/UCSD_reduced/` in this repository is a *reduced H2-only* variant;
this folder is the full mechanism.

## Version caveat

Some publications quote species/reaction counts that differ from the ones above, because they
used an earlier release. For example, Eckart et al., *Int. J. Hydrogen Energy* **48** (2023)
14068–14078, Table 1 of the supplementary material lists:

| label in that paper | species | reactions |
|---|---|---|
| San Diego (C1) | 50 | 247 |
| UCSD (C4) | 57 | 268 |

Those numbers do **not** match the 2016-12-14 release (59 / 271) exactly. If you need to
reproduce that paper bit-for-bit, pick the release whose header matches their counts from the
release archive on the UCSD page rather than using this snapshot.

Earlier releases are archived at the same URL, e.g.
`sdmech/sandiego20141004/`, `sdmech/sandiego20140217/`, `sdmech/sandiego20111122/`.
