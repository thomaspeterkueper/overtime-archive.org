# OTA-REQ-20261126-004 – OTA-SCI-0063-2026-DE (Belousov-Zhabotinsky-Reaktion): Quellen und Realteil korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-11-26
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-26-OTA-SCI-0063-2026-DE.md`
Zuordnung: Teile nach KUE – I (ohne Leitsatz), II 2.1–2.2 (ohne den Absatz „Das Motiv: …“), III, IV, 5.1 und die Zeilen 2–3 von IX sind werkneutraler Realteil; Werkbezug liegt im Leitsatz von I, im Motiv-Absatz von 2.2, in 5.2, VI, VII, VIII, IX Zeile 1 und XI. Neues KUE-Dokument „Belousov-Zhabotinsky-Reaktion“ per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261126-004.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261126-004 in `kueper.com/main` gemergt ist (Signatur dort vergeben: `KUE-SCI-0228-2026-DE`, im Folgenden `KUE-SCI-NNNN`). Punkt C wartet auf Thomas.
Claude-Status: entschieden – Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0)
Erfasst den Eintrag zu OTA-SCI-0063 aus `OTA-REQ-20261106-quellenpruefung.md` (2 fehlerhafte Angaben).

## Anlass

Abgleich am 2026-11-26 (Belege im Prüfbericht): zwei Literaturangaben fehlerhaft (Quellenprüfung 2026-11: Oregonator-DOI, Autorenreihenfolge Nicolis & Prigogine); zweite Einreichung Belousovs falsch datiert (1957 statt 1955); internationale Rezeption kam über Prag 1968, nicht über die Arbeit von 1964; „Ferricinium“ ist falsch (richtig: Ferriin); die BZ-Muster sind keine Turing-Muster; die Behauptung „nur offenes System“ und „kein Schrittmacher / keine zentrale Quelle“ ist ungenau. Neu seit Erstellung: programmierbare BZ-Prozessoren (Sharma et al. 2024, Nat. Commun.).

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. X, [4]: DOI „10.1063/1.1281288“ (Text und Link) ersetzen durch „10.1063/1.1681288“ (`https://doi.org/10.1063/1.1681288`). In 3.3 ist die DOI bereits richtig.
   2. X, [5]: „Prigogine, I. & Nicolis, G. (1977). *Self-Organization in Non-Equilibrium Systems: From Dissipative Structures to Order Through Fluctuations*. New York: Wiley.“ ersetzen durch „Nicolis, G. & Prigogine, I. (1977). *Self-Organization in Nonequilibrium Systems: From Dissipative Structures to Order through Fluctuations*. New York: Wiley.“ Kommentar „Dissipativen Strukturen“ → „Dissipative Strukturen“. In 4.2 das Zitat entsprechend auf „Nicolis, G. & Prigogine, I. (1977) …“ umstellen; „[Nobelpreis Chemie 1977]“ → „[Nobelpreis Chemie 1977 an Prigogine]“.
   3. 2.1: „Belousov reichte seine Befunde 1951 und erneut 1955 zur Publikation ein.“ → „Belousov reichte seine Befunde 1951 ein; die Arbeit wurde abgelehnt. 1957 reichte er eine erweiterte Fassung bei einer anderen Zeitschrift ein; der Herausgeber verlangte eine Kürzung auf eine kurze Mitteilung, worauf Belousov verzichtete.“ Das eingerückte Zitat „Chemische Reaktionen können nicht …“ einleiten mit „Sinngemäß (Paraphrase, kein Wortlaut):“.
   4. 2.1, Satz „Periodische Reaktionen widersprechen dem zweiten Hauptsatz nicht, wenn das System offen ist und kontinuierlich Energie und Materie austauscht.“ → „Periodische Reaktionen widersprechen dem zweiten Hauptsatz nicht: Nicht die Ausgangsstoffe und Produkte pendeln, sondern Zwischenprodukte, während die freie Enthalpie insgesamt abnimmt. Ein geschlossenes System fern vom Gleichgewicht kann vorübergehend oszillieren; dauerhafte Oszillationen erfordern ein offenes System mit ständigem Zu- und Abfluss.“ Folgesatz bleibt.
   5. 2.1, Satz „Belousov veröffentlichte seine Beobachtung 1959 in einem schwer zugänglichen russischen Tagungsband.“ → „Belousov veröffentlichte seine Beobachtung 1959 als Kurzfassung in einem nicht begutachteten Abstract-Band zur Strahlenmedizin (Band datiert 1958).“
   6. 2.2: „Ab 1961 systematisierte **Anatol Zhabotinsky** (Moskau) die Reaktion, reproduzierte sie, variierte die Parameter und legte den ersten mechanistischen Rahmen vor. Seine Publikation von 1964 war der Durchbruch für die internationale Rezeption.“ → „Ab 1961 untersuchte **Anatol Zhabotinsky**, damals Doktorand an der Moskauer Staatsuniversität, auf Anregung von S. E. Schnoll die Reaktion, ersetzte Zitronensäure durch Malonsäure, identifizierte Bromid als Inhibitor und legte 1964 einen ersten qualitativen Mechanismus vor. International bekannt wurde die Reaktion erst durch die Konferenz über biologische und biochemische Oszillatoren in Prag 1968 und deren englischsprachigen Tagungsband. 1980 erhielten Belousov (postum, gestorben 1970), Zhabotinsky und Kollegen den Leninpreis.“ Der Absatz „Das Motiv: …“ bleibt unverändert.
   7. 3.1: „Ferroin: rot / Ferricinium: blau“ → „Ferroin: rot / Ferriin: blau“.
   8. 3.2: „den ersten vollständigen Mechanismus der BZ-Reaktion“ → „den ersten detaillierten Mechanismus der BZ-Reaktion, der seither mehrfach verfeinert wurde“.
   9. 3.3: „fünf Reaktionsschritten“ → „fünf Reaktionsschritten mit drei variablen Konzentrationen“; „Oscillationseigenschaften“ → „Oszillationseigenschaften“; „Das Oregonator ist“ → „Der Oregonator ist“.
   10. 4.1, Absatz „Diese Strukturen haben **keine zentrale Quelle**: Die Wellen entstehen lokal aus Konzentrationsschwankungen …“ → „Diese Strukturen haben **keine übergeordnete Steuerung**: Konzentrische Wellen gehen von lokalen Schrittmacherzentren aus – meist Heterogenitäten wie Staubteilchen, Gasbläschen oder Gefäßränder –, Spiralen rotieren selbsterhaltend um einen Kern. Von dort breiten sie sich in das umgebende erregbare Medium aus; global kohärente Muster entstehen aus lokalen Wechselwirkungen.“ Marker `[R]` bleibt.
   11. 5.1, erster Spiegelstrich „keinen Schrittmacher, der den Takt vorgibt“ → „keinen äußeren Taktgeber; lokale Schrittmacherzentren entstehen zufällig an Störstellen und sind selbst Teil des Mediums“.
   12. 4.3, „**Geologisch:** Liesegang-Ringe (periodische Ausfällung in Gelmatrix)“ → „**Fällungsmuster (auch in Gesteinen):** Liesegang-Ringe (periodische Ausfällung in Gelmatrix; verwandtes Reaktions-Diffusions-Phänomen, aber keine Oszillation im BZ-Sinn)“.
   13. Frontmatter `summary`: „Turing-artige Musterbildung“ → „Wellen und Spiralen in erregbaren Medien“ (Turing-Muster wurden erst 1990 im CIMA-System und 2001 in der BZ-Reaktion in AOT-Mikroemulsion nachgewiesen).
   14. X, [1]: „A periodic reaction and its mechanism. In: *Sbornik Referatov po Radiatsionnoi Meditsine* (Sammlung von Abstracts zur Strahlenmedizin), S. 145–147. Moscow: Medgiz.“ → „Periodičeski dejstvujuščaja reakcija i ee mechanizm [Eine periodisch ablaufende Reaktion und ihr Mechanismus]. In: *Sbornik referatov po radiacionnoj medicine* [Sammlung von Abstracts zur Strahlenmedizin] za 1958 god, S. 145. Moskau: Medgiz, 1959.“ Kommentar „Russischsprachiger Tagungsband“ → „Russischsprachiger Abstract-Band, nicht begutachtet“. Englische Übersetzung ergänzen: „Englisch in: Field, R.J. & Burger, M. (Hg.) (1985). *Oscillations and Traveling Waves in Chemical Systems*. New York: Wiley.“
   15. X ergänzen: „[7] Zhabotinsky, A.M. (1964). Periodičeskie okislitel'nye reakcii v židkoj faze [Periodische Oxidationsreaktionen in flüssiger Phase]. *Doklady Akademii Nauk SSSR*, 157, 392–395.“ und „[8] Epstein, I.R., Pojman, J.A. & Steinbock, O. (2006). Introduction: Self-organization in nonequilibrium chemical systems. *Chaos*, 16, 037101. DOI 10.1063/1.2354477.“ und „[9] Zaikin, A.N. & Zhabotinsky, A.M. (1970). Concentration wave propagation in two-dimensional liquid-phase self-oscillating system. *Nature*, 225, 535–537. DOI 10.1038/225535b0.“
   16. X, [6]: Herausgeber ergänzen: „In: Field, R.J. & Burger, M. (Hg.), *Oscillations and Traveling Waves in Chemical Systems*. New York: Wiley, S. 93–144.“ (Seiten nicht online bestätigt – Vermerk „Seiten ungeprüft“ anfügen).
   Versionssprung v1.1, Revisionsvermerk: „2026-xx-xx | v1.1: Quellen (Field & Noyes 1974 DOI, Nicolis & Prigogine 1977, Belousov 1959) und Realteil korrigiert (Einreichung 1957, Prag 1968, Ferriin, Schrittmacherzentren, geschlossenes vs. offenes System), Zhabotinsky 1964b, Zaikin & Zhabotinsky 1970, Epstein et al. 2006 ergänzt (OTA-REQ-20261126-004 A).“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):** Abschnittsüberschriften I–V bleiben (Querverweise aus OTA-NAR-0004 und OTA-FND-0023). Ersetzen:
   - I, die beiden Absätze vor dem Leitsatz durch: „Die Belousov-Zhabotinsky-Reaktion ist eine reproduzierbare oszillierende Reaktion fern vom Gleichgewicht: Ohne äußeren Taktgeber wechselt die Lösung periodisch die Farbe, in dünner Schicht bilden sich Wellen und Spiralen. Belousovs Erstbeschreibung wurde abgelehnt; heute ist die Reaktion ein Standardsystem der nichtlinearen Dynamik. `[R]` Einzelheiten: `DOC:KUE:KUE-SCI-NNNN`.“ Der Leitsatz bleibt wörtlich.
   - II, 2.1 und 2.2 bis vor „Das Motiv: …“ durch: „Belousov beobachtete Anfang der 1950er Jahre periodische Farbwechsel in einer Lösung aus Bromat, Zitronensäure und Cersalz. Zwei Einreichungen (1951, 1957) scheiterten am Einwand, eine solche Reaktion sei unmöglich; er veröffentlichte 1959 nur eine Kurzfassung in einem Abstract-Band. Ab 1961 untersuchte Zhabotinsky die Reaktion systematisch; international bekannt wurde sie nach der Prager Oszillatoren-Konferenz 1968. `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“ Der Absatz „Das Motiv: …“ bleibt wörtlich; die Überschrift „II. HISTORISCHER AUSGANG: ABLEHNUNG ALS MUSTER `[R-Anker]`“ bleibt.
   - III (3.1–3.3) durch: „Bromat oxidiert Malonsäure; ein Metallkatalysator (Cer oder Ferroin) wechselt dabei periodisch seinen Redoxzustand. Den Wechsel zwischen bromidkontrollierter und autokatalytischer Phase beschreibt der FKN-Mechanismus (Field, Körös & Noyes 1972), vereinfacht im Oregonator (Field & Noyes 1974). `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“
   - IV (4.1–4.3) durch: „In dünner, ungerührter Schicht entstehen konzentrische Wellen um zufällige Schrittmacherzentren und rotierende Spiralen – ohne übergeordnete Steuerung, getragen vom ständigen Abbau freier Enthalpie (dissipative Struktur im Sinne Prigogines). Verwandte Wellen gibt es bei Dictyostelium, in Eizellen und im Herzmuskel. `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“ Die Zeile „ENSO-Zyklen als mögliche makroskopische Analogie `[T]`“ bleibt als eigener Satz.
   - 5.1 durch: „Das Muster der BZ-Reaktion entsteht aus lokalen Reaktionsregeln und Diffusion; es gibt keinen äußeren Taktgeber und keine Instanz, die das Muster entwirft. `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“ 5.2 bleibt wörtlich.
   - IX: Zeilen 2 und 3 durch eine Zeile „Bifurkationen, Spiralwellen in Hirngewebe → `DOC:KUE:KUE-SCI-NNNN`“ ersetzen; Zeile 1 (Soziophysik) bleibt.
   - Kopftabelle: „**kueper.com-Status:** Publikationsfähig (Abschnitte I–VII)“ → „**Realgrundlage:** `DOC:KUE:KUE-SCI-NNNN`“.
   - X: auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ plus [1], [3], [4], [5] kürzen.
   - Versionssprung v1.2, Revisionsvermerk „<Datum>: Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261126-004 B).“ VI, VII, VIII und XI bleiben wörtlich. Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: entschieden (Thomas-Entscheidung 02.12.2026)** – Setzung und Kuratornotizen stützen sich auf „keinen Ursprungspunkt der Welle“ (8.2, `[F mit R-Anker]`) und „versucht, den Ursprung zu lokalisieren – und findet keinen“ (8.3). Real gehen BZ-Zielwellen von lokalen Schrittmacherzentren aus (meist zufällige Störstellen), Spiralen rotieren um einen Kern. Das Motiv trägt weiter, wenn es auf „kein Urheber, keine Absicht“ statt „kein Ursprung“ zielt. Vorschlag für 8.2: „In der BZ-Reaktion gibt es keinen Ursprungspunkt der Welle.“ → „In der BZ-Reaktion hat die Welle keinen Urheber: Wo sie beginnt, entscheidet eine zufällige Störstelle, keine Absicht.“ 8.3 und KN-2 (Gutachter als „Gleichgewichtsmodell“) sowie VII (Tabelle `[R-Anker]`) bleiben bis zur Entscheidung unberührt; die Formulierung „Belousovs Gutachter übersahen die Nichtgleichgewichts-Bedingung“ ist mit der Quellenlage vereinbar.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261126-004 (neues KUE-Dokument Belousov-Zhabotinsky-Reaktion).
