# OTA-REQ-20261119-002 – OTA-SCI-0020-2026-DE (Relikt-Fenster): Realteil auf Verweise nach KUE kürzen und Quellen korrigieren

Status: done
Datum: 2026-11-19
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-19-OTA-SCI-0020-2026-DE.md`
Zuordnung: Teile nach KUE – Zhurong (§I.1): KUE-Gegenstück vorhanden (`DOC:KUE:KUE-SCI-0202-2026-DE`); Prudhoe Dome (§I.2): neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261119-001.md`. Relikt-Fenster-Synthese (§I.3), Spekulativteil (§II, inkl. Frequenz-Hypothese/AVI) und Transferteil (§III) bleiben.
Voraussetzung: Punkte A und C: `KUE-SCI-0202-2026-DE` (mindestens v0.1) in `kueper.com/main` – erfüllt (Stand 2026-11-19). Punkt B erst, wenn das neue KUE-Dokument aus EXT-OTA-KUE-20261119-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben: `KUE-SCI-0213-2026-DE`; im Folgenden `KUE-SCI-NNNN`). Punkt D zusammen mit B. Punkt E wartet auf Thomas.
Teilweise erledigt: 2026-11-20 – Punkte A und C umgesetzt in OTA-SCI-0020 v1.1 durch die Begutachtung (ECO-ARC-0038 §3b; KUE-SCI-0202 in `kueper.com/main`). Offen: B und D (warten auf das KUE-Dokument aus EXT-OTA-KUE-20261119-001), E (wartet auf Thomas).
Teilweise erledigt: 2026-11-22 – Punkte B und D umgesetzt in OTA-SCI-0020 v1.2 durch die Begutachtung (ECO-ARC-0038 §3b; KUE-SCI-0213 v0.1 in `kueper.com/main`). Offen bleibt nur Punkt E (wartet auf Thomas).
Erfasst die Punkte zu OTA-SCI-0020 aus `OTA-REQ-20261106-quellenpruefung.md`.

## Anlass

§I stützt sich ausschließlich auf Presseartikel. Prüfung am 2026-11-19: Zhurong-Angaben sind in KUE-SCI-0202 geprüft (Liu, Yan & Qin, National Science Review, 2026: etwa 4 m mächtige, fein geschichtete Lage, etwa 750 Mio. Jahre). Prudhoe Dome: Primärquelle Walcott-George et al., Nature Geoscience, 05.01.2026 – 509 m Bohrung, Lumineszenzalter 7,1 ± 1,1 ka, Sommer 3–5 °C wärmer. Die Angaben „25 % zusätzlicher Massenverlust / 1,4 m Meeresspiegeläquivalent“ und „heute wärmste Werte seit 6.800–7.800 Jahren“ sind in Primärquelle und Mitteilungen nicht zu finden.

## Gewünschte Änderung

A. **§I.1 „Spätwasser auf dem Mars“** – den Sachteil bis einschließlich „… um mehrere hundert Millionen Jahre nach hinten.“ ersetzen durch:
   > Der chinesische Rover Zhurong (gelandet im Mai 2021 in Utopia Planitia) fand mit Bodenradar in den obersten Metern eine rund 4 m mächtige, fein geschichtete Lage, die als Ablagerung in flachem Wasser im mittleren bis späten Amazonium gedeutet wird – etwa 750 Mio. Jahre (Liu, Yan & Qin, National Science Review, 2026). `[R]` Messung, `[I]` Deutung. Episodische Wasseraktivität im Amazonium wurde schon zuvor diskutiert; neu ist der Radarnachweis einer sedimentären Lage dieses Alters. Daten, Quellen und Einordnung: `DOC:KUE:KUE-SCI-0202-2026-DE`.
   Die beiden folgenden Aufzählungen zur Habitabilität („Auch nach der großen Phase …“, „Solche Fenster könnten Reliktbiosphären …“) und der Schlussabsatz („Zhurong liefert damit einen Beleg …“) bleiben; im Schlussabsatz „einen Beleg dafür“ → „einen Hinweis darauf“ (KUE führt die Deutung als `[I]`).
