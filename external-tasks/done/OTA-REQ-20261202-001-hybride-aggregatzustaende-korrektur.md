# OTA-REQ-20261202-001 – OTA-SCI-0035-2026-DE (Hybride Aggregatzustände in Metall-Nanopartikeln): Realteil an Leist et al. 2025 angleichen, Literatur korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Erledigt: 2026-12-04
Datum: 2026-12-02
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-02-OTA-SCI-0035-2026-DE.md`
Zuordnung: Teile nach KUE – werkneutraler Realteil sind I, II, III, IV, V, VI, 7.1, das Zitat in 7.2, 8.1 und IX. Werkbezug bleibt vollständig: Kuratoranmerkung, KN-01 bis KN-05, 7.2 „Mechanismus (spekulativ)“, 7.3, 8.2, 8.3 [F]. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261202-001.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261202-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Punkt C.1 wartet auf Thomas (C.2–C.4 entschieden und umgesetzt).
Claude-Status: entschieden – Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0): C.1 kaputte Werkverweise gestrichen (v1.2); C.2–C.4 am 02.12.2026 umgesetzt (v1.1). Offen bleiben nur A und B (normale Bearbeitung).
Erfasst die beiden ungeprüften Einzelangaben zu OTA-SCI-0035-2026 aus `status/quellenpruefung-2026-11.md`.

## Anlass

Abgleich am 2026-12-02 (Belege im Prüfbericht) mit dem Volltext der Originalarbeit (Leist et al. 2025, *ACS Nano*, DOI 10.1021/acsnano.5c08201, PMC12752686) und den Mitteilungen der Universitäten Nottingham (09.12.2025) und Ulm (12.12.2025): Das Dokument folgt den Pressemitteilungen und schmückt Zahlen aus. Falsch bzw. nicht belegt: Schmelzpunkt Pt „~1400 °C“ (richtig ca. 1768 °C), Partikelgröße „1–2 nm“, Schwellen „< 5“ und „5–10“ stationäre Atome, Volumenänderung „~3–5%“, „höchster Young-Modulus aller bekannten Materialien“, „Graphen … reagiert nicht mit Metallen“, Auflösung des amorphen Zustands „durch mechanische Störung“, Finanzierung durch DFG und Royal Society. Nicht gesagt wird, dass der korrallierte Zustand nur für Pt beobachtet wurde. Physics World erschien 2026, nicht 2025; die hexatische Phase ist ohne Originalarbeit zitiert.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. METADATA-Tabelle: „| **Material** | Platin/Palladium/Gold-Nanopartikel auf Graphen |“ → „| **Material** | Platin-, Palladium- und Gold-Nanopartikel auf Graphen (korrallierter Zustand nur bei Platin) |“.
   2. 1.1: „**Finanzierung:** DFG (Deutsche Forschungsgemeinschaft), EPSRC (UK, Grant EP/V000055/1), Royal Society“ → „**Finanzierung:** EPSRC-Programm „Metal Atoms on Surfaces and Interfaces (MASI) for Sustainable Future“ (UK)“.
   3. 1.2: „- Spannung: Niedervoltage (schonend für empfindliche Proben)“ → „- Spannung: 60 bzw. 80 kV (schonend für empfindliche Proben); Auflösung 90 pm bei 60 kV, 76 pm bei 80 kV“.
   4. 1.3: „- **Partikelgröße:** 1–2 nm“ → „- **Partikelgröße:** wenige Nanometer (Pt-Cluster ca. 2–3 nm bei Raumtemperatur; korrallierte Partikel bis ca. 20 nm)“.
   5. 1.3: „- Chemisch inert → reagiert nicht mit Metallen“ → „- Chemisch weitgehend inert – an Fehlstellen gehen Metallatome jedoch Bindungen mit Kohlenstoff ein“.
   6. 2.2: „- Bei **wenigen stationären Atomen** (< 10): Normale Kristallisation“ → „- Bei **wenigen, zufällig verteilten stationären Atomen** (weniger als etwa 10): Kristallisation bleibt möglich“; „- Bei **vielen stationären Atomen** (> 10): Blockierung der Kristallisation“ → „- Bei **mehr stationären Atomen**, besonders am Partikelrand: Kristallisation wird gestört“.
   7. 2.3: „- Normaler Schmelzpunkt: ~1400 °C“ → „- Normaler Schmelzpunkt: ca. 1768 °C“; „- **Corralled Liquid bleibt flüssig bis: 200–350 °C**“ → „- **Corralled Liquid ist bei 350 °C noch flüssig und erstarrt bei ca. 200 °C amorph**“; nach „- Unterkühlung: **>1000 °C**“ neue Zeile „- Beobachtet nur für Platin; Palladium und Gold zeigen diesen Zustand nicht“.
   8. 3.3: „- Sobald der Ring zerstört wird (z.B. durch mechanische Störung), entspannt sich das amorphe Metall und transformiert in normale kristalline Struktur“ → „- Später kristallisiert das amorphe Metall spontan oder unter Anregung durch den Elektronenstrahl; größere korrallierte Partikel (ca. 20 nm) bilden einen kristallinen Kern mit amorpher Hülle“.
   9. 4.1 „**Methode:**“: nach „- Computersimulationen der atomaren Bewegungen“ ergänzen „- LAMMPS mit EAM-Potential (Pt–Pt) und MEAM-Potential (Pt–C); Modell aus Doppellagen-Graphen und 430 Pt-Atomen“. Zeile unter „**Ergebnis:**“: „Die Simulationen bestätigen, dass corralled liquids thermodynamisch metastabil sind – sie können existieren, weil die Aktivierungsenergie für Kristallisation zu hoch ist.“ → „Die Simulationen stützen, dass die eingeschlossene Flüssigkeit metastabil ist; die Autoren sprechen von „frustrierter Nukleation“ \[T\].“
   10. 4.2: „- Kristallisation = Volumenreduktion (~3–5%)“ → „- Kristallisation = Volumenreduktion (festes Pt ist dichter als flüssiges); im Corral entsteht dadurch ein Unterdruck“; „- Graphen ist extrem steif (höchster Young-Modulus aller bekannten Materialien)“ → „- Graphen ist extrem steif (Elastizitätsmodul in der Ebene ca. 1 TPa)“.
   11. 5.2: Tabelle ersetzen durch:
       | Anzahl stationärer Atome | Verhalten |
       |---------------------------|-----------|
       | wenige (weniger als etwa 10), zufällig verteilt | Kristallisation möglich, Atome können als Keim wirken |
       | mehr, besonders am Partikelrand | Kristallisation gestört |
       | geschlossener Ring (Corral) | **Corralled Liquid** (metastabil, nur Pt) |
   12. 6.2: Unter „**Bedeutung:**“ ergänzen: „- Laut Mitteilung der Universität Nottingham erstmals; die Arbeit selbst formuliert: Corralling im Nanomaßstab war bisher nur für Elektronen und Photonen möglich.“
   13. 8.1: „- Hybride Aggregatzustände sind **stabil**, wenn Randbedingungen es erlauben“ → „- Hybride Aggregatzustände können **metastabil** existieren, wenn Randbedingungen es erlauben“.
   14. IX: „Im Dezember 2025 berichtete eine andere Studie über die **hexatische Phase** in 2D-Materialien (Phys.org).“ → „Im Dezember 2025 berichteten Bui et al. (*Science*, Universität Wien) über die **hexatische Phase** in einlagigem Silberiodid zwischen Graphenschichten.“; „- Atome haben orientierte Ordnung (hexagonale Symmetrie), aber keine Positionsordnung“ → „- Atome haben Orientierungsordnung (hexagonale Symmetrie), aber nur kurzreichweitige Positionsordnung“; „- → Nicht fest (keine Gitterplätze), nicht flüssig (keine freie Rotation)“ → „- → Nicht fest (keine Fernordnung der Positionen), nicht flüssig (Bindungswinkel bleiben geordnet)“.
   15. X: Nr. 3 „Platin kann bis zu 350 °C flüssig bleiben – **>1000 °C unter dem normalen Gefrierpunkt**.“ → „Eingeschlossenes Platin ist bei 350 °C noch flüssig – **>1000 °C unter dem normalen Erstarrungspunkt** (ca. 1768 °C).“
   16. QUELLEN:
      - 1. → „Leist, C., Ghaderzadeh, S., Kohlrausch, E. C., Biskupek, J., Norman, L. T., Popov, I., Alves Fernandes, J., Kaiser, U., Besley, E. & Khlobystov, A. N. (2025): Stationary Atoms in Liquid Metals and Their Role in Solidification Mechanisms. *ACS Nano*, online 09.12.2025. DOI: 10.1021/acsnano.5c08201. Open Access: PMC12752686.“ (Band/Heft/Seiten erst nach Prüfung am Verlag wieder einsetzen.)
      - 2. → „University of Nottingham (09.12.2025): „Research reveals new hybrid state of matter where solids meet liquids“. https://www.nottingham.ac.uk/news/research-reveals-new-hybrid-state-of-matter-where-solids-meet-liquids; Nachdruck ScienceDaily 11.12.2025 („Researchers catch atoms standing still inside molten metal“).“
      - 3. → „Universität Ulm (12.12.2025): „Neuer hybrider Aggregatzustand entdeckt“ / „Hybrid state of matter discovered“. https://www.uni-ulm.de/en/university-news/news-details/article/neuer-hybrider-aggregatzustand-entdeckt/“
      - 4. → „Dumé, I. (06.01.2026): „New hybrid state of matter is a mix of solid and liquid“. *Physics World*, IOP Publishing. https://physicsworld.com/a/new-hybrid-state-of-matter-is-a-mix-of-solid-and-liquid/“
      - 5. Graphene-Info: online nicht nachweisbar – nicht entfernen, als „(nicht verifiziert)“ kennzeichnen, bis die URL nachgetragen ist.
      - 6. → „Bui, T. A., Lamprecht, D., Madsen, J., Kurpas, M., Kotrusz, P., Markevich, A., Mangler, C., Kotakoski, J., Filipovic, L., Meyer, J. C., Pennycook, T. J., Skakalova, V. & Mustonen, K. (2025): Hexatic phase in covalent two-dimensional silver iodide. *Science*. DOI: 10.1126/science.adv7915. Preprint arXiv:2501.05759. Mitteilung Universität Wien, 05.12.2025.“
   17. Frontmatter (`epistemicStatus` um „F“ und `review`-Block wurden bei der Begutachtung am 2026-12-02 bereits direkt ergänzt): `summary` → „Hybride Aggregatzustände in Metall-Nanopartikeln: stationäre Atome und eingeschlossene unterkühlte Pt-Flüssigkeit auf Graphen (Leist et al. 2025) [R], Mechanismus und MD-Modell [T], Katalyse- und Werkbezüge [S]/[F].“
   Versionssprung v1.1 (Frontmatter und Kopf), Revisionsvermerk in „REVISIONSVERLAUF“: „2026-xx-xx | v1.1: Realteil an Leist et al. 2025 angeglichen (Schmelzpunkt Pt, Partikelgröße, Schwellen, nur Pt korralliert, Mechanismus, Finanzierung), Literatur und Metadaten korrigiert (OTA-REQ-20261202-001 A).“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):**
   - I bis VI ersetzen durch: „2025 beobachteten Leist et al. (Universität Ulm, University of Nottingham) mit dem SALVE-Mikroskop, dass in geschmolzenen Platin-Nanopartikeln auf Graphen einzelne Atome an Fehlstellen des Graphens fixiert bleiben \[R\]. Bilden diese stationären Atome einen geschlossenen Ring, bleibt die eingeschlossene Platinschmelze noch bei 350 °C flüssig – mehr als 1000 °C unter dem normalen Erstarrungspunkt – und erstarrt schließlich amorph \[R\]. Die Autoren erklären das mit geometrischer Fehlanpassung und behinderter Volumenänderung \[T\]. Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN`.“
   - 7.1 auf einen Satz kürzen („Platin auf Kohlenstoff ist einer der meistverwendeten Katalysatoren; seine Alterung durch Sintern ist ein bekanntes Problem → DOC:KUE:KUE-SCI-NNNN.“); Zitat Alves Fernandes und „Mechanismus (spekulativ)“ in 7.2 sowie 7.3 bleiben.
   - IX auf einen Satz mit Verweis kürzen (Wortlaut nach A, ohne Tabelle); X Nr. 1–6 und 8 auf einen Absatz mit Verweis zusammenfassen.
   - QUELLEN auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ plus Leist et al. 2025 kürzen; OTA-interne Referenzen bleiben. Kuratoranmerkung, KN-01 bis KN-05, 8.1 bis 8.3 bleiben wörtlich (in der Fassung nach A).
   - Versionssprung v1.2, Revisionsvermerk „<Datum> | v1.2: Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261202-001 B).“ Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: C.1–C.4 entschieden (Thomas, 02.12.2026); C.2–C.4 in v1.1, C.1 (streichen) in v1.2 umgesetzt:**
   1. Kaputte Werkverweise: `OTA-TEC-0030-2026-DE` („Nanokatalysatoren für Mars-Infrastruktur“, in 7.3 und VERWANDTE DOKUMENTE) und `OTA-TEC-0002-2095-DE` („Tesla-Resonanz-Module“, QUELLEN 9 und VERWANDTE DOKUMENTE) existieren nicht. Thomas entscheidet: auf vorhandene Dokumente umstellen (Tesla-Resonanz-Module werden andernorts als OTA-TEC-0029-2048/-2091 geführt, OTA-TEC-0030-2091-DE ist „Molekulare Spektroskopie für Mars-Exploration“), als geplant kennzeichnen oder streichen.
   2. KN-02: „Eine Flüssigkeit, die 1000 Grad unter ihrem Gefrierpunkt stabil bleibt, sollte nach klassischer Thermodynamik nicht existieren.“ – Unterkühlung ist mit der klassischen Thermodynamik verträglich (metastabil, kinetisch gehemmt). Kuratornotiz, bleibt; Thomas entscheidet, ob „stabil“ → „metastabil“ und der Halbsatz abgeschwächt wird.
   3. Kuratoranmerkung: „erweiterten … diese Kategorien um eine vierte: **hybride Aggregatzustände**“ ist stärker als Arbeit und Mitteilungen („may herald a new form of matter“); Kopfwort „Kanonisch“ vs. `status: AKTIV`. Setzung, bleibt; nur Hinweis.
   4. Abschnitt VII trägt den Marker [S], enthält aber in 7.1 und im Zitat 7.2 belegte Realaussagen. Vorschlag: Marker auf „[R] Kontext / [S] Spekulativ“ teilen – berührt die Werkroadmap, daher Thomas.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261202-001 (neues KUE-Dokument „Stationäre Atome und eingeschlossene unterkühlte Metallschmelzen auf Graphen“).
