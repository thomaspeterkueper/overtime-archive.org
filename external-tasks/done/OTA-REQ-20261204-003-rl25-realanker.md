# OTA-REQ-20261204-003 – OTA-TEC-0085-2026-DE (RL-25-Triebwerksklasse): Realanker präzisieren und aktualisieren, danach auf Verweis nach KUE kürzen

Status: done
Erledigt: 2026-12-07
Umgesetzt: Punkt A in OTA-TEC-0085-2026-DE v1.4.1 (2026-12-05), Punkt B in v1.5 (2026-12-07) nach KUE-SCI-0179-2026-DE v0.3
Datum: 2026-12-04
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-04-OTA-TEC-0085-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – `DOC:KUE:KUE-SCI-0179-2026-DE` (v0.2) ist laut Dossier Source of Truth für die Hydrolox-Realwissenschaft; die konkreten Restart-, Reuse- und Engine-out-Präzedenzfälle fehlen dort und kommen per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261204-002.md`. RL-25-Identität, die Kombination 450 kN @ 465 s [F], die [H]-Plausibilitätsprüfung, [OFFEN]-Punkte und das Komponentenschema bleiben OTA.
Voraussetzung: Punkt A sofort umsetzbar (nur [R]-Aussagen und Quellenanker). Punkt B erst, wenn `KUE-SCI-0179-2026-DE` in v0.3 mit den Ergänzungen aus EXT-OTA-KUE-20261204-002 in `kueper.com/main` gemergt ist. Keine Thomas-Punkte; Kanonwerte und [H]-Pfad bleiben unverändert.
Erfasst die fünf Einträge zu OTA-TEC-0085-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md` (5 zu ungenau: EUS, RL10 history ×2, Vinci/APU, SSME-Reuse).

## Anlass

Die fünf Quellenanker sind als Sammelbezeichnungen ohne Dokument, Datum oder URL angegeben. Außerdem hat sich ein Realanker überholt: NASA hat im Februar/März 2026 SLS Block 1B mit der Exploration Upper Stage gestrichen (Artemis IV/V mit Centaur V; Stand in KUE-SCI-0179 v0.2). Die EUS ist nie geflogen; ihr 4→3-Engine-out war ein Auslegungsziel.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. §3, „[R] Hydrolox-Leistung“: „RL10B-2/RL10C-2 ca. 110 kN bei 465,5 s“ → „RL10B-2 ca. 110 kN bei 465,5 s“ (Herstellerwerte in KUE-SCI-0179 §II; eine Variante „RL10C-2“ führt KUE nicht – nur mit eigener Quelle wieder aufnehmen).
   2. §9, „Engine-out“: Nach „… mit drei Triebwerken weiter auf die vorgesehene Trajektorie zu bringen **[R]**.“ einfügen: „Die EUS wurde nicht fertig entwickelt; NASA hat SLS Block 1B mit der EUS 2026 gestrichen. Der 4→3-Fall ist daher ein Auslegungsziel, kein Flugnachweis **[R]**.“ „Ein besonders naher Realanker“ → „Ein naher Auslegungsanker“.
   3. §7, „[R] Vinci-Restart“: am Ende ergänzen: „Beim zweiten Flug (VA263, 06.03.2025) zündete Vinci dreimal, die zweite Zündung nach 37 Minuten Küstenphase.“
   4. „Reale Quellenanker dieser Revision“ ersetzen durch:
      - NASA: *Space Launch System Exploration Upper Stage* (Factsheet) – vier RL10C-3, 4→3-Redundanz als Auslegungsziel; Space.com (März 2026): *NASA just picked a new upper stage for its SLS moon rocket amid Artemis shakeup* – Wegfall EUS/Block 1B.
      - NASA History: „55 Years Ago: The Flight of Apollo 6“ (04.04.2023) – zwei von fünf S-II-Triebwerken vorzeitig abgeschaltet, Rest brannte länger; Zahl „58 s“: MSFC, *Saturn V Launch Vehicle Flight Evaluation Report AS-502* (am Bericht bestätigen; bis dahin im Text „rund eine Minute länger als geplant [R, Zahl ungeprüft]“).
      - ASME: *RL10 Rocket Engine*, National Historic Mechanical Engineering Landmark Nr. 36 – erste Zwei-Burn-Mission Oktober 1966; Titan-Centaur/Helios mit sieben Zündungen und 5¼ h Küstenphase.
      - „NASA RL10/SLS history: rund 15.000 Hot Fires und > 2,3 Mio. s“: Dokument benennen (vermutlich L3Harris-/NASA-Mitteilung); sonst den Eintrag mit „[OFFEN – Quelle nicht benannt]“ kennzeichnen.
      - ESA: *Ariane 6: post-launch update* (Juli 2024) und *Ariane 6 takes flight for the second time* (06.03.2025) – Vinci-Wiederzündungen, APU.
      - „NASA SSME/RS-25 Reuse-Dokumentation“: Dokument (Titel, Jahr, NTRS-Nummer) benennen; sonst „[OFFEN – Quelle nicht benannt]“.
   5. Versionssprung v1.4.1, Revisionsvermerk: „<Datum> – v1.4.1: Quellenanker präzisiert, EUS-Status 2026 und Vinci-VA263 ergänzt (OTA-REQ-20261204-003 A). CYGNUS/RL-25-Kenndaten unverändert.“

