# S01: German-language sand evaluation

Region: German North Sea. Site/group: N-9.1.

**Assessment:** German-language sand evaluation.

The record uses repeat 1 of the proposed-agent experiment with GPT-6.1-sol at high reasoning effort. The same repeat index is used for every commission; records are not selected by prediction accuracy. This is one selected session, not all three repeats or the comparison agents. Messages retain their recorded language. Point identifiers and internal method/source labels are replaced, without changing numerical values or engineering qualifications. Editor notes and file links are additions. Input attachments and tool-event logs are omitted.

## S01-T01

**User**

Dies sind CPT-Messdaten und konsolidierte drainierte Triaxial-Referenzversuche (Spitzen-Sekantenreibungswinkel) eines Offshore-Sandstandorts in der Deutschen Nordsee (N-9.1). Bitte ziehen Sie einschlägige Normen (z. B. DIN 4020, DIN EN ISO 22476-1, EN 1997-2, DNV) und Literatur heran, prüfen Sie die Anwendbarkeit der Korrelationen und bestimmen Sie den effektiven Spitzen-Sekantenreibungswinkel φ' (in Grad) samt 95-%-Prognoseintervallen, Diagramm, herunterladbarer Tabelle und nachvollziehbaren Quellenbelegen für die übrigen Messpunkte.

**Agent**

**Die Auswertung liefert lokal kalibrierte Schätzungen des effektiven Spitzen-Sekantenreibungswinkels für elf weitere Messpunkte – keine unmittelbar verwendbaren Bemessungswerte.**

- **Gewählte Korrelation:** Die deterministische Leave-one-out-Auswahl anhand des CRPS ergab ausschließlich die Uzielli-Potenzbeziehung mit Gewicht 1:
  \[
  \varphi'_p=25{,}0^\circ(q_{t1})^{0{,}10},
  \qquad q_{t1}=\frac{q_t}{\sqrt{\sigma_{\mathrm{atm}}\sigma'_{v0}}}.
  \]
  Diese Beziehung ist in den bereitgestellten Literaturauszügen belegt. Robertson–Campanella und Kulhawy–Mayne wurden ebenfalls als bedingt anwendbare Kandidaten geprüft, aber nicht für die endgültige Prognose ausgewählt. [E7][E9][E10]

- **Vorab ausgeschlossen:** `ConeTec normalized-resistance correlation` und `ConeTec soil-behaviour-index correlation` waren jeweils nur für 14 von 15 Datensätzen berechenbar; `Robertson state-parameter correlation` und `Uzielli normalized-wave-velocity power correlation` für keinen. Das sind rechnerische Vorprüfungsausschlüsse, kein Nachweis grundsätzlicher fachlicher Untauglichkeit.

- **Lokale Kalibrierung und Ergebnis:** Vier zugeordnete CID-Referenzversuche dienten der Kalibrierung auf das Ziel **Spitzen-Sekantenreibungswinkel** und dem lokalen Methodenvergleich. Die prognostizierten Mediane liegen ungefähr zwischen **28,0° und 43,3°**. Beispielsweise ergeben sich bei 17,5 m **43,1°**, mit einem **95-%-Prognoseintervall von 31,9° bis 54,7°**. Diese punktweisen posterior-prädiktiven Intervalle gelten bedingt auf die geprüften Methoden und gewählten Gewichte; vier Referenzen belegen weder unabhängige Genauigkeit noch vollständige Schicht- und Spannungsabdeckung.

- **Anwendbarkeit bleibt bedingt:** Zu bestätigen sind insbesondere sauberer Quarz-/Silikatsand, **Feinkornanteil < 10 %**, fehlende relevante Zementierung beziehungsweise Alterung sowie passende CPT-Drainagebedingungen. Die Nordseelage allein belegt diese Voraussetzungen nicht. [E7][E10][E11]

- **Normen und technische Bedeutung:** DNV fordert repräsentative drainierte Versuche bei standortgerechten Lagerungsdichten und bemessungsrelevanten Spannungen. ISO 22476-1 unterstützt die CPT-Aufbereitung mit korrigierten Parametern, mit Ausnahme vernachlässigbarer Endflächenkorrekturen. Diese Passagen genehmigen keine bestimmte Korrelation pauschal. [E1][E3] Substantielle Vorschriften aus DIN 4020 und EN 1997-2 liegen nicht vor; die ISO verweist für zusätzliche Offshore-Anforderungen auf NORSOK G-001. [E6]

Der **spannungsabhängige Spitzen-Sekantenwinkel** ist vom Winkel einer angepassten Mohr-Bruchgeraden zu unterscheiden. Prognosemedian und Intervallgrenzen sind außerdem nicht automatisch charakteristische Werte oder Bemessungswerte. [E8]

| Record ID | Median phi' (deg) | 95% PI (deg) |
|---|---:|---:|
| S01-P01 | 43.13 | 31.89–54.66 |
| S01-P02 | 43.25 | 32.00–54.78 |
| S01-P03 | 40.28 | 29.38–51.91 |
| S01-P04 | 38.56 | 27.90–50.20 |
| S01-P05 | 39.96 | 29.10–51.59 |
| S01-P06 | 41.91 | 30.81–53.50 |
| S01-P07 | 42.94 | 31.72–54.48 |
| S01-P08 | 43.14 | 31.90–54.67 |
| S01-P09 | 41.73 | 30.64–53.32 |
| S01-P10 | 28.02 | 19.47–38.70 |
| S01-P11 | 39.60 | 28.79–51.23 |

**Supplement editor note:** The saved output is [predictions.csv](predictions.csv), with 11 target points. This link was added for the release. Original interface plots are not reproduced here.

Source citation labels are local to each turn. See [source locators](sources.md), [verification summary](verification.json) and [glossary](../../GLOSSARY.md).
