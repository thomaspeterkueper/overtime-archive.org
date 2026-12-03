# OTA-REQ-20261201-003 – OTA-SCI-0026-2026-DE (Interstellare Schwefelchemie, 2,5-Cyclohexadien-1-thion): Quellen und Realteil korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-12-01
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-01-OTA-SCI-0026-2026-DE.md`
Zuordnung: Teile nach KUE – werkneutraler Realteil sind 1.1, 1.2, 2.1, 2.2, der erste Satz von 2.3 und III. Werkbezug bleibt vollständig: KN-IV.1 (Zereya-Timeline, GENERATION MARS, AVI-Frequenzphysik, GANDHAKA) und der Resonator-Gedanke in 2.3. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261201-003.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261201-003 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Punkt C von Thomas am 02.12.2026 entschieden (umgesetzt).
Claude-Status: erledigt – A, B und C umgesetzt (OTA-SCI-0026 v1.4)
Erfasst die beiden Einträge zu OTA-SCI-0026-2026 aus `OTA-REQ-20261106-quellenpruefung.md` / `status/quellenpruefung-2026-11.md` (zu ungenau).

## Anlass

Abgleich am 2026-12-01 (Belege im Prüfbericht) mit der Originalarbeit (Araki et al. 2026, *Nature Astronomy*; Preprint arXiv:2511.23299), der MPE-Pressemitteilung vom 23.01.2026 und dem scinexx-Artikel vom 26.01.2026: Das Dokument folgt in mehreren Punkten scinexx statt der Originalarbeit. Falsch bzw. zu stark: „direkter Vorläufer Thiophenol“ (2,5-CT ist ein Strukturisomer von Thiophenol), „Panspermie“ (bezeichnet die Übertragung von Leben, nicht von Molekülen), „Lösung des Schwefelrätsels“, „92 identifizierte Spektrallinien“ (92 Linien wurden im Labor gemessen, im Survey 22 weitgehend unvermischte Merkmale ausgewertet), „synthetisierten … Hochauflösungs-Spektrometer“ (Entladung von Thiophenol, Chirped-Pulse-FTMW), „Schwingungsmoden“ (es sind Rotationsübergänge), Datum der Pressemitteilung (23.01., nicht 26.01.). Literatur 4 fehlt im Text bzw. betrifft nicht Thiophenol.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. 1.1: „Am 26. Januar 2026 veröffentlichte ein Forschungsteam des Max-Planck-Instituts für Extraterrestrische Physik (MPE) in Garching unter Leitung von Dr. Mitsunori Araki in *Nature Astronomy*“ → „Im Januar 2026 veröffentlichte ein Team um Mitsunori Araki (Max-Planck-Institut für extraterrestrische Physik, Garching, mit dem Centro de Astrobiología, CSIC-INTA) in *Nature Astronomy*“.
   2. 1.1: „Mit insgesamt 13 Atomen ist 2,5-CT das bisher größte schwefelhaltige Molekül, das im interstellaren Medium nachgewiesen wurde.“ → „… nachgewiesen wurde; der bisherige Rekord lag bei 9 Atomen (z. B. Dimethylsulfid, Ethylmercaptan).“
   3. 1.1 Nr. 1: „Lösung des kosmischen Schwefelrätsels: Bisherige spektrale Messungen in Molekülwolken zeigten bis zu tausendmal weniger Schwefel als theoretisch erwartet. Die neue Methodik demonstriert, dass komplexe Schwefelverbindungen existieren, aber schwer nachweisbar sind -- nicht, dass sie fehlen.“ → „Beitrag zum Schwefelrätsel: In dichten Molekülwolken liegt der in der Gasphase gemessene Schwefel deutlich unter der kosmischen Häufigkeit (nach Fuente et al. 2023 etwa eine Größenordnung; populärwissenschaftlich auch „bis zu tausendmal“). Der Fund stützt die Vermutung, dass ein Teil davon in schwer nachweisbaren komplexen Verbindungen steckt \[T\].“
   4. 1.1 Nr. 2: „Bindeglied zur Panspermie-Hypothese: Der direkte chemische Vorläufer von 2,5-CT, Thiophenol, wurde bereits in Meteoriten nachgewiesen. Dies bestätigt einen kontinuierlichen chemischen Pfad von interstellaren Molekülwolken über Kometen und Asteroiden zur frühen Erde.“ → „Bezug zu Kleinkörpern des Sonnensystems: 2,5-CT ist ein Strukturisomer von Thiophenol, das in kohligen Meteoriten berichtet wurde. Die Autoren sehen darin einen möglichen Hinweis auf eine Verbindung zwischen interstellarer Chemie und der Zusammensetzung von Kometen und Asteroiden \[T\]; ein durchgehender Pfad zur frühen Erde ist nicht belegt.“
   5. 1.1 Nr. 3: „(92 identifizierte Spektrallinien)“ → „(92 im Labor gemessene Rotationslinien zwischen 8 und 40 GHz)“.
   6. 1.2 Phase 1: „Die Wissenschaftler synthetisierten 2,5-CT im Labor und maßen mit einem Hochauflösungs-Spektrometer dessen charakteristische Radio-Signatur. Das Molekül zeigte 92 distinkte Spektrallinien -- einen einzigartigen Fingerabdruck.“ → „Die Wissenschaftler erzeugten 2,5-CT durch elektrische Entladung in Thiophenol und maßen mit einem Chirped-Pulse-Fourier-Transform-Mikrowellenspektrometer 92 Rotationslinien -- einen eindeutigen Fingerabdruck.“
   7. 1.2 Phase 2: „mit Archivdaten zweier Radioteleskope abgeglichen, die die Molekülwolke G+0,693--0,027 durchmustert hatten.“ → „mit einem Linien-Survey der Radioteleskope Yebes 40 m und IRAM 30 m in der Molekülwolke G+0,693--0,027 abgeglichen; ausgewertet wurden 22 weitgehend unvermischte Linienmerkmale (Säulendichte ca. 5,6 × 10¹² cm⁻², Häufigkeit ca. 4 × 10⁻¹¹ relativ zu H₂).“
   8. 2.1: „Die 2,5-CT-Entdeckung legt nahe: Dies ist kein Mangel, sondern ein Detektionsproblem.“ → „Die 2,5-CT-Entdeckung legt nahe, dass ein Teil der Lücke ein Detektionsproblem sein könnte \[T\]; geklärt ist sie nicht.“
   9. 2.2: Überschrift „2.2 Panspermie und Lebensbausteine“ → „2.2 Meteoriten und Lebensbausteine“; Text „Der chemische Vorläufer von 2,5-CT -- Thiophenol -- wurde in Meteoriten nachgewiesen. Dies etabliert einen Pfad: Molekülwolken → Kometen/Asteroiden → frühe Erde.“ → „Das Strukturisomer Thiophenol wurde in Meteoriten berichtet. Ein Pfad Molekülwolken → Kometen/Asteroiden → frühe Erde ist eine Hypothese \[H\].“
   10. III: Quellenhinweis ⁵ auf die Pressemitteilung bzw. scinexx (Formulierung „Spitze des Eisbergs“) setzen; Inhalt bleibt.
   11. Kopf: „\[Archivierungsdatum: 26. Januar 2026\]“ bleibt. Legende ergänzen: „\[T\] = Theorie/Deutung, \[H\] = Hypothese, \[S\] = Spekulation“ (die Marker werden nach A verwendet; `epistemicStatus` um „H“ ergänzen). Frontmatter-Tags „H2S“ und „SO2“ durch „Thiophenol“ und „G+0.693-0.027“ ersetzen (H₂S/SO₂ kommen im Text nicht vor); `summary` → „Interstellare Schwefelchemie: Nachweis von 2,5-Cyclohexadien-1-thion (Araki et al. 2026) [R], Deutung zum Schwefelrätsel [T], Werkbezüge [S].“
   12. LITERATUR ersetzen:
      - ¹ Araki, M., Sanz-Novo, M., Endres, C. P., Caselli, P., Rivilla, V. M., Jiménez-Serra, I. et al. (2026): A detection of sulfur-bearing cyclic hydrocarbons in space. *Nature Astronomy* 10. DOI 10.1038/s41550-025-02749-7. Preprint arXiv:2511.23299.
      - ² Max-Planck-Gesellschaft / MPE (23.01.2026): „Leben im Weltall: Neues zum Ursprung der Chemie des Lebens“. Pressemitteilung. https://www.mpg.de/26038988/urspruenge-der-chemie-des-lebens
      - ³ Podbregar, N. (26.01.2026): „Größtes interstellares Schwefelmolekül entdeckt“. scinexx.de. https://www.scinexx.de/news/kosmos/groesstes-interstellares-schwefelmolekuel-entdeckt/
      - ⁴ Yabuta, H., Williams, L. B., Cody, G. D., Alexander, C. M. O'D. & Pizzarello, S. (2007): The insoluble carbonaceous material of CM chondrites: A possible source of discrete organic compounds under hydrothermal conditions. *Meteoritics & Planetary Science* 42, 37–48 (von Araki et al. für Thiophenol in Meteoriten zitiert).
      - Fuente, A. et al. (2023): Gas phase Elemental abundances in Molecular cloudS (GEMS) VII. *A&A* 670, A114.
   Versionssprung v1.1 (Frontmatter und Kopf), Revisionsvermerk als neuer Abschnitt „REVISIONSVERLAUF“ am Ende: „2026-xx-xx | v1.1: Realteil an Araki et al. 2026 angeglichen (Isomer statt Vorläufer, Labor- und Survey-Linien, Methode, Depletion), Literatur und Metadaten korrigiert (OTA-REQ-20261201-003 A).“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):**
   - I (1.1 und 1.2) ersetzen durch: „2026 berichteten Araki et al. in *Nature Astronomy* den Nachweis von 2,5-Cyclohexadien-1-thion (C₆H₆S) in der Molekülwolke G+0,693–0,027 nahe dem galaktischen Zentrum \[R\]. Mit 13 Atomen ist es das bislang größte im interstellaren Medium nachgewiesene schwefelhaltige Molekül \[R\]. Die Autoren sehen darin einen möglichen Hinweis auf weitere, schwer nachweisbare komplexe Schwefelverbindungen \[T\]. Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN`.“
   - 2.1, 2.2 und III auf je einen Satz mit Verweis `→ DOC:KUE:KUE-SCI-NNNN` kürzen (Wortlaut nach A, ohne Zahlen).
   - LITERATUR auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ plus Araki et al. 2026 kürzen. KN-IV.1 und 2.3 bleiben wörtlich.
   - Versionssprung v1.2, Revisionsvermerk „<Datum> | v1.2: Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261201-003 B).“ Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: entschieden (Thomas, 02.12.2026), umgesetzt in v1.1** – 2.3 „Ringförmige Moleküle und Resonanzen“ ist die Brücke zu KN-IV.1 Nr. 3 (AVI):
   1. „Die 92 Spektrallinien repräsentieren verschiedene Schwingungsmoden -- jede Linie eine spezifische Frequenz.“ ist sachlich falsch: Es sind Rotationsübergänge, keine Schwingungsmoden. Vorschlag: „Die Spektrallinien sind Rotationsübergänge -- jede Linie eine spezifische Frequenz.“
   2. „Ringmoleküle können als molekulare Resonatoren fungieren.“ steht unmarkiert im Realteil; Vorschlag: Marker `[S]` ergänzen.
   3. KN-IV.1 Nr. 3 spricht ebenfalls von „92 Spektrallinien“ als Resonanzfrequenzen – Setzung, bleibt; Thomas entscheidet, ob dort „Rotationslinien“ stehen soll.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261201-003 (neues KUE-Dokument „Schwefelhaltige Moleküle im interstellaren Medium“).
