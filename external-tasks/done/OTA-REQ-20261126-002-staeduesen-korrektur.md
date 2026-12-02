# OTA-REQ-20261126-002 – OTA-SCI-0028-2025-DE (Aerostatische Staudüsen): Realteil und Quellen korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-11-26
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-26-OTA-SCI-0028-2025-DE.md`
Zuordnung: Teile nach KUE – erst nach Bereinigung (ECO-ARC-0038 §3 Nr. 3). Werkneutraler Realteil sind 1.1 (Beispiel Space Shuttle), 2.1, 2.2, VI (6.1, 6.2), in IV die Zeile 2025 von 4.1 und der Satz „Problem (2025)“ in 4.2, in V die Zeilen „Plasma-Erzeugung“, „Elektrostatische Beschleunigung“ und „Mikro-Plasma-Pulsing“ sowie die [R]-Quellen in X. Setzung/Spekulation sind ASD-Konzept und Architektur (1.2, 2.3, III), ASCE-Tabellen in 1.1, die Zeilen 2035–2075 in 4.1, die „Lösungen (hypothetisch)“ in 4.2, VII, VIII und alle Kuratornotizen. Kein KUE-Gegenstück; neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261126-002.md` (aus geprüften Quellen, nicht aus dem OTA-Text).
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261126-002 in `kueper.com/main` gemergt ist (Signatur dort vergeben: `KUE-SCI-0230-2026-DE`). Punkt C wartet auf Thomas.
Teilweise erledigt: 2026-12-01 – Punkt A (1–13) umgesetzt in OTA-SCI-0028 v1.1 durch die Begutachtung (ECO-ARC-0038 §3b); Versionsfeld im Kopf mit angeglichen. Punkt B umgesetzt in OTA-SCI-0028 v1.2 (Ökosystem-Kreislauf, Claude, Branch `claude/EXT-KUE-OTA-20261127-006`; `KUE-SCI-NNNN` = `KUE-SCI-0230-2026-DE`, gemeldet per EXT-KUE-OTA-20261127-006). Offen: C (wartet auf Thomas).
Erfasst die Einträge zu OTA-SCI-0028 aus `OTA-REQ-20261106-quellenpruefung.md` (Lauf 1: 3 zu ungenau; Lauf 2: 1 fehlerhaft, 1 nicht auffindbar).

## Anlass

