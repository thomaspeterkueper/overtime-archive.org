# OTA-REQ-20261201-001 – OTA-SCI-0008-2096-DE (Gender, Voice and Longevity): Realanker und Quellen korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-12-01
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-01-OTA-SCI-0008-2096-DE.md`
Zuordnung: Teile nach KUE – werkneutraler Realteil sind 1.1 (Lebenserwartung nach Geschlecht), 1.2 (etablierte Erklärungen) und 2.1 (Studien zu Singen und Gesundheit). Setzung bleibt vollständig: Bellmann-Studie 2096/2098 als Rahmen, Singen-Hypothese, 12-Hz-/Baumeister-Bezüge (Abstract „Sekundäre Beobachtung“, KN-01–03, IV), Resonanzkuppeln (V), 6.2, Revisionsverlauf 2096/2098. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261201-001.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261201-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Punkt C von Thomas am 02.12.2026 entschieden (umgesetzt).
Claude-Status: Punkte A, B und C umgesetzt (OTA-SCI-0008 v1.2, v1.3 bzw. v1.1)
Erfasst die fünf Einträge zu OTA-SCI-0008 aus `OTA-REQ-20261106-quellenpruefung.md` / `status/quellenpruefung-2026-11.md` (zu ungenau).

## Anlass

Abgleich am 2026-12-01 (Belege im Prüfbericht): Die HUNT-Angaben in 2.1 vermischen zwei Arbeiten – Cuypers et al. 2012 (Querschnitt, n ≈ 50.800, keine Mortalität) und Løkken et al. 2021 (n = 35.902, rund 8 Jahre Follow-up). Die Mortalitätsbefunde stammen aus Løkken 2021 und lauten anders als im Dokument: Teilnahme an „Musik, Gesang, Theater“ geht mit geringerer Krebsmortalität einher (HR 0,73), für Herz-Kreislauf-Mortalität zeigt diese Aktivität keinen signifikanten Zusammenhang. „20 Jahre Follow-up“ und „p < 0,001“ sind nicht belegt. Frankfurt (Kreutz et al. 2004) und Göteborg (Vickhoff et al. 2013) sind auffindbar, nennen aber den Vagus-Mechanismus nicht als Befund. Die „Schwedische Chorstudie 2018, n = 8.000“ ist nicht nachweisbar.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. 1.1, Überschrift „**\[R\] --- WHO Global Health Observatory (2023):**“ → „**\[R\] --- WHO Global Health Observatory, Indikator „Life expectancy at birth“ (WHOSIS_000001), Datenjahr 2019 (Werte gerundet, am GHO nachzuprüfen):**“. Tabellenwerte bleiben bis zur Prüfung am GHO; Zeile Deutschland ersetzen durch „Deutschland (Destatis, 2025) | 79,1 | 83,6 | +4,5“.
   2. 1.1: „alle historischen Zeiträume (Daten zurück bis 1900).“ → „heute in praktisch allen Ländern; historisch war der Abstand nicht durchgängig so groß \[R\].“
   3. 1.2: „**Problem:** Diese Faktoren erklären **2-3 Jahre** des Gaps.“ → „**Problem:** Diese Faktoren erklären nach Bellmanns Schätzung **2-3 Jahre** des Gaps \[H\].“ Der folgende Satz in Fett-Kursiv bleibt.
   4. 2.1, Block HUNT: Überschrift „**\[R\] --- HUNT-Studie (Norwegen, n\>50.000, 20 Jahre Follow-up):**“ → „**\[R\] --- HUNT-Studie (Norwegen, n = 35.902, rund 8 Jahre Follow-up; Løkken et al. 2021):**“. Die drei Unterpunkte ersetzen durch:
      - „Teilnahme an Musik, Gesang oder Theater: rund 27 % geringere Krebsmortalität (HR 0,73), bei Männern deutlicher als bei Frauen“
      - „Herz-Kreislauf-Mortalität: für diese Aktivität kein signifikanter Zusammenhang (geringer bei Museums- und Vereinsbesuch)“
      - „Beobachtungsstudie, adjustiert u. a. für Sozialstatus, Bildung und Gesundheit; keine Kausalität“
   5. 2.1, Block Frankfurt: Überschrift ergänzen „(Kreutz et al. 2004, Laienchor)“; Zeile „Immunglobulin A (IgA) steigt nach Chorprobe“ → „Sekretorisches Immunglobulin A (sIgA) steigt nach dem Singen; beim bloßen Hören sinkt Cortisol“; Zeile „Mechanismus: Vagus-Nerv → Parasympathikus → Immunstimulation“ → „Vermuteter Mechanismus: Vagus-Nerv → Parasympathikus → Immunstimulation \[H\]“.
   6. 2.1, Block Göteborg: Überschrift ergänzen „(Vickhoff et al. 2013, 15 Sänger)“; Zeile „Mechanismus: Gemeinsame Atmung → vagale Synchronisation“ → „Mechanismus: gemeinsam geführte, langsame Atmung → respiratorische Sinusarrhythmie (atmungsgekoppelte Herzfrequenzschwankung, unter 0,1 Hz)“.
   7. Quellen ergänzen (falls keine Literaturliste existiert, als neuen Abschnitt „Realquellen (Kurator, 2026)“ vor dem Revisionsverlauf):
      - Løkken, B. I., Merom, D., Sund, E. R., Krokstad, S. & Rangul, V. (2021): Association of engagement in cultural activities with cause-specific mortality determined through an eight-year follow up: The HUNT Study, Norway. *PLoS ONE* 16(3), e0248332. DOI 10.1371/journal.pone.0248332
      - Cuypers, K., Krokstad, S., Holmen, T. L., Knudtsen, M. S., Bygren, L. O. & Holmen, J. (2012): Patterns of receptive and creative cultural activities and their association with perceived health, anxiety, depression and satisfaction with life among adults: the HUNT study, Norway. *J Epidemiol Community Health* 66(8), 698–703. DOI 10.1136/jech.2010.113571
      - Kreutz, G., Bongard, S., Rohrmann, S., Hodapp, V. & Grebe, D. (2004): Effects of choir singing or listening on secretory immunoglobulin A, cortisol, and emotional state. *J Behav Med* 27(6), 623–635. DOI 10.1007/s10865-004-0006-9
      - Vickhoff, B. et al. (2013): Music structure determines heart rate variability of singers. *Front Psychol* 4, 334. DOI 10.3389/fpsyg.2013.00334
      - WHO Global Health Observatory: Life expectancy at birth (WHOSIS_000001). https://www.who.int/data/gho/data/indicators/indicator-details/GHO/life-expectancy
      - Statistisches Bundesamt (07.07.2026): Pressemitteilung Nr. 236 (Lebenserwartung 2025). https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/07/PD26_236_12621.html
   8. Status- und Versionsfeld im Kopf bleiben (in-universe). Versionssprung im Frontmatter v1.0 → v1.1, Revisionsvermerk im Revisionsverlauf als eigene, kenntlich reale Zeile: „2026-xx-xx (Kurator) | v1.1: Realanker 1.1/1.2/2.1 korrigiert (HUNT nach Løkken 2021, Kreutz 2004, Vickhoff 2013, WHO-Indikator, Destatis 2025), Realquellen ergänzt (OTA-REQ-20261201-001 A).“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):**
   - 1.1 (Tabelle und Konsistenzsatz) und 1.2 ersetzen durch: „Frauen leben weltweit im Mittel rund fünf Jahre länger als Männer; Biologie und Verhalten erklären einen Teil des Abstands \[R\]. Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN`.“ Bellmanns Frage „Was erklärt die restlichen 2-5 Jahre?“ bleibt als Überleitung (\[H\]).
   - 2.1 (Blöcke HUNT, Frankfurt, Göteborg) ersetzen durch: „Beobachtungs- und Laborstudien verbinden gemeinschaftliches Singen mit Stimmung, Immunmarkern (sIgA), atmungsgekoppelter Herzfrequenz und teils geringerer Mortalität; ein kausaler Lebensverlängerungseffekt ist nicht belegt \[R\]. → `DOC:KUE:KUE-SCI-NNNN`.“ Der Satz „**Zusammengefasst:** Regelmäßiges Singen = **+5-8 Jahre Lebenserwartung** \[S, extrapoliert aus Studien\]“ bleibt wörtlich.
   - Realquellen auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ kürzen.
   - Versionssprung v1.2, Revisionsvermerk „<Datum> (Kurator) | v1.2: Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261201-001 B).“ Nicht stärker kennzeichnen als KUE. `relatedDocuments` um KUE-SCI-NNNN ergänzen, falls das Schema KUE-Ziele erlaubt.

