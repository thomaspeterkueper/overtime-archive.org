# OTA-REQ-20261130-004 – OTA-TEC-0084-2026-DE (PELICAN Lunar Shuttle): Quellen korrigieren, realen Landerstand nachtragen, Staub-Realteil auf DOC:KUE:KUE-SCI-0185 kürzen

Status: done
Datum: 2026-11-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-30-OTA-TEC-0084-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden. `KUE-SCI-0185-2026-DE` (Lunarer Staub, v0.2) deckt Korngrößen, Feinfraktion, Abrasion, Exposition und die Silikose-Abgrenzung ab, `KUE-SCI-0182-2026-DE` (Landearchitekturen, v0.2) PSI, Abort/Engine-out und den Artemis-Stand, `KUE-SCI-0173-2026-DE` LLO vs. NRHO. Das NOXIA-Fahrzeugdossier bleibt OTA. Drei fehlende Anker gehen per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261130-003.md` nach KUE.
Voraussetzung: Punkt A ist sofort umsetzbar (nur [R]-Realanker, Quellenliste, Dossier-Status). Punkt B erst, wenn KUE-SCI-0185 in der Fassung aus EXT-OTA-KUE-20261130-003 in `kueper.com/main` gemergt ist. Unverändert bleiben: die Setzungen [F] (Einführung 2052, Flotte 18/14–16, 20-min-Antriebsphase, Verkehrsfrequenzen, ~2.800 Flüge/Jahr, Ticketanteil), alle [H]/[OFFEN]-Punkte, §14 (Abortarchitektur und Apollo-5-Anker), §21 NOXIA-Referenz und §22 Relationen.
Erledigt: Punkt A (A1–A4) am 2026-12-01 umgesetzt in OTA-TEC-0084-2026-DE v1.3 (Claude, Ökosystem-Kreislauf), Wortlaut wie vorgeschlagen. Punkt B am 2026-12-02 in v1.4 (Claude, Ökosystem-Kreislauf). Die Status-Nachträge in `kueper-ecosystem` (Quellenprüfung, OTA-KUE-Zuordnung) laufen separat.
Erfasst die sechs Einträge zu OTA-TEC-0084-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md` (4 „zu ungenau“) und `kueper-ecosystem/status/quellenpruefung-2026-11-offen.json` (2 „weiter_offen“).

## Anlass

Abgleich am 2026-11-30 (Belege im Prüfbericht):

