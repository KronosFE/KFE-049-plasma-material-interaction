# KFE-049: Plasma-Material Interaction in a Compact Spherical-Tokamak Breeder: Sputtering, Net Erosion, and Redeposition Setting the Plasma-Facing-Surface Lifetime

- **Paper:** [10.5281/zenodo.24546858](https://doi.org/10.5281/zenodo.24546858)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The physical-sputtering source term for the plasma-facing surfaces of Hyperion, a compact negative-triangularity spherical-tokamak breeder. The lifetime of a plasma-facing surface is set one incident ion at a time: the ion flux erodes the wall by physical sputtering, part of the eroded material returns by redeposition, and the difference, net erosion, fixes how long an armour tile lasts and how much high-Z material migrates into the plasma. The erosion source term is posed as a formal binary-collision transport problem and solved with the high-performance Monte-Carlo code RustBCA over a 36-case matrix of deuterium, tritium and helium ions on a tungsten first wall and on the candidate low-activation divertor alloy Ta32Re26W18Ti14V10, spanning 100 to 1000 eV and 0 to 60 degrees incidence. The deuterium-on-tungsten yield peaks at 1.35e-2 atoms per ion, on the accepted literature value of order 1e-2, and is identically zero at 100 eV because that energy lies below the analytic sputtering threshold of 213 eV that the same collision theory predicts, a parameter-free internal validation. Across all species the tungsten surface peaks at 8.92e-2 atoms per ion at the helium 1000 eV, 60 degree corner. The divertor alloy peaks higher, at 1.44e-1 atoms per ion, its erosion carried by the light titanium and vanadium constituents, which sputter above threshold across the whole range while the heavy tungsten, tantalum and rhenium stay below threshold up to 300 eV; in steady state this drives a self-limiting, heavy-enriched altered surface layer. Converting yields to a recession budget and closing the boundary through the sheath shows that at the sub-threshold impact energies of detached-divertor operation the effective yield collapses and net erosion is sub-monolayer per pulse, placing the tungsten first wall in the slow-erosion regime. The reference yield map fixes the source term on which the surface-erosion budget and the real-time erosion/redeposition tracker are built. The one honest gate is that these are physical-sputtering yields in the binary-collision approximation, without chemical sputtering or redeposition-resolved surface evolution, both of which reduce net erosion below the source-term values reported here. Design point I_p 9.66 MA, B_0 8.0 T, centrepost 16.84 T, Q 3.076, P_fus 85.04 MW, neutron wall load 1.885 MW/m2. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`plasma-material-interaction-in-a-compact-spherical-tokamak.pdf`](plasma-material-interaction-in-a-compact-spherical-tokamak.pdf) | The paper, print-clean PDF |
| [`plasma-material-interaction-in-a-compact-spherical-tokamak.html`](plasma-material-interaction-in-a-compact-spherical-tokamak.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-049%20%E2%80%94%20plasma-material-interaction-in-a-compact-spherical-toka/plasma-material-interaction-in-a-compact-spherical-tokamak.html)) |
| [`KFE-049_package/`](KFE-049_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-049_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-049_LICENSE-DATA`](KFE-049_package/KFE-049_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-049_package
sh KFE-049_verify.sh       # check every file against its SHA-256 checksum
sh KFE-049_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-049_REPRODUCE.md`](KFE-049_package/KFE-049_REPRODUCE.md).
Provenance and validation: [`KFE-049_PROVENANCE.md`](KFE-049_package/KFE-049_PROVENANCE.md).
Field definitions: [`KFE-049_DATA_DICTIONARY.md`](KFE-049_package/KFE-049_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Plasma-Material Interaction in a Compact Spherical-Tokamak Breeder: Sputtering, Net Erosion, and Redeposition Setting the Plasma-Facing-Surface Lifetime*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546858

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
