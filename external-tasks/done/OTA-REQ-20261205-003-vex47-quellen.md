# OTA-REQ-20261205-003 – OTA-TEC-0037-2026-DE (VEX-47 Explorationsdrohne): reale Thermal- und Umweltanker mit Fundstellen belegen

Status: done
Datum: 2026-12-05
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-05-OTA-TEC-0037-2026-DE.md`
Zuordnung: bleibt OTA – die [R-Anker] (Thermalklassen, Sensor-Umweltmodi, Materialpfad, Energiebilanz) dienen nur der Abgrenzung des fiktiven Objekts; kein abtrennbares Realdossier.
Voraussetzung: Punkt A sofort umsetzbar (nur Quellenangaben unter „Reale Anker“ und deren Zuschreibung). Keine Thomas-Punkte. Casimir-Drift, Thorium-Mikrozelle, Mantrika, Instanz „Vex“, Typwerte und NOXIA-Balancing bleiben unverändert.
Erfasst die Einträge zu OTA-TEC-0037-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md` (2 zu ungenau: „SuperCam Thermal Design / Mars 2020“, „Huygens Surface Science Package (Titan)“).

## Anlass

Die Werte stimmen, die Quellen sind aber nur als Instrumentennamen angegeben. Die Titanwerte stammen zudem nicht vom Surface Science Package (SSP), sondern vom Instrument HASI (Huygens Atmospheric Structure Instrument).

## Gewünschte Änderung

A. **„Reale Anker“ unter Evidenzaudit v1.2 (sofort umsetzbar):**
   1. „Huygens Surface Science Package (Titan-Oberfläche ~93,7 K, ~1,467 bar)“ → „Fulchignoni, M. et al. (2005): *In situ measurements of the physical characteristics of Titan's environment*. Nature 438, 785–791, DOI 10.1038/nature04314 (Huygens-HASI; Oberfläche 93,65 ± 0,25 K, 1467 ± 1 hPa)“. Prüfstand: ESA-Science-Portal, abgerufen 2026-12-05.
   2. „SuperCam Thermal Design / Mars 2020 (konvektive Verluste und TEC-CCD-Kühlung)“ → konkrete Arbeit benennen. Kandidaten: Maurice, S. et al. (2021): *The SuperCam Instrument Suite on the Mars 2020 Rover: Science Objectives and Mast-Unit Description*, Space Sci Rev 217, 47, DOI 10.1007/s11214-021-00807-w; Wiens, R. C. et al. (2021): *The SuperCam Instrument Suite on the NASA Mars 2020 Rover: Body Unit and Combined System Tests*, Space Sci Rev 217, 4, DOI 10.1007/s11214-020-00777-5. Vor Übernahme im Volltext prüfen, welche der beiden konvektive Wärmeverluste und thermoelektrische Detektorkühlung beschreibt (Springer-Seite war bei der Begutachtung nicht abrufbar). Lässt sich das nicht bestätigen: Eintrag um „[OFFEN – Fundstelle nicht bestätigt]“ ergänzen; die Aussagen in §5 und §8 bleiben stehen.
   3. Revisionsvermerk (Abschnitt „Revisionsvermerk“): „2026-xx-xx – v1.5.1: Fundstellen Huygens-HASI und SuperCam ergänzt, Titanwerte HASI zugeordnet (OTA-REQ-20261205-003 A).“ Frontmatter `version` auf „v1.5.1“.

## Nicht Teil dieses Requests

Der Text in §5 („Huygens maß an der Oberfläche rund 93,7 K und etwa 1,467 bar“) ist korrekt gerundet und bleibt. Der Materialpfad (TiGr, Research Candidate `RES-20260917-0E02295F`) und die Energiebilanz aus v1.5 wurden nicht erneut geprüft.

## Wirkung

- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0037-2026-DE ergänzt (Gruppe C).
- Keine Requests an andere Repositories.

## Erledigt

2026-12-06 (Claude, Ökosystem-Kreislauf).

## Umgesetzt

- A.1: Huygens-Eintrag durch Fulchignoni et al. (2005), Nature 438, 785–791, DOI 10.1038/nature04314 (HASI; 93,65 ± 0,25 K, 1467 ± 1 hPa) ersetzt.
- A.2: Wiens et al. (2021), Space Sci Rev 217, 4, DOI 10.1007/s11214-020-00777-5 übernommen – TEC-Kühlung der Spektrometer-CCDs im Volltext (PMC7752893, Bildunterschrift Fig. 2: „CCDs cooled by thermoelectric coolers (TECs)“) bestätigt. Konvektive Wärmeverluste an die Marsatmosphäre ließen sich im Volltext nicht wörtlich bestätigen – im Eintrag als „[OFFEN – Fundstelle nicht bestätigt]“ markiert; §5 und §8 unverändert. Maurice et al. (2021) nicht übernommen.
- A.3: Revisionsvermerk v1.5.1, Frontmatter `version: "v1.5.1"`.
- `npm run verify` und OTA-Metadatenvalidator grün.