- „NASA/CR-2007-214685“ ist Walton (2007), *Adhesion of Lunar Dust*. Der mitgenannte Titel *The Effects of Lunar Dust on EVA Systems During the Apollo Missions* gehört zu Gaier, NASA/TM-2005-213610. Das Zitat vermischt zwei Berichte.
- NASA-STD-3001 Vol. 2 Rev. F (genehmigt 14.07.2026), [V2 6053] in §6.2.8.3: Das Zitat ist korrekt, nur ohne Datum und URL.
- NTRS 20090006703 ist ein AGU-Abstract von Collier et al. (2008) und belegt nur den SIDE-Tageswert von etwa +10 V. Für den Nachtwert um −100 V fehlt eine Quelle.
- Bei Kalácska 2024 und Dotson 2025 fehlen die Titel. Die Angabe „Dust Mitigation portfolio“ ist die NASA-Seite *Dust Mitigation* (EDS TRL 7, Stand 29.07.2026).
- Apollo 11: 756,3 s ist die Brenndauer des Abstiegstriebwerks (Mission Report, Tab. 7-V). Von PDI bis zur Landung vergingen etwa 755 s (Tab. 3-I).
- Der „Offene Cross-Document-Abgleich“ ist durch `OTA-TEC-0025-2050-DE` v3.1 (19.09.2026) erledigt.
- Den realen Landerstand 2026 nennt das Dossier nicht. Er gehört zu dem Punkt „Vorläufersystem vor 2052 [OFFEN]“.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. §2, „**Realer Anker:**“: „der spätere Powered Descent von PDI bis zur Landung dauerte 756,3 s, also etwa 12,6 min.“ → „der spätere Powered Descent von der PDI-Zündung bis zur Landung dauerte rund 755 s (Brenndauer des Abstiegstriebwerks 756,3 s), also etwa 12,6 min.“
   2. §17, nach dem letzten Aufzählungspunkt neuer Absatz: „**[R] Realer Stand 2026:** Seit Apollo 17 (1972) ist kein bemannter Mondlander geflogen. Artemis II hat den Mond im April 2026 bemannt umrundet. Artemis III soll 2027 im Erdorbit das Andocken von Orion an Testfahrzeuge der kommerziellen Lander (Blue Moon MK2, Starship) erproben; die erste Landung ist für Artemis IV (2028) geplant. Ein realer Vorläufer des PELICAN existiert damit noch nicht. Programmstand und Architekturgrenzen: `DOC:KUE:KUE-SCI-0182-2026-DE`.“
   3. Dossier-Status, Abschnitt „### Offener Cross-Document-Abgleich“: Überschrift → „### Cross-Document-Abgleich (erledigt)“; Absatz ersetzen durch: „`OTA-TEC-0025-2050-DE` v3.1 (2026-09-19) übernimmt beide Präzisierungen: keine dokumentierte Apollo-Silikose; 20 min = PELICAN-Antriebsabstieg PDI→Touchdown, nicht Gesamttransfer.“
   4. Zeile „**Reale Anker:**“ (nach dem Evidenzaudit v1.2) ersetzen durch eine Liste:
      - „Walton, O. R. (2007): *Adhesion of Lunar Dust*. NASA/CR-2007-214685 (NTRS 20070020448). https://ntrs.nasa.gov/citations/20070020448“
      - „Gaier, J. R. (2005): *The Effects of Lunar Dust on EVA Systems During the Apollo Missions*. NASA/TM-2005-213610 (NTRS 20050160460). https://ntrs.nasa.gov/citations/20050160460“
      - „NASA (2020): *Lunar Dust and its Impact on Human Exploration* (NESC-Workshop). NASA/TM-2020-5008219 (NTRS 20205008219). https://ntrs.nasa.gov/citations/20205008219“
      - „NASA-STD-3001 Vol. 2 Rev. F (genehmigt 14.07.2026), [V2 6053] *Lunar Dust Contamination*, §6.2.8.3. https://standards.nasa.gov/system/files/tmp/NASA-STD-3001%20Vol%202%20Rev%20F.pdf“
      - „Collier, M. R. et al. (2008): *The Lunar Potential Determination Using Apollo-Era Data and Modern Measurements and Models*. AGU Fall Meeting 2008, Abstract (NTRS 20090006703) – SIDE-Tageswert etwa +10 V. Nachtseitenwert um −100 V: Lunar Prospector (Halekas et al.), Einzelnachweis nachzutragen. https://ntrs.nasa.gov/citations/20090006703“
      - „Kalácska, G. et al. (2024): *The Abrasive Effect of Moon and Mars Regolith Simulants on Stainless Steel Rotating Shaft and Polytetrafluoroethylene Sealing Material Pairs*. Materials 17(17), 4240. DOI 10.3390/ma17174240“
      - „Dotson, B., St. John, A., Hall, R., Sapkota, D., Britt, D. & Metzger, P. (2025): *Understanding the Effects of Geotechnical Properties on Viscous Erosion Rate from Plume Surface Interactions*. Planetary and Space Science 261, 106117. DOI 10.1016/j.pss.2025.106117; Preprint arXiv:2504.06944“ (Band 261 aus dem bisherigen Zitat übernommen; die DOI löst zu Planetary and Space Science auf, die Verlagsseite war nicht lesbar)
      - „NASA, *Dust Mitigation* (Technologieportfolio, Stand 29.07.2026) – EDS TRL 7, abgeleitete Systeme TRL 4–5. https://www.nasa.gov/dust-mitigation/“
      - „Apollo 11 Mission Report (MSC-00171, 1969), Tab. 3-I und 7-V – PDI 102:33:05, Landung 102:45:39,9, DPS-Brenndauer 756,3 s. https://www.nasa.gov/wp-content/uploads/static/apollo50th/pdf/A11_MissionReport.pdf“
      - „Realer Programmstand Artemis/HLS: `DOC:KUE:KUE-SCI-0182-2026-DE`; Mondstaub-Grundlagen: `DOC:KUE:KUE-SCI-0185-2026-DE`.“

   Versionssprung v1.2 → v1.3, Revisionsvermerk in §18: „**v1.3 (2026-xx-xx):** Quellen korrigiert und vervollständigt (Walton 2007 und Gaier 2005 getrennt, NASA-STD-3001 Rev. F datiert, SIDE-Quelle präzisiert, Titel Kalácska 2024/Dotson 2025, NASA-Dust-Mitigation-Seite), Apollo-11-Zeit präzisiert, realen Artemis-/HLS-Stand 2026 mit Verweis auf DOC:KUE:KUE-SCI-0182-2026-DE ergänzt, Cross-Document-Abgleich mit OTA-TEC-0025-2050-DE v3.1 als erledigt vermerkt (OTA-REQ-20261130-004 A). Keine Fahrzeug-, Frequenz- oder NOXIA-Werte geändert.“

