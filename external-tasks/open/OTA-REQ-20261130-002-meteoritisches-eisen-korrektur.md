# OTA-REQ-20261130-002 – OTA-SCI-0059-2026-DE (Meteoritisches Eisen): Sachfehler im Realteil korrigieren, Quellen vervollständigen, danach Realteil auf Verweis nach KUE kürzen

Status: open
Datum: 2026-11-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-30-OTA-SCI-0059-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden. Abschnitte I–III entsprechen weitgehend `DOC:KUE:KUE-SCI-0059-2026-DE` (v1.0, Kanonisch, gleicher Titel). 4.2/4.3 (radiogene Wärme, Monazit/Thorit) liegen in `DOC:KUE:KUE-SCI-0174-2026-DE`, die Erzmineralogie des Sauerlands in `DOC:KUE:KUE-SCI-0226-2026-DE` §V. 4.1 (kurzlebige Radionuklide) kommt per `kueper.com/external-tasks/open/KUE-REQ-20261029-sci-0059-meteoritisches-eisen.md` (Ergänzung 2026-11-30) neu nach KUE-SCI-0059. Die Inventur führte das Dokument in Gruppe B; faktisch ist es K. Werkbezug (KN-1.2, KN-2.3, KN-3.3, KN-4.3, KN-5.1, §V Hexenteich, die [S→F]/[F]-Zeilen in §VI, Serie „Die Kette vom Hexenteich“) bleibt in OTA.
Voraussetzung: Punkt A ist sofort umsetzbar (nur [R]-Realteil und Quellen). Punkt B erst, wenn `KUE-SCI-0059-2026-DE` in v1.1 mit den Änderungen aus `KUE-REQ-20261029-001` und `KUE-REQ-20261029-001 (Ergänzung 2026-11-30)` in `kueper.com/main` gemergt ist. B.III und C entschieden (Thomas-Entscheidung 02.12.2026) und in v1.1.1 umgesetzt; B.III entfällt (Abschnitt III bleibt als [F]-Setzung). **Claude-Status: wartet auf Thomas** nur noch für KN-5.1 (Begründung der Hexenteich-Setzung). Fiktion [F], Spekulation [S→F] und die kuratorischen Notizen bleiben wörtlich.
Teilweise erledigt: 2026-12-02 – Punkt A (1–11) umgesetzt in OTA-SCI-0059 v1.1 (Ökosystem-Kreislauf, Claude, Branch `claude/OTA-REQ-20261130-002-A`). Offen: B (wartet auf KUE-SCI-0059 v1.1 in `kueper.com/main`), B.III und C (warten auf Thomas).
Teilweise erledigt: 2026-12-04 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – Punkt B (B.1, B.2, B.4–B.7; B.3 entfällt nach C.1) umgesetzt in OTA-SCI-0059 v1.2; Voraussetzung KUE-SCI-0059 v1.1 in `kueper.com/main` erfüllt. Offen bleibt nur KN-5.1 / Begründung der Hexenteich-Setzung (wartet auf Thomas).
Erfasst die zwei offenen Einträge zu OTA-SCI-0059 aus `kueper-ecosystem/status/quellenpruefung-2026-11-offen.json` (WNA NORM, GK Menden; beide „ungeprüft“), auf die `OTA-REQ-20261106-quellenpruefung.md` verweist.

## Anlass

Abgleich am 2026-11-30 (Belege im Prüfbericht):

