# OTA-REQ-20261204-004 – OTA-TEC-0030-2091-DE (Molekulare Spektroskopie für Mars-Exploration): Realteil korrigieren und auf Verweis nach KUE kürzen, Literatur präzisieren

Status: open (Punkte A und B umgesetzt, Punkt C wartet auf Thomas)
Datum: 2026-12-04
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-04-OTA-TEC-0030-2091-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – der einzige [R]-Abschnitt 1.1 (Nachweis von 2,5-Cyclohexadien-1-thion) ist in `DOC:KUE:KUE-SCI-0247-2026-DE` (v0.1, in `kueper.com/main`) vollständig und korrigiert enthalten. 1.2, II [T], III [S]/[S/F]/[F], IV und KN-V.1 sind Extrapolation bzw. Setzung und bleiben OTA.
Voraussetzung: Punkte A und B sofort umsetzbar (KUE-SCI-0247 v0.1 liegt in `kueper.com/main`). Punkt C: **Claude-Status: wartet auf Thomas** (Werkverweis, dessen Ziel unklar ist). KN-V.1 und alle [T]/[S]/[F]-Abschnitte bleiben wörtlich.
Erfasst die drei Einträge zu OTA-TEC-0030-2091-DE aus `OTA-REQ-20261106-quellenpruefung.md` (3 zu ungenau: Araki et al. 2026, NASA MEP ISRU Roadmap, ESA ExoMars Reports).

## Anlass

Abschnitt 1.1 übernimmt Fehler, die bei OTA-SCI-0026 (Prüfbericht 2026-12-01) korrigiert wurden: Die „zweistufige Methodik“ (Laborspektrum, dann Suche im Radiosurvey) ist seit Jahrzehnten Standardverfahren der Astrochemie und wurde 2026 nicht „etabliert“ und nicht „zum Goldstandard“. Die 92 Linien sind Labormessungen (8–40 GHz, Chirped-Pulse-Fourier-Transform-Mikrowellenspektroskopie, Erzeugung in einer Entladung von Thiophenol), keine „Synthese“ im präparativen Sinn; im Survey (Yebes 40 m, IRAM 30 m) wurden 22 weitgehend unvermischte Merkmale ausgewertet, nicht „Archivdaten“. Die Literatur 2 und 3 bezeichnet kein identifizierbares Dokument.

## Gewünschte Änderung

A. **Abschnitt 1.1 auf Grundinformation mit Verweis kürzen (ECO-ARC-0038 §3a; sofort umsetzbar).** Überschrift „1.1 Die Araki-Methodik“ und die Zeile „[R] Real -- Empirisch dokumentiert“ bleiben. Text von „Im Januar 2026 etablierte …“ bis „… Weltraum.“ ersetzen durch:
   > 2026 berichteten Mitsunori Araki (MPE Garching) und Kollegen den Nachweis von 2,5-Cyclohexadien-1-thion (C₆H₆S) in der Molekülwolke G+0,693–0,027 nahe dem galaktischen Zentrum, rund 27.000 Lichtjahre entfernt. Das Vorgehen folgt dem Standardverfahren der Astrochemie: Zuerst wird das Rotationsspektrum im Labor gemessen (hier 92 Linien zwischen 8 und 40 GHz), dann werden die Linien in einem tiefen Radiosurvey gesucht (Yebes-40-m- und IRAM-30-m-Teleskop). Mit 13 Atomen ist 2,5-CT das größte bisher interstellar nachgewiesene schwefelhaltige Molekül.^¹^ Einzelheiten: `DOC:KUE:KUE-SCI-0247-2026-DE`.

