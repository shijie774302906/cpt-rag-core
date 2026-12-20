# Short glossary

| Term | Meaning in these records |
|---|---|
| CPT / CPTu | Cone penetration testing / piezocone testing with pore-pressure measurement. |
| Su | Undrained shear strength, reported in kPa. |
| CIUC | Isotropically consolidated undrained triaxial compression test. |
| CAUC | Anisotropically consolidated undrained triaxial compression test. It does not by itself specify all consolidation details. |
| CK0U | K0-consolidated undrained test; the cited Busan relationships use a compression-strength reference. |
| CKU | An abbreviation retained from the original replies. It is not silently normalized to CK0U; the source locator and stated test conditions should be consulted. |
| CT in shorthand method names | Relationships taken from the ConeTec manual, such as pore-pressure or shear-wave velocity relationships. The displayed formula and source locator specify which one. |
| DSS | Direct simple shear. Its strength reference is not automatically interchangeable with triaxial compression strength. |
| DMT | Flat dilatometer test; mentioned where source-specific coefficients must not be mixed with CPT relationships. |
| Bq | Pore-pressure ratio, defined by the formula used in the reply. |
| OCR | Overconsolidation ratio. |
| CRPS_log | Continuous ranked probability score evaluated on log strength. Lower values indicate a better probabilistic score for the evaluated calibration comparison. |
| ARE | Absolute relative error. A smaller value indicates lower relative error on the evaluated points. |
| Leave-one-out comparison | Repeatedly hold out one local reference point, calibrate with the others, then score that point. It does not evaluate all prediction targets. |
| Log-error calibration and fusion model / 对数误差校准与融合模型 | The probabilistic calculation referred to in the replies: empirical formula errors are modeled on a logarithmic scale, calibrated against local strength tests and, for multiple formulas, combined with error dependence considered. Intervals are conditional on the selected formulas, inputs and model assumptions. This term replaces an internal module label; it is not a scenario identifier. Full model settings are outside this record supplement. |
| Relative / absolute tolerance | Numerical comparison thresholds used by the reported arithmetic checks, not prediction-error or engineering-acceptance limits. |

Descriptive method names replace internal registry codes in the transcripts. The accompanying formulas and source locators identify the actual relationships. Different reference-test types and source-reported equivalent-strength labels are retained because they affect interpretation; the glossary does not establish their equivalence.

| Additional term | Meaning |
|---|---|
| phi | Effective peak secant friction angle, in degrees for sand predictions. |
| Vs | Shear-wave velocity, in m/s. |
| OCR prediction | Overconsolidation ratio, dimensionless. |
| Selected-run metrics | Metrics for the released repeat, not the manuscript three-repeat averages. |
