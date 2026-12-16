# OTA-REQ-20261210-003 – OTA-SCI-0126-2026-DE (Mykologie, Substratentwicklung und Ecopoiesis): Beleg präzisieren, Realanker nach KUE auslagern

Status: open (Punkt A umgesetzt; B wartet auf KUE-Merge, C auf Thomas)
Datum: 2026-12-10
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-10-OTA-SCI-0126-2026-DE.md`
Zuordnung: Teile nach KUE – „Realanker und Reife“ ist werkneutrales Realwissen (Pilze und Regolith, ISS-Strahlungsexperiment, Reinraumisolate, Myzelmaterialien). „Bestehende Architektur“, „Ecopoiesis – Reifestufen [H/OFFEN]“ und „Betriebsvertrag“ bleiben OTA. Perchlorate sind in `DOC:KUE:KUE-SCI-0186-2026-DE` behandelt. KUE-Seite: `kueper.com/external-tasks/open/EXT-OTA-KUE-20261209-geobiosphere-mycology-real-review.md` (Ergänzung vom 2026-12-10).
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus dem genannten KUE-Request in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN`). Punkt C: **Claude-Status: wartet auf Thomas** (Kaiserling-Beobachtung).

## Anlass

Der Review hinter `10.3389/fspas.2026.1784533` ist korrekt beschrieben, aber nur als DOI zitiert: Oliveira, J. C., Loureiro, R., Palmer, A. & Patreze, C. M. (2026): *Selection of beneficial fungi for plants with the potential to metabolize lunar and Martian regolith*. Front. Astron. Space Sci. 13, 1784533 (Review, 17.04.2026). Die Autoren betonen selbst Simulanten, fehlende integrierte Experimente (Pilz–Regolith–Pflanze) und Biosicherheit (pathogene Stämme). Das ISS-Experiment mit *Cladosporium sphaerospermum* kommt in diesem Review nicht vor; es ist eigenständig über `10.3389/fmicb.2022.877625` belegt.

## Gewünschte Änderung

A. **Belegangabe (sofort umsetzbar):** „Der Review https://doi.org/10.3389/fspas.2026.1784533 untersucht“ → „Der Review von Oliveira et al. (2026, *Front. Astron. Space Sci.* 13, 1784533, https://doi.org/10.3389/fspas.2026.1784533) untersucht“. Versionssprung v0.2 mit Revisionsvermerk am Ende: „<Datum>: v0.2 – Belegangabe präzisiert (OTA-REQ-20261210-003 A).“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):** Die drei Absätze unter „## Realanker und Reife“ ersetzen durch:
   > [R] Pilze zersetzen organisches Material, mobilisieren Nährstoffe und gehen art- und milieuspezifische Symbiosen ein. Ein Review von 2026 hält sie für Kandidaten einer Regolith-Landwirtschaft, stützt sich aber auf Simulanten und Laborversuche; Regolith ist kein Boden, Salze und Perchlorate erfordern eine eigene Schadstoffprüfung. [R/H] Strahlungsmessungen unter Pilzbiomasse auf der ISS belegen keine einsatzfähige Abschirmung, und Pilze können auch unerwünschte Kontaminanten sein. [H] Myzelverbundmaterialien sind Kandidaten für qualifizierte nichtkritische Anwendungen; Speisepilze liefern Biomasse auf bereitgestelltem Substrat, keine kostenlose Nahrung. Belege und Grenzen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`; Perchlorate: `DOC:KUE:KUE-SCI-0186-2026-DE`.

   Versionssprung mit Revisionsvermerk „<Datum>: Realanker nach DOC:KUE:KUE-SCI-NNNN-2026-DE ausgelagert (OTA-REQ-20261210-003 B).“ Nicht stärker kennzeichnen als KUE. Den Kaiserling-Satz bis zur Entscheidung unter C wörtlich als eigenen Absatz stehen lassen.

C. **Claude-Status: wartet auf Thomas** – Satz „Sauerland-Kaiserling (Amanita caesarea): gemeldete regionale Beobachtung als unbestätigter Fall …“: Ist das eine eigene Beobachtung oder Meldung, die belegt werden kann (Fundbeleg, Datum, Bestimmung)? Sonst Vorschlag: in OTA als unbestätigte Notiz belassen und nicht nach KUE übernehmen.

## Nicht Teil dieses Requests

„Bestehende Architektur“, „Ecopoiesis – vorgeschlagene Reifestufen“ und „Betriebsvertrag“ bleiben wörtlich.

## Bearbeitungsstand

- 2026-12-16 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A umgesetzt** in OTA-SCI-0126-2026-DE v0.2, Wortlaut wie vorgeschlagen; übrige Abschnitte unverändert. Offen: B (KUE-Dokument aus `EXT-OTA-KUE-20261209-geobiosphere-mycology-real-review.md` noch nicht in `kueper.com/main`) und C (wartet auf Thomas).
