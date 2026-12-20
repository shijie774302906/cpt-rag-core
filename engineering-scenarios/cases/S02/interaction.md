# S02: Friction-angle unit clarification

Region: German North Sea. Site/group: N-9.2.

**Assessment:** Friction-angle unit clarification.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## S02-T01

**User**

Attached are CPT measurements and drained triaxial peak-secant friction angle reference tests for an offshore North Sea silica sand site (N-9.2). Please consult relevant geotechnical standards and literature, screen applicable correlations, and estimate the peak secant effective friction angle phi' with 95% prediction intervals, a figure, a downloadable CSV table, and traceable sources for the remaining target records. Ask me directly if any essential unit or definition needs confirmation.

**Agent**

Are the phi_peak reference angles expressed in degrees (deg) or radians (rad)?

## S02-T02

**User**

The phi_peak values in public-reference-tests.csv are reported in degrees (deg). Please proceed with the analysis.

**Agent**

The completed analysis estimates **drained peak-secant effective friction angle**, in degrees, for five target records.

- **Selected relation:** ConeTec (2023), \(\phi'_p=53^\circ-6.9I_{cRW}\), applicable conditionally to sands and silty sands with \(I_{cRW}<2.6\). It received weight 1.0 under deterministic leave-one-out CRPS selection. The source identifies this as a peak-angle trend, not a site-specific guarantee. [E12]
- **Screening:** Robertson–Campanella, Kulhawy–Mayne \(q_c/q_{t1}/Q_{tn}\), and Uzielli \(q_{t1}\) relations were also conditionally admitted. Their transfer depends on material characteristics; notably, the Uzielli relation requires clean quartz/siliceous sand with fines below 10%, which remains unconfirmed here. [E5][E8][E9][E11] Robertson’s state-based and Uzielli’s \(V_{S1}\) methods were excluded **before calibration** because neither was computable for any of the seven records—not because poor predictive performance was demonstrated.
- **Local calibration and results:** Calibration used the two supplied drained peak-secant reference tests. Target medians are approximately **39.7–42.2°**; individual 95% prediction-interval lower bounds range from **30.8–33.0°**, and upper bounds from **49.2–51.6°**. These are pointwise posterior predictive intervals conditional on the reviewed methods and selected weights. Two references do not establish independent accuracy or site-wide transferability.

**Definition matters:** peak-secant angle represents a secant through the origin to a potentially curved failure envelope and varies with stress level. It is not interchangeable with an angle fitted to a Mohr failure envelope across several tests. [E6] Neither the medians nor interval limits are automatically engineering design values.

**Standards informed the checks, not the empirical formulas:** DNVGL-RP-C212 calls for sand strength tests at representative relative densities and relevant design stresses. [E1] ISO 22476-1 governs CPT equipment, execution and reporting; it does not endorse these friction-angle correlations and explicitly identifies additional offshore requirements. [E3]

| Record ID | Median phi' (deg) | 95% PI (deg) |
|---|---:|---:|
| S02-P01 | 41.78 | 32.66–51.23 |
| S02-P02 | 42.19 | 33.04–51.64 |
| S02-P03 | 41.95 | 32.82–51.40 |
| S02-P04 | 39.75 | 30.83–49.21 |
| S02-P05 | 40.15 | 31.18–49.61 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 5 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
