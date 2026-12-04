# OTA-REQ-20261202-003 – OTA-SCI-0037-2026-DE (Vakuumresonanz, STAR-Λ–Λ̄-Spinkorrelation): Realteil und Literatur korrigieren, danach Realteil auf Verweis nach KUE-SCI-0168 kürzen

Status: done
Datum: 2026-12-02
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-02-OTA-SCI-0037-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – `KUE-SCI-0168-2026-DE` v0.2 (Messbefund STAR/CMS, QCD-Deutung, Grenzen) deckt II und den CMS-Teil von 5.1 vollständig ab; Casimir-Grundlage in `KUE-SCI-0012-2026-DE` §6.1. Bleibt OTA: III.1/III.3 als kurze Realanker, IV, V (Hypothesen/Spekulation), 5.3, VI, VIII (Omnizedenz), alle Kuratornotizen (χ-Feld, noXIA, RESO). Abweichungen nach KUE per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261202-003.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B setzt `KUE-SCI-0168-2026-DE` ≥ v0.2 in `kueper.com/main` voraus (erfüllt); empfohlen nach Merge von EXT-OTA-KUE-20261202-003 (dann v0.3). Punkt C bis auf C.3 (8.2) und C.9 am 02.12.2026 entschieden und umgesetzt.
Claude-Status: entschieden (Thomas-Entscheidung 02.12.2026) – C.3 Teil 8.2 umgesetzt (v1.2.1; „Vakuumresonanz“/„Feldkondensation“ konditional als Modellbegriffe). C.1, C.2, C.3 (5.3), C.4–C.7 am 02.12.2026 umgesetzt (v1.2); C.9 am 02.12.2026 umgesetzt (Verweise in OTA-SCI-0036 v1.2 und OTA-SCI-0041 v1.1.3 gestrichen); C.8 mit Punkt B erledigen.
Erfasst die 3 ungeprüften Einzelangaben zu OTA-SCI-0037-2026-DE aus `status/quellenpruefung-2026-11.md` (alle geprüft).

## Anlass