B. **Nach KUE-Merge (EXT-OTA-KUE-20261130-003):** Realteil auf minimale Grundinformation mit Verweis kürzen (ECO-ARC-0038 §3a). Vorschlag wörtlich:
   1. §3, die drei Punkte „[R] Staubgrößenanker“, „[R/OFFEN] Feinfraktion“ und „[R] Elektrostatikanker“ ersetzen durch:
      „- **[R] Mondstaub:** Die Korngrößen hängen vom Standort ab (Median submillimetergroßer Böden grob 40–130 µm, um 70 µm). Die Eigenschaften der feinsten Fraktion (<45 µm) sind eine anerkannte Wissenslücke. Die Oberfläche lädt sich je nach Beleuchtung und Plasma auf, etwa +10 V im Sonnenlicht und negativ auf der Nachtseite; das ist keine Konstante. Zahlen und Quellen: `DOC:KUE:KUE-SCI-0185-2026-DE`.“
      (Den Nachtwert „um −100 V“ nur übernehmen, wenn KUE-SCI-0185 ihn nach EXT-OTA-KUE-20261130-003 mit Primärquelle führt.)
   2. §4.1, Absatz „**[R] Abrasivitätsanker:** …“ ersetzen durch: „**[R/T] Abrasivitätsanker:** In einem Edelstahl/PTFE-Dichtungstest wirkten lunare Regolith-Simulanzien signifikant stärker abrasiv als marsianische (Kalácska et al. 2024). Das stützt die Prämisse höherer Dichtungsbelastung im Lunarbetrieb. Ein Wartungsfaktor oder eine Dominanz der Staubabrasion folgt daraus nicht. Einzelheiten: `DOC:KUE:KUE-SCI-0185-2026-DE`.“
   3. §4.2, beide Absätze vor „**Abgrenzung:**“ ersetzen durch: „Apollo-Besatzungen berichteten nach Staubexposition über akute Reizungen von Augen, Nase, Rachen und Haut („lunar hay fever“). NASA-STD-3001 begrenzt lunare Partikel <10 µm in der bewohnbaren Atmosphäre auf 0,3 mg/m³ (zeitgewichtet, intermittierende Exposition bis zu sechs Monate). Das ist ein Human-System-Grenzwert, keine PELICAN-Filterleistung. Toxikologie und Grenzwert: `DOC:KUE:KUE-SCI-0185-2026-DE`.“ – „**Abgrenzung:**“ (keine Apollo-Silikose) und der Satz zur Langzeittoxizität bleiben unverändert.
   4. §7, Absatz „**[R/H] Verdichtungsanker:** …“ ersetzen durch: „**[R/T] Verdichtungsanker:** Simulantenversuche zeigen, dass schon leichte Verdichtung die viskose Plume-Erosion deutlich senken kann (Dotson et al. 2025: bis etwa 50 %). Stark kohäsive Böden können dagegen wieder stärker erodieren. Ein Flugnachweis einer PELICAN-Landung ist das nicht. Einzelheiten: `DOC:KUE:KUE-SCI-0185-2026-DE`, PSI allgemein: `DOC:KUE:KUE-SCI-0182-2026-DE`.“
   5. §17, Punkt „**[R/H] Electrodynamic Dust Shield (EDS):** …“ ersetzen durch: „**[R/H] Electrodynamic Dust Shield (EDS):** NASA führt das EDS-Grundkonzept nach der Oberflächendemonstration auf Blue Ghost 1 (März 2025) mit TRL 7, abgeleitete Anwendungen mit TRL 4–5. Daraus folgt keine Flugreife jeder PELICAN-Dichtung, Radiator- oder Kabinenanwendung. Reifegrade: `DOC:KUE:KUE-SCI-0185-2026-DE`.“
   6. Unverändert bleiben: §2 (Zeitdefinition und Apollo-11-Anker), die übrigen Punkte in §3, §4.1 erster Absatz, §5 „[H] Wartungsinterpretation“, §11 „[H] Wartungskausalität“, §13 „Epistemische Grenze“, §14 vollständig, §17 die übrigen Punkte und das „Evidenzaudit v1.2“ als historischer Vermerk.

   Versionssprung v1.3 → v1.4, Revisionsvermerk in §18: „**v1.4 (2026-xx-xx):** Mondstaub-Realteil (§3, §4, §7, §17) auf Grundinformation gekürzt, Einzelheiten nach DOC:KUE:KUE-SCI-0185-2026-DE ausgelagert; Abrasivitäts- und Verdichtungsanker auf [R/T] angeglichen (OTA-REQ-20261130-004 B). Setzung, Werkbezug und NOXIA-Werte unverändert.“

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261130-003 (KUE-SCI-0185 um Oberflächenpotentiale, Dotson 2025, EDS-Reifegrad und Rev. F ergänzen).
- `OTA-TEC-0025-2050-DE`: bereits angeglichen (v3.1), keine Änderung. Die Kuratornotiz KN-05 (kürzere PELICAN-Wartungsintervalle als bei KITE) ist Setzung und bleibt; sie steht nicht im Widerspruch zum [H]-Vorbehalt dieses Dossiers.
- `noxiagame`: keine Wirkung – `pelican-lunar-shuttle` übernimmt Typ und Kanonwerte, die sich nicht ändern.
- `status/quellenpruefung-2026-11-offen.json` (kueper-ecosystem): die zwei Einträge zu OTA-TEC-0084 als geklärt markieren (CR-2007-214685 = Walton 2007; Rev. F/§6.2.8.3 korrekt).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0084 ergänzen.