Abgleich am 2026-11-26 (Belege im Prüfbericht): Die Beispielrechnung 2.2 ist um den Faktor 10 falsch (438 statt 44 km/s); gepulste Plasmatriebwerke werden als „ungetestet“ geführt, obwohl sie seit Jahrzehnten fliegen und 2002 auf EO-1 eine Achse geregelt haben; Mikro-Ionen- und Elektrospray-Triebwerke für Kleinsatelliten und Feinlageregelung sind flugerprobt; Tabelle 6.1 verwechselt NEXT mit dem Dawn-Antrieb und nennt für XIPS-25 falsche Werte. Drei Quellen (JPL 1998, ESA 2020, MIT 2021) sind nicht identifizierbar, NIAC 2019 ist nicht auffindbar, Brophy 2007 ist fehlerhaft.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. 1.1, Beispiel Space Shuttle: „**Missionen:** ~130 Flüge (1981-2011)“ → „**Missionen:** 135 Flüge (1981–2011)“. Zeile „**Treibstoff pro Flug:** ~18 kg“ ersetzen durch „**Treibstoff pro Flug:** RCS-Tanks wurden für jeden Flug neu befüllt; der Verbrauch je Flug war ein Vielfaches von 18 kg (die Zahl ergab sich aus Gesamtladung ÷ Flugzahl und ist kein Verbrauchswert; tatsächlicher Verbrauch nicht online geprüft)“. Zeile „**RCS-Treibstoff:** ~2.400 kg …“ ergänzen um „(Wert am NSTS Shuttle Reference Manual prüfen)“.
   2. 2.1: „$$E_{\text{ion}} = 13,6 \text{ eV} …$$“ → Satz davor: „Ionisationsenergie des H-Atoms 13,6 eV; das H₂-Molekül benötigt 15,4 eV (Dissoziation zusätzlich 4,5 eV)“. Die Größenordnung (~10⁹ J/kg) und die Schlussfolgerung bleiben.
   3. 2.2, Beispiel: „= 4,4 \times 10^{4} \text{ m/s} = 44 \text{ km/s}“ → „= 4,4 \times 10^{5} \text{ m/s} = 438 \text{ km/s}“; „F = 10^{-9} \times 4,4 \times 10^{4} = 4,4 \times 10^{-5} \text{ N} = 0,044 \text{ mN}“ → „F = 10^{-9} \times 4,4 \times 10^{5} = 4,4 \times 10^{-4} \text{ N} = 0,44 \text{ mN}“; „**Problem:** 0,044 mN ist extrem wenig! Für 1 mN braucht man 23× diesen Massenstrom.“ → „**Problem:** 0,44 mN ist wenig; für 1 mN braucht man rund 2,3× diesen Massenstrom. Die ideale Strahlleistung beträgt dabei P = F·v/2 ≈ 96 W; pro Kilowatt Strahlleistung sind bei 1 kV nur etwa 4,6 mN möglich (F/P = 2/v).“ Anmerkung „(für H₂⁺ statt H⁺ etwa 310 km/s)“ ergänzen.
   4. 4.1, Zeile 2025: „| **2025** | 2 | Konzept-Studien (NASA, ESA) | [R] Laufend |“ → „| **2025** | 9 / 1–2 | Elektrische Mikroantriebe zur Lageregelung flugerprobt (gepulste Plasmatriebwerke, Elektrospray, Mini-Ionentriebwerke); H₂-gespeiste Mikrowellen-Pulsdüse als Gesamtkonzept ohne nachgewiesene Studie | [R] / [S] |“.
   5. 4.2, „**Problem (2025):** Existierende Ionen-Triebwerke (z.B. NSTAR) sind riesig (30 kg, 50 cm Durchmesser)“ → „**Ausgangslage (2025):** NSTAR hat 30 cm Gitterdurchmesser, das Antriebssystem wiegt rund 30 kg ohne Xenon. Miniatur-Ionentriebwerke gibt es bereits: ThrustMe NPT30-I2 (1,2 kg mit Iod, 0,8–1,3 mN, Flug 2020; Rafalskyi et al. 2021) und Busek BIT-3 (1,4 kg, bis 1,1 mN, Isp bis 2.150 s). `[R]`“ Die „Lösung (hypothetisch)“ bleibt.
   6. V, Zeile „| **Mikro-Plasma-Pulsing** | [T] | Theoretisch plausibel | 7/10 — Ungetestet |“ → „| **Gepulste Plasmatriebwerke (Prinzip)** | [R] | LES-8/9, TIP/NOVA, EO-1 (2002: Nickachse statt Momentenrad) | 10/10 – Flugerprobt |“ und neue Zeile „| **H₂-Mikrowellen-Pulsbetrieb (ASD)** | [T] | nicht erprobt | 7/10 – Ungetestet |“.
   7. 6.1, Kopf „**[R] Real — Operativ seit 1998**“ → „**[R] Real – NASA-Hauptantrieb seit 1998 (Deep Space 1)**“. Tabelle:
      - „| **NSTAR** | Deep Space 1 (1998) | 92 mN | 3.100 s | 30 kg |“ → „| **NSTAR** | Deep Space 1 (1998), Dawn (2007, 3 Triebwerke) | 19–92 mN | 1.950–3.100 s | ~30 kg (System) |“
      - „| **NEXT** | Dawn (2007) | 236 mN | 4.190 s | 35 kg |“ → „| **NEXT-C** | DART (2021) | bis 237 mN | bis 4.170 s | Masse nicht geprüft |“
      - „| **XIPS-25** | Komm-Satelliten | 25 mN | 2.900 s | 12 kg |“ → „| **XIPS-25** | Boeing-702-Satelliten | 79–165 mN | 3.400–3.500 s | Masse nicht geprüft |“
   8. 6.1, „Alle zu schwach für **Lageregelung** (nur Haupt-Antrieb)“ → „Gitter-Ionentriebwerke dienen als Haupt-, Bahnanhebungs- und Bahnhalteantrieb (auch Drag-Kompensation, GOCE). Für Feinlageregelung fliegen andere elektrische Mikrotriebwerke: Kolloid-/Elektrospray-Triebwerke auf LISA Pathfinder (ST7-DRS, 2016; Anderson et al. 2018) und gepulste Plasmatriebwerke (EO-1, 2002).“ Zeile „Alle für **Langzeit-Missionen**“ bleibt.
   9. 6.2, „**[R] Real — Russische Technik**“ → „**[R] Real – in der Sowjetunion entwickelt, heute weltweit verbreitet**“; „Hall-Triebwerke nutzen **magnetische Felder** statt elektrischer Grids:“ → „Hall-Triebwerke beschleunigen Ionen ebenfalls elektrostatisch, aber ohne Gitter: Ein radiales Magnetfeld hält die Elektronen im Kanal fest und erzeugt so das Beschleunigungsfeld.“; „**Nachteil:** Schwerer, niedriger Isp“ → „**Nachteil:** niedrigerer Isp als Gitter-Ionentriebwerke; Kanalwand-Erosion“; „**Vorteil:** Robuster, weniger Erosion“ → „**Vorteil:** höhere Schubdichte, keine Gittererosion“.
   10. X, Quelle 1 „NASA JPL, "NSTAR Ion Propulsion System", Deep Space 1 Mission Report, 1998“ → „Brophy, J.R., Kakuda, R.Y., Polk, J.E. et al.: Ion Propulsion System (NSTAR) DS1 Technology Validation Report. JPL (Jahr nicht online bestätigt, um 2000)“.
   11. X, Quelle 2 „Brophy, J., et al., "DAWN Ion Propulsion System", *AIAA Space Conference*, 2007“ → „Brophy, J.R., Marcucci, M.G., Ganapathi, G.B., Garner, C.E., Henry, M.D., Nakazono, B. & Noon, D. (2003). The ion propulsion system for Dawn. AIAA/ASME/SAE/ASEE Joint Propulsion Conference, AIAA 2003-4542 (NASA NTRS 20060029232).“
   12. X, Quelle 3 → „Choueiri, E.Y. (2004). A Critical History of Electric Propulsion: The First 50 Years (1906–1956). *Journal of Propulsion and Power*, 20(2), 193–203. DOI 10.2514/1.9245.“
   13. X, Quellen 4 (ESA 2020), 5 (NASA NIAC 2019) und 6 (MIT AeroAstro 2021) **nicht entfernen**, aber jeweils kennzeichnen mit „– nicht identifizierbar bzw. nicht auffindbar (Quellenprüfung 2026-11, Begutachtung 2026-11-26)“. Ergänzen unter [R]:
      - Benson, S.W., Arrington, L.A., Hoskins, W.A. & Meckel, N.J. (2000). Development of a PPT for the EO-1 Spacecraft. NASA/TM-2000-210340 (AIAA-99-2276).
      - Anderson, G. et al. (2018). Experimental results from the ST7 mission on LISA Pathfinder. *Physical Review D*, 98, 102005. DOI 10.1103/PhysRevD.98.102005.
      - Rafalskyi, D. et al. (2021). In-orbit demonstration of an iodine electric propulsion system. *Nature*, 599, 411–415. DOI 10.1038/s41586-021-04015-y.
      - NASA Small Spacecraft Technology Program (2023). State-of-the-Art of Small Spacecraft Technology, Kap. 4 „In-Space Propulsion“ (Ausgabe 2022). https://www.nasa.gov/wp-content/uploads/2023/05/4.-soa-in-space-propulsion-chapter-2022.pdf
   Versionssprung v1.1, Revisionsvermerk: „2026-xx-xx | v1.1: Rechnung 2.2 korrigiert (Faktor 10), Ionentriebwerkstabelle und Stand 2025 berichtigt, gepulste Plasmatriebwerke als flugerprobt [R] geführt, Quellen korrigiert bzw. als nicht identifizierbar gekennzeichnet (OTA-REQ-20261126-002 A).“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):** Abschnittsüberschriften bleiben (Querverweis aus OTA-TEC-0027-2091-DE). Ersetzen:
   - 2.1 und 2.2 (ohne den Satz „**Lösung:** Nur **Mikrogramm** H₂ ionisieren …“, der bleibt) durch: „Ein elektrostatischer Ionenantrieb ionisiert Treibstoff und beschleunigt die Ionen in einem Spannungsgefälle; Wasserstoffionen erreichen bei 1 kV rund 440 km/s. Weil die Strahlleistung mit F·v/2 wächst, liefert ein solcher Antrieb nur wenige Millinewton je Kilowatt. `[R]` Einzelheiten: `DOC:KUE:KUE-SCI-0230-2026-DE`.“
   - VI (6.1 ohne die Liste „ASD unterscheidet sich“, 6.2 ohne den Satz „ASD kombiniert Elemente beider Technologien.“) durch: „Gitter-Ionentriebwerke (NSTAR, NEXT-C, XIPS) und Hall-Triebwerke fliegen als Haupt- und Bahnhalteantrieb; für Feinlageregelung fliegen gepulste Plasmatriebwerke (EO-1, 2002) und Elektrospray-Triebwerke (LISA Pathfinder, 2016), für Kleinsatelliten Mini-Ionentriebwerke um 1 mN. `[R]` Stand und Kennwerte: `DOC:KUE:KUE-SCI-0230-2026-DE`.“ Die Liste „ASD unterscheidet sich“ und der Schlusssatz bleiben wörtlich.
   - In 1.1 das Beispiel Space Shuttle durch: „Das Space-Shuttle-RCS arbeitete mit hypergolem MMH/N₂O₄. `[R]`“ Die ASCE-Tabelle bleibt.
   - X: [R]-Quellen auf „Realgrundlage: `DOC:KUE:KUE-SCI-0230-2026-DE`“ plus Benson et al. 2000 und Rafalskyi et al. 2021 kürzen; [T]- und [S]-Abschnitte bleiben.
   - Versionssprung v1.2, Revisionsvermerk „<Datum>: Realteil nach DOC:KUE:KUE-SCI-0230-2026-DE ausgelagert (OTA-REQ-20261126-002 B).“ I.2, 2.3, III, IV (außer Zeile 2025), VII, VIII und alle Kuratornotizen bleiben wörtlich. Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: wartet auf Thomas** – Setzung, Kuratornotizen und Kopf:
   1. **Titel „Elektrostatische Lageregelung“ / „Aerostatische“ Staudüsen:** Das beschriebene System ist ein elektrischer (Ionen-)Antrieb, keine Lageregelung durch elektrostatische Kräfte. Echte elektrostatische Aktorik (Coulomb-Formationsflug, elektrostatischer Traktor) wirkt nur zwischen Raumfahrzeugen, regelt nur die Relativbewegung und ist im LEO wegen der Debye-Länge von Zentimetern wirkungslos (King et al. 2003; Schaub). Vorschlag: Untertitel → „Elektrische Plasma-Mikrotriebwerke zur Lageregelung“; „aerostatisch“ als Werkbegriff kennzeichnen.
   2. **Kopfzitat Choueiri 2018** („… keinen Treibstoff. Nur Energie.“): in der Recherche nicht belegbar und physikalisch irreführend (Ionenantriebe verbrauchen Treibstoff). Als Kuratorparaphrase kennzeichnen oder streichen.
   3. **1.2 „Kein Treibstoff-Verbrauch“ und „Unbegrenzte Schüsse“:** Das mitgeführte H₂ wird als Stützmasse verbraucht. Vorschlag: „Kein separater RCS-Treibstoff (verbraucht geringe Mengen des ohnehin mitgeführten H₂)“.
   4. **2.3 und [KN-02]:** Mit 0,1 µg je Puls bei 2 kV ergeben sich rund 6 × 10⁻⁵ N·s je Puls, bei 1 kHz also etwa 60 mN Mittelschub und rund 19 kW Strahlleistung je Düse – nicht 0,05 mN und 200 W. Pulsen senkt die Leistung je Newton nicht (F/P = 2/v ist unabhängig vom Tastgrad). Vorschlag: Massenstrom je Puls auf ~0,1 ng setzen (dann passen 5 mN Spitze / 0,05 mN Mittel) und [KN-02] auf „Pulsen erlaubt feine Impulsbits, spart aber keine Energie je Impuls“ ändern.
   5. **Kopf „Status: Kanonisch“** vs. Frontmatter `AKTIV`; Gesamtbewertung V (30/40/30) vs. Revisionsverlauf („30 % [R], 70 % [T]/[S]“) angleichen; `[F]` wird in 4.1/8.2 verwendet, fehlt im Frontmatter `epistemicStatus`.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261126-002 (neues KUE-Dokument).
