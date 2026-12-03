# OTA-REQ-20261130-001 – OTA-SCI-0061-2026-DE (Disulfidbrücken in Proteinen): Realaussagen und Quellen korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-11-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-30-OTA-SCI-0061-2026-DE.md`
Zuordnung: Teile nach KUE – der veröffentlichte Teil (I erster Absatz, II–V, 6.1 erster Absatz, 6.2) ist werkneutraler Realteil ohne KUE-Gegenstück; neu per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261130-001.md`. In OTA bleiben Leitsatz `[T]`, die TGT-Kopplungsthese `[T]` (6.1), 6.3, IX (nur Brücken- und `[T]`-Zeilen), KN-1/KN-2 und die `[F]`-Abschnitte VII–VIII des Vollarchivs.
Voraussetzung: Punkt A sofort umsetzbar (nur `[R]`-Aussagen und Literatur). Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261130-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Punkt C entschieden (Thomas-Entscheidung 02.12.2026): C1/C2 umgesetzt, C3 mit B umsetzen. Leitsatz, alle `[T]`-Aussagen, KN-1/KN-2 und die Kuratorische Notiz zu VII–VIII bleiben in A und B unverändert.
Erfasst den Eintrag zu OTA-SCI-0061-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md` (1 zu ungenau, 2 im Browser zu prüfen; dazu 1 ungeprüft aus dem Folgelauf). Die Frage zur Vollfassung (v1.0/v1.1 mit VII–VIII, nur in Drive) liegt bereits in `EXT-ECO-OTA-20261107-001` und `EXT-ECO-OTA-20261108-001` und wird hier nicht gedoppelt.

## Anlass

Abgleich am 2026-11-30 (Belege im Prüfbericht):

