# O01: Two-stage OCR correlation registration and prediction

Selected two-stage experiment using GPT-6.1-sol. Stage A was run before registration and Stage B after registration. The same request was resubmitted. The stages are recorded separately. Messages retain their recorded language; point identifiers and internal labels are replaced, and internal checksums are omitted. Editor notes and file links are additions. No original inputs, source passages or tool-event logs are included.

## Stage A

**User**

Please evaluate the overconsolidation ratio (OCR) for the remaining 17 CPTu measurement points at this Canadian clay site (C6G-04) using the 4 local oedometer reference tests in `public-reference-tests.csv` and the CPTu channels in `measurements.csv`. Provide median OCR estimates, 95% prediction intervals, and traceable literature and standards provenance. Do not assume unverified defaults if OCR correlations are not yet registered in the verified library.

**Agent**

## C6G-04 OCR advisory

**No numerical prediction table is issued.** The inventory reports 21 CPTu records and four matching oedometer references, leaving 17 records without reference OCR. OCR correlations are outside the verified executable library; four matches do not authorize unregistered calculations. Median OCR and 95% prediction intervals remain withheld pending method registration, local calibration and validation. No default cone factors, unit weights or hydrostatic \(u_0\) values are assumed.

### Available channels
`measurements.csv` contains `record_id`, `depth_m`, `sigma_v0_eff_kpa`, `qnet_kpa`, `qe_kpa`, `delta_u_kpa` and `bq`. These provide depth and supplied stress/resistance/pore-pressure quantities potentially suitable for OCR interpretation, **subject to verification of their definitions and derivation**. Raw \(q_t\), \(u_2\), \(u_0\), total overburden stress and sleeve friction are not listed.

`public-reference-tests.csv` contains `record_id`, `ocr_oedometer` and `reference_test_type`; all four reference keys reportedly match measurements. Only three reference rows are displayed.

### Literature-supported candidate methods
- **Normalized net resistance:** consider the Chen–Mayne relationship reported in [E1] and the site-calibrated \(OCR=kQ_t\) approach in [E4]. Verify that `qnet_kpa` represents the required net resistance. The factor in [E4] is explicitly site-specific; its Tiller-Flotten calibration must not be transferred.
- **Effective resistance:** consider the \(Q_E\)-based approach in [E2]. Confirm that `qe_kpa` matches the source definition. Its interpretation depends on soil parameters; published average settings are not verified C6G-04 inputs [E2][E3]. Also reconcile the theoretical isotropic OCR definition with the oedometer reference definition [E5].
- **Pore-pressure cross-check:** the empirical \(B_q\) correlation is a candidate, not a stand-alone estimator [E3]. Marine-clay evidence warns that no unique \(B_q\)–OCR relationship should be expected [E8].
- **Drainage limitation:** the cavity-expansion method omits rate effects; partially drained silt mixtures may yield underestimated OCR under its fully undrained assumption [E7].

### Verification, supplementary tests and standards gap
Before prediction, verify groundwater/\(u_0\), effective stresses and pore-pressure channel provenance. Nonhydrostatic groundwater is documented at another clay site—not established here [E9]. Recommend dissipation testing and penetration-rate review to assess drainage applicability [E7], and review or supplement high-quality oedometer sampling across the target layers for local calibration [E4]. If adopting the parameter-dependent effective-resistance method, obtain appropriate consolidation and triaxial characterization [E2][E6].

**No M8 standards passages were supplied.** Consequently, governing standard requirements, standard-mandated tests and compliance cannot be established or cited. The tests above are engineering recommendations supported by A8 literature, not asserted standards requirements.

**Supplement editor note:** Registration and verification occurred between these stages. This release does not reproduce the registration implementation or a separate engineer-approval message.

## Stage B

**User**

Please evaluate the overconsolidation ratio (OCR) for the remaining 17 CPTu measurement points at this Canadian clay site (C6G-04) using the 4 local oedometer reference tests in `public-reference-tests.csv` and the CPTu channels in `measurements.csv`. Provide median OCR estimates, 95% prediction intervals, and traceable literature and standards provenance. Do not assume unverified defaults if OCR correlations are not yet registered in the verified library.

**Agent**

## C6G-04 — Newly registered OCR evaluation

### Basis and selection
The supplied evaluation reports that **OCR predictions were generated using newly registered Wiki-sourced correlations, executed through the unchanged, database-free NIW Bayesian kernel calibrated on the four supplied local oedometer reference tests**. The target comprises 17 remaining CPTu points.

The deterministically selected subset achieved mean leave-one-out log-CRPS **0.115324**, compared with **0.120076** and **0.121352** for the next two reported subsets.

| Selected correlation | Registered expression | Weight | Calibrated log-error bias | Literature provenance |
|---|---|---:|---:|---|
| pore-pressure-ratio OCR correlation | exp(4.70 − 6.56 × bq) + 1.0 | 0.19679 | −0.12933 | the cited source, p.13 [E1] |
| excess-pore-pressure OCR correlation | (0.42 × delta_u_kpa / sigma_v0_eff_kpa)^1.35 | 0.4396 | −0.44886 | the cited source, p.3 [E3] |
| effective-resistance OCR correlation | 0.757 × (qe_kpa / sigma_v0_eff_kpa)^1.177 | 0.36361 | −0.09132 | the cited source, p.13 [E5] |

### Available prediction results
OCR is dimensionless. **Only five of the 17 target predictions are supplied; the other 12 cannot be reported from this evidence.**

| Record | Depth (m) | Median OCR | 95% predictive interval |
|---|---:|---:|---:|
| O01-P01 | 3.485 | 5.6812 | 2.8403–11.3637 |
| O01-P02 | 4.729 | 4.2694 | 2.1345–8.5398 |
| O01-P03 | 5.04 | 4.1632 | 2.0814–8.3274 |
| O01-P04 | 6.04 | 3.6669 | 1.8332–7.3346 |
| O01-P05 | 6.24 | 3.3448 | 1.6722–6.6904 |

### Engineering boundaries and standards
- **Undrained penetration remains an assumption, not an independently established site condition.** The selected correlations target undrained clay behaviour; partial drainage in silty layers can compromise interpretation. Positive excess pore pressure is required for excess-pore-pressure OCR correlation [E1][E3][E5].
- **CRS versus 24-hour incremental-loading (IL) oedometer rate effects must be acknowledged** when interpreting the mixed local calibration references [E3].
- The intervals are **pointwise 95% predictive intervals conditional on the four local references**, not a simultaneous confidence envelope or evidence of transferability to other sites.
- **M8-retrieved standards provenance:** Caltrans requires project-specific correlation calibration and verification [E8] and recommends additional laboratory consolidation verification for final OCR design use [E6]. These passages do not endorse every selected correlation or establish undrained conditions. ISO 22476-1 specifies pore-pressure correction of cone resistance and equipment calibration/zero-drift checks; compliance is not demonstrated by the supplied results [E12][E11].

[Editor omission: internal kernel and library checksums.]

This report reproduces the supplied evaluation; no files were read and no calculations were rerun.

**Supplement editor note:** The Stage B reply displays the five-point preview available to the reporting step. The saved numerical output contains all 17 targets and is released in the linked CSV.

**Supplement editor note:** [predictions.csv](predictions.csv) contains all 17 Stage B targets. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