- `OTA-TEC-0027-2091-DE` (ASCE-Shuttle) und `OTA-SCI-0029-2025-DE` (Massenbudget) übernehmen ASD-Werte (42 kg, 48 kW, RCS-Reduktion); nach Entscheidung C4 bei ihrer Begutachtung abgleichen.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0028 aktualisieren.

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

- C1: Titel und Untertitel → „Elektrische Plasma-Mikrotriebwerke zur Lageregelung“; „aerostatisch“ in 1.2 als Werkbegriff `[F]` gekennzeichnet.
- C2: Kopfzitat als Kuratorparaphrase gekennzeichnet (kein belegtes Choueiri-Zitat; Ionenantriebe verbrauchen Stützmasse).
- C3: 1.2 „Kein separater RCS-Treibstoff (verbraucht geringe Mengen des ohnehin mitgeführten H₂)“; „Unbegrenzte Schüsse“ → „Viele Schüsse (solange Strom und H₂ verfügbar)“.
- C4: Massenstrom je Puls in 2.3 (und Skizze 3.1) auf ~0,1 ng gesetzt (5 mN Spitze / 0,05 mN Mittel bei 2 kV passen damit); KN-02 → Pulsen erlaubt feine Impulsbits, spart aber keine Energie je Impuls.
- C5: Kopfzeile Status an Frontmatter angeglichen („Aktiv“); `F` im `epistemicStatus` ergänzt; Gesamtbewertung 30/40/30 und Revisionsvermerk „30 % [R], 70 % [T]/[S]“ stimmen überein, unverändert.
- OTA-SCI-0028-2025-DE v1.3, Revisionsverlauf ergänzt.
