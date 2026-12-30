# OTA-REQ-20261223-002 – OTA-TEC-0020-2091-DE (Tribologie & Staub-Ökonomie): Marsstaub-Parameter in I an den Feldbefund 2026 angleichen

Status: open (Punkt A umgesetzt, Punkt B wartet auf KUE-Merge)
Datum: 2026-12-23
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-23-OTA-TEC-0020-2091-DE.md`
Zuordnung: bleibt OTA – Werkdokument (Ersatzteilökonomie); die Staubparameter in I sind ein kurzer, dienender Realanker. Der Vergleich Mars-/Mondstaub fehlt in KUE und wird über `kueper.com/external-tasks/open/EXT-OTA-KUE-20261223-001.md` in KUE-SCI-0185 ergänzt.
Voraussetzung: Punkt A sofort umsetzbar nach Thomas' Regel „Physik und Setzung“ vom 02.12.2026 (reine Parameterzeilen; die kanonischen Wechselintervalle in IV–VI bleiben unverändert und bleiben auch mit der korrigierten Zeile plausibel, weil Staubmenge, Haftung und Thermozyklen den Verschleiß treiben). Punkt B erst, wenn das Ergebnis von EXT-OTA-KUE-20261223-001 in `kueper.com/main` liegt.

## Anlass

- I nennt den Abrasivitätsindex „Extrem hoch“. Der erste Feldbefund an Raumanzugmaterial auf dem Mars (PIXL auf Perseverance, 1.645 Sols; VanBommel u. a., PNAS, 27.10.2026) zeigt windgerundete Körner, die weniger abrasiv sind als Mondstaub; die Proben zeigten kaum sichtbaren Verschleiß. Abrasiv wirken auf dem Mars vor allem windgetriebene größere Partikel: Der MEDA-Windsensor von Perseverance wurde durch Partikeleinschläge beschädigt (Stott u. a., EPSC 2026).
- Die Partikelgrößen „1–100 µm“ sind nach unten zu eng: PIXL fand an den Proben Partikel um 2 µm und ultrafeine Anteile bis etwa 100 nm.
- Die übrigen Zeilen (Perchlorate, Elektrostatik, Thermozyklen) sind zutreffend.

## Gewünschte Änderung

A. Abschnitt I:
   1. „**Abrasivitätsindex:** Extrem hoch (basaltisch, eisenreich)“ → „**Abrasivitätsindex:** Hoch (basaltisch, eisenreich; Feinstaub windgerundet, weniger abrasiv als Mondstaub – Verschleiß vor allem durch windgetriebene Körner und Anhaftung)“.
   2. „**Partikelgrößen:** 1--100 µm (respirable Fraktion relevant)“ → „**Partikelgrößen:** ~0,1--100 µm (Feinstaub um 2 µm, ultrafeine Anteile bis ~100 nm; respirable Fraktion relevant)“.
   3. Version v1.1 (Frontmatter und Kopfzeile); Revisionsvermerk: „<Datum>: v1.1 – Staubparameter in I an den PIXL-Feldbefund 2026 angeglichen; II–VIII unverändert (OTA-REQ-20261223-002 A).“

B. Nach dem Merge der KUE-Ergänzung: unter der Tabelle in I die Zeile „*Realgrundlage: `DOC:KUE:KUE-SCI-0185-2026-DE` (Vergleich Mond-/Marsstaub), `DOC:KUE:KUE-SCI-0186-2026-DE` (Perchlorate).*“ ergänzen, Version v1.2.

## Nicht Teil dieses Requests

II–VIII (Eintrittspfade, Materialien, Wechselintervalle, Massenbudget, Flottenökonomie, Hooks, Narrative Regeln) und [KN-01] bleiben wörtlich.

## Quellen

- NASA/JPL (26.10.2026): NASA's Perseverance Offers Clues to Protect Crews from Mars Dust. https://www.jpl.nasa.gov/news/nasas-perseverance-offers-clues-to-protect-crews-from-mars-dust/
- WashU Source (29.10.2026): WashU study helps Martian astronauts prepare for dust (VanBommel u. a., PNAS). https://source.washu.edu/2026/10/washu-study-helps-martian-astronauts-prepare-for-dust/ – PNAS-DOI vor Übernahme am Original ergänzen.
- Stott, A. u. a. (2026): Life on the edge of a Martian storm track: extracting information on aeolian processes at Jezero from MEDA hardware failures on Mars 2020. EPSC 2026, DOI 10.5194/epsc2026-588. https://meetingorganizer.copernicus.org/EPSC2026/EPSC2026-588.html

## Wirkung

`kueper.com`: EXT-OTA-KUE-20261223-001 (KUE-SCI-0185 §2.1).

## Bearbeitungsstand

- 2026-12-30 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A umgesetzt** in OTA-TEC-0020-2091-DE v1.1 (Frontmatter und Kopfzeile), Wortlaut wie vorgeschlagen; II–VIII und [KN-01] unverändert. **Punkt B** bleibt offen, bis EXT-OTA-KUE-20261223-001 in `kueper.com/main` liegt – Request bleibt deshalb offen.
