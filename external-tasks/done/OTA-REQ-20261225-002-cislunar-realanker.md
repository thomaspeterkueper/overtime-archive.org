# OTA-REQ-20261225-002 – OTA-TEC-0025-2050-DE (Cislunares Transportsystem): Status-Kopf, Mars-Signallaufzeit, Marsstaub-Gesundheit, Evidenznotiz

Status: done
Erledigt: 2027-01-01 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – A1–A4 und B wörtlich umgesetzt in OTA-TEC-0025-2050-DE v1.4; Wang u. a. (2025) am Original geprüft (Justin L. Wang u. a., „Potential Health Impacts, Treatments, and Countermeasures of Martian Dust on Future Human Space Exploration“, GeoHealth 9(2), Feb. 2025, DOI 10.1029/2024GH001213 – Titel und Erstautor stimmen; die Studie nennt „silica“, die 3-µm-Angabe stammt aus der CU-Boulder-Mitteilung). Fahrzeugwerte, Setzung und Kuratornotizen unverändert.
Datum: 2026-12-25
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-25-OTA-TEC-0025-2050-DE.md`
Zuordnung: bleibt OTA – Werk- und Engineering-Setzung (Fahrzeugklassen, Föderation, Luna Script); die Realanker (Erde-Mond-Parameter, Mondstaub, Delta-v-Referenzen) sind kurz und dienend. Mondstaub ist in `DOC:KUE:KUE-SCI-0185-2026-DE`, Perchlorate in `DOC:KUE:KUE-SCI-0186-2026-DE` behandelt.
Voraussetzung: alle Punkte sofort umsetzbar – A1 nach Thomas' Regel „Status-Kopf“ vom 02.12.2026, A2 und A3 nach der Regel „Physik und Setzung“ (reine Parameterzeilen; Handlung, Weltlogik und Fahrzeugwerte bleiben), B als neue Notiz am Dokumentende. Keine Thomas-Punkte.

## Anlass

- Kopf: „Version: 3.3 (Kanonisch)“, „Status: Kanonisch“; Frontmatter: `version: v1.3`, `status: AKTIV`.
- IX nennt für Mars „Kommunikations-Delay 4–24 Minuten“. Real liegt die einfache Signallaufzeit Erde–Mars bei rund 3 bis 22 Minuten (Entfernung ~55–401 Mio. km) [R]; OTA-TEC-0023-2091-DE nennt 3–22 Minuten.
- 4.3 führt das Gesundheitsrisiko von Marsstaub als „Gering“. Wang u. a. (GeoHealth, 2025) werten Mars-Daten so aus, dass Marsstaub reich an Quarz (Silikose-Risiko) ist, Perchlorate (Schilddrüse, Anämie) und Spurenmetalle enthält und mit Korngrößen um 3 µm tief in die Lunge gelangen kann [R/H]. Der PIXL-Feldbefund 2026 bestätigt Perchlorate und reaktives Eisen (siehe OTA-REQ-20261223-002).
- 3.3: Eine Wohnsektion von 12 m Durchmesser mit 0,2 g dreht sich mit rund 5,5 U/min [R, eigene Rechnung]. Das liegt über den meist genannten Komfortgrenzen für Daueraufenthalt (etwa 2–4 U/min; die Literatur streut und hält Anpassung an höhere Raten für möglich) – nach Fachwissen, nicht online belegt.
- Realer Stand Gateway: NASA hat die Arbeiten an Gateway im Februar/März 2026 pausiert (GAO-26-108556, Juli 2026). Die südliche L2-9:2-NRHO bleibt als Bahnreferenz gültig; das OTA-Gateway ist Setzung.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. Kopf: „Version: 3.3 (Kanonisch)“ → „Version: 1.4“ und „Status: Kanonisch“ → „Status: Aktiv“ (die bisherige Kopf-Zählung 3.x bleibt im Revisionsverlauf sichtbar).
   2. IX, Zeile „Kommunikations-Delay“: „4--24 Minuten“ → „3--22 Minuten“.
   3. 4.3, Zeile „Gesundheitsrisiko“, Spalte Mars-Staub: „Gering“ → „Erheblich: Quarz, Perchlorate, Spurenmetalle; Feinstaub um 3 µm lungengängig (Wang u. a. 2025)“.
   4. Version v1.4 (Frontmatter); Revisionsverlauf: „2026-MM-TT | v1.4: Status-Kopf an Frontmatter angeglichen; Mars-Signallaufzeit und Marsstaub-Gesundheitsrisiko an den realen Stand angepasst; Evidenznotiz ergänzt; Fahrzeugwerte, Setzung und Kuratornotizen unverändert (OTA-REQ-20261225-002).“
B. **Sofort umsetzbar:** Vor „**XIII. REVISIONSVERLAUF**“ einfügen:

   > **ARCHIVISCHE EVIDENZNOTIZ (2026)**
   >
   > Die Rotationssektion in 3.3 (12 m Durchmesser, 0,2 g) dreht sich mit rund 5,5 U/min; das liegt über den meist genannten Komfortgrenzen von etwa 2–4 U/min [R]. Im Archiv gilt sie als Setzung [F]. Das reale NASA-Gateway wurde 2026 pausiert (GAO-26-108556); die NRHO-Angaben in 3.2 und 3.4 sind reine Bahnreferenz. Mondstaub: `DOC:KUE:KUE-SCI-0185-2026-DE`; Perchlorate im Marsstaub: `DOC:KUE:KUE-SCI-0186-2026-DE`.

## Nicht Teil dieses Requests

Bevölkerung, Politik, Fahrzeugdaten (II–IV), Gateway-Station (V), Preise, Luna Script, Sicherheitsstatistik, Flotte und alle Kuratornotizen bleiben wörtlich. Bereits direkt korrigiert (2026-12-25, Begutachtung): Frontmatter-Titel (bisher nur Signatur).

## Quellen

- Wang, J. u. a. (2025): Martian dust health risks (GeoHealth), DOI 10.1029/2024GH001213; Mitteilung CU Boulder, 31.03.2025: https://www.colorado.edu/today/2025/03/31/martian-dust-could-pose-health-risks-future-astronauts – Titel und Erstautor vor Übernahme am Original prüfen.
- GAO-26-108556 (Juli 2026): NASA – Assessments of Major Projects. https://files.gao.gov/reports/GAO-26-108556/index.html
- Signallaufzeit: Entfernung 54,6–401 Mio. km geteilt durch c ergibt 3,0–22,3 min (eigene Rechnung).

## Wirkung

`kueper.com`: Ergänzung zu `EXT-OTA-KUE-20261223-001` (Wang u. a. 2025 für den Gesundheitsvergleich Mond-/Marsstaub in KUE-SCI-0185).