- `OTA-FND-0012-2026-DE`, `OTA-SCI-0044-2026-DE`, `OTA-RED-0022-MULTI-DE` verweisen auf OTA-SCI-0035 (Grenzflächen-Physik); keine Änderung nötig.
- Andere Repositories: keine direkte Wirkung erkannt.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0035-2026 aktualisiert.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – C.2–C.4 in OTA-SCI-0035-2026-DE v1.1 umgesetzt: KN-02 „stabil“ → „metastabil“, Thermodynamik-Halbsatz korrigiert; Kuratoranmerkung an „may herald a new form of matter“ angeglichen; Marker VII geteilt („[R] Kontext / [S] Spekulativ“); Kopf „Status: Aktiv“ entspricht Frontmatter (Regel 2). Offen: C.1 kaputte Werkverweise OTA-TEC-0030-2026-DE und OTA-TEC-0002-2095-DE (wartet auf Thomas); A und B normale Bearbeitung (A dann v1.2).

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – C.1 in OTA-SCI-0035-2026-DE v1.2 umgesetzt: kaputte Werkverweise OTA-TEC-0030-2026-DE (7.3, VERWANDTE DOKUMENTE) und OTA-TEC-0002-2095-DE (QUELLEN 9, VERWANDTE DOKUMENTE) gestrichen, Revisionsvermerk ergänzt. Offen: A und B normale Bearbeitung (A dann v1.3, B erst nach KUE-Merge); nichts mehr wartet auf Thomas.

