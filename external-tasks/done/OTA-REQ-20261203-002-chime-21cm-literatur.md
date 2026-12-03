# OTA-REQ-20261203-002 – OTA-SCI-0101-2026-DE (CHIME-21-cm-Autokorrelation): Literatur vervollständigen, Begleitarbeit belegen

Status: done
Datum: 2026-12-03
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-03-OTA-SCI-0101-2026-DE.md`
Zuordnung: bleibt OTA – Abschnitte 1–4 fassen eine einzelne Messung so knapp zusammen, wie es die AVI-P-Einordnung braucht; 5–7 (Triggerprüfung, T2-Rolle, Fazit) sind Werkbezug zu Thomas' eigenem Modell. Kein KUE-Gegenstück; ein eigenes KUE-Dokument zu 21-cm-Intensity-Mapping lohnt erst mit weiteren Messungen (bei der nächsten Begutachtung erneut prüfen).
Voraussetzung: Punkt A sofort umsetzbar (nur Abschnitte 1 und 4, bibliographisch bzw. Wiedergabe der Studie). Keine Thomas-Punkte.
Erfasst den Eintrag zu OTA-SCI-0101-2026 aus `OTA-REQ-20261106-quellenpruefung.md` / `status/quellenpruefung-2026-11.md` (Begleitarbeit „zu ungenau“, nur DOI).

## Anlass

Abgleich am 2026-12-03 mit den arXiv-Abstracts und der Mitteilung der University of British Columbia (ScienceDaily, 09.10.2026):
- Messarbeit: CHIME Collaboration (Amiri, M. et al.), „Detection of the Cosmological 21 cm Signal in Auto-correlation at z ~ 1 with the Canadian Hydrogen Intensity Mapping Experiment“, ApJ 1009(2), 159 (2026), DOI 10.3847/1538-4357/ae9835; arXiv:2511.19620. 94 Nächte (Daten von 2019), 608,2–707,8 MHz, 0,4 < k < 1,5 h/Mpc.
- Signifikanzen: Der Preprint v1 nennt 12,5σ sowie 8,7σ und 9,2σ in den Teilbändern; das Dokument nennt 12,4σ, 8,6σ und 9,1σ. Die Zeitschriftenfassung wurde nicht im Volltext geprüft.
- Begleitarbeit: CHIME Collaboration (Amiri, M. et al.), „Interpretation of 21 cm Auto Power Spectrum Measurement at z ~ 1 by the Canadian Hydrogen Intensity Mapping Experiment“, ApJ 1009(2), 160 (2026), DOI 10.3847/1538-4357/ae9747; arXiv:2603.25680. Abweichung von TNG100 mit 3,1σ und von TNG300 mit 4,0σ. Die Autoren führen sie am ehesten auf die Stärke der nichtlinearen Rotverschiebungsraum-Clusterung von HI in den Simulationen zurück, nicht auf die HI-Gesamtmenge. Das stützt Abschnitt 4 des Dokuments.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. Abschnitt 1, Satz „Peer reviewed: *The Astrophysical Journal* (2026), DOI 10.3847/1538-4357/ae9835.“ → „Peer reviewed: CHIME Collaboration (Amiri, M. et al.), *The Astrophysical Journal* 1009(2), 159 (2026), DOI 10.3847/1538-4357/ae9835; Preprint arXiv:2511.19620 (dort 12,5σ bzw. 8,7σ und 9,2σ; die Werte oben folgen der Zeitschriftenfassung, am 2026-12-03 nicht am Volltext geprüft).“
   2. Abschnitt 1, Satz „Eine peer-reviewte Begleitarbeit … DOI 10.3847/1538-4357/ae9747.“ → „Eine peer-reviewte Begleitarbeit interpretiert die Messung mit parametrischen HI-Clustering-Modellen und IllustrisTNG-Vorhersagen: CHIME Collaboration (Amiri, M. et al.), *Interpretation of 21 cm Auto Power Spectrum Measurement at z ~ 1 by the Canadian Hydrogen Intensity Mapping Experiment*, *The Astrophysical Journal* 1009(2), 160 (2026), DOI 10.3847/1538-4357/ae9747; arXiv:2603.25680.“
   3. Abschnitt 4, nach dem ersten Satz einfügen: „Konkret weicht die Messung von TNG100 mit 3,1σ und von TNG300 mit 4,0σ ab; die Autoren führen das am ehesten auf die Stärke der nichtlinearen Rotverschiebungsraum-Clusterung von HI in den Simulationen zurück, nicht auf die HI-Gesamtmenge.“

Nicht ändern: Abschnitte 2, 3, 5, 6, 7, Leitsatz in 4.

Versionssprung v1.0 → v1.0.1 mit Revisionsvermerk (Datum, „Literatur vervollständigt, TNG-Abweichung beziffert, OTA-REQ-20261203-002“). Danach den Eintrag zu OTA-SCI-0101 in `OTA-REQ-20261106-quellenpruefung.md` als erledigt vermerken.

## Wirkung

Keine Wirkung auf andere Repositories erkannt. KUE-SCI-0192 (FRB-Baryonenkanal) ist thematisch verwandt, aber nicht betroffen.

## Erledigt

Status: done
Erledigt: 2026-12-03 (Ökosystem-Kreislauf, Claude, Branch `claude/EXT-KG-OTA-20261202-005`, zusammen mit EXT-KG-OTA-20261202-005/-006/-007 am selben Dokument)

## Umgesetzt

- Punkt A.1–A.3 in `OTA-SCI-0101-2026-DE` v1.1 (gemeinsamer Versionssprung auf v1.1 statt v1.0.1, weil die KG-Requests zugleich Abschnitte 2, 3 und 7 berühren). Wortlaut sinngemäß übernommen; TNG-Abweichung (3,1σ / 4,0σ) und Begründung der Autoren in 4 gegen arXiv:2603.25680 v1 geprüft.
- Abweichung von „Nicht ändern: 2, 3, 7“: Die Änderungen dort stammen aus EXT-KG-OTA-20261202-005/-006 (Kennzeichnung `[H]`, Systematikliste); AVI-P-Triggerprüfung, T2-Rolle und AVI-P-Fazit bleiben unverändert.
- Eintrag zu OTA-SCI-0101 in `OTA-REQ-20261106-quellenpruefung.md` als erledigt vermerkt.
