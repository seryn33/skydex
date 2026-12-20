---
id: euclid-dr1-wide-j061153-cluster-lens
name: "J061153.73-352751.36: Group/Cluster-Scale Strong Lens Candidate in Euclid DR1 Wide"
batch_count: null
short_description: "Group/cluster strong lens candidate in Euclid DR1 Wide (theta_E=1.71\", r_arc=3.15\", mu=10.5x, dBIC=+1086.9)"
subtitle: "Euclid DR1 Wide (VIS, Y, J, H) | z_phot = 0.52 | theta_E = 1.71\" | mu = 10.5x | dBIC = +1086.9 vs H0_2disks"
claim: >-
  Identifies J061153.73-352751.36 (Euclid MER -929738624354642680; z_phot = 0.52, BCG VIS = 19.43, H = 17.42) in Euclid
  DR1 Wide as a group/cluster-scale strong gravitational lens candidate. A bright, curved,
  tangential blue arc at r = 3.15" (VIS SNR = 255.7, axis ratio a/b = 3.31, azimuthal span 54.9 deg, curvature ratio
  0.964) is 0.94 mag bluer than the BCG in 4-band PSF-matched photometry (VIS-H = 0.929 +/- 0.009 vs 1.865 +/- 0.001).
  Lenstronomy modeling on 5,466 VIS pixels (SIE + external shear + 3 red-member SIS perturbers) yields theta_E = 1.71",
  e_lens = 0.468, |gamma_ext| = 0.068, and mu_tot = 10.51x, outperforming 1-disk and 2-disk unlensed null models by
  dBIC = +1540.4 and dBIC = +1086.9 respectively. A key limitation is that H1_cluster predicts no bright opposite
  counter-image and spectroscopy is required to confirm the source redshift.
claim_type: new discovery
status: candidate
kind: strong-gravitational-lens-cluster
uat:
  - Strong gravitational lensing
  - Galaxy clusters
  - Gravitational lensing
author: "@seryn33"
date: "2026-12-20"
known_host: false
moving: false
discoverer: "Samuel De Queiroz (@seryn33)"
discovered_date: "2026-12-20"
viewer: data-plot
images:
  crosshair: false
  fov_arcsec: 18.1
  scale_label: "ESA Euclid DR1 Wide (VIS 0.10\"/px, NISP Y/J/H) · 18.1\" x 18.1\" (N up, E left)"
  cutout_label: "Euclid DR1 H/Y/VIS RGB cutout and 12.1\" zoom highlighting the 3.15\" giant blue tangential arc"
  cutouts:
    - src: findings/assets/euclid-dr1-wide-j061153-cluster-lens/euclid_rgb_cutout.webp
      label: "Euclid DR1 H/Y/VIS RGB cutout (18.1\" x 18.1\", N up, E left): red BCG (z_phot = 0.52), red group members, and giant curved blue arc at r = 3.15\" (dashed circle: theta_E = 1.71\")"
    - src: findings/assets/euclid-dr1-wide-j061153-cluster-lens/j061153_vis_zoom.webp
      label: "12.1\" x 12.1\" RGB and high-resolution Euclid VIS zoom showing the tangential blue arc at 3.15\" (SNR = 255.7, span = 54.9 deg)"
coords:
  ra_deg: 92.9738624094
  dec_deg: -35.464268009
  epoch_mjd: null
identifiers:
  - EUCL-DR1 J061153.73-352751.36
  - Euclid MER -929738624354642680
  - WISEA J061153.77-352751.4
summary_rows:
  - label: Einstein radius & shear
    value: "1.71\" (|gamma| = 0.068)"
    dim: "SIE e = 0.468 + 3 red-member SIS perturbers (0.55\", 0.25\", 0.37\")"
  - label: giant blue arc
    value: "r = 3.15\" (SNR = 255.7)"
    dim: "a/b = 3.31, span 54.9 deg, dtheta = 7.3 deg, curvature = 0.964"
  - label: model selection (VIS)
    value: "dBIC = +1086.9"
    dim: "H1_cluster vs H0_2disks (+1540.4 vs H0_disk; 5,466 VIS pixels)"
  - label: magnification
    value: "mu_tot = 10.51x"
    dim: "Single lensed Sersic source under H1_cluster"
  - label: 4-band color contrast
    value: "d(VIS-H) = -0.936 mag"
    dim: "Arc VIS-H = 0.929 +/- 0.009 vs BCG 1.865 +/- 0.001"
  - label: deflector photo-z
    value: "z_phot = 0.52"
    dim: "Euclid DR1 PHZ median (BCG Sersic VIS = 19.43, H = 17.42)"
viewer_data:
  export_pill: "J061153.73-352751.36: 4-band PSF-matched AB magnitudes (Euclid VIS, Y, J, H)"
  plot:
    mode: scatter
    title: "J061153.73-352751.36: 4-Band PSF-Matched Aperture SED (VIS, Y, J, H)"
    x_label: "Effective wavelength (microns: VIS=0.71, Y=1.08, J=1.37, H=1.77)"
    y_label: "PSF-matched aperture AB magnitude"
    invert_y: true
    x_min: 0.60
    x_max: 1.90
    y_min: 17.8
    y_max: 22.6
    legend_pos: bottom-right
    series:
      - label: "BCG deflector (VIS-H = 1.865 +/- 0.001)"
        color: "#ef4444"
        style: line
        points:
          - [0.71, 20.014]
          - [1.08, 18.886]
          - [1.37, 18.529]
          - [1.77, 18.149]
      - label: "Giant blue arc at 3.15\" (VIS-H = 0.929 +/- 0.009)"
        color: "#38bdf8"
        style: line
        points:
          - [0.71, 22.059]
          - [1.08, 21.340]
          - [1.37, 21.131]
          - [1.77, 21.130]
