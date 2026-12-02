# OTA-REQ-20261127-003 – OTA-SCI-0041-2026-DE (Geomagnetische Polumkehr-Dauern): Quellen und Studienangaben korrigieren

Status: open
Datum: 2026-11-27
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-27-OTA-SCI-0041-2026-DE.md`
Zuordnung: Entscheidung Thomas (Inventur Gruppe T) – das Dokument dient der AVI-/R(a)-Integration (Omnizedenz v2.3). Werkneutral ist nur die Darstellung der Studie (Abschnitt I ohne KN-Notizen); dafür schlägt `kueper.com/external-tasks/open/EXT-OTA-KUE-20261127-002.md` ein neues KUE-Dokument „Dauer geomagnetischer Polumkehrungen“ vor (`KUE-SCI-0200-2026-DE` behandelt nur die Perm-Umkehr und die Biokrise). Die eigene Zenodo-Auswertung (II, Anhang A) und die AVI-Teile (III–VII) bleiben in OTA.
Voraussetzung: Punkt A sofort umsetzbar (bibliographisch und Wiedergabe der Studie). Punkt B entschieden (Thomas-Entscheidung 02.12.2026) und umgesetzt. Punkt C: **Claude-Status: wartet auf Thomas** (KUE-Gegenstück `KUE-SCI-0235-2026-DE` liegt vor; offen ist, wie mit den Teilen der eigenen Zenodo-Auswertung in 1.3/1.4 umzugehen ist).
Teilweise erledigt: 2026-12-02 – Punkt A (1–5) umgesetzt in OTA-SCI-0041 v1.1.1 (Ökosystem-Kreislauf, Claude, Branch `claude/OTA-REQ-20261127-003-A`), Wortlaut wie vorgeschlagen; Versionsfeld im Kopf angeglichen. Offen: B und C (warten auf Thomas).
Erfasst den Eintrag zu OTA-SCI-0041 aus `OTA-REQ-20261106-quellenpruefung.md` (1 fehlerhaft, 1 nicht auffindbar, 2 zu ungenau).

## Anlass

Abgleich am 2026-11-27 (Belege im Prüfbericht): Die Studie (Yamamoto, Boulila, Takahashi & Lippert, *Communications Earth & Environment*, online 20.01.2026, DOI 10.1038/s43247-026-03205-8) berichtet zwei Umpolungen von etwa **18 000 und 70 000 Jahren** gegenüber üblicherweise rund 10 000 Jahren; Geodynamo-Modelle zeigen Dauern bis etwa 130 000 Jahre (Pressemitteilungen Kochi University 30.01.2026, University of Utah 04.02.2026). Die Executive Summary schreibt der Studie dagegen „30.000 und 68.000 Jahre“ zu – das sind die Werte der eigenen Zenodo-Auswertung (|VGP| ≤ 45°). Tabelle 1.4 gibt beide Werte bereits richtig getrennt an. Literaturangaben 17, 20 und 21 sind unvollständig bzw. Platzhalter.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. Executive Summary, erster Satz: „dokumentiert erstmals geologisch belegte geomagnetische Polumkehrungen mit Dauern von 30.000 und 68.000 Jahren --- bis zu 7× länger als das bisherige Paradigma von ≤10.000 Jahren.“ → „dokumentiert erstmals geologisch belegte geomagnetische Polumkehrungen mit Dauern von etwa 18.000 und 70.000 Jahren --- bis zu 7× länger als die übliche Dauer von rund 10.000 Jahren. Die eigene Auswertung der Zenodo-Daten (Übergang bei |VGP| ≤ 45°) ergibt 30.000 und 68.000 Jahre (Abschnitt II).“ Der Folgesatz „Die quantitative Analyse … bestätigt und erweitert die Paper-Ergebnisse.“ → „Die quantitative Analyse der Zenodo-Quelldaten (348 Datenpunkte, IODP Site U1408) ist eine eigene, nicht begutachtete Auswertung.“
   2. Literatur 17: „Lhuillier, F., Hulot, G. & Gallet, Y. (2013). „Statistical properties of reversals and chrons in numerical dynamos." Phys. Earth Planet. Interi. 220, 19--36.“ → „Lhuillier, F., Hulot, G. & Gallet, Y. (2013). „Statistical properties of reversals and chrons in numerical dynamos and implications for the geodynamo." Phys. Earth Planet. Inter. 220, 19--36.“
   3. Literatur 20: Platzhalter „\[Referenz zu ergänzen\]“ ersetzen durch „Preprint, Kennung ungeprüft; zum Stand der Diskussion siehe `DOC:KUE:KUE-SCI-0169-2026-DE` §V. Belegt ist u. a. Le Mouël, J.-L., Lopes, F., Courtillot, V. & Gibert, D. (2019). On forcings of length of day changes: From 9-day to 18.6-year oscillations. Phys. Earth Planet. Inter. 292, 1--11. DOI 10.1016/j.pepi.2019.04.006.“
   4. Literatur 21: „Zotov, L. et al. (2022/2025). LOD-Variabilität und Chandler-Wobble. \[Referenz zu ergänzen\].“ → „Zotov, L. et al. LOD-Variabilität und Chandler-Wobble. \[Referenz nicht ermittelt – vom Kurator zu ergänzen\]“ (Hinweis: L. Zotov, Erdrotation, ist nicht O. D. Zotov aus KUE-SCI-0169).
   5. Literatur 14: DOI als Link `https://doi.org/10.1038/s43247-026-03205-8` und Zusatz „online 20.01.2026“.
   Versionssprung v1.1.1, Revisionsvermerk in XII: „**2026-xx-xx** --- Version 1.1.1: Studienwerte in der Executive Summary von der eigenen Zenodo-Auswertung getrennt (18/70 kyr laut Paper, 30/68 kyr eigene Auswertung); Literatur 14, 17, 20, 21 präzisiert (OTA-REQ-20261127-003 A).“ KN-Notizen, II–IX und Anhang bleiben unverändert.

