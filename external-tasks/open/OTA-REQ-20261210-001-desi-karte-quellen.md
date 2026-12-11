# OTA-REQ-20261210-001 – OTA-SCI-0123-2026-DE (Die große Karte – DESI Legacy Imaging Surveys): Realanker belegen, Werkverweise und Status klären

Status: open (Punkt A umgesetzt, Punkt B wartet auf Thomas)
Datum: 2026-12-10
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-10-OTA-SCI-0123-2026-DE.md`
Zuordnung: bleibt OTA – Abschnitt I ist ein kurzer, dienender Realanker für die Setzung (II–III); kein eigenes KUE-Dokument nötig.
Voraussetzung: Punkt A sofort umsetzbar (nur [R]-Abschnitt I und Quellen). Punkt B: **Claude-Status: wartet auf Thomas** (Werkverweise und Kanonstatus).

## Anlass

Die Zahlen in Abschnitt I stimmen mit der Mitteilung des Berkeley Lab vom 10.08.2026 überein (5,6 Billionen Pixel, 263.407 Aufnahmen, rund 75 % des Himmels, fast 4 Milliarden Objekte, ergänzt um WISE-Infrarotdaten, öffentlich im Legacy Survey Sky Viewer). Das Dokument nennt aber keine Quelle. Die Kartenbasis dient seit Juni 2026 der Zielauswahl für DESI; „Vorbereitung präziser Entfernungsmessungen“ ist richtig, aber indirekt.

## Gewünschte Änderung

A. **Realanker belegen (sofort umsetzbar):**
   1. Abschnitt I, nach dem ersten Absatz ergänzen: „Die Karte vereint die drei bodengebundenen Durchmusterungen DECaLS (Blanco-Teleskop, Cerro Tololo), MzLS (Mayall-Teleskop, Kitt Peak) und BASS (Bok-Teleskop, Steward Observatory) mit Daten des NASA-Satelliten WISE. **[R]**“
   2. Zweiter Absatz, „Primärer wissenschaftlicher Zweck ist die Vorbereitung präziser Entfernungsmessungen zur Erforschung der Dunklen Energie“ → „Primärer wissenschaftlicher Zweck ist die Auswahl der Ziele für das Spektroskopieprogramm DESI, das mit präzisen Entfernungsmessungen die Dunkle Energie untersucht“.
   3. Vor „**IV. Verwandte Dokumente**“ einen Abschnitt „**Quellen**“ einfügen: „Lawrence Berkeley National Laboratory (10.08.2026): *Scientists Release Biggest 2D Map of the Universe*. https://newscenter.lbl.gov/2026/08/10/scientists-release-biggest-2d-map-of-the-universe/ · NSF NOIRLab, Mitteilung noirlab2620 (August 2026). https://noirlab.edu/public/news/noirlab2620/ · Viewer: https://www.legacysurvey.org/viewer“
   4. Versionssprung v1.1 (Frontmatter und Kopftabelle „Version“) und Zeile im Revisionsverlauf: „<Datum> | Version 1.1: Realanker I belegt und präzisiert (OTA-REQ-20261210-001 A).“

B. **Claude-Status: wartet auf Thomas**
   1. **Werkverweise:** Abschnitt II nennt „OTA-HIS-0005“ für die AXIS-Anomalie, die Tabelle in IV „OTA-HIS-0005-2087-DE – Das Flackern / Die Entdeckung“. Dieses Dokument gibt es nicht; vorhanden ist `OTA-HIS-0005-2050-DE` (Mars Industrial Independence). Ebenso trägt `OTA-RED-0018-2091-DE` den Titel „STUFE-OMEGA – Auditive Kontamination & Frequenz-Exposition“, nicht „Geheimhaltungsstufe 5“. Welche Dokumente sind gemeint? Danach `relatedDocuments` (derzeit leer) füllen.
   2. **Status:** Frontmatter `status: "ENTWURF"`, Kopftabelle „Status: Kanonisch“. Welcher Stand gilt?

## Nicht Teil dieses Requests

II (kanonische Einordnung [F]), KN-01, III (symbolische Lesart) und der alte Revisionsverlauf bleiben wörtlich.

## Umsetzungsstand

- Teilweise erledigt: 2026-12-11 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – Punkt A (1–4) umgesetzt in OTA-SCI-0123-2026-DE v1.1, Wortlaut wie vorgeschlagen; II, KN-01, III und alter Revisionsverlauf unverändert.
- Punkt B bleibt offen (wartet auf Thomas: Werkverweise, Status).