B. **§I.2 „Frühes Holozän: Prudhoe Dome“** – den Sachteil bis einschließlich „… über Jahrtausende eisfrei zu halten.“ ersetzen durch:
   > Unter der heute etwa 500 m dicken Eiskappe Prudhoe Dome in Nordwestgrönland zeigen Lumineszenzalter der Sedimente, dass der Untergrund vor 7,1 ± 1,1 Tausend Jahren Tageslicht sah – die Kappe war im frühen Holozän vollständig abgeschmolzen. Die Sommertemperaturen lagen damals nach Paläodaten etwa 3–5 °C über heute, ein Bereich, den Projektionen bis 2100 erreichen (Walcott-George et al., Nature Geoscience, 2026). `[R]` Messung, `[I]` Deutung, `[H]` Zukunftsvergleich. Daten, Quellen und Einordnung: `DOC:KUE:KUE-SCI-NNNN`.
   Der Schlussabsatz („Prudhoe Dome ist somit ein Beispiel …“) bleibt.
C. **Quellennachweis** – Nr. 1–5 ersetzen durch „Zhurong: siehe `DOC:KUE:KUE-SCI-0202-2026-DE`“; Nr. 13 → „Bader, J. et al. (2020): Global temperature modes shed light on the Holocene temperature conundrum. *Nature Communications* 11“; Nr. 16 → „Kite, E. S., Tutolo, B. M., Turner, M. L. et al. (2025): Carbonate formation and fluctuating habitability on Mars. *Nature* 643, 60–66“.
D. **Mit B:** Quellennachweis Nr. 6–10 ersetzen durch „Prudhoe Dome: Walcott-George, C. K. et al. (2026), Nature Geoscience, DOI 10.1038/s41561-025-01889-9; siehe `DOC:KUE:KUE-SCI-NNNN`“. Frontmatter `summary` (nennt fälschlich „kosmologische Beobachtungen“) ersetzen durch „Relikt-Fenster: spätes Wasser auf dem Mars (Zhurong) und holozäne Enteisung des Prudhoe Dome als Realanker [R/I], Relikt-Fenster-Taxonomie und Frequenz-Hypothese [S], Transfer in die Werke [T/W]; Realteile in KUE-SCI-0202 und KUE-SCI-NNNN.“ Versionssprung (A/C allein: v1.1; mit B/D: v1.2), Revisionsvermerk: „<Datum>: Realteil nach DOC:KUE:KUE-SCI-0202-2026-DE (und KUE-SCI-NNNN) ausgelagert, Quellen korrigiert (OTA-REQ-20261119-002).“ Nicht stärker kennzeichnen als KUE.

## Wartet auf Thomas

E. Claude-Status: wartet auf Thomas
   - **Kuratorische Notiz** und Abstract: „verknüpft zwei reale Fallstudien … vollständige Abschmelzung“ – korrekt; „Status: Kanonisch“ in der Kopfzeile gegenüber Frontmatter `status: AKTIV` klären.
   - **Tags** („Magnetfeld“, „Kosmologie“) passen nicht zum Inhalt; Vorschlag: „Mars“, „Grönland“, „Holozän“, „Habitabilität“ ergänzen, „Magnetfeld“/„Kosmologie“ prüfen.
   - Spekulativteil §II.4 bleibt unverändert (AVI-Bezug, eigenes Modell).

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261119-001 (neues Dokument Prudhoe Dome; Ergänzung KUE-SCI-0202 um Kite et al. 2025).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0020 ergänzt.

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

- Kopfzeile „Status: Aktiv“ war bereits an Frontmatter angeglichen (geprüft); Kuratorische Notiz und Abstract korrekt, unverändert.
- Tags in OTA-SCI-0020 v1.3: „Mars“, „Grönland“, „Holozän“, „Habitabilität“ ergänzt; „Magnetfeld“ und „Kosmologie“ entfernt (im Text ohne Bezug); „AVI“, „Resonanz“ bleiben.
- §II.4 (AVI-Bezug, eigenes Modell) unverändert.