B. **Nach Merge von KUE-SCI-0179 v0.3 (ECO-ARC-0038 §3a):**
   1. §7: Die drei Punkte „[R] RL10-Restart-Envelope“, „[R] Vinci-Restart“ und „[R] Reuse-Referenz“ ersetzen durch:
      > **[R] Realgrundlage (Kurzfassung):** Hydrolox-Oberstufentriebwerke sind real mehrfach wiederzündbar – das RL10 zündete in den 1970er-Jahren (Helios) siebenmal in einer Mission, Vinci dreimal auf dem zweiten Ariane-6-Flug. Wiederverwendung ist mit dem Shuttle-Triebwerk RS-25 belegt, aber nur mit Inspektion und Rezertifizierung. Präzedenzfälle und Quellen: `DOC:KUE:KUE-SCI-0179-2026-DE` §VI.

      „[OFFEN] RL-25-Reuse“ und der Kryo-Punkt bleiben wörtlich.
   2. §9, „Engine-out“: die beiden Realanker (EUS, Apollo 6) ersetzen durch: „Teilausfalltoleranz ist real belegt (Apollo 6) bzw. war für die gestrichene SLS-EUS ausgelegt; Einzelheiten: `DOC:KUE:KUE-SCI-0179-2026-DE`. Diese Fälle belegen prinzipielle Teilausfalltoleranz, aber **nicht** die Engine-out-Fähigkeit von CYGNUS.“ „[H] Phasenabhängigkeit“ bleibt wörtlich.
   3. „Reale Quellenanker dieser Revision“ auf „Realgrundlage: `DOC:KUE:KUE-SCI-0179-2026-DE` (dort Einzelquellen)“ kürzen.
   4. Versionssprung v1.5, Revisionsvermerk: „<Datum> – v1.5: Restart-/Reuse-/Engine-out-Realanker nach DOC:KUE:KUE-SCI-0179-2026-DE ausgelagert (OTA-REQ-20261204-003 B).“ Nicht stärker kennzeichnen als KUE.

## Nicht Teil dieses Requests

§3 „[H] Externe Plausibilitätsprüfung“ nennt „≥ 200 bar“, der offene Engineering-Request `EXT-ENG-OTA-20260928-rl25-propulsion-canonicalization.md` eine Kammerdruckklasse von 12–18 MPa. Das ist eine Kanon-/Engineering-Frage und wird dort entschieden, nicht hier. Status ENTWURF, Komponentenschema und die vier Testfragen bleiben unverändert.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261204-002 (Ergänzung KUE-SCI-0179).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0085-2026-DE ergänzt (Gruppe K).

## Bearbeitungsstand

- 2026-12-05 (Claude, Ökosystem-Kreislauf): **Punkt A umgesetzt** in `OTA-TEC-0085-2026-DE` v1.4.1 (A1–A5 wie angefordert; die beiden unbenannten Quellen als „[OFFEN – Quelle nicht benannt]“, Apollo-6-Dauer als „rund eine Minute länger als geplant [R, Zahl ungeprüft]“).
- Der in „Zuordnung“ genannte KUE-Request `EXT-OTA-KUE-20261204-002` existierte nicht; als Umschlag nachgereicht: `.kueper/outbox/20261205-ota-to-kue-sci-0179-praezedenzfaelle.json`.
- **Punkt B** bleibt offen, bis `KUE-SCI-0179-2026-DE` v0.3 auf `kueper.com/main` liegt.
- 2026-12-07 (Claude, Ökosystem-Kreislauf): `KUE-SCI-0179-2026-DE` v0.3 in `kueper.com/main` (Präzedenzfälle nach Umschlag 20261205, Quellen geprüft). **Punkt B umgesetzt** in `OTA-TEC-0085-2026-DE` v1.5. Abweichung vom vorgegebenen Wortlaut B1: statt „das RL10 zündete in den 1970er-Jahren (Helios) siebenmal in einer Mission“ steht „das RL10 ist dafür ausgelegt und wurde bei Centaur im Flug neu gestartet“ – die Helios-Angabe ist in der angegebenen ASME-Quelle (Landmark Nr. 36) nicht enthalten und wurde auch in KUE nicht übernommen. Umschlag `.kueper/outbox/20261205-ota-to-kue-sci-0179-praezedenzfaelle.json` damit erfüllt und entfernt.