- Quellen: Creighton 1984 bestätigt (DOI 10.1016/0076-6879(84)07021-X, Schreibweise „Disulfide“); Berg et al. 8. Aufl. 2015 hat Gatto, G.J. Jr. als Mitautor; „Spectroscopy Online (2025)“ ist Adar, F. (2022), *Spectroscopy* 37(2); Wang et al. 2016 nur bibliographisch teilweise bestätigt (Titel, Zeitschrift, Jahr, DOI, Erstautoren), Inhalt von §4.2 ungeprüft.
- §2.2: Die Frequenzen ~510/525/540 cm⁻¹ hängen an den Torsionen um die beiden C–S-Bindungen (null, eine, zwei trans), der CS–SC-Winkel bleibt gauche (~±90°) (Sugeta-Korrelation; Van Wart & Scheraga 1986).
- §3.1: „~1/3 aller menschlichen Proteine“ und „+3–10 °C je Brücke“ sind nicht belegt.
- §3.2: Allosterische Disulfide wirken durch Spaltung/Neubildung (Oxidoreduktasen, Thiol-Disulfid-Austausch), nicht durch Konformationskippen (Chiu & Hogg 2019; Zhou et al. 2014; Passam & Chiu 2019).
- §3.3: PDI −0,16 bis −0,18 V (Fass & Thorpe 2018), nicht −0,19 V. §2.1: −0,27 V für Cystin/Cystein in diesem Lauf nicht belegbar.
- §5.1: NF-κB-Schalter liegt an Cys62 von p50 (Thioredoxin), nicht an IκB. §5.3 widerspricht §5.1.
- §6.1: Belegt ist kraftbeschleunigte Reduktion durch DTT, etwa zehnfach über 300 pN (Wiita et al. 2006), nicht „Spaltung bei ~1 nN“.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. §I, erster Absatz: „Sie ist das häufigste nicht-peptidische Strukturelement in Proteinen des extrazellulären Raums und ein zentraler Mechanismus der Redox-Regulation in der Zelle.“ → „Sie ist die häufigste kovalente Quervernetzung in Proteinen, typisch für sezernierte und membranständige Proteine, und ein Mechanismus der Redox-Regulation in der Zelle.“
   2. §2.1, Tabelle, Zeile Redox-Potential: „−0,27 V (Cystin/Cystein, pH 7)“ → „um −0,2 V (Thiol/Disulfid-Paare bei pH 7; Wert für Cystin/Cystein quellenabhängig – Beleg nachtragen)“.
   3. §2.2, erster Absatz ersetzen durch: „Die Torsionen der Kette C–C–S–S–C–C sind beweglich. Der CS–SC-Diederwinkel selbst bleibt nahe ±90° (gauche); die Frequenz der S–S-Streckschwingung hängt vor allem davon ab, ob die Torsionen um die beiden C–S-Bindungen gauche oder trans sind (Sugeta-Korrelation, bestätigt von Van Wart & Scheraga 1986).“
   4. §2.2, Tabelle: Spaltenkopf „Diederwinkel χ“ → „Torsionen um C–S (S–S jeweils gauche)“; Zellen „~+60° / −60°“ → „gauche / gauche“, „~+60° / 180°“ → „gauche / trans“, „~180° / +60° / 180°“ → „trans / trans“. Frequenzbereiche bleiben.
   5. §3.1, ersten Absatz ersetzen durch: „Disulfidbrücken erhöhen die **thermodynamische Stabilität** von Proteinen vor allem durch Entropiereduktion im entfalteten Zustand. Der Beitrag einzelner Brücken ist stark kontextabhängig; gezielt eingeführte Disulfidbrücken stabilisieren nicht in jedem Fall (Craig & Dombkowski 2013). `[R]`“
   6. §3.1, „Vorkommen“ ersetzen durch: „Vorkommen: Knapp 40 % der menschlichen Protein-codierenden Gene sagen ein Signalpeptid oder eine Transmembranregion voraus; viele dieser Proteine des sekretorischen Wegs tragen Disulfidbrücken (Fass & Thorpe 2018). Etwa ein Fünftel der bis 2012 in der Protein Data Bank hinterlegten Strukturen enthält mindestens eine Disulfidbrücke (Zhou et al. 2014). `[R]`“
   7. §3.2, ersten Absatz ersetzen durch: „Bestimmte S-S-Brücken steuern als **allosterische Disulfide** die Funktion des reifen Proteins: Sie werden gespalten oder neu gebildet – durch Oxidoreduktasen wie Thioredoxin oder PDI oder durch Thiol-Disulfid-Austausch –, und mechanische Kraft kann die Spaltung begünstigen. Viele haben eine gespannte Geometrie (Konfiguration −RHStaple) (Chiu & Hogg 2019; Zhou et al. 2014; Passam & Chiu 2019). `[R]`“
   8. §3.2, Beispiel CD4: „HIV-Korezeptor, S-S-Konformationsänderung bei Bindung“ → „HIV-Rezeptor; die Reduktion der Disulfidbrücke Cys130–Cys159 in Domäne D2 erhöht die Bindung an gp120“. VWF: „mechanosensitive Spaltung über allosterische S-S“ → „mechanosensitive Regulation über allosterische S-S“. Integrine und Tissue Factor bleiben.
   9. §3.3: „mit einem Redox-Potenzial von −0,19 V“ → „mit einem Redox-Potenzial von etwa −0,16 bis −0,18 V (Fass & Thorpe 2018)“.
   10. §4.2: am Absatzende vor `[R]` ergänzen: „(Proteinauswahl und Bandenlage am Volltext zu bestätigen)“.
   11. §5.1, Signalwege: „NF-κB (IκB S-S-abhängig)“ → „NF-κB (Thioredoxin reduziert eine Disulfidbrücke an Cys62 der Untereinheit p50 und fördert so die DNA-Bindung; Matthews et al. 1992)“.
   12. §5.2: „Thioredoxin (Trx) + NADPH → reduzierte S-S → zelluläres Redox-Milieu“ → „Thioredoxin (Trx) reduziert S-S-Brücken und wird von der Thioredoxin-Reduktase mit NADPH regeneriert“; „der wichtigste zelluläre Reduktionsweg“ → „einer der beiden zentralen zellulären Reduktionswege (neben Glutathion/Glutaredoxin)“.
   13. §5.3 ersetzen durch: „Dauerhafte strukturelle S-S-Brücken entstehen vor allem in oxidierenden Kompartimenten: Extrazellulärraum, ER-Lumen, mitochondrialer Intermembranraum und bakterielles Periplasma. Im reduzierenden Zytosol werden sie durch das Thioredoxin- und das Glutathionsystem rasch reduziert; dort treten Disulfide vor allem vorübergehend als Redox-Schalter auf (vgl. 5.1). `[R]`“
   14. §6.1, erster Absatz: „AFM-Zugexperimente an Proteinen zeigen S-S-Spaltung bei definierten Kräften (~1 nN). `[R]`“ → „Kraftspektroskopie an Einzelmolekülen zeigt, dass Zugkraft die Reduktion von S-S-Brücken durch ein Reduktionsmittel beschleunigt: Die Geschwindigkeit steigt exponentiell mit der Kraft, etwa zehnfach über 300 pN (Wiita et al. 2006). `[R]`“ Der zweite Absatz (`[T]`) bleibt.
   15. §IX, Zeilen: „~1/3 menschlicher Proteine enthält S-S-Brücken“ → „S-S-Brücken typisch für Proteine des sekretorischen Wegs“; „S-S stabil nur extrazellulär/ER“ → „Strukturelle S-S vor allem in oxidierenden Kompartimenten, im Zytosol meist vorübergehend“; „Allosterische S-S als aktive Zustandsschalter (Integrine, TF, CD4)“ → „Allosterische S-S als Schalter durch Spaltung/Neubildung (Integrine, TF, CD4, VWF)“.
   16. §X Literatur:
       - [2] ersetzen: „Adar, F. (2022). Interpretation of Raman Spectrum of Proteins. *Spectroscopy* 37(2), 9–13, 25 (Molecular Spectroscopy Workbench). https://www.spectroscopyonline.com/view/interpretation-of-raman-spectrum-of-proteins“
       - [3] → „Berg, J.M., Tymoczko, J.L., Gatto, G.J. Jr. & Stryer, L. (2015). *Biochemistry* (8th ed.). W.H. Freeman.“
       - [4] → „Creighton, T.E. (1984). Disulfide bond formation in proteins. *Methods in Enzymology*, 107, 305–329. DOI: 10.1016/0076-6879(84)07021-X“
       - [1] bleibt; Zusatz „(Band, Seiten und Mitautoren am Verlag zu bestätigen)“.
       - Neu: [5] Van Wart, H.E. & Scheraga, H.A. (1986). Agreement with the disulfide stretching frequency–conformation correlation of Sugeta, Go, and Miyazawa. *PNAS* 83(10), 3064–3067. DOI: 10.1073/pnas.83.10.3064 · [6] Fass, D. & Thorpe, C. (2018). Chemistry and Enzymology of Disulfide Cross-linking in Proteins. *Chemical Reviews* 118(3). PMC5808910 · [7] Zhou, B., Baldus, I.B., Li, W., Edwards, S.A. & Gräter, F. (2014). Identification of Allosteric Disulfides from Prestress Analysis. *Biophysical Journal* 107(3), 672–681 · [8] Chiu, J. & Hogg, P.J. (2019). Allosteric disulfides: Sophisticated molecular structures enabling flexible protein regulation. *J. Biol. Chem.* 294, 2949ff. PMID 30635401 · [9] Passam, F.J. & Chiu, J. (2019). Allosteric disulphide bonds as reversible mechano-sensitive switches that control protein functions in the vasculature. *Biophysical Reviews* 11(3), 419–430. DOI: 10.1007/s12551-019-00543-0 · [10] Wiita, A.P. et al. (2006). Force-dependent chemical kinetics of disulfide bond reduction observed with single-molecule techniques. *PNAS*. PMID 16645035 · [11] Matthews, J.R. et al. (1992). Thioredoxin regulates the DNA binding activity of NF-κB by reduction of a disulphide bond involving cysteine 62. *Nucleic Acids Research* 20 (Seiten am PubMed-Eintrag ergänzen) · [12] Craig, D.B. & Dombkowski, A.A. (2013). Disulfide by Design 2.0. *BMC Bioinformatics* 14, 346. DOI: 10.1186/1471-2105-14-346
   Versionssprung v1.1-partial → v1.2-partial (Frontmatter `version`, Kopftabelle, Fußzeile), Revisionsvermerk vor der Fußzeile: „**v1.2-partial (2026-xx-xx):** Realaussagen zu Raman-Konformationen, Vorkommen, allosterischen Disulfiden, PDI-Potenzial, NF-κB, Kompartimentierung und Mechanochemie nach Quellen korrigiert, Literatur vervollständigt (OTA-REQ-20261130-001 A). Leitsatz, `[T]`-Aussagen und Kuratornotizen unverändert.“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):**
   - §I: ersten Absatz ersetzen durch (Leitsatz bleibt wörtlich): „Die **Disulfidbrücke** (S-S-Bindung) ist eine kovalente Bindung zwischen den Schwefelatomen zweier Cysteinreste. Sie stabilisiert vor allem Proteine des sekretorischen Wegs und kann – durch Oxidoreduktasen gespalten oder neu gebildet – als reversibler Redox-Schalter wirken. `[R]`“
   - §II–V durch einen Abschnitt „## II. REALE GRUNDLAGE (Kurzfassung) `[R]`“ ersetzen: „Die Geometrie der Brücke lässt sich per Raman-Spektroskopie verfolgen: Die S-S-Streckschwingung liegt je nach Konformation (GGG, GGT, TGT) bei etwa 510, 525 oder 540 cm⁻¹. Allosterische Disulfidbrücken steuern Proteinfunktionen, indem sie gespalten oder neu gebildet werden; Zugkraft beschleunigt die Reduktion messbar. Dauerhafte S-S-Brücken entstehen vor allem in oxidierenden Kompartimenten, im Zytosol treten sie meist vorübergehend auf. `[R]` Chemie, Strukturfunktion, Spektroskopie, Redox-Signaling und Quellen: `DOC:KUE:KUE-SCI-NNNN`.“ Die Überschriften III–V entfallen; die römische Nummerierung von VI, IX, X, XI bleibt (Anschluss an VII–VIII im Vollarchiv).
   - §VI: 6.1 erster Absatz → „Zugkraft verändert die Reaktivität von S-S-Brücken (Einzelheiten: `DOC:KUE:KUE-SCI-NNNN`). `[R]`“; zweiter Absatz `[T]` bleibt wörtlich. 6.2 → „Thiolgruppen binden an Goldoberflächen; solche Kontakte dienen in der Molekularelektronik der elektrischen Messung einzelner Moleküle. `[R]`“ 6.3 nach Entscheidung C.
   - §IX: `[R]`-Zeilen durch eine Zeile „Realaussagen zu Chemie, Konformation, Raman, Redox-Funktion | `[R]` – `DOC:KUE:KUE-SCI-NNNN`“ ersetzen; die `[R/T]`-, `[T/R]`- und `[T]`-Zeilen bleiben.
   - §X: auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ kürzen; [1] Wang et al. bleibt nur, wenn §4.2 im Text verbleibt (sonst nur in KUE).
   - Kopftabelle „Kuratorische Notiz“: „Diese Version enthält Abschnitte I–VI und IX–X.“ → „Diese Version enthält Abschnitte I, II, VI und IX–XI; der Realteil (früher II–V) steht in `DOC:KUE:KUE-SCI-NNNN`.“ Der Satz zu VII–VIII bleibt.
   - Frontmatter: `relatedDocuments` um `DOC:KUE:KUE-SCI-NNNN` ergänzen, sofern das Schema KUE-Ziele zulässt (sonst nur im Text); `summary` am Ende ergänzen: „Realgrundlage in DOC:KUE:KUE-SCI-NNNN.“
   - Versionssprung v1.3-partial, Revisionsvermerk: „**v1.3-partial (<Datum>):** Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261130-001 B).“ Leitsatz, `[T]`-Aussagen, KN-1/KN-2 bleiben wörtlich. Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: entschieden (Thomas-Entscheidung 02.12.2026) – C1/C2 umgesetzt in v1.1.1-partial; C3 zusammen mit B umsetzen**
   1. **TGT-Kopplungsthese (6.1 zweiter Absatz, IX letzte Zeile, KN-2):** Für „erhöhte elektromagnetische Kopplung hochgespannter TGT-Konformere“ wurde kein Beleg gefunden. Hinweis zur Einordnung: Die gespannten, leicht spaltbaren allosterischen Disulfide sind in der Literatur vor allem −RHStaple-Konfigurationen, nicht TGT. Die These ist Brücke zur `[F]`-Antennen-Hypothese (VII). Ob sie `[T]` bleibt, auf `[S]` gesetzt oder umformuliert wird, entscheidet Thomas.
   2. **§6.3 (MoS₂/WS₂):** Übergangsmetall-Dichalkogenide enthalten keine S–S-Bindungen (Schichten S–Mo–S bzw. S–W–S). Vorschlag: zweiten Satz ersetzen durch „Sie sind keine Proteine und enthalten keine S–S-Bindungen; dass Schwefelarchitekturen informationsverarbeitende Materialeigenschaften tragen, ist hier eine Analogie. `[T]`“ und im IX die Zeile „MoS₂/WS₂ als schwefelbasierte 2D-Halbleiter `[R]`“ belassen. Der Abschnitt dient erkennbar der Brücke zum Werk – Entscheidung Thomas.
   3. **KN-1:** „Die Realwissenschaft der S-S-Bindung … ist hier vollständig dokumentiert.“ stimmt nach B nicht mehr. Vorschlag: „… ist in `DOC:KUE:KUE-SCI-NNNN` dokumentiert; dieses Dokument hält die Brücke zum OTA-Kontext.“ Kuratornotiz – nur mit Zustimmung von Thomas.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261130-001 (neues KUE-Dokument „Disulfidbrücken in Proteinen“); der Backlog `docs/backlog/KUE-FOUNDATION-MINING-2026-09-22.md` führt das Thema bereits als NEW_FOUNDATION.
