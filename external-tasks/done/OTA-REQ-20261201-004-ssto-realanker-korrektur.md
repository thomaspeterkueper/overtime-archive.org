# OTA-REQ-20261201-004 – OTA-SCI-0029-2025-DE (SSTO-Massenbudget, ASCE-Schließaudit): Realanker und Quellenanker präzisieren

Status: done
Erledigt: 2026-12-02 (Claude, Ökosystem-Kreislauf)
Umgesetzt: Punkt A (1–10) in OTA-SCI-0029-2025-DE v1.2, Wortlaut wie vorgeschlagen; GAO-Titel am Original übernommen. Setzungen II, IV, V-Zielwerte, VII, VIII unverändert.
Datum: 2026-12-01
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-01-OTA-SCI-0029-2025-DE.md`
Zuordnung: bleibt OTA – der Realteil (I, Rechenmethode in III, Vergleichsanker in V, VI, IX) dient nur dem Audit der ASCE-Setzung. Tsiolkovsky und Hydrolox-Kennwerte sind in KUE schon belegt (`KUE-SCI-0173-2026-DE`, `KUE-SCI-0179-2026-DE`) und werden nur referenziert; kein Umzug.
Voraussetzung: keine – Punkt A sofort umsetzbar (nur `[R]`-Anker, Rundung und Quellen). Setzung (II, IV, V-Zielwerte 24–72 h / 2 Mio. USD / 40×, VII, VIII) bleibt unverändert.
Erfasst den Eintrag zu OTA-SCI-0029 aus `OTA-REQ-20261106-quellenpruefung.md` / `status/quellenpruefung-2026-11.md` („NASA JSC Thermal Protection Systems“ zu ungenau) und die drei ungeprüften Einzelangaben (Dresia 2021, B1080, STS-7) – alle drei inzwischen belegt.

## Anlass

Abgleich am 2026-12-01 (Belege im Prüfbericht): Alle Rechnungen in I und III sind intern stimmig (nachgerechnet). Dresia et al. 2021 untersuchen teilwiederverwendbare Zweistufer; die Strukturkoeffizienten liegen bei 3,9–13 %, für wiederverwendbare LOX/LH₂-Erststufen bei 10,2–13,0 % (Tab. 3) – „bis etwa zehn Prozent“ ist zu niedrig und schwächt das Audit unnötig. Der Falcon-9-Rekord (B1080, Nov. 2024) wurde im März 2025 von B1088 (rund 9 Tage) unterboten. Die STS-Turnaround-Quelle belegt den Rückgang von 187 Tagen (STS-2) auf 60 Tage (STS-7). Für „NASA JSC Thermal Protection Systems“ gibt es eine konkrete NASA-Quelle (KSC-Factsheet 2008).

## Gewünschte Änderung

A. **Korrekturen (sofort umsetzbar):**
   1. 1.1: „Reale optimierte Stufenstudien zeigen Strukturkoeffizienten bereits grob im Bereich mehrerer Prozent bis etwa zehn Prozent, bevor bei einem wiederverwendbaren SSTO sämtliche Nutzlast-, TPS-, Lande- und Reserveanforderungen addiert sind.“ → „Reale optimierte Stufenstudien zeigen Strukturkoeffizienten ε = m_s/(m_s + m_p) von rund 4–13 %, für wiederverwendbare LOX/LH₂-Erststufen eines Zweistufers 10–13 % (Dresia et al. 2021, Tab. 3) – das erreicht die 11,4-%-Grenze bereits, bevor bei einem wiederverwendbaren SSTO sämtliche Nutzlast-, TPS-, Lande- und Reserveanforderungen addiert sind.“ Der Folgesatz bleibt. Neuer Satz am Ende von 1.1: „Reale SSTO-Demonstratoren blieben unterhalb des Orbits; das X-33/VentureStar-Programm wurde nach dem Versagen des Komposit-LH₂-Tanks (1999) im März 2001 eingestellt (GAO-01-826T). `[R]`“
   2. 3.2: „Das liegt rund **2,18 km/s** unter“ → „Das liegt rund **2,19 km/s** unter“ (9,25 − 7,065 = 2,185, aufgerundet).
   3. 5.1, erster Punkt: „… einen Wiederflugrekord von rund **13,5 Tagen** auf.“ → „… einen Wiederflugrekord von rund **13,5 Tagen** auf; B1088 unterbot ihn im März 2025 mit rund 9 Tagen.“ Der Folgesatz bleibt.
   4. 5.1, zweiter Punkt: „noch in der Größenordnung von **60 Tagen** lag (STS-7).“ → „von 187 Tagen (STS-2) auf **60 Tage** (STS-7) sank (Schwartz 1985).“
   5. 5.1, dritter Punkt: „NASA führt diese Aufgaben ausdrücklich als Teil des operativen TPS-Supports.“ → „Nach NASA wurden nach jeder Shuttle-Mission im Mittel rund 50 Kacheln ersetzt und das Kachelsystem neu wasserabweisend behandelt (NASA Facts FS-2008-02-042-KSC).“
   6. 5.2: am Anfang ergänzen: „Realanker: Das Shuttle-Programm kostete über die Laufzeit im Mittel rund 1,5 Mrd. USD je Flug (Dollar von 2010; Pielke & Byerly 2011). `[R]`“ – die ASCE-Zielwerte bleiben unverändert.
   7. 6.1: „mit geringer Brennstoffdichte,“ → „mit geringer Brennstoffdichte (LH₂ ≈ 71 kg/m³ am Siedepunkt),“; am Ende von 6.1 ergänzen: „Reale Hydrolox-Kennwerte: `DOC:KUE:KUE-SCI-0179-2026-DE`.“
   8. 6.2: am Ende ergänzen: „Stand 2026: Reaction Engines ist seit 31.10.2024 in Administration; SABRE wird real nicht weiterentwickelt (vgl. `OTA-REQ-20261030-sabre-realgrundlage.md`). `[R]`“
   9. IX, Quellenanker ersetzen bzw. präzisieren:
      - „Tsiolkovsky-Raketengleichung / klassische Orbitalmechanik.“ → „… Orbitalmechanik; reale Δv-Bilanzen: `DOC:KUE:KUE-SCI-0173-2026-DE`.“
      - Dresia, K., Jentzsch, S., Waxenegger-Wilfing, G., Hahn, R., Deeken, J., Oschwald, M. & Mota, F. (2021): Multidisciplinary Design Optimization of Reusable Launch Vehicles for Different Propellants and Objectives. *Journal of Spacecraft and Rockets*. DOI 10.2514/1.A34944; arXiv:2009.01664 – teilwiederverwendbare Zweistufer, ε 3,9–13 %.
      - Robinson-Smith, W. (24.11.2024): SpaceX breaks turnaround record, launching Falcon 9 booster, B1080, twice in less than 2 weeks. Spaceflight Now. https://spaceflightnow.com/2024/11/24/live-coverage-spacex-to-launch-23-starlink-satellites-on-falcon-9-rocket-from-cape-canaveral-5/
      - Robinson-Smith, W. (20.03.2025): SpaceX launches 450th Falcon 9 rocket, breaks booster turnaround record on NRO mission. Spaceflight Now. https://spaceflightnow.com/2025/03/20/live-coverage-spacex-to-launch-reconnaissance-satellites-for-the-nro-on-falcon-9-rocket-from-vandenberg/
      - Schwartz, R. (1985): Overview of STS ground operations/orbiter turnaround STS-1 through STS-7. NASA JSC Space Shuttle Technical Conference, Part 1. https://ntrs.nasa.gov/citations/19850008617
      - „NASA JSC Thermal Protection Systems — …“ → „NASA (2008): Orbiter Thermal Protection System. NASA Facts FS-2008-02-042-KSC. https://www3.nasa.gov/centers/kennedy/pdf/167473main_TPS-08.pdf — TPS-Inspektion, Reparatur und Austausch als reale Betriebsaufgaben.“
      - Neu: U.S. General Accounting Office (20.06.2001): Testimony GAO-01-826T zum X-33/Reusable-Launch-Vehicle-Programm (Titel am Original übernehmen). https://www.govinfo.gov/content/pkg/GAOREPORTS-GAO-01-826T/html/GAOREPORTS-GAO-01-826T.htm
      - Neu: Pielke, R. Jr. & Byerly, R. (2011): Shuttle programme lifetime cost. *Nature* 472, 38. DOI 10.1038/472038d
   10. Versionssprung v1.2, Revisionsvermerk: „2026-xx-xx | v1.2: Realanker präzisiert (Dresia-Spanne, X-33, B1088, STS-2→7, Shuttle-TPS und -Kosten, LH₂-Dichte, SABRE-Stand), Quellenanker belegt, Rundung 2,19 km/s (OTA-REQ-20261201-004 A).“ Dossier-Status bleibt AKTIV, ASCE-Massenschluss bleibt `[T/F/OFFEN]`.

## Wirkung

- `OTA-REQ-20261030-sabre-realgrundlage.md` Punkt 1: Stand der Administration ergänzt (bevorzugter Bieter Juni 2025, Verkauf Ende 2025 offen) – dort als Ergänzung vom 2026-12-01 eingetragen.
- `OTA-TEC-0027-2091-DE` (ASCE-Shuttle): bei dessen Begutachtung die Strukturkoeffizienten-Spanne mitprüfen.
- `kueper.com`: kein Request; optional später ein KUE-Dokument „Wiederverwendbare Träger und SSTO-Massenschluss“ (DC-X, X-33, Skylon/SABRE, Shuttle, Falcon 9), falls weitere OTA-Dokumente denselben Realteil brauchen.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0029 aktualisiert.