B. **Claude-Status: entschieden und umgesetzt (Thomas-Entscheidung 02.12.2026, v1.1.2)** – Status-Register (VII) und 1.4/2.1 führen Ergebnisse der eigenen Zenodo-Auswertung als „ESTABLISHED“ (Dauern 30–68 kyr, RPI-VGP r = 0,629, RPI-Mittelwerte). Vorschlag: als „[R, eigene Auswertung, nicht begutachtet]“ führen; „ESTABLISHED“ nur für Aussagen des Papers (18/70 kyr, variable Dauern als intrinsische Eigenschaft, Simulationen bis ~130 kyr). Ebenso „Die Zenodo-Daten sind vollständig verifiziert“ (Executive Summary) → „Die Zenodo-Daten wurden geladen und ausgewertet“. Das berührt den χ-Index und die epistemische Selbsteinordnung des Dokuments – daher Entscheidung Thomas.

C. **Claude-Status: wartet auf Thomas (KUE-SCI-NNNN = `KUE-SCI-0235-2026-DE`, in `kueper.com/main`; offen: Umgang mit eigener Zenodo-Auswertung in 1.3/1.4)** – Kürzung nach ECO-ARC-0038 §3a, falls Thomas die Studiendarstellung nach KUE geben will: Abschnitt I (1.1–1.4 ohne KN-1.4) auf die Grundinformation „Yamamoto et al. (2026) fanden in eozänen Tiefseesedimenten vor Neufundland (IODP U1408, ~40 Ma) zwei Umpolungen von etwa 18 000 und 70 000 Jahren; Geodynamo-Simulationen zeigen stark variable Dauern bis etwa 130 000 Jahre. `[R]` Einzelheiten: `DOC:KUE:KUE-SCI-NNNN`.“ kürzen; erst nach Merge des KUE-Dokuments aus EXT-OTA-KUE-20261127-002 und nach Entscheidung von Thomas.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261127-002 (neues KUE-Dokument „Dauer geomagnetischer Polumkehrungen“, Querverweis auf KUE-SCI-0200).
- Verwandte AVI-Dokumente (`OTA-OBS-0005-2026-DE`, `OTA-SCI-0036-2026-DE`) bei ihrer Begutachtung mit Punkt B abgleichen.

## Umgesetzt

2026-12-02, Claude (Ökosystem-Kreislauf):

- **Punkt A** vollständig: OTA-SCI-0041 v1.1.1 – Executive Summary trennt 18/70 kyr (Paper) von 30/68 kyr (eigene Zenodo-Auswertung, nicht begutachtet); Literatur 14 mit DOI-Link und „online 20.01.2026“, 17 mit vollständigem Titel und „Phys. Earth Planet. Inter.“, 20 mit Verweis auf `DOC:KUE:KUE-SCI-0169-2026-DE` §V und Le Mouël et al. 2019, 21 als „nicht ermittelt“. KN-Notizen, II–IX und Anhang unverändert. Der Satz „Die Zenodo-Daten sind vollständig verifiziert“ bleibt bis zur Entscheidung B stehen.
- Prüfungen: `tools/validate_ota_metadata.py`, Metadaten-Checks, `npm run verify` grün.
- **Punkte B und C** offen, warten auf Thomas.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – B umgesetzt in OTA-SCI-0041 v1.1.2: eigene Zenodo-Ergebnisse (30/68 kyr, RPI-Mittelwerte, r = 0,629) in 1.4, 2.1 und VII als „[R, eigene Auswertung, nicht begutachtet]“, „ESTABLISHED“ nur für Paper-Aussagen; Executive Summary „vollständig verifiziert“ → „geladen und ausgewertet“. C nicht umgesetzt: Das KUE-Gegenstück liegt inzwischen als `KUE-SCI-0235-2026-DE` in `kueper.com/main` (Ergebnis von EXT-OTA-KUE-20261127-002), aber Abschnitt I mischt Studienangaben mit Teilen der eigenen Zenodo-Auswertung (1.3 Datensatz/Polaritätsverteilung, 1.4 Spalte „Zenodo-Daten“), die nach Zuordnung in OTA bleiben. Offen: C – ob Abschnitt I auf die Grundinformation mit Verweis auf `DOC:KUE:KUE-SCI-0235-2026-DE` gekürzt wird und was dabei mit 1.3 (Datensatz, Polaritätsverteilung) und der Zenodo-Spalte in 1.4 geschieht (wartet auf Thomas).