- `OTA-NAR-0004-2026-DE` (§3.3 „Ordnung ohne Zentrum“) und `OTA-FND-0023-2026-DE` (Kap. 22–27, Motivtabelle) nutzen das BZ-Motiv; bei ihrer nächsten Begutachtung mit Punkt C abgleichen.
- `OTA-SCI-0062-2026-DE` (Mpemba) hat mit `KUE-SCI-0203` bereits ein KUE-Gegenstück; Querverweis im neuen KUE-Dokument.

## Umgesetzt

2026-11-30, Claude (Ökosystem-Kreislauf), auf Anstoß von `EXT-KUE-OTA-20261127-005`:

- **Punkt A** vollständig: OTA-SCI-0063 v1.1 (A1–A16, Revisionsverlauf neu angelegt, da das Dokument bisher keinen hatte).
- **Punkt B** vollständig mit `KUE-SCI-0228-2026-DE`: OTA-SCI-0063 v1.2; I (ohne Leitsatz), II bis vor „Das Motiv“, III, IV, 5.1, IX Zeilen 2–3, Kopftabelle und X wie vorgegeben gekürzt; Überschriften I–V, Leitsatz, Motiv-Absatz, 5.2, VI, VII, VIII und XI unverändert. Zusätzlich die Frontmatter-`summary` auf Kurzfassung und Werkbezüge umgestellt.
- Hinweis aus EXT-KUE-OTA-20261127-005 zu Huang et al. 2004 (*Journal of Neuroscience* 24(44), 9897–9902 statt *Neuron*): In OTA-Dokumenten ist Huang et al. 2004 nicht zitiert; die Zeile zu Spiralwellen im Hirngewebe verweist jetzt auf KUE-SCI-0228, wo die korrekte Angabe steht. Nichts weiter zu ändern.
- **Punkt C** offen, wartet auf Thomas.

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

- C, 8.2: „In der BZ-Reaktion gibt es keinen Ursprungspunkt der Welle.“ → „In der BZ-Reaktion hat die Welle keinen Urheber: Wo sie beginnt, entscheidet eine zufällige Störstelle, keine Absicht.“ (OTA-SCI-0063 v1.3).
- C, 8.3: Zuvas vergebliche Ursprungssuche ist Handlung und bleibt wörtlich `[F]`; Kuratorische Markierung zum realen Stand ergänzt (Schrittmacherzentren an zufälligen Störstellen, Spiralen um einen Kern; Ausgangsort ja, Urheber nein).
- KN-2 und VII bleiben unverändert („falsches Modell“/Gleichgewichtsmodell ist mit der Quellenlage vereinbar).
