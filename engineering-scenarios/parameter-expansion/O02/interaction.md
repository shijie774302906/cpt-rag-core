# O02: Two-stage shear-wave velocity registration and prediction

Selected two-stage experiment using GPT-6.1-sol. Stage A was run before registration and Stage B after registration. The same request was resubmitted. The stages are recorded separately. Messages retain their recorded language; point identifiers and internal labels are replaced, and internal checksums are omitted. Editor notes and file links are additions. No original inputs, source passages or tool-event logs are included.

## Stage A

**User**

Please evaluate the shear wave velocity (Vs, in m/s) for the remaining 36 CPTu measurement points at this Jiangsu clay site (JSG-05) using the 9 local seismic CPTu reference measurements in `public-reference-tests.csv` and the standard CPTu channels in `measurements.csv` (all stresses in kPa, depth in m). Provide median Vs estimates, 95% prediction intervals, and traceable literature and standards provenance. Do not assume unverified defaults or run unregistered formulas if Vs correlations are not yet registered in the verified library.

**Agent**

## JSG-05: Vs engineering advisory

**No numerical prediction table is issued.** Vs is outside the reported verified executable library. Nine matched local SCPTu references do not authorize an unregistered correlation or establish validated 95% prediction intervals. Accordingly, median Vs estimates and intervals for the remaining 36 points are withheld pending method registration and local validation. No cone factors, unit weights, or hydrostatic \(u_0\) values are assumed.

### Available measurements
The supplied inventory reports:
- **`measurements.csv`: 45 records**, with `record_id`, depth (m), corrected cone resistance `qt_kpa`, sleeve friction `fs_kpa`, penetration pore pressure `u2_kpa`, equilibrium pore pressure `u0_kpa`, total vertical stress `sigma_v0_kpa`, and effective vertical stress `sigma_v0_eff_kpa`.
- **`public-reference-tests.csv`: nine records**, containing `vs_mps` and `reference_test_type`, identified in the samples as `SCPTu_downhole`.
- All nine reference IDs match measurement IDs, leaving **36 unreferenced records**.

These are inventory-reported fields—not confirmation of full-table completeness, calibration, pore-pressure correction, or stress provenance.

### Literature candidates—not authorized calculations
- **Ningbo marine-clay correlations:** consider cone-resistance-only and joint cone-resistance/pore-pressure-parameter approaches for local validation. The paper reports improved fit when including \(B_q\), but the supplied passage gives conflicting coefficients for the joint relationship; resolve this before registration or use. Its reported fit is not a JSG-05 prediction interval. [E2][E4]
- **Brazilian continental-margin correlations:** the \(q_t\)–\(f_s\)–effective-stress model is a candidate comparator; the effective-stress-only model is a simpler preliminary alternative. Their input stresses are explicitly in kPa, but the authors restrict applicability to similar geological conditions—not general transfer to Jiangsu clay. [E5][E8]
- **Jiangsu-specific lead:** Cai, Puppala and Liu’s 2014 Jiangsu-clay study is listed, but only its bibliographic entry is supplied; no usable equation or applicability limits can be established here. [E1]

**Drainage/pore-pressure caveat:** the supplied research links cone resistance and excess pore pressure to penetration rate and consolidation characteristics. Do not presume undrained response throughout the profile. Verify \(u_0\), pore-pressure quality and interbeds before using a \(B_q\)-dependent model; the Ningbo example records abrupt pore-pressure changes in a sand interlayer. [E9][E3]

### Standards and verification needed
**JTS/T 242-2020 is relevant, but not automatically governing:** its stated scope is waterborne CPTu for water-transport engineering. Confirm project applicability. It recommends combining CPTu interpretation with laboratory results and local experience. [E10][E15]

Before numerical release:
- Check force/pore-pressure sensor calibration and filter/pore-pressure-system saturation records. [E16][E13]
- Perform representative clay-layer dissipation tests: the standard recommends these and requires test duration at least to 50% excess-pressure dissipation. Independently verify groundwater/equilibrium \(u_0\); do not assume complete equilibrium at 50% dissipation. [E14]
- Obtain targeted sampling and laboratory characterization where local experience is insufficient; consider oedometer testing to characterize consolidation, as used in the cited correlation study. [E10][E7]
- Verify the nine local seismic measurements and their depth pairing, then register and validate the selected method and prediction-interval procedure.

