# OTA-REQ-20261228-002 – OTA-TEC-0032-2091-DE (UPE-Diagnostik): Realanker an KUE-SCI-0175 angleichen, Detektorkühlung, Photoencephalographie

Status: open
Datum: 2026-12-28
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-28-OTA-TEC-0032-2091-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – Spektren, Intensitäten und die Kopf-UPE-Debatte stehen in `DOC:KUE:KUE-SCI-0175-2026-DE` (v0.3, in `kueper.com/main`). Der Realteil hier ist bereits kurz (je ein [R]-Absatz in 2.1, 3.1, 4.1, 5.1); keine Kürzung, nur Angleichung und Verweis. Geräteklassen, MGH-Protokolle, RESO-, Monolith- und Λ-Haplogruppen-Bezüge bleiben Setzung.
Voraussetzung: A und B sofort umsetzbar – A betrifft nur [R]/[T]-Absätze und darf nach ECO-ARC-0036 §5.1 nicht stärker kennzeichnen als KUE-SCI-0175; B nach Thomas' Regel „Physik und Setzung“ vom 02.12.2026 (reine Spezifikationszeilen ohne Handlungsbezug). C: **Claude-Status: wartet auf Thomas** (gleiche offene Frage wie OTA-REQ-20261204-004 Punkt C).

## Anlass

- 2.1 [R]: „Systematische Reviews belegen die Korrelation … (10–10⁴ Photonen/s·cm²) …“ ist stärker als KUE-SCI-0175, das für oxidative Stoffwechselprozesse wenige bis einige hundert Photonen/s·cm² nennt und höhere Raten nur bei starkem oxidativem Stress.
- 2.1 [T]: SNSPD messen nicht „bei Raumtemperatur“. Klassische SNSPD arbeiten bei wenigen Kelvin; Hochtemperatur-Supraleiter-Detektoren sind bisher bei rund 20 K gezeigt (Charaev et al. 2023; Merino et al. 2023). Peltier-Kühlung erreicht weder 65 K (UPE-SCAN) noch 85 K (UPE-pEEG); SPAD arbeiten dagegen ungekühlt oder Peltier-gekühlt.
- 3.1 [S]: „Samba Sensors“ stellt faseroptische Druckaufnehmer her, keine Wearable-NIRS-Geräte.
- 4.1 [R]: Der Begriff „Photoencephalography“ wird nicht „seit 2024“ diskutiert; er geht auf Casey et al. 2025 (iScience, online 12.02.2025; PMC11927727) zurück, die ihn als mögliche künftige Methode vorschlagen. Eine Gegenanalyse (Salari et al. 2026, Preprint) führt starke Kopfsignale auf Hintergrundlicht zurück und hält ein Signal eher für Kopfhaut- als für Hirn-UPE. Der Satz „Erste Evidenz zeigt …“ ist deshalb [H], nicht [R].
- Tabelle VII nennt „OTA-TEC-0029-2091-DE Tesla-Resonanz-Module“; dieses Dokument gibt es nicht.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. 2.1 [R]: „Das Konzept der UPE als nicht-invasiven globalen Redox-Readout ist seit den 2020er Jahren etabliert. Systematische Reviews belegen die Korrelation zwischen UPE-Intensität (10–10⁴ Photonen/s·cm²) und oxidativem Stress, Entzündungsmarkern und mitochondrialer Effizienz.“ → „UPE wird seit den 2020er-Jahren als nicht-invasiver globaler Redox-Readout vorgeschlagen. Reviews beschreiben Intensitäten von wenigen bis einigen hundert Photonen/s·cm² und einen engen Zusammenhang mit oxidativen Stoffwechselprozessen; bei starkem oxidativem Stress treten höhere Raten auf. Eine etablierte klinische UPE-Diagnostik gibt es 2026 nicht (Realstand: `DOC:KUE:KUE-SCI-0175-2026-DE`).“
   2. 2.1 [T]: „Miniaturisierte Supraleitende Nanodraht-Einzelphoton-Detektoren (SNSPD, ab 2040er verfügbar) ermöglichen Messungen bei Raumtemperatur mit ausreichender Sensitivität für den klinischen Einsatz.“ → „Miniaturisierte supraleitende Nanodraht-Einzelphoton-Detektoren (SNSPD) mit kompakten geschlossenen Kryokühlern ermöglichen klinische Messungen außerhalb des Labors; Hochtemperatur-SNSPD wurden 2023 bei rund 20 K gezeigt.“
   3. 3.1 [S]: „aktueller Wearable-NIRS-Geräte (Samba Sensors, etc.)“ → „aktueller Wearable-NIRS-Geräte“.
   4. 4.1 [R]: Vor „Erste Evidenz zeigt“ den Marker **\[H\]** setzen (neuer Absatz). Den Satz „Der Begriff 'Photoencephalography' wird in der Literatur seit 2024 diskutiert (PMC11927727).“ ersetzen durch: „Der Begriff ‚Photoencephalography‘ wurde 2025 als mögliche künftige Methode vorgeschlagen (Casey et al. 2025, iScience 28, 112019; PMC11927727). Ob am Kopf gemessene UPE aus dem Gehirn stammt, ist strittig (Salari et al. 2026, Preprint; siehe `DOC:KUE:KUE-SCI-0175-2026-DE`, Abschn. IVa).“
   5. Tabelle VII: neue Zeile `DOC:KUE:KUE-SCI-0175-2026-DE` | „Ultraweak Photon Emission in biologischen Systemen (Realgrundlage)“ | „Realanker 2.1–5.1“.
