# K01: Out-of-library OCR guidance without local calibration

Region: Coastal Clay. Site/group: Unspecified coastal clay.

**Assessment:** Out-of-library OCR guidance without local calibration.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## K01-T01

**User**

Attached is a CPTu field measurement table (depth, qt, fs, u2, u0, total/effective vertical stress, and Vs) for a coastal clay site, with NO local oedometer or laboratory consolidation tests available yet. Please provide an auditable geotechnical evaluation plan for overconsolidation ratio (OCR) and preconsolidation stress (sigma'_p): identify applicable CPTu empirical correlations matching the uploaded channels, state their documented soil and applicability limits, and summarize governing standards requirements with verifiable source and page citations. Do NOT fabricate an uncalibrated numerical OCR design table before consolidation calibration is available.

**Agent**

## Advisory: OCR and preconsolidation stress evaluation

**No numerical OCR or \(\sigma'_p\) prediction table is generated.** These outputs are outside the verified executable library; local consolidation calibration is unavailable, and drainage, equilibrium pore pressure and stress inputs remain unverified. Published coefficients are not adopted as site defaults. No cone factors, unit weights or hydrostatic \(u_0\) values are assumed.

### 1. Available channels

The supplied inventory lists **8 records** in `measurements.csv`, with three example rows:

- Depth: `depth_m`
- Reported corrected cone resistance: `qt_MPa`
- Sleeve friction: `fs_kPa`
- Penetration pore pressure: `u2_kPa`
- Equilibrium pore pressure: `u0_kPa`
- Total/effective vertical stress: `sigma_v0_kPa`, `sigma_v0_eff_kPa`
- Shear-wave velocity: `Vs_m_s`
- Traceability identifier: `record_id`

These channels support candidate net-resistance, excess-pore-pressure and normalized interpretations, **after verification**. Column names do not establish measurement quality or how stresses and \(u_0\) were obtained. Convert \(q_t\) to consistent stress units before processing; check \(\sigma'_{v0}=\sigma_{v0}-u_0\), correction provenance and depth alignment. ASTM D5778-20 defines these stress and normalization relationships (PDF p.12) [E12].

### 2. Literature correlations to evaluate—not adopt uncalibrated

Here, the literature’s \(p'_c\) denotes preconsolidation stress.

| Candidate | Channel match and documented limitations |
|---|---|
| **Net cone resistance:** \(p'_c=k(q_t-\sigma_{v0})\); \(\mathrm{OCR}=p'_c/\sigma'_{v0}\) | Required channels are present. The literature explicitly identifies \(k\) as clay-/site-specific; published averages are not local calibration (PDF p.3) [E1]. |
| **Pore-pressure alternatives:** \(p'_c=k_2(u_2-u_0)\) and \(p'_c=k_3u_2\) | Both match the inventory, but coefficients vary between sites (PDF p.5) [E2]. The marine-clay study reports fitted relations \(p'_c=0.45(u_2-u_0)\) and \(p'_c=0.24q_{\mathrm{net}}\); these are comparison benchmarks, not adopted design factors (PDF p.6) [E4]. |
| **Normalized excess pressure:** \(\mathrm{OCR}=(0.42\Delta u/\sigma'_{v0})^{1.35}\) | Reported from 36 clay sites; requires credible excess pressure and effective stress. The review cautions that supporting data and sample quality vary (PDF p.3) [E1]. |

**Applicability controls:** The marine-clay study’s reference database had sensitivity **below 12** and OCR **below 4.5**. Its calibration used CRS oedometer preconsolidation stresses; rate effects mean these should not be treated as interchangeable with incremental-load results (PDF p.4) [E3]. Those bounds describe that dataset, not every correlation above.

Do not presume undrained penetration throughout a coastal clay profile. Thin draining layers can reduce measured pore pressure and bias the cone-axis yield interpretation (PDF p.15) [E6]. That alternative iterative method should remain deferred: the supplied excerpts do not provide the complete yield-stress calculation and calibration relationship [E7].

Use \(V_s\) with CPTu as **supplementary characterization**, not a standalone calibrated OCR estimate. The Norwegian-clay literature supports combined \(V_s\)/pore-pressure charts and notes potentially unreliable sleeve friction in soft clay (PDF pp.7–8) [E8], [E9].

### 3. Standards checks and supplementary investigation

**Contractual governing status is not established by the supplied passages.** Relevant provisions are:

- **Calibration and saturation:** Review cone/sleeve measuring-range calibration, pore-pressure calibration and net-area-ratio determination. Verify filter condition and complete pore-pressure-system saturation before penetration—ISO 22476-1:2012, Annex A.2.2–A.2.3 and A.1.4 (PDF pp.36, 34) [E14], [E15].
- **Groundwater and stresses:** Verify \(u_0\) through local pore-pressure measurements and appropriate dissipation observations; obtain density/unit-weight evidence for overburden stresses. ISO requires knowledge of initial pore pressure and total stress profiles for processing (PDF p.33) [E17], [E18]. ASTM warns that a single groundwater-head assumption may fail with perched aquifers (PDF p.12) [E12].
- **Dissipation tests:** Select representative depths to investigate drainage and equilibrium pressure. ISO §5.9 requires time records of pore pressure and cone resistance; normally continue to at least \(t_{50}\), with frequent early readings and documentation of clamped-rod deviations (PDF p.27) [E16].
- **Local consolidation calibration:** Obtain nearby high-quality samples for oedometer testing; document sample quality and CRS versus incremental-load procedure. Caltrans recommends laboratory consolidation verification for final-design OCR correlations in fine-grained SBTn zones 1–4 (PDF p.9) [E10]. Where applicable, its module requires project-specific calibration and a calibration boring within **10 ft** of the CPT (PDF p.2) [E13].

**Release criterion:** Produce depth-based OCR/\(\sigma'_p\) estimates only after hydraulic/stress verification, soil-applicability checks and local consolidation calibration, retaining test-method provenance, correlation residuals and uncertainty.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