- Der Anteil radiogener Wärme am Wärmefluss der Erde ist gemessen, aber unsicher. KamLAND (Gando et al. 2011, *Nature Geoscience* 4, 647–651) kommt auf etwa die Hälfte von rund 44 TW, Borexino (Agostini et al. 2020, *Phys. Rev. D* 101, 012009) auf 38,2 (+13,6/−12,7) TW. „~80 %“ ist nur der obere Rand.
- Das Widmanstätten-Gefüge entsteht im festen Metall, wenn sich Kamacit aus Taenit entmischt, nicht aus einer Schmelze. Mikroskopische Widmanstätten-Strukturen kommen auch in Stählen vor. Die Abkühlraten sind je nach Gruppe breiter als 1–100 °C/Myr (siehe KUE-REQ-20261029-001 Pkt. 2).
- Ugarit-Axt: Jambon (2017, *J. Archaeol. Sci.*, DOI 10.1016/j.jas.2017.09.008) weist die Herkunft über Ni/Co nach, nicht über Fe₃O₄. Mörigen: Nachweis über die Zusammensetzung, 900–800 v. Chr. (Hofmann et al. 2023). Am Tutanchamun-Dolch ist ein Widmanstätten-Muster belegt (Matsui et al. 2022).
- ²⁶Mg-Überschüsse sind in Ca-Al-reichen Einschlüssen und Chondren belegt, nicht in Eisenmeteoriten. ⁶⁰Fe ist in Eisenmeteoriten nur indirekt erschlossen (Cook et al. 2021, *ApJ* 917, 59).
- Remanenzträger in meteoritischem Metall sind vor allem Tetrataenit-Inseln der „cloudy zone“ (Einsle et al. 2018, *PNAS* 115, E11436; Bryson et al. 2015, *Nature* 517, 472). Magnetit sitzt vor allem in der Schmelzkruste (Buchwald & Clarke 1989, *Am. Mineral.* 74, 656).
- Die Sauerländer Eisenerze vom Lahn-Dill-Typ sind überwiegend Hämatit (Schmitt et al. 2024, *Mineralium Deposita* 59, 1777–1801). Für Monazit als Begleitmineral fand sich kein Beleg.
- Quellenprüfung: Die WNA-Seite ist am 29.04.2024 aktualisiert und nennt für Monazit 5–12 % Thorium. Blatt Menden ist die GK 1:25 000 Blatt 4512, Erläuterungen, 2. Aufl., Krefeld 1980.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. §1.2, Einleitungssatz: „weit vor der Entdeckung der Verhuttung (~1200 v. Chr.)“ → „lange vor der Ausbreitung der Eisenverhüttung zu Beginn der Eisenzeit (in Anatolien um 1200 v. Chr.)“.
   2. §1.2, Tabelle: Zeile Ugarit „| Bronzezeitliche Axte, Ugarit | ~1400 v. Chr. | Fe3O4-Einschlusse, Ni-Anomalie |“ → „| Axt, Ugarit (Syrien) | ~1400 v. Chr. | Ni- und Co-Gehalt (pXRF; Jambon 2017) |“. Zeile Mörigen „| Pfeilspitzen, Moerigen (Schweiz) | ~900 v. Chr. | Widmanstaetten-Nachweis |“ → „| Pfeilspitze, Mörigen (Schweiz) | ~900–800 v. Chr. | Zusammensetzung (Ni, Ge; Gruppe IAB) (Hofmann et al. 2023) |“.
   3. §2.1, zweiter Satz: „Es entsteht durch extrem langsame Abkuhlung (1–100 Grad C pro Million Jahre) im Asteroiden-Mutterkörper: Die Eisen-Nickel-Schmelze entmischt sich in zwei Phasen, die in charakteristischen Lamellen kristallisieren.“ → „Es entsteht im bereits festen Metall durch sehr langsame Abkühlung im Asteroiden-Mutterkörper (je nach Gruppe etwa 10 bis mehrere 1000 °C pro Million Jahre): Aus der nickelreichen Phase Taenit entmischt sich nickelarmer Kamacit in charakteristischen Lamellen.“
   4. §2.2, letzter Satz: „Kein irdischer Herstellungsprozess erzeugt dieses Gefuge.“ → „Mikroskopische Widmanstätten-Strukturen kennt man auch aus Stählen und anderen Legierungen; diagnostisch ist das makroskopische Lamellenmuster oktaedritischer Eisenmeteorite.“
   5. §3.2, erster Satz: „Kamacit ist das ferromagnetischste naturlich vorkommende Mineral:“ → „Kamacit zählt zu den magnetisch stärksten natürlich vorkommenden Fe-Ni-Phasen:“ (wie in KUE-SCI-0059 §3.2).
   6. §4.1, letzter Absatz: „Beide Isotope sind in heutigen Eisenmeteoriten vollstandig zerfallen. Ihre einstige Prasenz ist nachweisbar durch Tochterisotope (26Mg aus 26Al-Zerfall; 60Ni aus 60Fe-Zerfall) in anomalen Haufigkeiten.“ → „Beide Isotope sind heute vollständig zerfallen. Ihre einstige Präsenz zeigen Tochterisotope: ²⁶Mg-Überschüsse vor allem in Ca-Al-reichen Einschlüssen und Chondren, ⁶⁰Ni-Anomalien, aus denen für Eisenmeteorite die anfängliche ⁶⁰Fe-Menge nur modellabhängig erschlossen wird (Cook et al. 2021). Hf-W-Daten zeigen, dass die Mutterkörper magmatischer Eisenmeteorite sehr früh akkretierten und ihre Kerne innerhalb etwa einer Million Jahre bildeten (Kruijer et al. 2014).“
   7. §4.2, letzter Absatz, erster Satz: „Diese drei Isotope sind fur ~80 % der Erdinnenwärme verantwortlich.“ → „Zusammen mit Uran-235 liefern diese Isotope nach Geoneutrino-Messungen etwa die Hälfte (KamLAND 2011) bis vier Fünftel (Borexino 2020, große Unsicherheit) des heutigen Wärmeflusses der Erde.“
   8. §4.3, Tabelle Monazit, Spalte Th-Gehalt: „4–12 % ThO2“ → „etwa 5–12 % Th (WNA 2024)“.
   9. §5.1, erster Satz: „Das Sauerland gehort zur Rheinischen Schiefermasse“ → „Das Sauerland gehört zum Rheinischen Schiefergebirge“ (Fachbegriff). Der übrige Inhalt von §5.1 ist Teil von C.
   10. Literatur:
       - „Goldstein, J.I. et al. (2009)“ → „Goldstein, J.I., Scott, E.R.D. & Chabot, N.L. (2009)“.
       - „World Nuclear Association (2023). Naturally Occurring Radioactive Material (NORM).“ → „World Nuclear Association: Naturally-Occurring Radioactive Materials (NORM). Information Library, aktualisiert 29.04.2024. https://world-nuclear.org/information-library/safety-and-security/radiation-and-health/naturally-occurring-radioactive-materials-norm“
       - „Geologische Karte NRW, Blatt Menden/Sauerland (Geologischer Dienst NRW).“ → „Geologisches Landesamt Nordrhein-Westfalen (Hrsg.): Geologische Karte von Nordrhein-Westfalen 1:25 000, Blatt 4512 Menden, Erläuterungen, 2. Aufl., Krefeld 1980 (Prüfstand: DNB-Katalogeintrag).“
       - Neu: „Gando, A. et al. (KamLAND Collaboration) (2011). Partial radiogenic heat model for Earth revealed by geoneutrino measurements. *Nature Geoscience* 4, 647–651. DOI 10.1038/ngeo1205.“ · „Agostini, M. et al. (Borexino Collaboration) (2020). Comprehensive geoneutrino analysis with Borexino. *Phys. Rev. D* 101, 012009.“ · „Jambon, A. (2017). Bronze Age iron: Meteoritic or not? A chemical strategy. *Journal of Archaeological Science* 88, 47–53. DOI 10.1016/j.jas.2017.09.008.“ (Band/Seiten vor Übernahme am DOI prüfen) · „Hofmann, B.A. et al. (2023). *Journal of Archaeological Science* 157, 105827.“ · „Kruijer, T.S. et al. (2014). Protracted core formation and rapid accretion of protoplanets. *Science* 344, 1150–1154.“
   11. Umlaute: Der Text ersetzt durchgehend ä/ö/ü durch a/o/u oder ae („Agypten“, „Gefuge“, „Atzung“). Die Korrektur gilt nur in den [R]-Abschnitten und der Literatur, die kuratorischen Notizen bleiben unberührt. Die Einzelstellen außerhalb von A.1–A.10 stehen in der Liste der Direktkorrekturen des Prüfberichts.

   Versionssprung v1.0 → v1.1 (Frontmatter, Kopftabelle, Endzeile), Revisionsvermerk am Ende: „<Datum> | v1.1: Realteil korrigiert (Widmanstätten-Entstehung, Fundtabelle Ugarit/Mörigen, ²⁶Al/⁶⁰Fe-Nachweis, Anteil radiogener Erdwärme, Monazit-Th-Gehalt), Quellen vervollständigt (OTA-REQ-20261130-002 A).“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):** Die Abschnittsnummern I–VI bleiben, weil `OTA-TEC-0035-2026-DE` auf „OTA-SCI-0059, Abschn. III“ verweist. Die kuratorischen Notizen bleiben wörtlich an ihrer Stelle.
   1. **Abschnitt I:** Die Überschrift bleibt. 1.1 und 1.2 (mit Tabelle) ersetzen durch:
      > Eisenmeteorite sind Bruchstücke der Metallkerne früh aufgeschmolzener Asteroiden. Sie bestehen aus einer Eisen-Nickel-Legierung mit charakteristischen Spurenelementen; vor allem Nickel und Kobalt unterscheiden sie von verhüttetem Eisen. `[R]` Vor der Ausbreitung der Eisenverhüttung zu Beginn der Eisenzeit (in Anatolien um 1200 v. Chr.) war meteoritisches Eisen der wichtigste Eisenwerkstoff. Belegt sind unter anderem Perlen aus Gerzeh in Ägypten (um 3200 v. Chr.) und der Dolch aus dem Grab Tutanchamuns (um 1350 v. Chr.). `[R]` Funde, Datierungen und Nachweismethoden: `DOC:KUE:KUE-SCI-0059-2026-DE`.

      [KN-1.2] folgt unverändert.
   2. **Abschnitt II:** Die Überschrift bleibt. 2.1–2.3 ersetzen durch:
      > Beim sehr langsamen Abkühlen im Mutterkörper entmischt sich das feste Metall in nickelarmen Kamacit und nickelreichen Taenit. In oktaedritischen Eisenmeteoriten entsteht so das makroskopische Widmanstätten-Gefüge, das nach Schliff und Ätzung sichtbar wird und als sicheres Kennzeichen meteoritischer Herkunft gilt. `[R]` Phasen, Abkühlraten und chemische Klassifikation: `DOC:KUE:KUE-SCI-0059-2026-DE`.

      [KN-2.3] folgt unverändert.
   3. **Abschnitt III – Claude-Status: entschieden, entfällt (C.1: Abschnitt III bleibt wörtlich als [F] mit Kuratornote, v1.1.1):** Die Überschrift bleibt vorerst. Folgt Thomas Variante C.1(a), werden 3.1–3.3 ersetzt durch:
      > Kamacit ist stark ferromagnetisch; seine Sättigungsmagnetisierung entspricht etwa der von reinem Eisen (rund 1,7 MA/m, Magnetit rund 0,48 MA/m). `[R]` Langzeitstabile Remanenz, mit der Paläomagnetiker frühe Magnetfelder von Asteroidenkernen rekonstruieren, tragen vor allem nanoskalige Tetrataenit-Inseln der „cloudy zone“. Magnetit tritt in Eisenmeteoriten vor allem in der Schmelzkruste und in Verwitterungsprodukten auf. `[R]` Einzelheiten: `DOC:KUE:KUE-SCI-0059-2026-DE`.

      [KN-3.3] folgt unverändert.
   4. **Abschnitt IV:** Die Überschrift bleibt. 4.1 (Tabelle und Absatz) ersetzen durch:
      > Die kurzlebigen Radionuklide Aluminium-26 (Halbwertszeit rund 0,72 Mio. Jahre) und in geringerem Maß Eisen-60 (rund 2,6 Mio. Jahre) heizten die frühesten Asteroiden auf und ermöglichten ihr Aufschmelzen und die Bildung metallischer Kerne. Heute sind beide vollständig zerfallen. `[R]` Einzelheiten: `DOC:KUE:KUE-SCI-0059-2026-DE`.

      4.2 (Tabelle und Absatz) und die Tabelle in 4.3 ersetzen durch:
      > Langfristig liefern Uran, Thorium-232 und Kalium-40 radiogene Wärme; nach Geoneutrino-Messungen stammt etwa die Hälfte bis vier Fünftel des heutigen Wärmeflusses der Erde aus diesem Zerfall. `[R]` Wichtigste natürliche Thoriumträger sind Monazit und Thorit. `[R]` Wärmeleistungen und Trägerminerale: `DOC:KUE:KUE-SCI-0174-2026-DE`.

      [KN-4.3] folgt unverändert.
   5. **Abschnitt V:** Die Kürzung hängt von C.2 ab. Unabhängig davon am Ende von 5.1 ergänzen: „Erzmineralogie der devonischen Eisenerze: `DOC:KUE:KUE-SCI-0226-2026-DE` §V.“ [KN-5.1] bleibt unverändert.
   6. **Abschnitt VI, Literatur:** Die Tabelle bleibt, abgesehen von den Zeilen unter C. Die Literatur auf „Realgrundlage: `DOC:KUE:KUE-SCI-0059-2026-DE`, `DOC:KUE:KUE-SCI-0174-2026-DE`, `DOC:KUE:KUE-SCI-0226-2026-DE`“ kürzen; die GK Blatt 4512 Menden (Werkbezug Sauerland) bleibt in der Fassung aus A.10.
   7. Frontmatter: `relatedDocuments` nur dann um die drei KUE-Signaturen ergänzen, wenn das Schema KUE-Ziele zulässt; sonst stehen die Verweise nur im Text. Versionssprung v1.2, Revisionsvermerk: „<Datum> | v1.2: Realteil nach DOC:KUE:KUE-SCI-0059-2026-DE, DOC:KUE:KUE-SCI-0174-2026-DE und DOC:KUE:KUE-SCI-0226-2026-DE ausgelagert (OTA-REQ-20261130-002 B).“ Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: entschieden und umgesetzt (Thomas-Entscheidung 02.12.2026, v1.1.1); wartet auf Thomas nur noch: KN-5.1 / Begründung der Hexenteich-Setzung (C.2 letzter Satz)**
   1. **Magnetit als Träger der Kette:** §3.1 nennt als Bildungsweg (b) die „radiogene Aufschmelzung“; dafür gibt es keinen Beleg. Magnetit ist in meteoritischem Metall kein typischer Remanenzträger, sondern sitzt in Schmelzkruste und Verwitterungsprodukten. `OTA-TEC-0035` (Hysterese-Speicher „Fe₃O₄/Magnetit in Bronze- und Eisengliedern“, Verweis auf Abschn. III), `OTA-SCI-0119` und `OTA-TEC-0123` („Dreier-Cluster“ mit dem gemeinsamen Grundstoff Fe₃O₄) stützen sich darauf. Varianten: (a) Realteil korrigieren wie in B.3 und die Überschrift ändern in „III. MAGNETISCHE EIGENSCHAFTEN METEORITISCHEN EISENS“. Die Setzung, dass das Artefakt Magnetit trägt (etwa aus Schmelzkruste oder Korrosion), wird dann in OTA-TEC-0035 als [F] ausgewiesen. (b) Abschnitt III bleibt und wird als [S] gekennzeichnet. Zeile VI „Magnetit-Mikrodomanen entstehen in meteoritischem Eisen | [R]“ entsprechend anpassen.
   2. **Sauerland (§5.1, §4.3, Tabelle VI):** Drei Punkte. „Monazit tritt als Begleitmineral in den Eisenerzformationen auf“ ist unbelegt; die Lahn-Dill-Erze sind überwiegend Hämatit mit wenig Magnetit. „Unterirdisches Wasser in Karst- und Höhlensystemen moduliert die Feldlinienführung“ ist physikalisch nicht haltbar, weil Wasser nur schwach diamagnetisch ist. „Ferromagnetische Gesteinsmassen“ trifft auf hämatitdominierte Erze nur eingeschränkt zu. Vorschlag: Die Aussagen und die Tabellenzeilen „Monazit als Begleitmineral in Sauerland-Eisenerzen“ und „Lokale Magnetfeldanomalien im Sauerland“ werden [S] bzw. „nicht belegt“; regional messbare Anomalien nur mit Quelle (aeromagnetische Karte des GD NRW) als [R]. KN-5.1 stützt sich darauf; ob die Setzung (Hexenteich als Ort erhöhter Feldvariation) anders begründet wird, entscheidet Thomas.
   3. **Thorium im Artefakt (KN-4.3, OTA-TEC-0035):** Uran und Thorium sind lithophil. Im Metall von Eisenmeteoriten kommen sie praktisch nicht vor, nur in Silikat- und Phosphateinschlüssen. Diese Aussage beruht auf Fachwissen, ein Primärbeleg kommt per KUE-REQ-20261029-001 (Ergänzung 2026-11-30). Die Wärmequelle der Kette ist ausdrücklich [F]; ob ein Hinweis auf diese reale Grenze in OTA-TEC-0035 aufgenommen wird, entscheidet Thomas.
   4. **Kopftabelle und Marker:** „Status: Kanonisch“ und „kueper.com-Status: Publikationsfaehig (Abschnitte I–IV)“ widersprechen dem Frontmatter `status: AKTIV` und dem bestehenden KUE-SCI-0059. Vorschlag: „Status: Aktiv“; die Zeile „kueper.com-Status“ ersetzen durch „Realgrundlage: DOC:KUE:KUE-SCI-0059-2026-DE“. Frontmatter `epistemicStatus` `["R","T","S"]`; der Text enthält [F]-Zeilen, Vorschlag `["R","T","S","F"]`.

