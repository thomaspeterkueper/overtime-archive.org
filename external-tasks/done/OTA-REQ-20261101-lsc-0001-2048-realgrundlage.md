# OTA-REQ-20261101-002 – OTA-LSC-0001-2048-DE (Biofeedback-Resonanz): Realteil korrigieren

Status: done
Datum: 2026-11-01
Quelle: Begutachtung nach ECO-ARC-0037 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-01-OTA-LSC-0001-2048-DE.md`
Claude-Status: entschieden – Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0)
Betrifft: Part I (Neurophysiologie, E1) und Literaturliste. χ-Feld-Hypothese, GANDHAKA-Setzung und Kritik-Teil bleiben unberührt.

## Befunde und Änderungsvorschlag

1. **Literatur [2] falsch betitelt:** richtig ist Canolty, R. T. & Knight, R. T. (2010), „The functional role of cross-frequency coupling“, *Trends Cogn. Sci.* 14(11), 506–515. Literatur [1] vervollständigen: Berger, H. (1929), „Über das Elektrenkephalogramm des Menschen“, *Arch. Psychiatr. Nervenkr.* 87, 527–570.
2. **2.2 „Alpha-Synchronisation korreliert mit visueller Aufmerksamkeit (r = 0,6)“:** ohne Quelle und in der Richtung irreführend. Etabliert ist: Alpha-Leistung sinkt über den Arealen, die einen beachteten Reiz verarbeiten, und steigt über ignorierten Arealen (funktionelle Hemmung; Jensen & Mazaheri 2010, „Shaping functional architecture by oscillatory alpha activity: gating by inhibition“, *Front. Hum. Neurosci.* 4, 186). Vorschlag: Satz so umformulieren, r-Wert streichen, Quelle ergänzen. [R], `forschung`
3. **3. „MI ≈ 0,02–0,05 (typisch)“:** unbelegt; die Größe hängt stark von Methode, Region und Datensatz ab (Tort et al. 2010, *J. Neurophysiol.* 104, 1195–1210). Vorschlag: Zahl streichen oder mit Quelle und Methode versehen.
4. **Setzung (Entscheidung Thomas):** Zeitmarker 2048 (Titel, `year`), der Inhalt reicht aber bis 2096 (GANDHAKA 2085–2091, „Demut 2096“). Außerdem erklärt das Dokument das χ-Feld-Programm für falsifiziert, während OTA-SCI-0023, OTA-LSC-0006 und OTA-BIO-0022 es als wirksame OTA-Physik nutzen. Klären, ob Perspektivenbruch gewollt ist; ggf. Zeitmarker anpassen oder Widerspruchsregister.

## Wirkung

Nur OTA-intern (siehe Punkt 4). Keine Wirkung auf andere Repositories.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – In `OTA-LSC-0001-2048-DE` v1.1:
- Punkt 1: Literatur [1] (Berger 1929) vervollständigt, [2] richtig als Canolty & Knight (2010), „The functional role of cross-frequency coupling“, Trends Cogn. Sci. 14(11), 506–515.
- Punkt 2: Alpha-Aussage in 2.2 auf den etablierten Befund (funktionelle Hemmung) umformuliert, r-Wert gestrichen, Jensen & Mazaheri 2010 als Quelle [5] ergänzt.
- Punkt 3: Unbelegter MI-Richtwert gestrichen, Methodenabhängigkeit mit Tort et al. 2010 als Quelle [6].
- Revisionsvermerk neu angelegt. Offen: Zeitmarker 2048 gegen Inhalt bis 2096 und Verhältnis zum χ-Feld-Kanon anderer Dokumente (wartet auf Thomas).

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

- `OTA-LSC-0001-2048-DE` v1.2: Punkt 4 – Zeitmarker 2048 bleibt und ist in den Metadaten als Beginn vermerkt (Inhalt bis 2096); Kuratornote zur Perspektivdifferenz am Ende von Abschnitt 13 mit Verweis auf OTA-BIO-0022-2026-DE (χ-Feld-Hypothese dort als wirksame OTA-Physik).
- Gegennote KN-10 in `OTA-BIO-0022-2026-DE` v1.2; KG-Umschlag `.kueper/outbox/20261202-ota-to-kg-chi-feld-perspektive.json` statt Widerspruchsregister.
