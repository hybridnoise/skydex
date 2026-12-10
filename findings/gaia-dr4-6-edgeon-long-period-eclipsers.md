---
id: gaia-dr4-6-edgeon-long-period-eclipsers
name: "Gaia DR4 191258505762367872"
batch_count: 6
short_description: "Six isolated dead-edge-on (i~90 deg) 2.8-7.7 yr eclipsing astrometric binaries, including 2 dark WDs"
claim: "Six isolated (nbrs5=0, ipd=0, G>9, 0 arXiv hits) Gaia DR4 long-period (2.77-7.70 yr) astrometric binaries with dead-edge-on inclinations (89.37-93.70 deg, geometric eclipse probability 0.13%-0.21%) show deep EpochPhotometry dips, including two nearby dark white dwarf candidates: 191258505762367872 (G=9.40, i=90.18 deg, m2=0.60 Msun, fluxratio=0.010) and 117889744106063744 (G=11.93, i=89.37 deg, m2=0.49 Msun, fluxratio=0.064)."
claim_type: new discovery
kind: dark-companion
moving: false
discoverer: "Nolan Andrews (@hybridnoise)"
discovered_date: "2026-12-10"
reported_to: "staged on Zenodo (Paper 21)"
viewer: data-plot
coords:
  ra_deg: 83.633006
  dec_deg: 40.805816
  epoch_mjd: 57936.0
identifiers:
  - "Gaia DR4 191258505762367872"
  - "Gaia DR4 117889744106063744"
  - "Gaia DR4 186519404487952384"
  - "Gaia DR4 139733810334712064"
images:
  cutout: null
  fov_arcsec: 48
  survey: dss2
  blink_surveys:
    - dss2
    - unwise
summary_rows:
  - label: lead
    value: "G = 9.40 · P = 3.37 yr · i = 90.18 deg"
    dim: "m1 = 1.42 Msun · m2 = 0.60 Msun · fluxratio = 0.010 (dark WD)"
  - label: sibling
    value: "G = 11.93 · P = 7.70 yr · i = 89.37 deg"
    dim: "117889744106063744 · m1 = 0.80 · m2 = 0.49 · fr = 0.064"
  - label: vetting
    value: "6/6 nbrs5 = 0 · 0 G<8 within 60\" · 0 arXiv"
    dim: "Rule 18 (G>9, 85<=i<=95 deg) · p_ecl = 0.13%-0.21%"
viewer_data:
  export_pill: "N=6 dead-edge-on 2.8-7.7 yr binaries · 2 dark WDs"
  plot:
    mode: scatter
    x_label: "Gaia DR4 Orbital Period P (yr)"
    y_label: "Inclination Offset |i - 90 deg| (deg)"
    series:
      - label: "Dark-WD candidates (fluxratio <= 0.064, N=2)"
        color: "#dc2626"
        style: points
        points:
        - [3.37, 0.18]
        - [7.7, 0.63]
      - label: "Edge-on multi-dip astrometric binaries (N=4)"
        color: "#1d4ed8"
        style: points
        points:
        - [4.31, 0.55]
        - [4.9, 0.56]
        - [2.77, 3.52]
        - [3.21, 3.7]
---

## Summary

Cross-matching Gaia DR4 raw `EpochPhotometry` against `531,381` long-period (`P >= 1000 d`) astrometric orbits in `gaiadr4.nss_two_body_orbit` and enforcing strict dead-edge-on geometry (`85 <= i <= 95 deg`), non-saturated magnitudes (`G > 9.0`), and zero crowding (`nbrs5 = 0`, `ipd = 0`, zero `G < 8` stars within `60"`) yields **six isolated, previously unpublished `2.8–7.7 yr` eclipsing astrometric binaries** (geometric eclipse probability `0.13%–0.21%`).

### Two Nearby Dark White Dwarf Candidates
- **Gaia DR4 191258505762367872:** `G = 9.40`, `d = 229.6 pc`, `P = 3.37 yr` (`a = 2.84 AU`), **`i = 90.18 deg`**, `m1 = 1.42 Msun`, **`m2 = 0.60 Msun`**, **`fluxratio = 0.010`** (99% dark), `-606.4σ` dip, `var = NON_VARIABLE`, `4` TESS sectors, `0` GALEX UV excess (cool/old WD).
- **Gaia DR4 117889744106063744:** `G = 11.93`, `d = 178.3 pc`, `P = 7.70 yr` (`a = 4.25 AU`), **`i = 89.37 deg`**, `m1 = 0.80 Msun`, **`m2 = 0.49 Msun`**, **`fluxratio = 0.064`**, `2` dips, `var = NON_VARIABLE`, `8` TESS sectors.

### Four Additional Edge-On Multi-Dip Binaries
- **186519404487952384** (`G = 10.12`, `P = 4.31 yr`, `i = 90.55 deg`, 2 dips)
- **139733810334712064** (`G = 14.62`, `P = 4.90 yr`, `i = 89.44 deg`, 3 dips)
- **70508730050202368** (`G = 11.27`, `P = 2.77 yr`, `i = 93.52 deg`, 2 dips)
- **124160602516419456** (`G = 13.18`, `P = 3.21 yr`, `i = 93.70 deg`, 2 dips)