## Erledigt

Status: done
Erledigt: 2026-12-02 (Ökosystem-Kreislauf, Claude), Branch `claude/OTA-REQ-20261130-004-B`

## Umgesetzt

- Punkt A: OTA-TEC-0084-2026-DE v1.3 (2026-12-01).
- Punkt B: OTA-TEC-0084-2026-DE v1.4 – B1–B5 im vorgeschlagenen Wortlaut. Voraussetzung erfüllt: KUE-SCI-0185 v0.3 aus `EXT-OTA-KUE-20261130-003` liegt auf `kueper.com/main` (2026-12-01). Den Nachtseitenwert „um −100 V“ führt KUE-SCI-0185 nicht mehr; OTA nennt deshalb nur „negativ auf der Nachtseite“. Werte (40–130 µm, ~70 µm, <45 µm, +10 V, 0,3 mg/m³, bis etwa 50 %, TRL 7) mit KUE-SCI-0185 v0.3 abgeglichen.
- Unverändert nach B6: §2, übrige Punkte in §3, §4.1 erster Absatz, „Abgrenzung“ und Langzeittoxizität in §4.2, §5, §11, §13, §14, übrige Punkte in §17, Evidenzaudit v1.2 (einschließlich dessen historischer Nennung „~−100 V“).
- Prüfungen: `tools/validate_ota_metadata.py`, Metadaten-Checks, `npm run verify` grün.
