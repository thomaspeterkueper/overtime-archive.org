# OTA-REQ-20261218-001 – OTA-SCI-0097-2026-DE (Iterius Prime, Standortanalyse): Utopia-Eiswert korrigieren, neue Eisbefunde und Quellen ergänzen

Status: open (Punkt A umgesetzt, Punkt B wartet auf Thomas)
Datum: 2026-12-18
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-18-OTA-SCI-0097-2026-DE.md`
Zuordnung: bleibt OTA – die Realaussagen in §3–§7 sind kurze Anker für die Standortwahl. Für Utopia existiert ein KUE-Gegenstück: `DOC:KUE:KUE-SCI-0233-2026-DE` (v0.1, in `kueper.com/main`).
Voraussetzung: Punkt A sofort umsetzbar (nur [R]-Aussagen und Quellen). Punkt B: **Claude-Status: wartet auf Thomas** (Kanon: Wasserstrategie von Iterius).

## Anlass

- **Sachfehler §5:** „je nach Radarspur eine Unterkante in etwa 10–170 m Tiefe“. NASA/JPL (22.11.2016) nennt 80–170 m als **Mächtigkeit** der Ablagerung unter 1–10 m Boden, mit 50–85 % Wassereis; KUE-SCI-0233 gibt es ebenso wieder. Das Volumen von rund 14.300 km³ Wasser stimmt (JPL-Bild PIA21138).
- **§3 veraltet:** Genau in dieser Region (östliches Noctis Labyrinthus, 7,55° S, 93,23° W; rund 80 km vom Noctis-Landing-Vorschlag) beschrieben Lee et al. 2023 einen mutmaßlichen Reliktgletscher: eine Sulfatablagerung mit Gletscherformen, mindestens 6 km lang. Eis ist nicht nachgewiesen; ob darunter welches erhalten ist, ist offen. 2024 deuteten Lee & Shubham die Umgebung als stark erodierten Vulkan mit möglichem Resteis. Beides sind Tagungsbeiträge (LPSC), keine begutachteten Artikel.
- **§4 unvollständig:** Eine Studie von 2025 schätzt an drei Kandidatenstellen an der Grenze von Arcadia und nördlichem Amazonis Planitia Eis in einigen zehn Zentimetern Tiefe.
- Das Dokument nennt keine einzige Fundstelle. Die Koordinate 6,5° S / 92,45° W ist am Workshop-Abstract bestätigt (6°29′38″ S, 92°27′12″ W).

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. §5, erster Satz → „[R] SHARAD-Daten zeigen eine sehr große eisreiche Untergrundablagerung; NASA nennt etwa 14.300 km³ Wasser, eine Mächtigkeit von etwa 80–170 m und eine Bodenbedeckung von etwa 1–10 m. Stand und Quellen: `DOC:KUE:KUE-SCI-0233-2026-DE`.“
   2. §3, nach dem [R]-Absatz neuer Absatz: „[R] 2023 wurde rund 80 km südwestlich des Vorschlags, bei etwa 7,55° S, 93,2° W, eine Sulfatablagerung mit Gletscherformen beschrieben (Tagungsbeitrag). [H] Ob darunter noch Wassereis erhalten ist, ist offen; nachgewiesen ist keines.“
   3. §4, nach dem [R]-Absatz: „[R] Eine Studie von 2025 schätzt an Kandidatenstellen im Übergang von Arcadia zum nördlichen Amazonis Planitia die Eistiefe auf einige zehn Zentimeter.“
   4. Neuer Abschnitt „Quellen“ am Ende mit den unten genannten Fundstellen.
   5. Version v1.2 (Frontmatter und Kopfzeile „Version“); Revisionsvermerk „<Datum>: v1.2 – Utopia-Eiswert korrigiert, Eisbefunde 2023/2025 und Quellen ergänzt (OTA-REQ-20261218-001 A).“

B. **Claude-Status: wartet auf Thomas** – Soll der mutmaßliche Reliktgletscher in §8/§12 als weitere **Prospektionsoption** [F/H] für Alpha-7 genannt werden (neben Importreserve und hydratisierten Mineralen)? Vorschlag: „mögliches Resteis unter Sulfatablagerungen der Region (Prospektionsfrage)“. Die Engineering-Entscheidung („flaches Eis nicht garantiert“) bliebe unberührt.

## Quellen

- Lee, P. et al. (2015): Noctis Landing. First Landing Site/Exploration Zone Workshop, Abstract 1050. https://www.nasa.gov/sites/default/files/atoms/files/mars-c-abstracts_in_order_of_presentation10242015_0.pdf
- Lee, P., Shubham, S. & Schutt, J. W. (2023): A relict glacier near Mars’ equator. LPSC 54, Abstract 2998. https://www.hou.usra.edu/meetings/lpsc2023/pdf/2998.pdf
- Lee, P. & Shubham, S. (2024): Large eroded volcano complex and buried glacier ice in eastern Noctis Labyrinthus. LPSC 55, Abstract 2745; gelesen über https://www.eurekalert.org/news-releases/1037523
- NASA/JPL (2016): https://www.jpl.nasa.gov/news/mars-ice-deposit-holds-as-much-water-as-lake-superior/ und https://www.jpl.nasa.gov/images/pia21138-location-of-large-subsurface-water-ice-deposit-in-utopia-planitia-mars
- Geomorphological Evidence of Near-Surface Ice at Candidate Landing Sites in Northern Amazonis Planitia, Mars. *JGR Planets* 130(5), e2024JE008724 (2025), DOI 10.1029/2024JE008724. https://pubs.usgs.gov/publication/70266466 (Autorenliste vor Übernahme ergänzen)

## Nicht geprüft

Die Aussagen zu Arsia Mons (§6) und Candor Chaos (§7) wurden am 2026-12-18 nicht am Original nachgelesen.

## Wirkung

Nur OTA-intern; KUE-SCI-0233 enthält die Utopia-Werte bereits.

## Bearbeitungsstand

- 2026-12-23 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A (1–5) umgesetzt** in OTA-SCI-0097-2026-DE v1.2, Wortlaut wie vorgeschlagen; Autorenliste der JGR-Planets-Arbeit 2025 nach USGS-Publikationsseite ergänzt (Luzzi, Heldmann, Williams, Nodjoumi, Deutsch, Sehlke). Revisionsvermerk als eigener Abschnitt am Dokumentende, weil das Dokument keinen hatte. §1–§2, §6–§12 unverändert.
- **Punkt B** bleibt offen (wartet auf Thomas: Prospektionsoption Reliktgletscher).