C. **Claude-Status: entschieden (Thomas, 02.12.2026), umgesetzt in v1.1** – Fiktion als Befund und Prämissen der Hypothese:
   1. 2.2 „**\[R\] --- Schwedische Chorstudie (2018, n=8.000):**“ samt Tabelle (68/32 %, 47/18 %, 82/34 %): Die Studie ist nicht nachweisbar. Vorschlag: als Setzung `[F]` kennzeichnen (Studie der OTA-Welt) oder streichen. Real belegt ist nur, dass in Schweden etwa 600.000 Menschen (rund 6 %) in Chören singen (Karlstad University 2024), ohne Geschlechterquote.
   2. „Frauen singen häufiger \[R\]“ (Abstract), „Frauen singen 2-3× häufiger als Männer \[R\]“ (Abstract, 2.2 Interpretation, 6.1): ohne Beleg; Vorschlag `[H]`. Das ist die Prämisse der Singen-Hypothese.
   3. Abstract „Effekte sind messbar und lebensverlängernd (+5-8 Jahre, geschätzt) \[R, S\]“ → Vorschlag „mit geringerer Mortalität assoziiert \[R\]; eine Lebensverlängerung um 5–8 Jahre ist nicht belegt \[S\]“. Abstract „5-8 Jahre länger“ und 6.1 „5-6 Jahre länger“ an „rund 5 Jahre (weltweit)“ angleichen.
   4. 12-Hz-Bezüge mit `[R]`: Abstract „(12 Hz ± 0.3 Hz) \[R, …\]“, KN-01 „12 Hz erscheint in allen Baumeister-Strukturen \[R\]“ und „12 Hz ist optimal für menschliche Physiologie (Singen, Atmung) \[R\]“, IV 4.1 „Optimale Frequenz: **12-15 Hz**“ unter `[R]` und „**\[R\] --- Baumeister-Strukturen**“. Baumeister-Strukturen sind Setzung (`[F]`/`[W]`); eine reale Vagus-Aktivierung bei 12–15 Hz ist nicht belegt (die atmungsgekoppelte Herzfrequenzschwankung beim Singen liegt unter 0,1 Hz, Vickhoff 2013). Vorschlag: `[F]` bzw. `[S]`.
   5. 6.1 „Männer singen nicht wegen kultureller Konditionierung \[R, teilweise\]“ und 3.1 (ohne Marker) → Vorschlag `[H]`.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261201-001 (neues KUE-Dokument „Singen, Chor und Gesundheit – Evidenzlage“).