B. **LITERATUR (sofort umsetzbar):**
   1. ¹ → „Araki, M. et al. (2026): *Nature Astronomy* 10, 401, DOI 10.1038/s41550-025-02749-7; Realgrundlage `DOC:KUE:KUE-SCI-0247-2026-DE`; Werkbezug OTA-SCI-0026-2026-DE.“
   2. ² „NASA Mars Exploration Program (2020-2025). ISRU Technology Roadmap.“ und ³ „ESA (2023). ExoMars Mission Reports: Molecular Detection Systems.“ bezeichnen kein identifizierbares Dokument und werden im Text nicht zitiert. Ersetzen durch reale Anker für Mars-In-situ-Spektroskopie (Titel und Fundstellen vor Übernahme am Verlag bestätigen):
      - Wiens, R. C. et al. (2021): The SuperCam Instrument Suite on the NASA Mars 2020 Rover: Body Unit and Combined System Tests. *Space Science Reviews* 217, 4.
      - Bhartia, R. et al. (2021): Perseverance's Scanning Habitable Environments with Raman and Luminescence for Organics and Chemicals (SHERLOC) Investigation. *Space Science Reviews* 217, 58.
      - Goesmann, F. et al. (2017): The Mars Organic Molecule Analyzer (MOMA) Instrument. *Astrobiology* 17(6–7), 655–685.
      - Ergänzend `DOC:KUE:KUE-SCI-0184-2026-DE` (Planetare Raman-Spektroskopie).
      Lässt sich ein Eintrag nicht bestätigen, ohne Band/Seiten übernehmen; die Nummern ² und ³ entfallen dann, wenn kein Ersatz bestätigt ist.
   3. Versionssprung v1.1 (Frontmatter, Kopftabelle „Version“), Revisionsvermerk: „<Datum>: v1.1 – Abschnitt 1.1 korrigiert und auf Grundinformation mit Verweis DOC:KUE:KUE-SCI-0247-2026-DE gekürzt; Literatur präzisiert (OTA-REQ-20261204-004 A/B).“ Nicht stärker kennzeichnen als KUE (dort Status Entwurf, Zeitschriftenfassung nicht am Volltext geprüft).

C. **Claude-Status: wartet auf Thomas** – VERWANDTE DOKUMENTE nennt „OTA-TEC-0029-2048-DE | Tesla-Resonanz-Module | Mars-Energiesysteme“. OTA-TEC-0029-2048-DE heißt „Quantensensorik & KI-Integration für LOD-Validierung“, OTA-TEC-0029-2026-DE „Thermische Dioden …“. Welches Dokument gemeint ist (oder ob der Verweis nach der Regel „Kaputte Werkverweise“ gestrichen wird), entscheidet Thomas.

## Nicht Teil dieses Requests

1.2 (Tabelle Stand 2026: „2 m³“, „CPU-basiert“, „~350 Moleküle“) ist unmarkiert. Bei einer späteren Fassung prüfen, ob die Werte als [R] belegt (CDMS „Molecules in Space“) oder als [T] gekennzeichnet werden; II.2 vermischt Gasphasen-Rotationsspektren mit Festkörper-Mineralsignaturen – das betrifft die [T]-Extrapolation und bleibt hier unverändert. Kopfzeile „Status: Kanonisch“ gegenüber Frontmatter `AKTIV` wird wie in anderen OTA-Dokumenten nicht angefasst.

## Wirkung

- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0030-2091-DE ergänzt (Gruppe K).
- Keine neue KUE-Aufgabe: KUE-SCI-0247 enthält bereits alle Angaben der Grundinformation.

## Bearbeitungsstand

- 2026-12-07 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkte A und B umgesetzt** in OTA-TEC-0030-2091-DE v1.1 – Abschnitt 1.1 durch die vorgeschlagene Grundinformation mit Verweis `DOC:KUE:KUE-SCI-0247-2026-DE` ersetzt; Literatur ¹ wie vorgeschlagen; ² und ³ durch die drei Instrumentenarbeiten ersetzt (Titel und Fundstellen am 2026-12-07 über OSTI/Springer, NASA ADS und NASA GSFC/PMC bestätigt; MOMA-Titel mit vollständigem Untertitel) plus Verweis auf KUE-SCI-0184; Versionssprung v1.1 (Frontmatter und Kopftabelle), Revisionsvermerk. Voraussetzung KUE-SCI-0247 v0.1 in `kueper.com/main` erfüllt.
- **Punkt C** bleibt offen (wartet auf Thomas).