- `OTA-SCI-0023-2025-DE` / `KUE-SCI-0231-2026-DE` (irdische Schwefelgase): kein Überlapp, nur Querverweis möglich.
- Andere Repositories: keine direkte Wirkung erkannt.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0026-2026 aktualisiert.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – Punkt C in OTA-SCI-0026-2026-DE v1.1 umgesetzt: 2.3 „Schwingungsmoden“ → Rotationsübergänge, Resonator-Satz als [S]; KN-IV.1 Nr. 3 „92 Spektrallinien“ → „92 Rotationslinien“ (Messprinzip, Regel 1), AVI-Brücke als Setzung unverändert. Kopf-„Status: Kanonisch“ vs. Frontmatter AKTIV: Frontmatter gilt (Regel 2). Offen: Punkte A (Realteil, Literatur, Metadaten; dann v1.2) und B (KUE-Auslagerung nach Merge von EXT-OTA-KUE-20261201-003) – kein Thomas-Punkt, normale Bearbeitung.

Teilweise erledigt: 2026-12-03 (Claude, Ökosystem-Kreislauf) – Punkt A in OTA-SCI-0026-2026-DE v1.3 umgesetzt (Realteil 1.1, 1.2, 2.1, 2.2, III; Legende [T]/[H]/[S]; `epistemicStatus` um H; Tags, `summary`, Header-Version; LITERATUR ersetzt; Revisionsvermerk). Die Versionsnummern verschieben sich um eins, weil Punkt C bereits v1.2 belegt: A = v1.3, B wird v1.4. Offen: Punkt B.

## Erledigt

Status: done
Erledigt: 2026-12-03 (Ökosystem-Kreislauf, Claude, Branch `claude/OTA-REQ-20261201-003-B`)

## Umgesetzt

- Punkt B in `OTA-SCI-0026-2026-DE` v1.4: KUE-Dokument ist `KUE-SCI-0247-2026-DE` (kueper.com, aus EXT-OTA-KUE-20261201-003, gemergt 2026-12-03). I durch den vorgegebenen Absatz mit Verweis ersetzt; 2.1, 2.2 und III auf je einen Satz mit `→ DOC:KUE:KUE-SCI-0247-2026-DE` gekürzt, ohne Zahlen; LITERATUR auf „Realgrundlage“ plus Araki et al. 2026 (*Nature Astronomy* 10, 401). 2.3 und KN-IV.1 wörtlich unverändert. Kennzeichnung nicht stärker als in KUE.
- Punkte A (v1.3) und C (v1.2) waren bereits umgesetzt.