Abgleich am 2026-12-02 (Belege im Prüfbericht) mit der STAR-Arbeit (*Nature* 650, 65–71; arXiv:2506.05499), CMS-PAS-HIN-26-002, den BNL-Mitteilungen vom 04.02. und 06.02.2026 und KUE-SCI-0168 v0.2: Kernzahlen korrekt. Zu korrigieren: „relatives Polarisationssignal“ (P ist ein Spin-Korrelationsparameter), Marker [HYPOTHETICAL] für die Definition P = 1/3, fehlender SU(6)-/Burkardt-Jaffe-Kontext, [ESTABLISHED] für die nur vorläufige CMS-Messung (KUE: „[R, vorläufig]“), Satzrest zum „Beam Energy Scan II 2025–2028“ (BES-II endete 2021), „erstmals“ im Prolog (widerspricht III.3), unvollständige Literatur (Band/Seiten, Artikelnummer, Einordnung Weinberg/Popper), fehlender DESI-Kontext zur Dunklen Energie.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):** (Alt-Text über Zeilenumbrüche hinweg wie im Original)
   1. I, 2. Absatz: „Die RHIC-Daten liefern nun erstmals eine *direkte experimentelle Zugangsmöglichkeit* zu dieser Frage, auch wenn die ontologische Deutung des Vakuums weiterhin umstritten bleibt.“ → „Die RHIC-Daten eröffnen nun einen *neuen experimentellen Zugang* zu dieser Frage – über die Spin-Dynamik während der Hadronisierung –, auch wenn die ontologische Deutung des Vakuums weiterhin umstritten bleibt.“
   2. 2.3: „entsprechend einem relativen Polarisationssignal von rund **(18 ± 4)%**, mit 4,4σ Signifikanz gegenüber null.“ → „in Prozent ausgedrückt rund **(18 ± 4) %** (statistische und systematische Unsicherheit quadratisch addiert), mit 4,4σ Signifikanz gegenüber null.“
   3. 2.3: „**\[HYPOTHETICAL\]** Für parallele Spins beträgt das mit der STAR-Methode maximal messbare Korrelationsmaß P = 1/3. Unter der Annahme“ → „**\[ESTABLISHED\]** Für parallele Spins beträgt das mit der STAR-Methode maximal messbare Korrelationsmaß P = 1/3. **\[HYPOTHETICAL\]** Unter der Annahme“; und „Der Messwert ist damit innerhalb der Unsicherheiten vereinbar.“ → „Die STAR-Autoren bezeichnen den Messwert als mit diesem Modell vereinbar (nominell liegt er rund 2σ darüber); das Burkardt-Jaffe-Modell (P = 0,015 ± 0,002) wird von den Daten nicht gestützt.“
   4. 2.4: „Publikation: STAR Collaboration, *Nature* (Februar 2026), DOI: 10.1038/s41586-025-09920-0.“ → „Publikation: STAR Collaboration, *Nature* 650, 65–71 (online 4. Februar 2026), DOI: 10.1038/s41586-025-09920-0.“
   5. 5.1: „RHIC beendete seine letzten Kollisionen im Februar 2026 und wird für den Electron-Ion Collider umgebaut; ein „Beam Energy Scan II 2025--2028" findet nicht statt.“ → „**\[ESTABLISHED\]** RHIC beendete seine letzten Kollisionen am 6. Februar 2026 und wird zum Electron-Ion Collider umgebaut; weitere STAR-Ergebnisse beruhen auf bereits aufgezeichneten Daten. Vergleichsmessungen bei niedrigeren Energien sind an anderen Anlagen vorgeschlagen (z. B. SPD/NICA, Preprint 2026).“
   6. 5.1: „**\[ESTABLISHED\]** **Vorläufiger Kollaborationsbefund (noch nicht peer-reviewed):**“ → „**\[ESTABLISHED, vorläufig\]** **Vorläufiger Kollaborationsbefund (noch nicht peer-reviewed):**“; nach „der zugrunde liegende Mechanismus ist offen.“ einfügen: „Für gleichartige Paare (ΛΛ, Λ̄Λ̄) findet CMS bei kleinem ΔR negative Korrelationen; in pp sind die Korrelationen größer als in pPb. Eine Zeitschriftenfassung lag am 2026-12-02 nicht vor.“
   7. 5.1: „Die Vakuumenergie ist ein Hauptkandidat für die Dunkle Energie.“ → „Die Vakuumenergie (kosmologische Konstante) ist der Standardkandidat für die Dunkle Energie; DESI-Daten (DR2, 2025) bevorzugen in Kombination mit CMB und Supernovae allerdings mit 2,8–4,2σ eine zeitlich veränderliche Dunkle Energie – noch nicht entschieden.“
   8. VII, Kurzfristig: „RHIC selbst hat 2026 den Kollisionsbetrieb beendet und geht in den EIC-Umbau über.“ → „RHIC selbst hat am 6. Februar 2026 den Kollisionsbetrieb beendet und geht in den EIC-Umbau über.“
   9. IX Quellen:
      - STAR-Eintrag ersetzen: „STAR Collaboration: „Measuring spin correlation between quarks during QCD confinement“, *Nature* 650, 65–71 (2026), online 4. Februar 2026. DOI: 10.1038/s41586-025-09920-0. Preprint: arXiv:2506.05499 (Preprint-Titel: „Probing QCD Confinement with Spin Entanglement“).“
      - Yang et al.: „Physical Review Letters 121 (2018).“ → „Physical Review Letters 121, 212001 (2018). arXiv:1808.08677.“
      - Weinberg aus „Wissenschaftsphilosophie“ in eine neue Rubrik „**Kosmologische Konstante und Dunkle Energie**“ verschieben und dort ergänzen: „DESI Collaboration: „DESI DR2 Results II: Measurements of Baryon Acoustic Oscillations and Cosmological Constraints“, arXiv:2503.14738 (2025).“
      - Popper: „– Zur Frage der Realität theoretischer Entitäten.“ → „– Zur Abgrenzung empirisch prüfbarer Aussagen (Falsifizierbarkeit).“
      - Unter „Primärliteratur“ ergänzen: „Realgrundlage und Forschungsstand: `DOC:KUE:KUE-SCI-0168-2026-DE`.“
   10. Metadaten (`title` und `review`-Block wurden bei der Begutachtung am 2026-12-02 bereits direkt korrigiert): `relatedDocuments: []` ersetzen durch
      ```yaml
      relatedDocuments:
        - target: "KUE-SCI-0168-2026-DE"
          relation: "basis"
          context: "Realgrundlage: STAR- und CMS-Messung der Λ–Λ̄-Spinkorrelation, Einordnung."
        - target: "KUE-SCI-0012-2026-DE"
          relation: "basis"
          context: "Casimir-Effekt und Quantenvakuum (§6.1)."
        - target: "OTA-RED-0022-MULTI-DE"
          relation: "related"
          context: "Im Dokument ausdrücklich unter den Querverweisen aufgeführt."
          descriptionStatus: "explicit"
        - target: "OTA-FND-0005-2025-DE"
          relation: "related"
          context: "Im Dokument ausdrücklich unter den Querverweisen aufgeführt (AVI-Modell, Vakuum-Katastrophe)."
          descriptionStatus: "explicit"
        - target: "OTA-SCI-0024-2026-DE"
          relation: "related"
          context: "Im Dokument ausdrücklich unter den Querverweisen aufgeführt."
          descriptionStatus: "explicit"
        - target: "OTA-TEC-0022-2025-DE"
          relation: "related"
          context: "Im Dokument ausdrücklich unter den Querverweisen aufgeführt (RESO-Antrieb)."
          descriptionStatus: "explicit"
        - target: "OTA-BIO-0003-2195-EN"
          relation: "related"
          context: "In KN-6.1 genannt (χ-Feld, VKS)."
          descriptionStatus: "explicit"
        - target: "OTA-RED-0023-2026-DE"
          relation: "related"
          context: "Verweist auf dieses Dokument als experimentelle Grundlage."
          descriptionStatus: "explicit"
      ```
      (Ziele vor dem Eintragen auf Existenz prüfen; `npm run verify` muss grün bleiben.)
   Versionssprung v1.2 (Frontmatter und Kopf „**Version:** 1.2“), Revisionsvermerk als neue Zeile unter dem v1.1-Vermerk: „2026-xx-xx | v1.2: Realteil an STAR (*Nature* 650) und CMS-PAS-HIN-26-002 angeglichen (Korrelationsparameter statt Polarisation, SU(6)/Burkardt-Jaffe, CMS als vorläufig markiert, RHIC-Ende 06.02.2026, DESI-Kontext), Literatur und Metadaten korrigiert (OTA-REQ-20261202-003 A).“

