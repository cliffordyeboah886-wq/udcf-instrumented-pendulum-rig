# UDCF Instrumented Pendulum Cutting Rig (IPCR) Digital Twin v3.6.1

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24947743.svg)](https://doi.org/10.5281/zenodo.24947743)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--9001--2643-brightgreen)](https://orcid.org/0009-0000-9001-2643)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<!-- After publishing v3.6.1 on Zenodo, replace the DOI above with the new v3.6.1 DOI (or with the concept DOI). -->

A single-file browser calculator that mirrors the Instrumented Pendulum Cutting Rig (IPCR) used in the manuscript *"Unified Dimensionless Cutting Framework: A Reduced-Order Energy Criterion for Dynamic Material Separation and Real-Time Control"* (under submission). From the pendulum mass and the release angle it calculates the impact speed, and from the impact speed and the specimen it calculates the separation index η of the Unified Dimensionless Cutting Framework (UDCF).

This is a calculator with an illustrative animation. It is not a finite-element or dynamic simulation, and it does not replace a measurement.

## The model

Impact speed from the release angle (pendulum length L = 1.2 m, free-swing loss 0.45 J, g = 9.81 m/s²):

$$v = \sqrt{\frac{2\,[\,m g L (1-\cos\theta) - 0.45\,]}{m}}$$

Separation index:

$$\eta = k_Y \frac{m v^2}{2\,d\,\tau_{ult}\,A}, \qquad A = L_e \cdot d, \qquad W_s = \tau_{ult} L_e d^2, \qquad \Pi_E = \frac{\tfrac12 m v^2}{W_s}$$

Two derived speeds:

- Necessary speed, v_nec = √(2 W_s / m): below it Π_E < 1, and severance is impossible whatever k_Y.
- Critical speed, v_crit = v_nec / √k_Y: the speed at which η = 1.

The 0.45 J free-swing loss is an estimate. With horizontal release (90°) the impact speed is limited to about 4.85 m/s.

## What the tool offers

- Inputs: mass, release angle, thickness d, effective length L_e, ultimate shear strength τ_ult and recovery factor k_Y, with unit selection.
- Presets: six materials (τ_ult and the chosen k_Y) and the seven measured scenarios of Table 2. A scenario preset sets the release angle that gives the scenario-mean speed. The tool opens on scenario A2.
- Outputs: η, impact speed, v_nec, v_crit and the kinetic energy at impact. A warning appears when the impact speed is below v_crit.
- A graded outcome after a release: Π_E < 1 (impossible), η < 1 (no severance predicted), 1 ≤ η < 1.16 (inside the input-noise margin) or η ≥ 1.16 (severance predicted). The animation shows this prediction, not a measurement.
- A plain-text report for export. A safety-interlock switch guards the release button, as on the rig.

## How to read the result

- η ≥ 1 is necessary, not sufficient, for severance.
- k_Y is bracketed, not calibrated (dermis 0.0653 ≤ k_Y < 0.340; polymer, oak and pine have upper bounds only; the values for steel and aluminium alloy are assumed). Mild steel and aluminium alloy cannot be cut on this rig; they appear only in the literature-informed scenarios of the manuscript.
- The 1.16 margin covers input noise only, with k_Y and τ_ult taken as exact.
- The geometrical–frictional impedance factor Φ is **not** part of this version. It is a proposed refinement that belongs to the UDCF Digital Twin v4.1 PRO and is not part of the validation in the manuscript.

## Running the tool

Open `UDCF_instrumented_pendulum_rig_v3.6.1.html` in a current web browser. The first time, an internet connection is needed to load Tailwind CSS 3.4.16, MathJax 3.2.2 and the Inter and JetBrains Mono fonts from public content-delivery networks; the versions are pinned. The calculation runs locally and no data are sent anywhere.

## Checking the tool

Version 3.6 was tested in a simulated browser. The seven measured scenarios of Table 2 reproduce the tabulated η and speeds (to the 0.1° resolution of the release-angle display), and the release angles of the hold-out protocol reproduce the planned impact speeds.

## Changes from v3.6

- The status badge no longer upper-cases symbols (version 3.6 could show "H" for η), and the area label now reads A = Lₑ × d.
- The critical speed is written v_crit everywhere, as in the Profiler and the manuscript (version 3.6 used v_c).
- The pendulum drawing shows the whole tool tip at large release angles.
- The footer names The Yeboah Institute.
- The safety interlock, "Release pendulum" and "Export research data" now sit directly under the animation and results, so the release can be watched without scrolling.

## Changes from v3.5

- The defaults are now those of scenario A2 of the manuscript. Version 3.5 opened with a 10 kg mass, k_Y = 0.95 and τ_ult = 5 MPa (η = 277), none of which corresponds to a scenario of the manuscript.
- Material and Table 2 presets are added; the k_Y of 0.95 is removed.
- g = 9.81 m/s², as in the paper and the hold-out protocol (v3.5 used 9.80665).
- The outcome labels no longer read "Success" or "Insufficient Energy". Π_E and v_nec are added.
- The Greek letters and subscripts in the labels are no longer upper-cased (η had appeared as "H", and the symbol in the critical-speed label was garbled).
- The report names the quantities correctly (the kinetic energy at impact was labelled "Effective Energy"), and the library versions are pinned.

## Related software

- UDCF Profiler: https://doi.org/10.5281/zenodo.25172645
- UDCF Digital Twin v4.1 PRO: https://doi.org/10.5281/zenodo.24885545

## Citation

Please cite the software record on Zenodo (see the DOI badge) and, once published, the manuscript. See `CITATION.cff`.

## Licence

MIT Licence for the code.

## Author

Clifford Yeboah, The Yeboah Institute, Mampong-Akuapem, Eastern Region, Ghana. ORCID: 0009-0000-9001-2643.
