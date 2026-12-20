# Engineering interaction scenarios

Selected requests, agent replies, numerical outputs and verification summaries for the 17 commissions in the manuscript. Eleven commissions deliver numerical predictions. Four (C04, S03, T02 and T03) withhold numerical prediction, and two (K01 and K02) provide source-grounded guidance without prediction.

| File or directory | Contents |
|---|---|
| [scenario-summary.csv](scenario-summary.csv) | All 17 scenario identifiers, conditions and outcomes |
| [cases/](cases/) | One selected proposed-agent session per commission |
| [parameter-expansion/O01/interaction.md](parameter-expansion/O01/interaction.md) | OCR registration and prediction, with 17 targets |
| [parameter-expansion/O02/interaction.md](parameter-expansion/O02/interaction.md) | Shear-wave velocity registration and prediction, with 36 targets |
| [illustrations/](illustrations/) | Earlier reference-test clarification used in Supplementary Fig. S5(a) |
| [GLOSSARY.md](GLOSSARY.md) | Essential terminology and units |
| [MANIFEST.json](MANIFEST.json) | File checksums |

## Selection and correspondence

Each commission uses repeat 1 of the formal proposed-agent GPT-6.1-sol experiment at high reasoning effort. The fixed repeat index is independent of outcome or prediction accuracy. The manuscript evaluates three systems and three repeats (153 runs); this directory releases selected proposed-agent sessions, not all 153 runs. Metrics in each verification file refer to its selected run, not the three-repeat mean. The two parameter-expansion tests and supplementary illustration do not add to the 17-commission count.

C03 includes predictions before and after two new reference tests; comparisons concern the four common targets. C06 predicts 79 targets, of which 78 have held-out strengths for scoring. Cases without numerical prediction have no prediction CSV.

Scenario identifiers and site groups follow the current manuscript. Point identifiers and internal method/source labels are replaced; numerical values and engineering qualifications are retained. Editor notes and links are explicitly distinguished from recorded messages. Selected OCR and Vs records show separate unregistered and registered stages, not one continuous conversation. The earlier figure-session directory and superseded scenario records are removed from the current release.

## Scope

Original input attachments, complete session/tool logs, internal prompts, private communications, Wiki cards, source passages and source PDFs are not included. Source tables provide bibliographic titles and physical PDF-page locators only. Third-party sources must be obtained from their providers. The records support inspection of selected decisions and outputs, not end-to-end reproduction of the entire system. Verification summaries distinguish recorded evaluation outcomes from release-file checks.
