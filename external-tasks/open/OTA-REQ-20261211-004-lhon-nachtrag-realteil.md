# OTA-REQ-20261211-004 – OTA-SCI-0048-NACHTRAG-2026-DE (Λ-Ergänzungsmodule): LHON- und Arzneimittelangaben korrigieren, UPE-Sockel auf KUE verweisen

Status: open (Punkt A umgesetzt; B wartet auf KUE-Merge, C auf Thomas)
Datum: 2026-12-11
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-11-OTA-SCI-0048-NACHTRAG-2026-DE.md`
Zuordnung: Teile nach KUE – A.1 (UPE) hat ein KUE-Gegenstück (`KUE-SCI-0175-2026-DE` v0.3); der reale LHON- und Arzneimittelteil (B.1/B.2 Spalte LHON, C.1, C.2 Spalte LHON-Status, C.3) hat keines → `kueper.com/external-tasks/open/EXT-OTA-KUE-20261211-002.md`. Λ-FSS, UPE-Staging und EIQM-Setzung bleiben OTA.
Voraussetzung: Punkt A sofort umsetzbar (nur [R]-Abschnitte und Quellen; KUE-SCI-0175 v0.3 liegt in `kueper.com/main`). Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261211-002 in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN`). Punkt C: **Claude-Status: wartet auf Thomas**.

## Anlass

