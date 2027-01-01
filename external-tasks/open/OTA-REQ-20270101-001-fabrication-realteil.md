# OTA-REQ-20270101-001 – OTA-TEC-0089-2026-DE (Mars Fabrication Center): Realteil §3 nach KUE auslagern

Status: open
Datum: 2027-01-01
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2027-01-01-OTA-TEC-0089-2026-DE.md`
Zuordnung: Teile nach KUE – die werkneutralen [R]-Punkte in §3 (Polymer-AM und Recycling im Orbit, Metall-AM-Demonstrator auf der ISS, Qualifikation additiv gefertigter Raumfahrthardware, Regolith-Fertigung) haben kein KUE-Gegenstück und tragen im Dossier keine Quellen. Sie werden per `kueper.com/external-tasks/open/EXT-OTA-KUE-20270101-002.md` als neues KUE-Dokument mit Quellen angelegt. P0–P5, Feedstock-Zustände, Qualification Ladder, Utility Contract und alle Mars-Architekturwerte bleiben OTA.
Voraussetzung: erst umsetzbar, wenn das Ergebnis von EXT-OTA-KUE-20270101-002 in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN`). Keine Thomas-Punkte.

## Anlass

§3 enthält sieben Realpunkte ohne Quellenangabe. Die ersten drei und der letzte sind werkneutraler Technikstand und gehören nach ECO-ARC-0038 §1 nach kueper.com. Inhaltlich sind sie Ende 2026 richtig (ESA-Demonstrator: Laser-Draht-DED mit Edelstahl, seit Januar 2024 im Columbus-Modul; bis Juli 2026 fünf Proben, die fünfte nach einer Anomalie abgebrochen; Bodenauswertung angekündigt, Zahlen noch nicht veröffentlicht).

## Gewünschte Änderung (nach KUE-Merge, ECO-ARC-0038 §3a)

1. §3: Die Punkte „**[R]** Polymerbasierte additive Fertigung …“, „**[R]** Metall-AM im Weltraum wurde 2024 …“ und „**[R]** LPBF und andere Metall-AM-Verfahren …“ ersetzen durch:
   > **[R]** Polymer-AM ist im Orbit erprobt, Polymer-Recycling als Demonstrator; Metall-AM wurde ab 2024 auf der ISS mit einem geschlossenen Laser-Draht-Demonstrator (Edelstahl) gezeigt – ein Technologienachweis, keine betriebsreife Fertigung. Sicherheitskritische AM-Hardware braucht auch am Boden Prozesskontrolle, Materialdaten, Inspektion und Freigabe. Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.
2. Den Punkt „**[R/H]** Regolith-/Simulant-basierte Fertigung …“ wörtlich lassen und anhängen: „Einzelheiten: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“
3. Die Punkte „**[H/OFFEN]** Pulverbasierte Metall-AM auf Mars …“, „**[R/H/OFFEN]** Die End-to-End-Kette …“ und „**[R/H]** Recycling kann Nachschub reduzieren …“ bleiben wörtlich.
4. Wortlaut der Grundinformation an die gemergte KUE-Fassung anpassen; nicht stärker kennzeichnen als KUE. Version v1.4, Versionshistorie: „v1.4 (2027-xx-xx): werkneutraler Realteil §3 nach DOC:KUE:KUE-SCI-NNNN-2026-DE ausgelagert (OTA-REQ-20270101-001).“

## Nicht Teil dieses Requests

§§ 1–2, 4–24, Engineering-Grenze, Dossier-Status, Standort- und Industriebezug v1.3 sowie alle [T/F]-Setzungen bleiben unverändert.

## Quellen

- ESA, „3D-printed metal: unlocking crew autonomy“ (21.07.2026): https://www.esa.int/Science_Exploration/Human_and_Robotic_Exploration/epsilon/3D-printed_metal_unlocking_crew_autonomy
- ESA, „A close-up look at the first metal part made in space“ (13.11.2025): https://www.esa.int/articles/a-close-up-look-at-the-first-metal-part-made-in-space

## Wirkung

`kueper.com`: EXT-OTA-KUE-20270101-002.
