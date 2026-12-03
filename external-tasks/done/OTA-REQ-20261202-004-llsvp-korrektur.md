# OTA-REQ-20261202-004 – OTA-SCI-0043-2026-DE (LLSVPs und Kern-Mantel-Grenze): Literatur und Realteil ergänzen, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-12-02
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-02-OTA-SCI-0043-2026-DE.md`
Zuordnung: Teile nach KUE – werkneutraler Realteil sind I, II, III, IV, VI.1, VIII (ohne Seismizitätsbezug), IX Fragen 1–4 und 6. Werkbezug bleibt vollständig: 0, V, VI.2, VII (AVI/Omnizedenz [S]), IX Frage 5, X, XIII. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261202-004.md`; kein KUE-Gegenstück (KUE-SCI-0235 gehört zu OTA-SCI-0041).
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261202-004 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Punkt C am 02.12.2026 entschieden und umgesetzt.
Claude-Status: erledigt – A, B und C umgesetzt (OTA-SCI-0043 v1.3, v1.4, v1.2); KUE-Signatur `KUE-SCI-0249-2026-DE`
Erfasst die beiden Einträge zu OTA-SCI-0043-2026 aus `OTA-REQ-20261106-quellenpruefung.md` / `status/quellenpruefung-2026-11.md` (Dannberg/Cottaar 2021 „zu ungenau“; Wang & Klemperer 2026 „browser_pruefen“ – Angabe bestätigt).

## Anlass