Hinweis: 2026-12-04 (Claude, Ökosystem-Kreislauf) – EXT-OTA-KUE-20261202-001 erledigt, `KUE-SCI-0250-2026-DE` v0.1 in `kueper.com/main`. Für Punkt B gilt `NNNN` = `0250`. Offen: Punkte A und B.

## Erledigt

2026-12-04 – Claude (Begutachtung, ECO-ARC-0038 §3b), Branch `claude/review-2026-12-04`; Voraussetzung KUE-SCI-0250-2026-DE v0.1 in `kueper.com/main` erfüllt.

- **A** in OTA-SCI-0035-2026-DE v1.3: A.1–A.17 im vorgeschlagenen Wortlaut (Versionsnummer um zwei verschoben, weil C bereits v1.1/v1.2 belegte).
- **B** in v1.4: I–VI durch die vorgeschlagene Kurzfassung ersetzt (neue Sammelüberschrift „I.–VI. Realgrundlage (Kurzfassung)“; KN-01 bis KN-04 wörtlich erhalten), 7.1 auf einen Satz, IX auf einen Satz mit Verweis (Wortlaut nach A), X Nr. 1–6 und 8 zu einem Absatz, Nr. 7 bleibt; QUELLEN auf Realgrundlage plus Leist et al. 2025 gekürzt, OTA-interne Referenzen bleiben.
- Unverändert: Kuratoranmerkung, 7.2, 7.3, VIII (8.1 in der Fassung nach A), KN-05, Werkverweise, `relatedDocuments`.
- `npm run verify` grün.