reproduce:
  data_inputs: "Public ESA Euclid DR1 Wide cutouts (Tile 102035035; VIS, NIR_Y, NIR_J, NIR_H) and MER/PHZ catalogs for Euclid MER -929738624354642680. Machine-readable photometry, vetting, and lenstronomy duel receipt: findings/code/euclid-dr1-wide-j061153-cluster-lens/j061153_results.json."
reported_to: "not yet"
---

## Summary & Novelty

**Author:** Samuel De Queiroz (ORCID [0009-0003-7113-7784](https://orcid.org/0009-0003-7113-7784), `@seryn33`).

From a wide-field 24" x 24" giant-arc search across **2,077 rich red-sequence groups and clusters** selected from 1,908,308 red galaxies in ESA Euclid DR1 Wide (~1,900 deg^2), **J061153.73-352751.36** (`Euclid MER -929738624354642680`, `RA = 92.973862 deg`, `Dec = -35.464268 deg`, Tile `102035035`) is evaluated as a **group/cluster-scale strong gravitational lens candidate**. The central red BCG has `z_phot = 0.52` (Euclid PHZ median, catalog Sersic `VIS = 19.43`, `H = 17.42`, `VIS - H = 2.02`) and is surrounded by red companion galaxies in the 18" x 18" field.

**Novelty checks (30" cone):** Absent from our 29,465-object master known-lens catalog (nearest known lens at `435.6"` / `7.26'`), NASA ADS (0 hits), Skydex (0 matches), VizieR keyword search (`-words=lens`, 0 hits), and 13 major DES/Legacy/KiDS/SuGOHI strong-lens VizieR catalogs (`Jacobs+19`, `Huang+20`, `Huang+21`, `Rojas+22`, `Stein+22`, `Storfer+24`, `Diehl+17`, `O'Donnell+22`, `Dawes+23`, `Petrillo+19`, `Li+20`, `Shu+22`, `Zaborowski+23`; 0 hits). A 30" NED cone search returns only five unreferenced WISEA IR sources (closest `WISEA J061153.77-352751.4`, `IrS`, no redshift). CDS SIMBAD TAP returned HTTP 404/timeout during automated verification.

![J061153.73-352751.36 Euclid DR1 RGB and VIS zoom](findings/assets/euclid-dr1-wide-j061153-cluster-lens/j061153_vis_zoom.webp)

## 4-Band PSF-Matched Photometry and Lenstronomy Model Comparison

At `r = 3.15"` (`dx = -1.44"`, `dy = +2.80"`) from the BCG lies a prominent curved blue tangential arc (`area = 328 px`, `VIS SNR = 255.7`, axis ratio `a/b = 3.31`, tangential misalignment `dtheta = 7.3 deg`, azimuthal span `54.9 deg`, curvature ratio `0.964`). Four-band PSF-matched aperture photometry (full receipt in `findings/code/euclid-dr1-wide-j061153-cluster-lens/j061153_results.json`) gives `VIS = 20.014 +/- 0.001`, `Y = 18.886 +/- 0.001`, `J = 18.529 +/- 0.001`, `H = 18.149 +/- 0.001` (`VIS - H = 1.865 +/- 0.001`) for the BCG, and `VIS = 22.059 +/- 0.003`, `Y = 21.340 +/- 0.008`, `J = 21.131 +/- 0.001`, `H = 21.130 +/- 0.008` (`VIS - H = 0.929 +/- 0.009`, `J - H = 0.001 +/- 0.008`) for the giant blue arc, which is **`0.936 mag` bluer** than the BCG in `VIS - H`.

We tested the lensing hypothesis on `5,466` VIS pixels after subtracting a two-Sersic BCG light model and masking unrelated off-color field objects while retaining the full sky annulus to penalize spurious counter-images:

| Model | Free params (k) | chi2 | red chi2 | BIC | dBIC (H1 vs null) |
|---|---:|---:|---:|---:|---:|
| `H0_disk` (1 unlensed Sersic) | 6 | 8714.7 | 1.596 | 8766.3 | **`+1540.4`** |
| `H0_2disks` (2 unlensed Sersics) | 12 | 8209.5 | 1.505 | 8312.8 | **`+1086.9`** |
| **`H1_cluster` (SIE + shear + 3 SIS + 1 lensed Sersic)** | **16** | **7088.2** | **1.301** | **7225.9** | **baseline** |

The best-fit `H1_cluster` model yields `theta_E = 1.71"`, `e_lens = 0.468`, external shear `|gamma_ext| = 0.068`, red-member SIS perturber Einstein radii `[0.547", 0.246", 0.366"]`, and total magnification `mu_tot = 10.51x`.

## Limitations and Recommended Follow-Up

1. **No confirmed opposite counter-image:** Under `H1_cluster`, no bright opposite counter-image is predicted in the opposite 130 deg sector (`0 sigma` predicted peak). Although a `12 sigma` residual peak appears in that opposite sector, it is not reproduced as a model-matched counter-image of the primary arc.
2. **Moderate lens ellipticity & photometric redshift only:** The deflector redshift (`z_phot = 0.52`) is photometric and `H1_cluster` prefers a moderately elliptical halo (`e = 0.468`), so a strongly curved star-forming galaxy or tidal feature at the group redshift cannot be excluded from imaging alone.
3. **Spectroscopy required:** Follow-up spectroscopy of the BCG and the `VIS = 22.06` blue arc is required for spectroscopic confirmation.

*Catalog-check note:* Absence from automated full-text and catalog queries does not exclude appearance under an unlisted cross-identifier or in unpublished follow-up lists.