B. **Kürzung auf Verweis (ECO-ARC-0038 §3a; KUE-SCI-0168 vorhanden):**
   - II (2.1–2.4, ohne KN-2.1) ersetzen durch: „**\[ESTABLISHED\]** Die STAR Collaboration hat 2026 in Proton-Proton-Kollisionen bei √s = 200 GeV am RHIC eine positive Spinkorrelation kurzreichweitiger ΛΛ̅-Hyperonenpaare gemessen (P_ΛΛ̅ ≈ 0,18, 4,4σ); bei großer Paarseparation ist sie mit null vereinbar. **\[INTERPRETATION\]** Die Autoren deuten dies als mit der Vererbung spin-korrelierter s-s̄-Paare aus dem QCD-Vakuumkondensat und mit Dekohärenz während der Hadronisierung vereinbar; gemessen ist die hadronische Korrelation, nicht ein „virtuelles“ Paar. Einzelheiten, Modellvergleich und Quellen: `DOC:KUE:KUE-SCI-0168-2026-DE`.“ KN-2.1 bleibt wörtlich.
   - 5.1, CMS-Absatz ersetzen durch: „**\[ESTABLISHED, vorläufig\]** Eine vorläufige CMS-Messung (2026) bei LHC-Energien findet keine vergleichbare positive ΛΛ̅-Kurzbereichskorrelation; eine Kollisionsenergieabhängigkeit ist möglich. → `DOC:KUE:KUE-SCI-0168-2026-DE`.“
   - III.3, Absatz Lamb/Casimir: Satz „Diese Befunde stützen …“ bleibt; am Ende ergänzen „→ `DOC:KUE:KUE-SCI-0012-2026-DE` §6.1“.
   - IX: „Primärliteratur (RHIC-Experiment)“ kürzen auf „Realgrundlage: `DOC:KUE:KUE-SCI-0168-2026-DE`“ plus STAR-Eintrag (Wortlaut nach A); BNL- und CMS-Eintrag entfallen (in KUE). Übrige Rubriken bleiben.
   - Alles Übrige (I, III, IV, V außer CMS-Absatz, VI–VIII, alle KN, Status-Übersicht) bleibt unverändert.
   - Versionssprung v1.3, Revisionsvermerk „<Datum> | v1.3: Realteil (II, CMS-Vergleich) nach DOC:KUE:KUE-SCI-0168-2026-DE ausgelagert (OTA-REQ-20261202-003 B).“ Nicht stärker kennzeichnen als KUE ([ESTABLISHED, vorläufig] für CMS).

