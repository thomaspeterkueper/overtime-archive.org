# OTA-REQ-20261203-001 – OTA-SCI-0098-2026-DE (Orbitaler WEP-Quantentest): Befund präzisieren und einordnen

Status: done
Datum: 2026-12-03
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-03-OTA-SCI-0098-2026-DE.md`
Zuordnung: bleibt OTA – der Realteil („Befund“, „Standarderklärung“) ist bereits auf die zum Verständnis nötige Grundinformation beschränkt; AVI-P-Triggerprüfung, Relevanz und Fazit sind Werkbezug (eigenes Modell von Thomas) und bleiben unverändert. Die werkneutrale Aussage geht als Ergänzung nach KUE-SCI-0177: `kueper.com/external-tasks/open/EXT-OTA-KUE-20261203-001.md`.
Voraussetzung: Punkt A sofort umsetzbar (nur Abschnitt „Befund“). Keine Thomas-Punkte.

## Anlass

Abgleich am 2026-12-03 mit dem Preprint (arXiv:2603.22981, 24.03.2026), dem Dryad-Datensatz (DOI 10.5061/dryad.4xgxd25rg), Science News (28.08.2026) und Physics World (21.09.2026):
- Publikation bestätigt: Zhang, D.-F. et al., „In-orbit test of the weak equivalence principle with atom interferometry“, *Science Advances* (28.08.2026), DOI 10.1126/sciadv.aeh4502; 25 Autoren, Leitung Zhan, M.-S. (Wuhan/Hefei). 280 Messtage, Testunsicherheit 2,8·10⁻⁸ – stimmt.
- Zentralwert: Preprint und Dryad-Abstract nennen (−3,1 ± 4,6)·10⁻⁷, Physics World „etwa −2,7·10⁻⁷“. Der Wert im Dokument ((−2,7 ± 4,7)·10⁻⁷) ist am Zeitschriftenvolltext nicht geprüft.
- Einordnung fehlt: Tests mit makroskopischen Körpern liegen bei etwa 10⁻¹³ (Labor) bzw. 10⁻¹⁵ (MICROSCOPE). „Präzisionskanal“ gilt nur innerhalb der Quantentests.

## Gewünschte Änderung

A. **Abschnitt „Befund“ (sofort umsetzbar):**
   1. Nach dem Satz „Aus 280 Tagen WEP-Daten … Resultat von (-2.7 +/- 4.7)e-7.“ einfügen: „Der Preprint (arXiv:2603.22981 v1) und der Dryad-Datensatz nennen (−3,1 ± 4,6)·10⁻⁷; maßgeblich ist die Zeitschriftenfassung (am 2026-12-03 nicht am Volltext geprüft).“
   2. Nach dem Satz „Laut Publikation verbessert sich die Präzision … um etwa drei Größenordnungen.“ einfügen: „Zur Einordnung: WEP-Tests mit makroskopischen Testmassen erreichen etwa 10⁻¹³ am Boden und etwa 10⁻¹⁵ im Orbit (MICROSCOPE: Touboul, P. et al. 2022, Phys. Rev. Lett. 129, 121102). Der orbitale Atominterferometer-Test ist damit der genaueste WEP-Test mit quantenmechanischen Testmassen, nicht der genaueste WEP-Test überhaupt.“
   3. Zeile „Peer reviewed: …“ ergänzen: „… DOI 10.1126/sciadv.aeh4502. Preprint: arXiv:2603.22981. Daten: Dryad, DOI 10.5061/dryad.4xgxd25rg.“

Nicht ändern: Standarderklärung, AVI-P-Triggerprüfung, AVI-P-Relevanz (einschließlich Leitsatz), OTA-Fazit.

Versionssprung v1.0 → v1.0.1 mit Revisionsvermerk (Datum, „Befund präzisiert und eingeordnet, OTA-REQ-20261203-001“).

## Wirkung

- `kueper.com`: Ergänzung von KUE-SCI-0177 (Quantensensorik) – EXT-OTA-KUE-20261203-001.
- Keine Wirkung auf KG, SSF oder NOXIA erkannt.

## Erledigt

Status: done
Erledigt: 2026-12-04 – Ökosystem-Kreislauf (Claude), Branch `claude/OTA-REQ-20261203-001`.

## Umgesetzt

- Punkt A in `OTA-SCI-0098-2026-DE` v1.0.1: A.1 Zentralwert laut Preprint/Dryad mit Vorbehalt zur Zeitschriftenfassung, A.2 Einordnung gegenüber makroskopischen WEP-Tests (MICROSCOPE, Touboul et al. 2022), A.3 Preprint- und Datennachweis in der Zeile „Peer reviewed“ – jeweils wörtlich wie gewünscht; Revisionsvermerk ergänzt.
- Standarderklärung, AVI-P-Triggerprüfung, AVI-P-Relevanz und OTA-Fazit unverändert.
- Die werkneutrale Ergänzung von KUE-SCI-0177 läuft getrennt über `kueper.com/external-tasks/open/EXT-OTA-KUE-20261203-001.md`.
