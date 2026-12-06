# OTA-REQ-20261204-002 – OTA-TEC-0034-2026-DE (Wasserextraktor Typ M): Realanker präzisieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Erledigt: 2026-12-06 (Claude, Ökosystem-Kreislauf)
Umgesetzt: Punkt A in OTA-TEC-0034-2026-DE v1.3.1 (2026-12-05); Punkt B in v1.4 (2026-12-06) mit `DOC:KUE:KUE-SCI-0171-2026-DE` als Realgrundlage.
Datum: 2026-12-04
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-04-OTA-TEC-0034-2026-DE.md`
Zuordnung: Teile nach KUE – die [R]-/[R-Anker]-Aussagen in §3 (Vorkommen, Sublimation, Dampfdiffusion, Mikrowellenbelege an Simulanten, massive Eislager) und die realen Energie- und Perchloratanker sind werkneutral, ohne KUE-Gegenstück. Typ-M-Identität, Designbänder [H], Standortschwellen, Epoche, Störungen, Ökonomie, NOXIA-Referenz (§1–§2, §4–§22 ohne Realanker) bleiben OTA. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261204-001.md`.
Voraussetzung: Punkt A sofort umsetzbar (nur Quellenangaben und Kennzeichnung unbenannter Quellen). Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261204-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Keine Thomas-Punkte; NOXIA-Balancing und Designbänder bleiben unverändert.
Teilweise erledigt: 2026-12-05 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – Punkt A (1–6) umgesetzt in OTA-TEC-0034-2026-DE v1.3.1; A.4 und A.5: Quellen nicht am Volltext bestätigbar, daher „[OFFEN – Quelle nicht benannt]“ gesetzt, Zahlen unverändert. Offen: B (wartet auf das KUE-Dokument aus EXT-OTA-KUE-20261204-001 in `kueper.com/main`).
Erfasst die Einträge zu OTA-TEC-0034-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md` (1 zu ungenau: Ethridge/NTRS; 1 im Browser zu prüfen: Inglezakis 2026).

## Anlass

Das Dossier ist sorgfältig nach Evidenz geschichtet (Evidenzaudit v1.3). Offen sind eine ungenaue Quellenangabe, eine unvollständige Zeitschriftenangabe und drei Stellen, an denen sich der Text auf eine nicht benannte Quelle stützt.

## Gewünschte Änderung

A. **Quellen präzisieren (sofort umsetzbar):**
   1. „Reale Anker“, Eintrag „Ethridge/NASA NTRS 20110009919“ → „Ethridge, E. (NASA MSFC): *Using Microwaves to Heat Lunar Soil*, Webinar-Folien (IEEE Spectrum/COMSOL), 10.02.2011, NTRS 20110009919 – Folien, nicht begutachtet“.
   2. §3, Satz „eine NASA-Präsentation berichtet … mindestens 95 % extrahiertes Wasser in rund zwei Minuten“ um „(Ethridge 2011, NTRS 20110009919)“ ergänzen. Optional nach der Quelle: „davon 99 % in der Kühlfalle aufgefangen“.
   3. „Reale Anker“, Eintrag Inglezakis (2026) → „Inglezakis, V. J. (2026): *Martian aqua: occurrence of water and appraisal of acquisition technologies*. Advances in Space Research 77(1), 635–670, DOI 10.1016/j.asr.2025.11.002“ (Strathprints-Eintrag geprüft 2026-12-04).
   4. §5, „In einer 2026 veröffentlichten Systemauswertung …“ und „Für 12 Gew.-% Eis wurden experimentell … 3,24–5,04 MJ/kg H₂O berichtet“: jeweils die Quelle im Satz benennen. Ist es Inglezakis (2026), „(Inglezakis 2026)“ einfügen; lässt sich die Quelle nicht am Volltext bestätigen, den Satz mit „[OFFEN – Quelle nicht benannt]“ kennzeichnen. Zahlen nicht ändern.
   5. §3, „Neuere Mehrphysikmodelle für offene lunare Mikrowellenextraktion …“: Quelle benennen oder „[OFFEN – Quelle nicht benannt]“ ergänzen.
   6. Revisionsvermerk (Abschnitt „Evidenzaudit“ bzw. neue Zeile): „2026-xx-xx – v1.3.1: Quellenangaben Ethridge 2011 und Inglezakis 2026 präzisiert, unbenannte Quellen gekennzeichnet (OTA-REQ-20261204-002 A).“ Frontmatter `version` auf „v1.3.1“.

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):**
   1. §3: Die fünf Aufzählungspunkte mit Marker [R] bzw. [R-Anker]/[R/H-Anker] (Vorkommen, Sublimation, Dampfdiffusion, Mond-/Simulantenbelege, Mehrphysikmodelle, massive Eislager) ersetzen durch:
      > **[R] Realgrundlage (Kurzfassung):** Marsregolith enthält in mittleren und hohen Breiten Poreneis unter einer Trockenschicht von Zentimetern bis Metern; an manchen Steilhängen liegen zudem massive, nahezu reine Eislager. Beim typischen Oberflächendruck um 600 Pa, nahe dem Tripelpunkt, sublimiert Eis überwiegend direkt; der poröse Overburden bremst den Dampftransport. Mikrowellenerhitzung setzt an lunaren Simulanten Wasser ohne Aushub frei, mit stark materialabhängigem Ertrag; Mars-Leistungswerte gibt es nicht. Belege, Zahlen und Grenzen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.

      Die beiden [H]-Punkte (Verfahren, Mikrowellen-in-situ) und „Grenzen des Systems“ bleiben wörtlich.
   2. §5: Den Punkt „**[R] Thermodynamischer Referenzboden**“ und die Quellenangaben in „Prozesswärme ist nicht Anlagenstrom“ und „[R/H] Mechanischer Zusatzaufwand“ belassen, jeweils am Satzende ergänzen: „Einzelheiten: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“ [OFFEN]- und Geltungsbereich-Punkte bleiben wörtlich.
   3. „Reale Anker“ unter dem Evidenzaudit: am Anfang ergänzen „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“ Die Liste bleibt als Herkunftsnachweis des Audits stehen.
   4. Versionssprung v1.4 (bzw. nächste freie Nummer), Revisionsvermerk: „<Datum> – v1.4: Realteil §3 nach DOC:KUE:KUE-SCI-NNNN-2026-DE ausgelagert (OTA-REQ-20261204-002 B).“ Nicht stärker kennzeichnen als KUE.

## Nicht Teil dieses Requests

Designbänder (2–40 Gew.-%, > 5 Gew.-%, < 2 Gew.-%, Overburden < 2 m), Epoche, Generationen, Störungen, Ökonomie und NOXIA-Referenz bleiben unverändert. Frontmatter `relatedDocuments: []` wird hier nicht befüllt.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261204-001 (neues KUE-Dokument).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0034-2026-DE ergänzt (Gruppe B).

## Bearbeitungsstand

- 2026-12-06 (Claude, Ökosystem-Kreislauf): **Punkt B umgesetzt** in `OTA-TEC-0034-2026-DE` v1.4 (B1–B4 wie angefordert). Abweichung von der Voraussetzung: Ein KUE-Gegenstück existiert bereits – `kueper.com/src/content/kue/sci/kue-sci-0171-2026-de.md` („Wassergewinnung auf dem Mars – Eisressourcen, Energiebilanzen und ISRU-Verfahren“, v0.2) deckt Poreneis, massive Eislager (Dundas 2018), Tripelpunkt/Sublimation, Dampfdiffusion, Mikrowellenbelege an lunaren Simulanten (Cole 2023, Cheng 2026), Energiebilanz (Inglezakis 2026) und Perchlorat ab. `KUE-SCI-NNNN` ist daher durch `KUE-SCI-0171-2026-DE` ersetzt; der im Prüfbericht genannte Request `EXT-OTA-KUE-20261204-001` (neues KUE-Dokument) entfällt und wurde nie angelegt.