Abgleich am 2026-12-02 (Belege im Prüfbericht) mit Crossref-Metadaten und Originalabstracts:
- Die Expression of Concern zu Wang & Klemperer (2026) ist bestätigt (Science 392(6802), 1029, DOI 10.1126/science.aej0835, 2026-06-04). Rücknahme oder Auflösung ist bis heute nicht verzeichnet.
- Lit. 10 ist eine einzige Arbeit (Dannberg, Myhill, Gassmöller & Cottaar 2021, GJI 227(2), 1028–1059).
- Bei Lit. 8 und 11 fehlen die DOIs.
- Rogers et al. (2025) sind ohne ihr Hauptergebnis zitiert (keine systematische SV-Unterdrückung unter LLVPs).
- Es fehlen der Dichte-Ausgleich nach Richards et al. (2023) und die Ursprungsalternativen Theia (Yuan et al. 2023) und subduzierte Kruste (Krymarys et al. 2025).
- Wang & Klemperer betrifft den obersten Mantel, nicht die Kern-Mantel-Grenze.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. 1.1 Tabelle, Zeile Dichte: „umstritten; Lau et al. (2017) inferieren im Mittel ca. +0,5 % über die unteren zwei Drittel, Koelemeijer et al. (2017) finden dagegen Modelle mit insgesamt geringerer Dichte besser vereinbar“ → „umstritten; Lau et al. (2017) inferieren im Mittel ca. +0,5 % über die unteren zwei Drittel, Koelemeijer et al. (2017) finden dagegen Modelle mit insgesamt geringerer Dichte besser vereinbar; Richards et al. (2023) schlagen überwiegend thermische LLVPs mit einem dichten, chemisch abweichenden Kern in den untersten 100–200 km vor“ (Marker [H/OFFEN] bleibt).
   2. 1.1 Tabelle, Zeile Volumen: „Cottaar & Lekic (2016): ca. 8,0 ± 0,9 % des Mantelvolumens im verwendeten Clustermodell“ → „Cottaar & Lekic (2016): ca. 8,0 ± 0,9 % des Mantelvolumens (9,1 ± 1,0 % der Mantelmasse) im verwendeten Clustermodell“.
   3. 1.2: „Übersichts- und Modellstudien berichten häufig **S-Wellen-Reduktionen von etwa 10–30 %**.“ → „Übersichts- und Modellstudien berichten häufig **S-Wellen-Reduktionen von etwa 10–30 %** (Dannberg et al. 2021: beobachtet bis etwa 30 %).“
   4. 1.3, nach „… während Biggin et al. paläomagnetische Datensätze und Geodynamo-Simulationen verwenden.“ neuen Absatz einfügen: „Nach Rogers et al. liegen in der Satellitenära 12–18 % der SV-Energie an der Erdoberfläche unter den LLVP-Projektionen, im Feldmodell COV-OBS.x2 29–37 % (an der CMB 33–49 %). Die afrikanische LLVP trägt an der Oberfläche etwa 2,5-mal so viel SV-Energie bei wie die pazifische, an der CMB etwa 1,3-mal. Eine systematische Unterdrückung der SV unter den LLVPs finden die Autoren nicht.“
   5. 2.3 Tabelle, letzte Zeile: „Alternative Ursprünge (thermochemische Piles, subduziertes Material, Mischszenarien) sind ausgeschlossen“ → „Alternative Ursprünge (thermochemische Piles, subduziertes Material – vgl. Krymarys et al. 2025 –, Reste des Mondbildungs-Impaktors nach Yuan et al. 2023, Mischszenarien) sind ausgeschlossen“ (Status „**nein** [OFFEN]“ bleibt).
   6. 5.3: „Wang & Klemperer (2026) stellten eine globale Karte kontinentaler Mantelbeben vor; **seit 4. Juni 2026 trägt der Science-Artikel jedoch eine Editorial Expression of Concern**.“ → „Wang & Klemperer (2026) stellten eine globale Karte kontinentaler Mantelbeben vor (459 Ereignisse seit 1990 unterhalb der Moho, also im obersten Mantel, nicht an der Kern-Mantel-Grenze); **seit 4. Juni 2026 trägt der Science-Artikel jedoch eine Editorial Expression of Concern** (Stand 2026-12-02 weder zurückgezogen noch aufgelöst).“ Der folgende Satz bleibt.
   7. IX Frage 4: „**Moderne SV vs. Paläodynamo:** Wie hängen Rogers-artige regionale SV-Muster mit den von Biggin modellierten langfristigen Randbedingungen zusammen?“ → „**Moderne SV vs. Paläodynamo:** Wie hängen Rogers-artige regionale SV-Muster mit den von Biggin modellierten langfristigen Randbedingungen zusammen – zumal Rogers et al. keine systematische SV-Unterdrückung unter den LLVPs finden, während in Biggins stark heterogenen Simulationen die Niedrigwärmeflussbereiche Fluss und Feld im flachen äußeren Kern unterdrücken?“
   8. LITERATUR:
      - Nr. 8 ergänzen: „… Nature Communications 8, 15241.“ → „… Nature Communications 8, 15241. DOI: 10.1038/ncomms15241.“
      - Nr. 10 ersetzen: „**Dannberg et al. / Cottaar et al. (2021), GJI 227.** ULVZ-Modell- und Übersichtsrahmen mit typischen S-Wellenreduktionen im Bereich von Zehnerprozenten.“ → „**Dannberg, J., Myhill, R., Gassmöller, R. & Cottaar, S. (2021).** *The morphology, evolution and seismic visibility of partial melt at the core–mantle boundary: implications for ULVZs.* Geophysical Journal International 227(2), 1028–1059. DOI: 10.1093/gji/ggab242.  \n   Nutzung: ULVZ-Modellrahmen; beobachtete S-Wellen-Reduktionen bis etwa 30 %.“
      - Nr. 11 ergänzen: „… Nature Communications 6, 7865.“ → „… Nature Communications 6, 7865. DOI: 10.1038/ncomms8865.“
      - Nr. 12, Quellenstatus: „Seit 2026-06-04 mit *Editorial Expression of Concern* (DOI: 10.1126/science.aej0835).“ → „Seit 2026-06-04 mit *Editorial Expression of Concern* (Thorp, H. H., Science 392(6802), 1029; DOI: 10.1126/science.aej0835); Stand 2026-12-02 keine Rücknahme oder Auflösung verzeichnet. Betrifft Beben im obersten kontinentalen Mantel, nicht die CMB.“
      - Unter „Struktur-, Dichte- und ULVZ-Anker“ anfügen:
        - „14. **Richards, F. D., Hoggard, M. J., Ghelichkhan, S., Koelemeijer, P. & Lau, H. C. P. (2023).** *Geodynamic, geodetic, and seismic constraints favour deflated and dense-cored LLVPs.* Earth and Planetary Science Letters 602, 117964. DOI: 10.1016/j.epsl.2022.117964.“
        - „15. **Yuan, Q. et al. (2023).** *Moon-forming impactor as a source of Earth's basal mantle anomalies.* Nature 623, 95–99. DOI: 10.1038/s41586-023-06589-1.“
        - „16. **Krymarys, E., Murakami, M., Saha, P. & Liebske, C. (2025).** *The presence of ancient subducted oceanic crust contributes to seismic anomalies in Large Low Shear Velocity Provinces.* Communications Earth & Environment 6, 713. DOI: 10.1038/s43247-025-02700-8.“
   9. Metadaten:
      - `relatedDocuments` (OTA-SCI-0026-2026-DE → OTA-SCI-0026-2048-DE, OTA-SCI-0036-2026-DE ergänzt) und `review`-Block wurden bei der Begutachtung am 2026-12-02 bereits direkt korrigiert.
      - Versionssprung v1.2 (Frontmatter und Kopf: „**Version:** 1.2 · Quellenaudit 2026-09-19, Ergänzung 2026-xx-xx“).
      - XII. REVISIONSVERLAUF neue Zeile: „| v1.2 | 2026-xx-xx | Literatur präzisiert (Dannberg et al. 2021, DOIs Koelemeijer/Tarduno, Expression of Concern zu Wang & Klemperer mit Fundstelle), Rogers-Ergebnis, Dichte-Ausgleich (Richards 2023) und Ursprungsalternativen (Yuan 2023, Krymarys 2025) ergänzt (OTA-REQ-20261202-004 A). |“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):**
   - I, II, III, IV und VI.1 durch einen Abschnitt „I. REALGRUNDLAGE (KURZ)“ ersetzen: „Im untersten Mantel liegen unter Afrika und dem Pazifik zwei großräumige Gebiete verringerter Scherwellengeschwindigkeit, die LLSVPs/LLVPs \[R\]; kleinräumigere Ultra-Low Velocity Zones (ULVZs) direkt über der Kern-Mantel-Grenze sind davon zu unterscheiden \[R\]. Dichte, Zusammensetzung und Ursprung – darunter ein früher basaler Magmaozean (Boukaré et al. 2025) und dessen durch Kern-Exsolution kontaminierte Variante BECMO (Deng et al. 2025) – sind offen \[H\]. Paläomagnetische Daten und Geodynamo-Simulationen sprechen dafür, dass laterale Wärmeflussunterschiede an der Kern-Mantel-Grenze das Erdmagnetfeld mindestens über einige hundert Millionen Jahre geprägt haben (Biggin et al. 2026) \[H\]; die moderne regionale säkulare Variation unter den LLVPs untersuchen Rogers et al. (2025) gesondert \[R\]. Die afrikanische Tiefmantelstruktur gilt als möglicher Einfluss auf die Südatlantische Anomalie (Tarduno et al. 2015) \[H\]. Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN`.“
   - VIII auf die Zeilen „Sekunden–Minuten“ und „Jahre–Jahrzehnte“ kürzen und darunter setzen: „Die übrigen Zeitskalen (Paläodynamo, LLSVP-Evolution, BMO/BECMO) → `DOC:KUE:KUE-SCI-NNNN`.“
   - IX: Fragen 1–4 und 6 durch „Offene Fragen zu Ursprung, Dichte, Geodynamo und SAA → `DOC:KUE:KUE-SCI-NNNN`.“ ersetzen; Frage 5 bleibt wörtlich.
   - VI.2, 5.1–5.3, VII, X, XIII und 0 bleiben wörtlich. In VI.2 und VII bleiben Verweise auf „Biggin et al.“ stehen.
   - LITERATUR auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ plus Nr. 2 (Biggin), 5 (Dumont), 11 (Tarduno), 12 (Wang & Klemperer) und 13 (OTA-SCI-0042) kürzen.
   - `epistemicStatus` bleibt R, H, S, OFFEN.
   - Versionssprung v1.3, Revisionsvermerk „| v1.3 | <Datum> | Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261202-004 B). |“. Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: entschieden (Thomas, 02.12.2026), umgesetzt in v1.2:**
   1. Wang & Klemperer (2026) betrifft Beben im obersten kontinentalen Mantel und trägt eine offene Expression of Concern. Soll die Arbeit in 5.3 und in der Literatur überhaupt bleiben (Vorschlag: streichen oder nur als Methodenbeispiel für Katalogarbeit behalten)?
   2. 5.3 „Stand **2026-08-30** …“: Recherchestand auf das Datum einer neuen Suche setzen? Am 2026-12-02 wurde bei begrenzter Suche weiterhin kein globaler Test gefunden.
   3. X.1 Zeile 3 „**OTA-SCI-0026**“ eindeutig machen: „**OTA-SCI-0026-2048-DE**“ (Kuratorregister).
   4. `relatedDocuments` „OTA-SCI-0082-2026-DE“ (Himmel von 2700 BCE) hat keinen erkennbaren Bezug. Stand schon in v1.0 (Februar), das Dokument entstand erst im Juli – streichen oder ersetzen?

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261202-004 (neues KUE-Dokument zu LLSVPs und Kern-Mantel-Grenze).
- `kueper-ecosystem`: `status/quellenpruefung-2026-11-offen.json` – Punkt Wang & Klemperer (browser_pruefen) erledigt; Angabe korrekt, Fundstelle der EoC ergänzt. `status/ota-kue-zuordnung.md`: Zeile OTA-SCI-0043-2026 aktualisiert.
- `OTA-SCI-0041-2026-DE` / `KUE-SCI-0235-2026-DE` und `KUE-SCI-0200-2026-DE`: nur Querverweis, kein Überlapp.
- Andere Repositories: keine direkte Wirkung erkannt.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – Punkt C in OTA-SCI-0043-2026-DE v1.2 umgesetzt: Wang & Klemperer in 5.3 nur als Methodenbeispiel für Katalogarbeit (oberster Mantel, nicht CMB), Literatur-Eintrag bleibt (C.1); Recherchestand 5.3 auf 2026-12-02 (C.2); X.1 „OTA-SCI-0026-2048-DE“ (C.3); OTA-SCI-0082-2026-DE aus `relatedDocuments` entfernt, kein Bezug im Text (C.4). Offen: Punkte A (Literatur und Realteil; dann v1.3) und B (KUE-Auslagerung nach Merge von EXT-OTA-KUE-20261202-004) – kein Thomas-Punkt, normale Bearbeitung.

Teilweise erledigt: 2026-12-03 (Claude, Ökosystem-Kreislauf) – Punkt A in OTA-SCI-0043-2026-DE v1.3 umgesetzt (A.1–A.9: Dichte-Zeile mit Richards 2023, Volumen/Masse, Dannberg-Wert, Rogers-Absatz in 1.3, Ursprungsalternativen in 2.3, Wang & Klemperer in 5.3 mit dem Wortlaut aus C zusammengeführt, IX Frage 4, LITERATUR 8/10/11/12 und neu 14–16, Kopf und Revisionsverlauf). Offen: Punkt B (dann v1.4).

## Erledigt

Status: done
Erledigt: 2026-12-04 – Ökosystem-Kreislauf (Claude), Branch `claude/OTA-REQ-20261202-004-B`.

## Umgesetzt

- Punkt B in OTA-SCI-0043-2026-DE v1.4 (`NNNN` = `0249`, `KUE-SCI-0249-2026-DE` seit 2026-12-04 in `kueper.com/main`, EXT-OTA-KUE-20261202-004 erledigt):
  - I–IV durch „I. REALGRUNDLAGE (KURZ)“ im Wortlaut von B ersetzt; 6.1 auf einen Verweis gekürzt (Überschrift bleibt für die Nummerierung von 6.2).
  - VIII auf „Sekunden–Minuten“ und „Jahre–Jahrzehnte“ gekürzt, Verweis für die übrigen Zeitskalen.
  - IX: Fragen 1–4 und 6 durch Verweis ersetzt, Frage 5 wörtlich.
  - LITERATUR auf „Realgrundlage“ plus Nr. 2, 5, 11, 12 und 13 gekürzt.
  - `epistemicStatus` unverändert; Kopf, Frontmatter-Version, `review.reason` und Revisionsverlauf (v1.4).
- Prüfungen: `tools/validate_ota_metadata.py` (nur bekannte Warnungen anderer Dokumente), `npm run verify` mit Linkprüfung grün.

