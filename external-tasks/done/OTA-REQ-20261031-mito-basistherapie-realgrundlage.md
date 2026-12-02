# OTA-REQ-20261031-002 – OTA-LSC-0004-2026-DE (Mitochondriale Basistherapie): Realgrundlage korrigieren

Status: done
Datum: 2026-10-31
Quelle: Begutachtung nach ECO-ARC-0037 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-10-31-OTA-LSC-0004-2026-DE.md`
Claude-Status: entschieden – Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0)
Betrifft: nur [R]/[T]-Kennzeichnungen in Teil IV und Tabelle 4.2. Λ-Synthese (Teil V, KN-01/03/04) bleibt unberührt.

## Befunde und Änderungsvorschlag

1. **CoQ10 „400 mg i.v. · stationär · [R]“ (Tabelle 4.1, KN-02):** Eine zugelassene i.v.-Darreichung von CoQ10 gibt es nicht. I.v.-Ubidecarenon existiert nur als Prüfpräparat (BPM31510-IV, Phase-2b-Studie Glioblastom, ESMO 2025; FDA-Rare-Pediatric-Disease-Designation für primären CoQ10-Mangel). Vorschlag: Zeile als [F] (EIQM-Protokoll 2031) bzw. [T] kennzeichnen; KN-02 („[R→F]“) so formulieren, dass nur die orale Dosierung real ist. [R] Befund, `quelle`.
2. **„Bei Komplex-I-Problemen wirkt CoQ10 als partieller Bypass“ (4.1) – sachlich falsch:** Den Komplex-I-Bypass über NQO1 zeigt das kurzkettige Analogon **Idebenon** (Haefeli et al. 2011, PLoS ONE, DOI 10.1371/journal.pone.0017963); CoQ10 ist ein schlechtes NQO1-Substrat. Idebenon ist in der EU für LHON zugelassen (Raxone, 2015). Vorschlag: Satz auf Idebenon umstellen, CoQ10 als Elektronenträger/Antioxidans belassen. [R].
3. **Evidenzstärke CoQ10 bei Mitochondrienerkrankungen:** Klare Wirksamkeit nur beim *primären* CoQ10-Mangel; für andere primäre Mitochondriopathien ist die Studienlage schwach bzw. negativ. Satz „verbessert Membranpotenzial, ATP-Produktion …“ als [T] (präklinisch/klein) kennzeichnen.
4. **Ubiquinol „bei gleicher mg-Dosis wirksamer“:** Bioverfügbarkeitsvorteil ist formulierungsabhängig und strittig – [T] statt implizit [R].
5. **Sicherheitsangabe:** „Bis 1200 mg/Tag klinisch untersucht“ – in Studien wurden deutlich höhere Dosen (bis 2400–3000 mg/Tag) geprüft; 1200 mg/Tag ist die gut belegte Sicherheitsgrenze (Observed Safe Level). Umformulieren (Quelle am Original prüfen).
6. **NMN/NR „noch laufende Forschung [T]“ (Tabelle 4.2):** Neu: NOPARK-Studie, Brage et al., *JAMA* (Okt. 2026), DOI 10.1001/jama.2026.18828 – 410 Patienten mit früher Parkinson-Krankheit, NR 2 × 500 mg/Tag über 52 Wochen: kein klinischer Nutzen (MDS-UPDRS geringfügig zugunsten Placebo), Nebenwirkungen vergleichbar. Vorschlag: ergänzen „große RCT ohne klinischen Nutzen bei Parkinson (2026)“. [R].
7. **Kopf-Status „Kanonisch“ vs. Frontmatter `AKTIV`** – bei der Umsetzung angleichen. (Tippfehler „Bioenergitik“ und „DS-I-Territoy“ wurden bei der Begutachtung direkt korrigiert.)

## Wirkung

Keine Wirkung auf andere Repositories erkannt. OTA-intern: `OTA-SCI-0048-2031-DE` bleibt als Fiktion unberührt; nur die [R]-Kennzeichnung der Brücke in diesem Dokument ändert sich.

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

In `OTA-LSC-0004-2026-DE` v1.1:
- Punkt 1: CoQ10-Akutzeile (400 mg i.v.) und KN-02 als [F] (EIQM-Protokoll 2031); realer Stand (nur Prüfpräparat BPM31510-IV) ergänzt; nur die orale Dosierung bleibt [R].
- Punkt 2: Komplex-I-Bypass auf Idebenon (Haefeli et al. 2011; Raxone 2015) umgestellt.
- Punkt 3: CoQ10-Wirksamkeit als [T] mit Evidenzlage (klar nur bei primärem CoQ10-Mangel).
- Punkt 4: Ubiquinol-Vorteil als [T], formulierungsabhängig und strittig.
- Punkt 5: Sicherheitsangabe: 1200 mg/Tag Observed Safe Level, geprüft bis 2400–3000 mg/Tag.
- Punkt 6: NOPARK-Studie (Brage et al., JAMA 2026) in Tabelle 4.2 ergänzt.
- Punkt 7: Status-Kopf AKTIV (Frontmatter gilt).
