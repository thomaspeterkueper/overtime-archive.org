# OTA-REQ-20261208-001 – OTA-SCI-0046-2026-DE (Neuronales Monitoring: EEG und UPE): UPE-Realteil auf Verweis nach KUE-SCI-0175 kürzen, Studienangaben korrigieren

Status: open (Punkte A und B umgesetzt, Punkt C wartet auf Thomas)
Datum: 2026-12-08
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-08-OTA-SCI-0046-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – Teil II (2.1–2.3) ist durch `DOC:KUE:KUE-SCI-0175-2026-DE` (v0.2.1, vor allem §III, §IV, §IVa) abgedeckt. Teil I (EEG-Grundlagen) ist kurzes Lehrbuchwissen und bleibt als Grundinformation. Teile III–V, DE-Protokoll, Λ-Profiling und alle kuratorischen Notizen bleiben OTA.
Voraussetzung: Punkte A und B sofort umsetzbar (KUE-SCI-0175 v0.2.1 liegt in `kueper.com/main`). Grundlage für die Markerteilung ist die Entscheidung von Thomas vom 2026-11-06 in `external-tasks/done/OTA-REQ-20261106-biophotonen-kopf-korrektur.md` (pEEG bleibt im Kanon als künftige Technik [S→F], nicht als Fortsetzung eines heutigen Befunds). Punkt C: **Claude-Status: wartet auf Thomas**.
Teilweise erledigt: 2026-12-09 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – A und B (1–5) umgesetzt in OTA-SCI-0046-2026-DE v1.1; kuratorische Notizen, 3.2 und 4.2 unverändert. Offen: C (wartet auf Thomas).

## Anlass

- Die „iScience-Studie (2024/25) mit 18 Probanden“ ist Casey et al. (2025), *iScience* 28(3), 112019. Teilgenommen haben 20 Personen; 18 gingen in die EEG-Auswertung ein.
- Das „UPE-Spektrum“ der Studie ist das Frequenzspektrum der Zählraten (Unterschiede zum Hintergrund nur unter 1 Hz). Lichtwellenlängen wurden nicht gemessen. Variabilität und Entropie unterschieden sich vom Hintergrund, änderten sich aber nicht zwischen den Aufgaben.
- Bei geschlossenen Augen korrelierte auch das Hintergrundsignal mit dem Alpha-Band; die Autoren verlangen Kontrollmessungen mit Abschirmung.
- Salari et al. (2026, arXiv:2603.26630v2, Preprint, eigene Messung an einer Person) finden unter strengem Lichtabschluss rund drei Größenordnungen weniger Licht als Casey et al. Sie führen deren Signale sehr wahrscheinlich auf Hintergrundlicht zurück, das Restsignal eher auf die Haut als auf das Gehirn.

## Gewünschte Änderung

A. **Kürzung Teil II (ECO-ARC-0038 §3a):** Die Überschrift „TEIL II“ bleibt. 2.1, 2.2 (mit Tabelle) und 2.3 ersetzen durch:
   > Lebendes Gewebe sendet ultraschwaches Licht aus oxidativen Stoffwechselreaktionen aus. `[R]` Casey et al. (2025) maßen am Kopf von 20 Personen (EEG-Auswertung: 18) Photonensignale, die sich in Variabilität und langsamen Schwankungen vom Hintergrund unterschieden und teilweise mit EEG-Rhythmen korrelierten. `[R]` Ob diese Signale Hirnaktivität abbilden, ist umstritten: Eine Gegenanalyse (Salari et al. 2026, Preprint) führt sie überwiegend auf Hintergrundlicht und Kopfhaut zurück. `[H]` Im Kanon ist pEEG eine künftige Messtechnik, deren Hirnbezug im Universum gesetzt ist. `[S→F]` Mechanismen, Intensitäten und Studienlage: `DOC:KUE:KUE-SCI-0175-2026-DE`.

   Die kuratorische Notiz „UPE/pEEG [R→T]“ folgt unverändert.

B. **Studienangaben und Marker außerhalb von Teil II:**
   1. 3.1, Tabelle, Zeile „Klinische Evidenz 2026“, Spalte UPE/pEEG: „Frühphase (n=18, ein Labor)“ → „Frühphase (n=20, EEG-Auswertung n=18, ein Labor; Hirnbezug umstritten)“. Zeile „Epistemischer Status“: „[R→T] Empirisch, früh“ → „[R] Messung / [H] Hirnbezug“.
   2. 4.1, Tabelle, Zeile 2026: „n=18, ein Labor, Proof-of-Concept“ → „n=20 (EEG-Auswertung n=18), ein Labor, Hirnbezug umstritten“; Klassifikation „[R]“ → „[R/H]“.
   3. Teil V, Zeile „pEEG-Korrelation (n=18)“: Klassifikation „[R→T]“ → „[R] Messung / [H] Hirnbezug“; Begründung → „Ein Labor; Gegenanalyse 2026 (Preprint)“.
   4. Querverweise: Zeile „DOC:KUE:KUE-SCI-0175-2026-DE | Realgrundlage UPE“ ergänzen.
   5. Versionssprung auf v1.1 (Frontmatter und Kopftabelle), Zeile im Revisionsverlauf: „v1.1 | <Datum> | UPE-Realteil nach DOC:KUE:KUE-SCI-0175-2026-DE ausgelagert; Studienangaben und Marker korrigiert (OTA-REQ-20261208-001 A/B).“

C. **Claude-Status: wartet auf Thomas**
   1. 3.2, erster Absatz: „Die iScience-Studie formuliert es explizit: …“ gibt die Studie nicht richtig wieder. Vorschlag: „Casey et al. (2025) lassen offen, ob sich aus passiver Lichtemission Hirnzustände so ableiten lassen wie aus elektrischen und magnetischen Feldern. Das OTA-Modell setzt auf Arbeitsteilung, nicht auf Gleichwertigkeit.“
   2. „Zusammenfassung des Kurators“ (Kernbefund „UPE erfasst den metabolisch-oxidativen Zustand des Gewebes“) und Notiz „UPE/pEEG“ („Das Proof-of-Concept ist real“): gegebenenfalls um „Hirnbezug umstritten“ ergänzen.
   3. 4.2: „Marsatmosphäre (0,6% O₂-Partialdruck, ca. 600 Pa Gesamtdruck)“ – real enthält die Marsluft nur rund 0,16 % Sauerstoff, und die Neuro-Labs liegen vermutlich in Druckhabitaten. Absicht oder Versehen? (Setzung [F], wird nicht ohne Entscheidung geändert.)

## Wirkung

- `kueper.com`: `EXT-OTA-KUE-20261208-001` (Studiendetails in KUE-SCI-0175 ergänzen; keine Voraussetzung für A/B).
- `OTA-LSC-0003-2026-DE`, `OTA-SCI-0048-NACHTRAG-2026-DE`: dieselbe Einordnung bei ihrer Begutachtung prüfen.