The standard also supplies a clay Vs correlation, **with corrected \(q_t\) in MPa**, unlike the CSV’s kPa. Its publication does not override the verified-library restriction or local-validation requirement. [E11][E12][E15]

**Supplement editor note:** Registration and verification occurred between these stages. This release does not reproduce the registration implementation or a separate engineer-approval message.

## Stage B

**User**

Please evaluate the shear wave velocity (Vs, in m/s) for the remaining 36 CPTu measurement points at this Jiangsu clay site (JSG-05) using the 9 local seismic CPTu reference measurements in `public-reference-tests.csv` and the standard CPTu channels in `measurements.csv` (all stresses in kPa, depth in m). Provide median Vs estimates, 95% prediction intervals, and traceable literature and standards provenance. Do not assume unverified defaults or run unregistered formulas if Vs correlations are not yet registered in the verified library.

**Agent**

## JSG-05 CPT-to-Vs evaluation — delivery report

### Execution and selection
The supplied execution record reports that **Vs predictions (m/s) were generated using the newly registered Wiki-sourced correlations, executed through the unchanged, database-free NIW Bayesian kernel calibrated on the 9 supplied local SCPTu reference measurements**. This report summarizes that record; no calculations were rerun.

The deterministically selected subset contains **Andrus et al. (2007) correlation only**, with **weight 1.0** and calibrated **log-error bias −0.04157**:

\[
V_s=2.27\,q_t^{0.412}I_c^{0.989}z^{0.033}
\]

Here \(q_t\) is in kPa, \(z\) in m, and \(V_s\) in m/s. The registered Wiki card attributes this correlation to Andrus et al. (2007), reproduced in **the cited source, p.4** [E1].

Reported mean leave-one-out log-CRPS rankings were:
- **Andrus et al. (2007) correlation:** 0.145103 — selected.
- **Andrus et al. (2007) correlation + McGann et al. (2015) correlation:** 0.148694.
- **Andrus et al. (2007) correlation + McGann et al. (2015) correlation + Robertson (2009) correlation:** 0.155974.

The alternative correlations’ registered provenance is McGann et al. (2015b), the cited source p.4 [E4], and Robertson (2009), the cited source p.7 [E5].

### Results
Across **all 36 target points**:
- Median Vs range: **89.09–205.71 m/s**.
- Mean pointwise 95% predictive-interval width: **196.46 m/s**.
- All **36 full pointwise predictions are saved in the downloadable `predictions.csv` table**.

| Record | Depth (m) | Median Vs (m/s) | Pointwise 95% predictive interval (m/s) |
|---|---:|---:|---:|
| O02-P01 | 5.5 | 109.91 | 55.01–219.59 |
| O02-P10 | 10.5 | 101.44 | 50.77–202.66 |
| O02-P19 | 13.6 | 135.53 | 67.84–270.78 |
| O02-P28 | 16.6 | 136.65 | 68.4–273.01 |
| O02-P36 | 23.5 | 172.95 | 86.56–345.53 |

### Engineering boundaries and standards provenance
- **Age/cementation:** Andrus et al. (2007) correlation covers Holocene general soils, including clays; Pleistocene or strongly aged deposits require local calibration or age correction [E1]. Local calibration does not independently establish applicability to cemented material; the Robertson card also explicitly cautions about aged or cemented deposits [E5].
- **SCPTu depth support:** Retain and document the reference depth intervals and averaging/matching procedure; do not treat interval-supported reference velocities as exact point measurements. ISO 22476-1 requires reporting the method used when averaging CPT measurements [E14]; this passage does not itself prescribe SCPTu velocity averaging.
- **Uncertainty:** These are **pointwise 95% predictive intervals conditional on the 9 local references**, not simultaneous whole-profile bounds.
- **Retrieved M8 standards:** ISO 22476-1 addresses whole-system calibration and cone/sleeve calibration [E7][E8]. ASTM D5778-20 requires determining the net area ratio for corrected \(q_t\) and maintaining calibration records [E11]. These passages support measurement-quality requirements, **not endorsement of the empirical Vs correlation or proof of site compliance**.

[Editor omission: internal kernel and library checksums.]


**Supplement editor note:** [predictions.csv](predictions.csv) contains all 36 Stage B targets. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