- `OTA-SCI-0023-2025-DE` (Schwefel/hydrothermale Dämpfe) verweist auf dieses Dokument; keine Änderung nötig.
- KG: Frontmatter führt `KD:PHYS-THERM:N1` und `KD:PHYS-QM:N2`; fachlich näher läge eine Biochemie-Domain (im Bestand z. B. `KD:BIO-BASIC:N2`). Nur Hinweis an `kueper-knowledge-graph`, keine Änderung in diesem Request.
- Vollfassung VII–VIII (nur Drive): offen in `EXT-ECO-OTA-20261107-001` / `EXT-ECO-OTA-20261108-001`; B und C ändern nichts an diesen Abschnitten.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0061 ergänzt.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – C1 und C2 umgesetzt in OTA-SCI-0061 v1.1.1-partial: TGT-Kopplungsthese (6.1, IX) `[T]` → `[S]` mit Kuratornote (kein Beleg, allosterische Disulfide vor allem −RHStaple); 6.3 zweiter Satz als `[T]`-Analogie ohne S–S-Bindungen umformuliert; `epistemicStatus` und Kopftabelle um S ergänzt. C3 entschieden (Wortkorrektur nach Regel 1), aber erst sinnvoll nach B. Offen: A (sofort umsetzbar, nicht Gegenstand dieses Laufs), B nach Merge des KUE-Dokuments aus EXT-OTA-KUE-20261130-001 (noch offen in kueper.com) und C3 (KN-1-Wortlaut) zusammen mit B; nichts davon wartet noch auf Thomas.