C. **Claude-Status: C.1–C.7, C.9 entschieden (Thomas, 02.12.2026) und umgesetzt; C.8 mit B** – Interpretations-/Spekulationsebene, Kuratornotizen, Omnizedenz:
   1. Markerlegende: [INTERPRETATION] steht für die QCD-Modelldeutung der STAR-Autoren (2.2, 2.3, 3.2 – in KUE [T]) und für die Omnizedenz-Sprache (VI, VIII). Vorschlag: für die QCD-Deutung einen eigenen Marker (z. B. [THEORETICAL] ≙ T) einführen; Thomas entscheidet.
   2. VI: „Die RHIC-Daten stützen ein Bild, in dem Identität …“ widerspricht der eigenen Warnung („NICHT durch die RHIC-Daten gestützt“). Vorschlag: „Die RHIC-Daten werden hier zum Anlass für ein Bild genommen, in dem Identität …“.
   3. 5.3 „Information als Grundkategorie“ („beim Übergang vom Virtuellen zum Realen“) und 8.2 „Vakuumresonanz“/„Feldkondensation“ („virtuelle Teilchenpaare als getaktetes Hintergrundrauschen existieren“, „virtuelle Zustände … auskristallisieren“) setzen die in 2.1/3.2 zurückgenommene Vorstellung als Tatsache voraus. Vorschlag: konditional formulieren („Wenn man … als Übergang vom Virtuellen zum Realen liest, …“). Setzung – nur auf Entscheidung.
   4. VII „Mittelfristig (10–30 Jahre)“ als [HYPOTHETICAL] markiert (Vakuumsensoren, Quanteninformation), während 3.2/5.2 dasselbe als [SPECULATIVE] ohne Grundlage einstufen. Vorschlag: [SPECULATIVE]. Ebenso 5.1 „Neue Teilchenphysik“: Teil „hypothetische supersymmetrische Partner“ → [SPECULATIVE].
   5. IV Position B: Zitat „Feynman-Diagramme sind Rechenhilfen, keine Abbilder der Realität.“ ohne Quelle – Anführungszeichen entfernen (sinngemäß) oder belegen.
   6. KN-5.1: „~40 Größenordnungen“ → optional „~40–45 Größenordnungen“ ((Λ_QCD)⁴ ≈ 10⁴³–10⁴⁴ × ρ_Λ). Kuratornotiz – nur auf Wunsch.
   7. Kopf „**Status:** Kanonisch“ vs. Frontmatter `AKTIV` – angleichen?
   8. Status-Übersicht (Anteile) nach B neu schätzen?
   9. Signaturkollision: OTA-SCI-0036-2026-DE (Z. 78, 110, 141, 232, 408, 537) und OTA-SCI-0041-2026-DE (Z. 616) verweisen auf „OTA-SCI-0037-2026-DE: Kosmologische Integration“ (DESI/DES, JWST, Axion-R(a), DM-Filamente). Unter der Signatur steht die Vakuumresonanz. Thomas entscheidet: neue Signatur für das geplante Kosmologie-Dokument und Verweise in 0036/0041 anpassen, oder Hinweis ergänzen.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261202-003 (Ergänzung KUE-SCI-0168 v0.3: CMS-Details, RHIC-Ende, NICA/SPD, Herkunftsebene/Prüfstand).
