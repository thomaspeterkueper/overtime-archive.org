# OTA-REQ-20261225-003 – OTA-TEC-0026-2091-DE (Bewusstseins-Technologie-Schnittstellen): Status-Kopf, Marker, KUE-Verweis, Invasivitätsklassen

Status: open
Datum: 2026-12-25
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-25-OTA-TEC-0026-2091-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – die Hirnepochen nach Mousley u. a. 2025 sind in `DOC:KUE:KUE-SCI-0212-2026-DE` (v0.1, in `kueper.com/main`) behandelt, Raumflug und Gehirn in `DOC:KUE:KUE-SCI-0211-2026-DE`. Der Realteil hier ist bereits minimal (ein Satz); es fehlt nur der Verweis. GANDHAKA, Omega, „Epoche 2.5“ und die Kopplungsmatrix bleiben Setzung.
Voraussetzung: alle Punkte sofort umsetzbar – A1 nach Thomas' Regel „Status-Kopf“ vom 02.12.2026, A2 als Metadatum, A3 nach ECO-ARC-0038 §3a (KUE-SCI-0212 v0.1 in `kueper.com/main`), A4 nach der Regel „Physik und Setzung“ (Beispielspalte unverändert), B als neue Notiz am Dokumentende. Kuratorische Notizen bleiben wörtlich. Keine Thomas-Punkte.

## Anlass

- Kopf: „Version: 1.1 (Final)“, „Status: Kanonisch“; Frontmatter: `status: ENTWURF`.
- `epistemicStatus` ist `["R", "S", "T", "I"]`, obwohl Kaia, GANDHAKA, S-S-Matrizen und Omega Werkfiguren bzw. -technik sind; der Marker F fehlt.
- 1.3 stützt sich auf Mousley u. a. 2025 ohne Verweis. KUE-SCI-0212 hält fest: Querschnittsstudie, Populationsmittel, keine individuellen Verläufe, keine Aussagen zu Kognition oder „kritischen Fenstern“.
- 1.2: ECoG ist nicht minimal-invasiv, sondern erfordert eine Kraniotomie (subdurale Elektroden). Als minimal-invasiv gelten real endovaskuläre Systeme (Synchron Stentrode) und Dünnfilm-Arrays, die über einen schmalen Schädelschlitz eingebracht werden (Precision Neuroscience, FDA-510(k)-Freigabe des Layer 7 Cortical Interface am 17.04.2025 für bis zu 30 Tage) [R].
- Stand Neuralink: erste Implantation Januar 2024 [R]; 21 Teilnehmende weltweit im Januar 2026 (Reuters, 28.01.2026) [R].

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. Kopf: „Status: Kanonisch“ → „Status: Entwurf“; „Version: **1.1 (Final)**“ → „Version: **1.2**“ (auch die Versionszeile am Dokumentende).
   2. Frontmatter: `epistemicStatus: ["R", "S", "T", "I"]` → `["R", "S", "T", "I", "F"]`.
   3. 1.3, nach „…(\~9, \~32, \~66, \~83 Jahre).“ einfügen: „Das ist ein Populationsmittel aus einer Querschnittsstudie, kein individueller Zeitplan (`DOC:KUE:KUE-SCI-0212-2026-DE`).“
   4. 1.2, Typ II, Spalte Invasivität: „Minimal-invasiv (ECoG)“ → „Semi-invasiv (ECoG, subdural)“.
   5. Revisionsvermerk: „v1.2 (2026-MM-TT): Status-Kopf an Frontmatter angeglichen, Marker F ergänzt, Verweis auf KUE-SCI-0212 und Invasivitätsklasse ECoG korrigiert, Evidenznotiz ergänzt; Setzung und Kuratornotizen unverändert (OTA-REQ-20261225-003).“
B. **Sofort umsetzbar:** Vor „## Revisionsvermerk“ einfügen:

   > **ARCHIVISCHE EVIDENZNOTIZ (2026)**
   >
   > Hirnepochen: `DOC:KUE:KUE-SCI-0212-2026-DE` (Mousley u. a. 2025); Raumflug und Gehirn: `DOC:KUE:KUE-SCI-0211-2026-DE`. „Epoche 2.5“, die g-Profile und die Kopplungsmatrix sind Setzung [F/S]. Reale Gehirn-Computer-Schnittstellen 2026: Neuralink mit 21 Teilnehmenden (Januar 2026); minimal-invasive Zugänge über Blutgefäße (Synchron) oder Dünnfilm-Arrays (Precision Neuroscience, FDA-Freigabe 2025 für bis zu 30 Tage) [R].

## Nicht Teil dieses Requests

Anmerkung des Kurators, Kopplungsmatrix 6.1 und KN-10.1 bleiben wörtlich. Die Abschnittsfolge der Drive-Fassung (1.3 vor 1.2) bleibt.

## Quellen

- Mousley, A. u. a. (2025), siehe `DOC:KUE:KUE-SCI-0212-2026-DE` (Quellenangabe dort).
- Reuters/The Star (29.01.2026): Elon Musk's Neuralink says it has 21 participants enrolled in trials. https://www.thestar.com.my/tech/tech-news/2026/01/29/elon-musk039s-neuralink-says-it-has-21-participants-enrolled-in-trials
- Precision Neuroscience (17.04.2025): FDA Clearance for High-Resolution Cortical Electrode Array. https://www.globenewswire.com/news-release/2025/04/17/3063418/0/en/Precision-Neuroscience-Receives-FDA-Clearance-for-High-Resolution-Cortical-Electrode-Array.html

## Wirkung

Nur OTA-intern; KUE-SCI-0212 deckt den Realteil bereits ab.