## Nicht Teil dieses Requests

Die kuratorischen Notizen, die [S→F]/[F]-Zeilen in §VI, die Werkzuordnung und Arbeitsbezeichnung (OTA-SCI-HSS-A) bleiben wörtlich. Andere OTA-Dokumente mit Verweis auf OTA-SCI-0059 (OTA-TEC-0035, -0123, OTA-SCI-0117/-0118/-0119, OTA-FND-0024/-0025, OTA-BIO-0027/-0028, OTA-NAR-0005) werden nicht angefasst.

## Wirkung

- `kueper.com`: KUE-REQ-20261029-001 (Ergänzung 2026-11-30) ergänzt den offenen `KUE-REQ-20261029-001` (KUE-SCI-0059 v1.1) und KUE-SCI-0174.
- `OTA-TEC-0035-2026-DE`, `OTA-SCI-0119-2026-DE`, `OTA-TEC-0123-2026-DE`: Bei ihrer Begutachtung die Magnetit-Annahme (C.1) prüfen. Bei OTA-FND-0024 2.1 („meteoritisches Eisen“ als Kettenmaterial) besteht ein Zusammenhang mit `OTA-REQ-20261106-kette-hexenteich-romankanon.md` Pkt. 12.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0059 ergänzen; die Inventurgruppe B ist hier faktisch K.

