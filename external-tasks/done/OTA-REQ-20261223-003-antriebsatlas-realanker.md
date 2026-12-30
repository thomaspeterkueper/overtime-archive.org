# OTA-REQ-20261223-003 – OTA-TEC-0022-2025-DE (Solare Antriebssysteme): Raptor-3-Werte, Treibstoffmassen-Tabelle und kaputte Werkverweise korrigieren, Evidenznotiz zum nuklearen Antrieb

Status: done
Erledigt: 2026-12-30
Datum: 2026-12-23
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-23-OTA-TEC-0022-2025-DE.md`
Zuordnung: bleibt OTA – der Atlas definiert die Antriebsgrenzen der Saga; die realen Anker (Tier I, Legacy Electric, Raketengleichung, Δv-Werte) sind kurz und dienend. Realwissen zu aktuellen Triebwerken gehört in `DOC:KUE:KUE-SCI-0242-2026-DE` (Ergänzung in `kueper.com/external-tasks/open/EXT-OTA-KUE-20261221-001.md`, Nachtrag 2026-12-23).
Voraussetzung: alle Punkte sofort umsetzbar – A und D betreffen nur [R]-Angaben bzw. eine neue Notiz am Dokumentende; B nach Thomas' Regel „Modellrechnung“ vom 02.12.2026 (Zahlenfehler korrigieren, Aussage von [KN-02] bleibt); C nach der Regel „Kaputte Werkverweise“ vom 02.12.2026. Keine Thomas-Punkte. Tier II–V, HERMES-Flotte, Timeline und Narrative Constraints bleiben unverändert.

## Anlass

- **Tier I, Tabelle „Schlüsselsysteme“:** Raptor 3 steht mit 380 s und 2.500 kN. SpaceX nannte am 03.08.2024 für Raptor 3 280 tf (≈ 2.750 kN) Schub auf Meereshöhe bei 350 s; rund 380 s erreicht nur die Vakuumversion.
- **III, „Treibstoffmassen-Verhältnis“:** Die Werte mischen Treibstoffmasse und Startmasse und sind teils falsch gerechnet. Nachrechnung mit m_T = m_trocken · (e^(Δv/(Isp·g₀)) − 1), m_trocken = 100 t: Chemie (450 s) 290 / 864 / 9.195 t; NTR (900 s) 97 / 210 / 864 t; VASIMR (5.000 s) 13 / 23 / 50 t; Fusion (30.000 s) 2,1 / 3,5 / 7,0 t. Bei 20 km/s braucht Chemie damit rund 1.300-mal so viel Treibstoff wie Fusion, nicht 74-mal.
- **Kaputte Werkverweise:** „OTA-TEC-0023-2091-DE – HERMES-Klasse Detailspezifikation“ (Tabelle und `relatedDocuments`) zeigt auf ein anderes Dokument (Mars Credit, MCR). „OTA-TEC-0024-2091-DE – ISRU & Treibstoffinfrastruktur“ (Tabelle und [KN-03]) gibt es nicht; OTA-TEC-0024-2150-DE behandelt Finanz-Metriken. Kein vorhandenes Dokument passt eindeutig.
- **Stand nuklearer Antrieb:** Das reale NTR-Demonstrationsprojekt DRACO (DARPA/NASA) wurde 2025 beendet (Haushaltsvorschlag 30.05.2025, DARPA-Mitteilung Ende Juni 2025; Begründung: gesunkene Startkosten). Die Werksetzung „Reaktivierung 2038“ [S] passt dazu; ein Hinweis auf den realen Stand fehlt.

## Gewünschte Änderung

A. Tier I, Tabelle „Schlüsselsysteme“, Zeile Raptor 3: Isp „380“ → „350 (Vakuumversion ~380)“, Schub „2.500“ → „2.750“. Übrige Zeilen unverändert.

B. III, „Treibstoffmassen-Verhältnis“:
   1. Unterzeile „**Für eine 100-Tonnen-Nutzlast (trocken):**“ → „**Treibstoffmasse für 100 t Trockenmasse (Raketengleichung, g₀ = 9,81 m/s²):**“.
   2. Tabellenwerte: Chemisch 290 t / 864 t / 9.195 t; NTR 97 t / 210 t / 864 t; VASIMR 13 t / 23 t / 50 t; Fusion 2,1 t / 3,5 t / 7,0 t.
   3. [KN-02]: „benötigt Chemie 74× mehr Treibstoff als Fusion“ → „benötigt Chemie rund 1.300-mal so viel Treibstoff wie Fusion“. Rest der Notiz unverändert.

C. Kaputte Werkverweise streichen:
   1. Tabelle „VERWANDTE DOKUMENTE“: Zeilen OTA-TEC-0023-2091-DE und OTA-TEC-0024-2091-DE entfernen.
   2. Frontmatter `relatedDocuments`: Eintrag `OTA-TEC-0023-2091-DE` entfernen.
   3. [KN-03]: Satz „Detaillierte ISRU-Spezifikationen werden in OTA-TEC-0024 dokumentiert.“ streichen; „Wer Wasserstoff kontrolliert, kontrolliert die Routen. --- T.P.K.“ bleibt.

D. Vor „**ENDE DOKUMENT**“ einfügen:

   > **ARCHIVISCHE EVIDENZNOTIZ (2026)** \[R\]
   >
   > Realer Stand Ende 2026: Ein nuklear-thermisches Triebwerk ist nie im All geflogen. Das Demonstrationsprojekt DRACO von DARPA und NASA wurde 2025 beendet; DARPA begründete das mit gesunkenen Startkosten. Tier II ist deshalb Werksetzung \[S\] auf Grundlage der NERVA-Bodentests (1960er/70er).

E. Revisionsverlauf: neue Zeile „<Datum> | Version 1.2: Raptor-3-Werte, Treibstoffmassen-Tabelle und KN-02 korrigiert, kaputte Verweise auf OTA-TEC-0023-2091/0024-2091 gestrichen, Evidenznotiz zum nuklearen Antrieb (OTA-REQ-20261223-003)“; Version v1.2 in Frontmatter, Kopfzeile und Schlusszeile.

## Nicht Teil dieses Requests

Tier II–V, HERMES-Abschnitt, Δv-Karte, ISRU-Tabellen, Timeline, Narrative Constraints und alle übrigen Kuratornotizen bleiben wörtlich. Ob eine HERMES-Detailspezifikation oder ein ISRU-Dokument geschrieben wird, entscheidet Thomas unabhängig davon.

## Quellen

- SpaceX-Leistungsdaten Raptor 3 (03.08.2024), wiedergegeben in: newspaceeconomy.ca (16.04.2026), https://newspaceeconomy.ca/2026/04/16/spacex-raptor-3-engines-and-the-next-step-in-starship-propulsion.md; Übersicht: https://www.wikiwand.com/en/Raptor_rocket_engine
- DRACO: https://en.wikipedia.org/wiki/Demonstration_Rocket_for_Agile_Cislunar_Operations (mit Verweisen auf Breaking Defense, 27.06.2025, und SpaceNews, 02.07.2025); https://breakingdefense.com/2025/06/darpas-draco-nuclear-propulsion-project-roars-no-more/
- Aviation Week (03.06.2025): Proposed NASA Budget Zeros Out Nuclear Thermal Propulsion Tech. https://aviationweek.com/space/budget-policy-regulation/proposed-nasa-budget-zeros-out-nuclear-thermal-propulsion-tech

## Wirkung

`kueper.com`: Nachtrag in EXT-OTA-KUE-20261221-001 (KUE-SCI-0242: Raptor-3-Kennwerte, Stand nuklearer Antrieb).

## Bearbeitungsstand

- 2026-12-30 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkte A–E umgesetzt** in OTA-TEC-0022-2025-DE v1.2 (Frontmatter, Kopfzeile, Schlusszeile), Wortlaut und Werte wie vorgeschlagen. Hinweis: Die 9.195 t (Chemie, 20 km/s) folgen mit g₀ = 9,80665 m/s²; mit 9,81 m/s² ergäbe sich ≈ 9.181 t – ohne Einfluss auf die Aussage von [KN-02]. Tier II–V, HERMES, Timeline, Narrative Constraints und übrige Kuratornotizen unverändert.
