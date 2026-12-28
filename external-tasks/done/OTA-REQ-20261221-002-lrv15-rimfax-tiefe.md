# OTA-REQ-20261221-002 – OTA-TEC-0015-2082-DE (LRV-15 „Dust-Walker“): RIMFAX-Tiefe in §3 und KN-01 an den Stand 2026 angleichen

Status: done
Erledigt: 2026-12-28 (Claude, Begutachtung nach ECO-ARC-0038 §3b)
Datum: 2026-12-21
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-21-OTA-TEC-0015-2082-DE.md`
Zuordnung: bleibt OTA – fiktive Fahrzeugspezifikation; die realen Randbedingungen in KN-01 sind dienend, ein KUE-Gegenstück zu Mars-Bodenradar gibt es nicht.
Voraussetzung: Punkt A sofort umsetzbar (neue Notiz am Dokumentende). Punkt B sofort umsetzbar nach Thomas' Regel „Physik und Setzung“ vom 02.12.2026: reine Spezifikationszeile ohne Handlungsbezug (so schon in v1.4 festgestellt). Der Marker der „CURATORIAL NOTE \[R\]“ ist nicht Teil dieses Requests; er steht als Punkt B in OTA-REQ-20261218-003 (wartet auf Thomas).

## Anlass

- §3 nennt für den hochauflösenden Kanal (RIMFAX-Band) „ca. 5 m“, KN-01 dagegen „Schichten bis etwa 15 m“ (Hamran et al. 2022). Beides passt nicht zusammen.
- Seit März 2026 liegt ein neuerer Befund vor: RIMFAX bildete im Jezero-Krater Schichten eines begrabenen Deltas bis rund 35 m Tiefe ab (Cardarelli et al. 2026, *Science Advances*, DOI 10.1126/sciadv.adz6095; UCLA-Mitteilung vom 26.03.2026). KN-01 ist damit überholt.

## Gewünschte Änderung

A. Vor „## Revisionsvermerk“ einfügen:

   > **ARCHIVISCHE EVIDENZNOTIZ (2026)**
   >
   > Nachtrag zu KN-01 \[R\]: RIMFAX bildete 2026 im Jezero-Krater Schichten bis rund 35 m Tiefe ab (Cardarelli et al. 2026, Sci. Adv., DOI 10.1126/sciadv.adz6095). Die Angabe „bis etwa 15 m“ in KN-01 gibt den Stand von 2022 wieder.

B. §3, Bodenradar: „hochauflösender Kanal (RIMFAX-Band): ca. 5 m“ → „hochauflösender Kanal (RIMFAX-Band): Schichten bis ca. 15–35 m“.

Version v1.5; Revisionsvermerk: „v1.5 (<Datum>): RIMFAX-Tiefe in §3 an KN-01 und den Befund von 2026 angeglichen, Evidenznotiz ergänzt; Anhang A \[F\], übrige Specs und Curatorial Note unverändert (OTA-REQ-20261221-002).“

## Quellen

- Hamran, S.-E. et al. (2022): Ground penetrating radar observations of subsurface structures in the floor of Jezero crater, Mars. *Sci. Adv.* 8, eabp8564.
- Cardarelli, E. et al. (2026): RIMFAX-Befund zum begrabenen Delta im Jezero-Krater. *Sci. Adv.*, DOI 10.1126/sciadv.adz6095 (Titel am Original prüfen). UCLA Newsroom, 26.03.2026: https://newsroom.ucla.edu/releases/ucla-researchers-uncover-buried-ancient-delta-on-mars

## Wirkung

Nur OTA-intern.

## Erledigung

- 2026-12-28 (Claude, Begutachtung nach ECO-ARC-0038 §3b): alle Punkte umgesetzt, Wortlaut wie vorgeschlagen; übrige Abschnitte und Kuratornotizen unverändert.