## Umgesetzt

2026-12-02, Claude (Ökosystem-Kreislauf):

- **Punkt A** vollständig: OTA-SCI-0059 v1.1 (Frontmatter, Kopftabelle, Endzeile), A1–A10 im vorgeschlagenen Wortlaut, Revisionsverlauf neu angelegt.
- A11: Umlaute in I–V (ohne KN-Notizen), Tabelle VI und Literatur repariert; kuratorische Notizen, Kopfblock und Untertitel unverändert. Eine eigene Liste der Einzelstellen enthält der Prüfbericht nicht (die vier Tippfehler dort waren schon am 2026-11-30 direkt korrigiert).
- Abweichungen: Jambon 2017 mit Zusatz „Band/Seiten am DOI noch zu prüfen“, weil der DOI aus diesem Lauf nicht abrufbar war. Cook et al. 2021 (*ApJ* 917, 59) als Literatureintrag ergänzt, weil A6 die Arbeit im Text zitiert; Titel nicht geprüft.
- §5.1 nur im ersten Satzteil geändert (A9); Karstwasser- und Monazit-Aussage bleiben für C.
- Prüfungen: `tools/validate_ota_metadata.py`, Metadaten- und Kodierungs-Checks, `npm run verify` grün.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – C umgesetzt in OTA-SCI-0059 v1.1.1 nach Regel 1: C.1 Abschnitt III wörtlich belassen (Weltlogik der Kette, OTA-TEC-0035 verweist darauf), als [F] gekennzeichnet mit Kuratornote (Magnetit in Schmelzkruste/Verwitterung, Remanenz in Tetrataenit), Tabelle VI angepasst; damit entfällt B.3. C.2 §5.1/§4.3/Tabelle VI: Monazit und Magnetfeldanomalien [S], Karstwasser [F], Kuratornote zum realen Stand. C.3 Kuratornote zu U/Th im Meteoriteneisen bei KN-4.3 (OTA-TEC-0035 bei seiner Begutachtung entsprechend). C.4 Status „Aktiv“, Realgrundlage-Zeile, `epistemicStatus` mit F. Offen: B (ohne B.3) nach Merge von KUE-SCI-0059 v1.1 (KUE-REQ-20261029 noch offen); KN-5.1 behauptet weiter reale Konsistenz des Hexenteichs (ferromagnetisches Gestein, Karstwasser) – ob die Setzung anders begründet wird (wartet auf Thomas).

2026-12-04, Claude (Begutachtung, ECO-ARC-0038 §3b), Branch `claude/review-2026-12-04`:

- **Punkt B** in OTA-SCI-0059 v1.2: I (1.1/1.2 mit Tabelle), II (2.1–2.3), IV (4.1 Tabelle/Absatz, 4.2 Tabelle/Absatz, Tabelle 4.3) durch die wörtlich vorgeschlagene Grundinformation ersetzt; Unterüberschriften 4.1/4.2 behalten, 4.3 entfällt mit ihrer Tabelle. §5.1 um den Verweis auf KUE-SCI-0226 §V ergänzt. Literatur auf die drei KUE-Verweise plus GK Blatt 4512 Menden gekürzt. `relatedDocuments` um die drei `DOC:KUE:`-Ziele ergänzt (Schema erlaubt Strings, wie OTA-SCI-0008). Kopf- und Endzeile auf v1.2, Revisionsvermerk.
- Unverändert: Abschnitt III, alle KN-Notizen, Kuratornoten, Tabelle VI, Werkbezug.
- `npm run verify` grün.