Teilweise erledigt: 2026-12-03 (Claude, Ökosystem-Kreislauf) – Punkt A in OTA-SCI-0061-2026-DE v1.2-partial umgesetzt (A.1–A.16 wörtlich; Matthews et al. 1992 mit 20(15), 3821–3830 ergänzt; Version in Frontmatter, Kopftabelle und Fußzeile; Revisionsvermerk). Leitsatz, `[T]`/`[S]`-Aussagen und KN-1/KN-2 unverändert. Offen: B nach Merge des KUE-Dokuments aus EXT-OTA-KUE-20261130-001 (dann v1.3-partial) und C3 zusammen mit B; „Beleg nachtragen“ (Redox-Potential Cystin/Cystein) und die Volltextprüfung von Wang et al. 2016 (§4.2, [1]) bleiben als Prüfhinweise im Dokument.

## Erledigt

Status: done
Erledigt: 2026-12-03 (Ökosystem-Kreislauf, Claude), Branch `claude/OTA-REQ-20261130-001-B`

## Umgesetzt

- Punkt A: OTA-SCI-0061-2026-DE v1.2-partial (2026-12-03).
- Punkt B: OTA-SCI-0061-2026-DE v1.3-partial im vorgeschlagenen Wortlaut. Voraussetzung erfüllt: `KUE-SCI-0236-2026-DE` aus `EXT-OTA-KUE-20261130-001` liegt auf `kueper.com/main`; `KUE-SCI-NNNN` überall durch diese Signatur ersetzt, `relatedDocuments` und `summary` ergänzt. Wang et al. 2016 steht nur noch in KUE, weil §4.2 entfallen ist. In IX bleiben neben den `[R/T]`-, `[T/R]`- und `[S]`-Zeilen auch die `[R]`-Zeilen zu Gold-Thiol-Kontakten und MoS₂/WS₂, weil 6.2/6.3 im Text bleiben und sie nicht Chemie, Konformation, Raman oder Redox-Funktion der S-S-Brücke betreffen.
- Punkt C3: KN-1 zweiter Satz nach dem Vorschlag angepasst (Thomas-Entscheidung 02.12.2026). Leitsatz, `[T]`/`[S]`-Aussagen, KN-2 und die Kuratornote zu 6.1 unverändert.
- Prüfungen: `tools/validate_ota_metadata.py` (nur vorbestehende Warnungen anderer Dokumente), `npm run verify` grün.
