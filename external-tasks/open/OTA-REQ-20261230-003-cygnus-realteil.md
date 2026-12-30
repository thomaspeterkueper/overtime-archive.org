# OTA-REQ-20261230-003 – OTA-TEC-0082-2026-DE (CYGNUS CTV): Stand Treibstoffübergabe nachtragen, Rotationsgravitation und Strahlung nach KUE auslagern

Status: open
Datum: 2026-12-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-30-OTA-TEC-0082-2026-DE.md`
Zuordnung: Teile nach KUE – Transfer, Hydrolox und Kryotransfer sind schon an `DOC:KUE:KUE-SCI-0173/0179/0182-2026-DE` rückgebunden. Die werkneutralen Realblöcke in §5 (historische NASA-Kriterien zur Rotationsgravitation, Kopf-Fuß-Gradient, Drehzahl-Radius-Designraum) und §9 (Artemis-I-Dosimetrie, NASA-STD-3001-Grenzen, August-1972-SPE) haben noch kein KUE-Gegenstück und werden per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261230-001.md` angelegt. CYGNUS-Werte (6 m Radius, 5,46 U/min, 72–84 h, Massen, RL-25, Flotte) bleiben OTA.
Voraussetzung: Punkt A sofort umsetzbar (eine [R]-Ergänzung zum Realstand; keine CYGNUS-Werte betroffen). Punkt B erst, wenn das Ergebnis von EXT-OTA-KUE-20261230-001 in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN` für das neue Dokument zur Rotationsgravitation; Strahlung als Ergänzung von `KUE-SCI-0004-2026-DE` oder eigenes Dokument). Keine Thomas-Punkte.

## Anlass

- Realstand Ende 2026: Eine Schiff-zu-Schiff-Treibstoffübergabe zwischen zwei Starships ist weiter nicht geflogen (Propellant Transfer Demonstration „NET Q1 2027“). Am 14.11.2026 wurde erstmals eine Starship-Oberstufe nach einem Orbitalflug vom Startturm gefangen (Flug 15); der Booster ging verloren. §4 bleibt inhaltlich richtig, der Stand fehlt.
- Artemis II (Start 01.04.2026, rund 10 Tage, Mondvorbeiflug) trug aktive HERA-Dosimeter und den verbesserten M-42-EXT-Sensor; veröffentlichte Dosiswerte liegen noch nicht vor (Auswertung 6–18 Monate).
- §5 und §9 tragen lange werkneutrale Realblöcke, die nach ECO-ARC-0038 §1 nach KUE gehören.

## Gewünschte Änderung

A. **§4, sofort:** An den Punkt „Starship Flight 3 demonstrierte am 14. März 2024 …“ anfügen:
   > Stand Ende 2026 ist eine Schiff-zu-Schiff-Übergabe zwischen zwei Starships noch nicht geflogen (Demonstration frühestens 2027); erstmals gefangen wurde am 14.11.2026 eine Starship-Oberstufe nach einem Orbitalflug.
   Version v1.10; Versionshistorie: „v1.10 (2026-xx-xx): Realstand Treibstoffübergabe/Starship-Fang ergänzt (OTA-REQ-20261230-003 A); keine CYGNUS-Werte verändert.“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):**
   1. §5: Die Punkte „[R] Historische NASA-Designrahmen“, „[R] Kopf-Fuß-Gradient“, „[R/H] Designraum bei festem 0,2g“ und „[R/H/OFFEN] Coriolis- und Cross-Coupling-Effekte“ ersetzen durch:
      > **[R]** Historische NASA-Kriterien der frühen 1970er nennen etwa 4–6 U/min als oberen Bereich, einen Mindestradius um 15 m und rund 15 % Unterschied der künstlichen Schwere zwischen Fuß und Kopf als tolerierbar; neuere Adaptationsstudien zeigen, dass höhere Raten unter kontrollierten Bedingungen erlernbar sind. Für 1,8 m Körperhöhe beträgt der Gradient bei `r = 6 m` etwa 30 %; ein Ziel um 2 U/min verlangt bei 0,2g rund 45 m Radius. Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.
      Der erste Punkt (`a = ω²r`, 5,46 U/min) und der Punkt „[H/OFFEN] Für kontinuierliche 72–84 h …“ bleiben wörtlich. „Realanker Rotationsgravitation“ → „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“
   2. §9: Die Punkte „[R] GCR-Grundlast“, „[R] Artemis-I-Gesamtmission“, „[R] NASA-Grenzrahmen“ und „[R] SPE-Akutrisiko“ ersetzen durch:
      > **[R]** Außerhalb des Erdmagnetfelds ist galaktische kosmische Strahlung eine kontinuierliche Grundlast; im abgeschirmten Orion lag sie auf Artemis I in der Größenordnung von 1 mSv pro Tag, Gürtelpassagen und Fahrzeugorientierung verändern die Dosis deutlich. Solare Teilchenereignisse sind episodisch und können binnen Stunden weit höhere Dosen liefern; ein lokaler Schutzraum senkt sie stark. NASA-STD-3001 setzt Karriere-, Ereignis- und Auslegungsgrenzen. Einzelheiten, Zahlen und Quellen: `DOC:KUE:KUE-SCI-0004-2026-DE` (bzw. das neue Dokument).
      „[R/H] Storm-Shelter“, „[R/H] Fenster“ und „[OFFEN] CYGNUS-Missionsdosis“ bleiben wörtlich. „Realanker Strahlung“ → Verweis wie oben.
   3. Wortlaut und Zahlen der Grundinformation an die gemergte KUE-Fassung anpassen; nicht stärker kennzeichnen als KUE. Version v1.11, Versionshistorie „Realteile §5/§9 nach DOC:KUE:… ausgelagert (OTA-REQ-20261230-003 B)“.

## Nicht Teil dieses Requests

§§ 1–3, 6–8, 10–22, alle CYGNUS-Werte, Konflikt- und `[OFFEN]`-Markierungen bleiben unverändert.

## Quellen

- Starship Propellant Transfer Demonstration (Stand 2026-12-07): https://en.wikipedia.org/wiki/Starship_Propellant_Transfer_Demonstration
- Starship Flug 15, Fang der Oberstufe am 14.11.2026, Verlust von Booster 22: https://www.natureworldnews.com/articles/73881/20261117/half-double-catch-worked-starship-flight-15-brings-ship-home-from-orbit-for-the-first-time.htm · https://www.aljazeera.com/news/2026/11/15/spacexs-starship-captured-by-launchpad-arms-in-dramatic-first
- Artemis-II-Dosimetrie (HERA, M-42 EXT, Auswertungszeitraum): https://www.fiercesensors.com/sensors/artemis-crew-back-home-nasa-studies-radiation-future-flights (13.04.2026)

## Wirkung

`kueper.com`: EXT-OTA-KUE-20261230-001.