B. **Sofort umsetzbar (Regel „Physik und Setzung“):**
   1. 2.2, Zeile Detektoren: „384 gekühlte SNSPD-Arrays (65 K, Peltier-Kühlung), verteilt auf 12 Ringe“ → „384 SNSPD-Arrays (Hochtemperatur-SNSPD, ~20 K, geschlossener Kryokühler), verteilt auf 12 Ringe“.
   2. 4.2, Zeile UPE-Detektoren: „128 gekühlte SPAD-Arrays (85 K Peltier)“ → „128 SPAD-Arrays (Peltier-gekühlt, ca. −30 °C)“.
   3. Version 1.1 (Frontmatter, Kopfzeile); Revisionsvermerk: „2026-MM-TT: v1.1 – Realanker 2.1/3.1/4.1 an KUE-SCI-0175 angeglichen (Intensität, Photoencephalographie als [H], Herstellerangabe gestrichen), Detektorkühlung physikalisch korrigiert, Verweis auf KUE-SCI-0175; Geräteklassen, Protokolle, Kuratornotizen und Λ-Bezug unverändert (OTA-REQ-20261228-002).“
C. **Claude-Status: wartet auf Thomas** – Tabelle VII, Zeile „OTA-TEC-0029-2091-DE Tesla-Resonanz-Module“: Das Dokument gibt es nicht; OTA-TEC-0029-2026-DE und -2048-DE haben andere Themen. Gleiche Frage wie OTA-REQ-20261204-004 Punkt C (Mars-Spektroskopie) – eine Entscheidung dort gilt auch hier.

## Nicht Teil dieses Requests

Kuratornotizen KN-00, KN-I.1, KN-II.1 u. a., Geräteparameter außer den beiden Kühlzeilen, die RESO-, Monolith- und Λ-Haplogruppen-Setzungen und das Hard-SF-Rating bleiben wörtlich.

## Quellen

- `DOC:KUE:KUE-SCI-0175-2026-DE` v0.3 (Intensitäten, Abschn. IVa mit Casey et al. 2025 und Salari et al. 2026).
- Casey, H. et al. (2025): Exploring ultraweak photon emissions as optical markers of brain activity. iScience 28(3), 112019. DOI 10.1016/j.isci.2025.112019. https://pmc.ncbi.nlm.nih.gov/articles/PMC11927727
- Salari, V. et al. (2026): Revisiting claims of extracranial biophoton detection from the human brain. arXiv:2603.26630 (Preprint, v2 26.05.2026). https://arxiv.org/abs/2603.26630
- Charaev, I. et al. (2023): Single-photon detection using high-temperature superconductors. Nature Nanotechnology (PubMed 36941357). https://pubmed.ncbi.nlm.nih.gov/36941357/
- Merino, R. L. et al. (2023): Two-dimensional cuprate nanodetector with single photon sensitivity at T = 20 K. arXiv:2208.05044. https://arxiv.org/abs/2208.05044
- Samba Sensors (Schweden), faseroptische Druckaufnehmer: https://www.cbinsights.com/company/samba-sensors

## Wirkung

Nur OTA-intern; KUE-SCI-0175 deckt den Realteil bereits ab.
