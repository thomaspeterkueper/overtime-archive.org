# OTA-REQ-20261205-001 – OTA-TEC-0090-2074-DE (Kaiwu 2074/75 – Reparaturfall der Wasserförderung): Quellenbasis präzisieren

Status: done
Datum: 2026-12-05
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-05-OTA-TEC-0090-2074-DE.md`
Zuordnung: bleibt OTA – der Realteil (§2, §10) ist kurz und dient nur der Setzung des Reparaturfalls; kein abtrennbarer Realtext. Ein späterer Verweis auf das geplante KUE-Dokument zu Mars-Wassereis (`kueper.com/external-tasks/open/EXT-OTA-KUE-20261204-001.md`) ist möglich, aber nicht Teil dieses Requests.
Voraussetzung: Punkt A sofort umsetzbar (nur Quellenangaben und ein [R]-Satz in §2). Keine Thomas-Punkte. Anlagenkonzept, Fehlerbild, Reparatur, Kanonstatus und `ENG-SYS-KAIWU-WATER-0001` bleiben unverändert.
Erfasst die Einträge zu OTA-TEC-0090-2074-DE aus `OTA-REQ-20261106-quellenpruefung.md` (2 zu ungenau: „NASA/NTRS Martian ISRU propellant-plant studies“, „NASA/NTRS ISS thermal-control pump reliability“).

## Anlass

§10 nennt vier Quellen nur als Gattung („NASA TechPort“, „NASA/NTRS …“). Die Quellenprüfung 2026-11 meldete zwei davon als zu ungenau. Bei der Begutachtung ließen sich RedWater und die ISS-Pumpenerfahrung konkret belegen. Ein im Juli 2026 vorgestelltes NASA-Papier bestätigt die Aussage in §2 sehr direkt: Bei den Pumpenbaugruppen der ISS-Wasserkreisläufe ist der Motorcontroller der lebensdauerbegrenzende Teil, und sein Austausch auf der Station wurde demonstriert.

## Gewünschte Änderung

A. **Quellen präzisieren (sofort umsetzbar):**
   1. §10, „NASA TechPort: ISRU-RedWater, Mars subsurface ice extraction using Coiled Tubing + RodWell.“ → „Mank, Z. D., Zacny, K. A. et al. (2021): *RedWater: A Rodwell System to Extract Water from Martian Ice Deposits*. Earth and Space 2021 (ASCE), DOI 10.1061/9780784483374.045 (Honeybee Robotics / Michigan Tech).“
   2. §10, „NASA/NTRS: ISS thermal-control pump reliability and pump-package anomaly experience.“ → zwei Einträge:
      - „Bruckner, R. J., Manco, R. A. (2014): *ISS Ammonia Pump Failure, Recovery, and Lesson Learned – A Hydrodynamic Bearing Perspective*. 42nd Aerospace Mechanisms Symposium, NTRS 20150004079 (Ausfall einer EATCS-Ammoniakpumpe am 31.07.2010; nicht berücksichtigte Lagerkräfte).“
      - „Rodriguez, A., Krutilek, C. (2026): *A Review of Pump Package Assembly Anomalies and Demonstration to Gain Motor Controller Replacement Capability*. ICES-2026-280, NTRS 20260002986 (Pumpenbaugruppen der ISS-Wasserkreisläufe; Motorcontroller lebensdauerbegrenzend; Austausch des Controllers auf der Station demonstriert).“
   3. §10, „NASA/NTRS: Martian ISRU propellant-plant studies …“: konkrete Arbeit benennen (Kandidat: Kleinhenz, J. E., Paz, A. (2017): *An ISRU Propellant Production System to Fully Fuel a Mars Ascent Vehicle*, AIAA 2017-0423 – vor Übernahme an NTRS bestätigen). Lässt sie sich nicht bestätigen, Eintrag um „[OFFEN – Quelle nicht benannt]“ ergänzen.
   4. §2, dritter Absatz, nach „… setzt aber verfügbare Ersatzmodule voraus.“ einfügen:
      > Bei den Pumpenbaugruppen der ISS-Wasserkreisläufe gingen ein früher Ausfall auf Kühlmittelchemie, die späteren Ausfälle und Degradationen auf den Motorcontroller zurück; NASA hat 2026 gezeigt, dass die Besatzung diesen Controller auf der Station ausbauen und wieder einbauen kann, statt die ganze Baugruppe zu tauschen (Rodriguez & Krutilek 2026). Bei einer Ammoniakpumpe des Außenkühlkreislaufs führten 2010 nicht ausgelegte Lagerkräfte zum Ausfall (Bruckner & Manco 2014).
   5. Revisionsvermerk (neuer Abschnitt „Revisionsvermerk“ am Ende): „2026-xx-xx – v1.1.1: Quellenbasis §10 präzisiert, ISS-Pumpenerfahrung in §2 belegt (OTA-REQ-20261205-001 A).“ Frontmatter `version` auf „v1.1.1“; Kopfzeile „Version: 1.1“ angleichen.

## Nicht Teil dieses Requests

Fehlerbild und Reparaturkette (§4–§6) sind [F/ENG] und bleiben wörtlich, auch wenn die reale ISS-Erfahrung sie stützt. „Technisch validiert“ bezieht sich auf KUEPER Engineering, nicht auf eine reale Prüfung.

## Wirkung

- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0090-2074-DE ergänzt (Gruppe C).
- Keine Requests an andere Repositories.

## Erledigt

2026-12-06 (Claude, Ökosystem-Kreislauf).

## Umgesetzt

- A.1–A.2: RedWater (Mank, Zacny et al. 2021), Bruckner & Manco (2014, NTRS 20150004079) und Rodriguez & Krutilek (2026, NTRS 20260002986) wie vorgeschlagen in §10 übernommen.
- A.3: Kleinhenz & Paz (2017) an NTRS bestätigt (Dokument 20170001421, AIAA SciTech Forum 2017, Grapevine); Titel und Autoren stimmen, Papiernummer AIAA 2017-0423 laut veröffentlichter Fassung.
- A.4: [R]-Sätze zur ISS-Pumpenerfahrung in §2 nach „… setzt aber verfügbare Ersatzmodule voraus.“ eingefügt.
- A.5: Revisionsvermerk v1.1.1 neu angelegt, Frontmatter und Kopfzeile auf 1.1.1.
- `npm run verify` und OTA-Metadatenvalidator grün.