- Andere Repositories: keine direkte Wirkung erkannt (Resonanzkuppeln/Mars in V sind Setzung).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0008 ergänzt.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – Punkt C in OTA-SCI-0008-2096-DE v1.1 umgesetzt: Schwedische Chorstudie als [F] mit Kuratornote KN-04 (realer Stand Karlstad 2024); „Frauen singen (2-3×) häufiger“, 3.1 und kulturelle Konditionierung (6.1) als [H]; Abstract-Mortalitätsaussage korrigiert, Gender-Gap auf „rund 5 Jahre (weltweit)“ angeglichen; 12-Hz-Bezüge [F]/[S] mit Kuratornote KN-05 (Vickhoff 2013); epistemicStatus um H, S ergänzt. Offen: Punkte A (Realanker-Korrekturen, Realquellen) und B (KUE-Auslagerung nach Merge von EXT-OTA-KUE-20261201-001) – kein Thomas-Punkt, normale Bearbeitung; A sollte die Version dann auf v1.2 setzen.

Teilweise erledigt: 2026-12-03 (Claude, Ökosystem-Kreislauf) – Punkt A in OTA-SCI-0008-2096-DE v1.2 umgesetzt (A.1–A.8: WHO-Indikator, Deutschland nach Destatis 2025 als Fußnote zur Tabelle, damit das Tabellenraster hält; historische Aussage, Bellmann-Schätzung [H], HUNT nach Løkken 2021, Frankfurt/Göteborg mit Studienangaben, Abschnitt „Realquellen (Kurator, 2026)“; Revisionszeile im bestehenden realen „Revisionsvermerk“ statt in der In-universe-Tabelle). Offen: Punkt B (dann v1.3).

## Erledigt

Status: done
Erledigt: 2026-12-03 – Ökosystem-Kreislauf (Claude), Branch `claude/OTA-REQ-20261201-001-B`.

## Umgesetzt

- Punkt B in `OTA-SCI-0008-2096-DE` v1.3: 1.1 (Tabelle, Fußnote, Konsistenzsatz) und die Faktorenlisten in 1.2 durch Grundinformation mit Verweis ersetzt; Bellmanns Schätzung (2-3 Jahre) und die Überleitung „Was erklärt die restlichen 2-5 Jahre?“ als \[H\] erhalten; 2.1 (HUNT, Frankfurt, Göteborg) durch den vorgesehenen Satz mit Verweis ersetzt, „Zusammengefasst … \[S\]“ wörtlich erhalten; Realquellen auf „Realgrundlage“ gekürzt; `relatedDocuments` um `DOC:KUE:KUE-SCI-0248-2026-DE` ergänzt; Revisionszeile v1.3.
- KUE-Gegenstück: `DOC:KUE:KUE-SCI-0248-2026-DE` „Singen, Chor und Gesundheit – Evidenzlage“ (v0.1, Entwurf; EXT-OTA-KUE-20261201-001, kueper.com `main` a2eedae).
- Punkte A (v1.2, 03.12.2026) und C (v1.1, 02.12.2026) siehe oben.