- `overtime-archive.org`: OTA-SCI-0036-2026-DE und OTA-SCI-0041-2026-DE (Signaturkollision, C9); OTA-RED-0023-2026-DE verweist auf dieses Dokument (keine Änderung nötig).
- Andere Repositories: keine direkte Wirkung erkannt.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): neue Zeile OTA-SCI-0037-2026-DE in Gruppe K.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – OTA-SCI-0037-2026-DE v1.2: neuer Marker [THEORETICAL] (≙ T) für die QCD-Modelldeutung in 2.2, 2.3, 3.2 (C.1); VI „RHIC-Daten stützen“ → „werden zum Anlass genommen“ (C.2); 5.3 konditional (C.3, Teil 1); VII Mittelfristig und SUSY in 5.1 [SPECULATIVE] (C.4); Feynman-Satz sinngemäß (C.5); KN-5.1 „~40–45“ (C.6); Kopf-Status „Aktiv“ = Frontmatter (C.7, Regel 2). Offen: C.3 Teil 8.2 (Omnizedenz-Begriffsdefinitionen) und C.9 Signaturkollision (wartet auf Thomas); C.8 Status-Übersicht zusammen mit B; A und B normale Bearbeitung (A dann v1.3).

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – C.9: Signaturkollision „OTA-SCI-0037-2026-DE: Kosmologische Integration“ nach der Regel „Kaputte Werkverweise“ aufgelöst – Verweise gestrichen in OTA-SCI-0036-2026-DE v1.2 (Executive Summary, 1.1, 1.2, 1.4, 4.2, 8.1) und OTA-SCI-0041-2026-DE v1.1.3 (XI). Offen: C.3 Teil 8.2 (Omnizedenz-Begriffsdefinitionen, wartet auf Thomas); C.8 mit B; A und B normale Bearbeitung.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – - C.3 Teil 8.2: OTA-SCI-0037-2026-DE v1.2.1 – Begriffsdefinitionen „Vakuumresonanz“ und „Feldkondensation“ konditional als Modellbegriffe der Omnizedenz gefasst („Modellbegriff der Omnizedenz, kein Befund: Wenn man … liest, …“); Terminologie-Mapping und Modell unverändert. Offen: C.8 (Status-Übersicht) zusammen mit Punkt B; A und B normale Bearbeitung (kein Thomas-Punkt mehr).

## Erledigt

Status: done
Erledigt: 2026-12-04 – Ökosystem-Kreislauf (Claude), Branch `claude/OTA-REQ-20261202-003-AB`.

## Umgesetzt

- Punkt B in `OTA-SCI-0037-2026-DE` v1.3: II (2.1–2.4) auf Grundinformation mit Verweis `DOC:KUE:KUE-SCI-0168-2026-DE` gekürzt (KN-2.1 wörtlich; Deutung der STAR-Autoren als [THEORETICAL] nach C.1), CMS-Absatz in 5.1 als [ESTABLISHED, vorläufig] mit Verweis, Casimir-Absatz in III.3 mit Verweis `DOC:KUE:KUE-SCI-0012-2026-DE` §6.1, IX „Primärliteratur“ auf Realgrundlage + STAR-Eintrag gekürzt (BNL- und CMS-Eintrag entfallen).
- Punkt A: A1 (Prolog), A5 (RHIC-Ende 06.02.2026, SPD/NICA), A7 (DESI-Kontext), A8 (VII), A9 (Quellen: STAR *Nature* 650, Yang et al. PRL 121, 212001, Rubrik „Kosmologische Konstante und Dunkle Energie“ mit DESI DR2, Popper), A10 (`relatedDocuments`, alle Ziele geprüft) wie gewünscht; A2–A4 und A6 betrafen Text in II bzw. im CMS-Absatz, der durch B ersetzt ist.
- C.8: Status-Übersicht nach B neu geschätzt ([THEORETICAL] ergänzt).
- `npm run verify` und `tools/validate_ota_metadata.py` grün. Alle Punkte A–C erledigt; nichts wartet auf Thomas.