- **Sulthiam-Fall (C.1):** Reinert et al. 2021 (*Orphanet J. Rare Dis.* 16, 64): zwei Kinder (8 und 11 Jahre) mit LHON-Mutationen m.14484T>C bzw. m.3460G>A; in Fibroblasten von LHON-Patienten sank die Atmung unter Sulthiam deutlich, in einer Kontrolllinie nicht. Die Autoren schreiben „may trigger“ und halten Kausalität für schwer beurteilbar. „Mechanistischer Beweis“ geht darüber hinaus.
- **Idebenon (B.2):** in der EU seit 2015 zugelassen (Klopstock et al. 2025), seit September 2025 auch von NICE für England empfohlen (ab 12 Jahren); in den USA im Frühjahr 2026 Complete Response Letter der FDA (BioWorld, 02.04.2026). „zugelassen“ ohne Ort ist ungenau.
- **Arzneimittelliste (C.2/C.3):** Der internationale Delphi-Konsens (De Vries et al. 2020, *J. Inherit. Metab. Dis.* 43, 800–818) bewertet alle 46 geprüften Wirkstoffe bzw. -gruppen bei primären Mitochondriopathien als grundsätzlich sicher, mit Einschränkungen (u. a. Valproat bei POLG kontraindiziert, Aminoglykoside nur nach Screening). Haloperidol ist dort ausdrücklich als sicher einsetzbar bewertet. Die Spalte „LHON-Status [R]“ (z. B. „Komplex-I-Hemmung dokumentiert“, „Dokumentierter LHON-Trigger“ bei Valproinsäure) gibt präklinische Signale oder unbelegte Angaben als klinischen Befund wieder.
- C.3 nennt Magnesium „klinisch validiert“ und die Schutzwirkung von CoQ10, Riboflavin, B12 und Folsäure als [R]; ein Beleg ist nicht angegeben.
- **UPE-Sockel (A.1):** Die „Normwerte (Literatur)“ (200–800 Photonen/s·cm² am Kopf, Kopfanteil 28–32 %, Entropie 0,85–0,92) sind ohne Quelle. KUE-SCI-0175 hält fest, dass die Kopf-UPE-Werte strittig sind (Casey et al. 2025 gegen Salari et al. 2026: unter strengem Lichtabschluss netto rund 41 Photonen/cm²/s an der Stirn).

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. A.1, Absatz unter der Überschrift ersetzen durch: „Ultraschwache Photonenemission des Menschen ist mit gekühlten Kameras oder Photomultipliern in völliger Dunkelheit messbar. Ob am Kopf gemessene Signale Hirnaktivität abbilden, ist strittig. `[R]`/`[H]` Stand, Werte und Quellen: `DOC:KUE:KUE-SCI-0175-2026-DE`.“ Überschrift der Tabelle „Realweltliche Basisparameter [R]“ → „Bezugswerte der Λ-Setzung [S] (ohne Literaturbeleg)“, Spaltenkopf „Normwert (Literatur)“ → „Bezugswert“.
   2. B.2, Zeile „Primäre Pharmakotherapie“, Spalte LHON: „Idebenon (zugelassen), CoQ10“ → „Idebenon (EU-Zulassung 2015; USA: Complete Response Letter der FDA 2026), CoQ10“.
   3. C.1, Satz „Das ist der mechanistische Beweis für selektive Mito-Toxizität bei vorbelasteten Mitochondrien.“ → „Das ist ein In-vitro-Hinweis auf selektive Mito-Toxizität bei vorbelasteten Mitochondrien; ob Sulthiam den Visusverlust auslöste, halten die Autoren für schwer beurteilbar.“ Nach „In beiden Fällen lag eine LHON-Mutation vor“ ergänzen: „(m.14484T>C bzw. m.3460G>A)“. Epistemologie-Zeile → „[R] Fallbericht (n = 2) und In-vitro-Befund · [H] Kausalität“. Quelle ergänzen: „Reinert, M.-C. et al. (2021). *Orphanet J. Rare Dis.* 16, 64. DOI 10.1186/s13023-021-01690-y“.
   4. C.2, Spaltenkopf „LHON-Status [R]“ → „Realer Befund [R/H]“; Zeile Antiepileptika: „Dokumentierter LHON-Trigger“ → „Sulthiam: Fallbericht (Reinert 2021); Valproat: bei POLG kontraindiziert, für LHON kein Beleg genannt“; Zeile Komplex-I-Inhibitoren: „Komplex-I-Hemmung dokumentiert“ → „Komplex-I-Hemmung präklinisch; klinisch laut Konsens bei Mitochondriopathien sicher einsetzbar (De Vries 2020)“. Unter der Tabelle neu: „*Realer Rahmen [R]: Ein internationaler Delphi-Konsens bewertet die meisten Arzneimittel bei primären Mitochondriopathien als grundsätzlich sicher, mit Einschränkungen für bestimmte Genotypen (De Vries et al. 2020, J. Inherit. Metab. Dis. 43, 800–818, DOI 10.1002/jimd.12196). Die übrigen Einträge dieser Spalte sind nicht einzeln belegt.*“
   5. C.3: „Magnesium (ETC-Komplex-I-Stabilisierung, klinisch validiert)“ → „Magnesium (ETC-Komplex-I-Stabilisierung, klinisch nicht belegt)“; Überschrift „[R]“ → „[R/H]“; letzter Satz „Der Nachtrag bestätigt ihre [R]-Basis.“ → „Ein klinischer Wirksamkeitsnachweis bei LHON liegt für diese Substanzen nicht vor [OFFEN].“
   6. Version v1.1 (Frontmatter und Kopf); Revisionsverlauf: „v1.1 | <Datum> | LHON-, Arzneimittel- und UPE-Angaben korrigiert, UPE-Sockel auf DOC:KUE:KUE-SCI-0175-2026-DE verwiesen (OTA-REQ-20261211-004 A).“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):** Den realen LHON-Teil kürzen: B.1 Spalte LHON und B.2 Spalte LHON bleiben als Gegenüberstellung (dienen der Differentialdiagnose-Setzung), ergänzt um „Stand und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`“. C.1 ersetzen durch: „2021 wurde bei zwei Kindern mit LHON-Mutation ein Visusverlust kurz nach Beginn einer Sulthiam-Behandlung beschrieben; in vitro hemmte Sulthiam die Atmung von LHON-Fibroblasten stärker als die einer Kontrolllinie. `[R]` Ob das ein ‚zweiter Schlag‘ war, ist offen `[H]`. Stand und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“ C.2 Spalte „Realer Befund“ und C.3 auf je einen Verweissatz kürzen. Λ-Spalten, KN-Notizen und Querverweise bleiben. Versionssprung mit Vermerk „Realteil nach DOC:KUE:… ausgelagert“.

C. **Claude-Status: wartet auf Thomas** – Reale Wirkstoffe als Λ-FSS-Risiko (C.2 Spalte „FSS-Λ-Relevanz“, KN-C.1 Haloperidol): Für OTA-LSC-0007 hat Thomas am 02.12.2026 entschieden, Haloperidol und Sulthiam als [F]-EIQM-Setzung mit Hinweis „keine reale medizinische Aussage“ zu kennzeichnen. Soll das hier genauso gelten? Vorschlag: Hinweis unter C.2 „Die Λ-Spalte ist Setzung [F]; sie ist keine reale Empfehlung zu Arzneimitteln.“ und KN-C.1 ergänzen um „Real gilt Haloperidol bei Mitochondriopathien laut Konsens als sicher einsetzbar (De Vries 2020).“

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261211-002 (neues KUE-Dokument LHON und Arzneimittel).

## Umsetzungsstand

- 2026-12-18 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A umgesetzt** in OTA-SCI-0048-NACHTRAG-2026-DE v1.1. Offen bleiben B (KUE-Dokument aus EXT-OTA-KUE-20261211-002 liegt noch nicht in `kueper.com/main`) und C (**Claude-Status: wartet auf Thomas**).
