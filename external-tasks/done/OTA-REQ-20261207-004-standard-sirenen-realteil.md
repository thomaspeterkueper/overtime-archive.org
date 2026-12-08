# OTA-REQ-20261207-004 – OTA-SCI-0093-2026-DE (Standard-Sirenen – Umgebungsbeschleunigung): Realteil nach KUE-Merge auf Grundinformation und Verweis kürzen

Status: done
Erledigt: 2026-12-08 (Claude, Ökosystem-Kreislauf)
Umgesetzt: OTA-SCI-0093-2026-DE v1.1, Punkte 1–4, Verweis auf KUE-SCI-0256-2026-DE; §5–9 und „Fassungen“ unverändert.
Datum: 2026-12-07
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-07-OTA-SCI-0093-2026-DE.md`
Zuordnung: Teile nach KUE – die Abschnitte 2–4 (Liodis et al., arXiv:2609.24476, und die methodische Einordnung) sind werkneutral; ein KUE-Dokument zu Standard-Sirenen gibt es nicht. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261207-003.md`. Die Abschnitte 5–7 (AVI, Test B, Beobachtungsmatrix), 8 (offene Fragen), 9 (epistemischer Status) und „Fassungen“ bleiben OTA.
Voraussetzung: erst umsetzbar, wenn das KUE-Dokument aus EXT-OTA-KUE-20261207-003 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Keine Thomas-Punkte; die AVI-Abschnitte und die Kontrollregel bleiben wörtlich.

## Anlass

Der Realteil gibt den Preprint korrekt wieder (am 2026-12-07 am Volltext abgeglichen: 50 helle BNS-Sirenen bis z ≤ 0,4 für CE + ET, Sichtlinienbeschleunigungen |a∥|/c = 10⁻⁸ bis 10⁻⁶ s⁻¹, Verschiebung von H0 zu kleineren Werten, Anteile ~10 % bzw. ~30 % mit > 3σ in mindestens einem Viertel der Realisierungen). Er ist aber werkneutrales Fachwissen und gehört nach ECO-ARC-0038 nach kueper.com.

## Gewünschte Änderung (nach KUE-Merge, ECO-ARC-0038 §3a)

1. Abschnitte „## 2. Beobachtungs- und Simulationsbasis“ und „## 3. Zentraler Befund“ ersetzen durch „## 2. Realgrundlage (Kurzfassung)“:
   > **[R]** Liodis, Vicente, Roy und Nissanke (Preprint 2026) simulieren Kataloge von 50 hellen Binär-Neutronenstern-Sirenen für Detektoren der nächsten Generation. Enthalten die Signale eine Sichtlinienbeschleunigung aus dichter Umgebung, die bei der Auswertung mit Vakuum-Wellenformen nicht modelliert wird, verschiebt sich der inferierte H0-Wert systematisch zu kleineren Werten; der kombinierte Posterior wird schmaler, aber um einen verzerrten Wert. Schon rund 10 % betroffene Ereignisse (bei |a∥|/c = 10⁻⁶ s⁻¹) können Abweichungen über drei Standardabweichungen erzeugen. Es ist eine Simulationsstudie, keine H0-Messung. Belege, Kennwerte und Grenzen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.
2. Abschnitt „## 4. Bedeutung für Präzisionskosmologie“ wird zu „## 3.“; der erste [H]-Absatz („Standard-Sirenen bleiben …“) entfällt, die Inferenzregel (Zitatblock) und der zweite [H]-Absatz bleiben wörtlich. Abschnitte 5–10 behalten ihre Nummern.
3. §10 Quelle: vor dem Eintrag „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“ ergänzen. Ist der Preprint bis zur Umsetzung in einer Zeitschrift erschienen, die Fundstelle so übernehmen, wie sie im KUE-Dokument steht.
4. Versionssprung auf v1.1 (Frontmatter und Kopfzeile „**Version:**“), Kopfzeile „**Stand:**“ auf das Umsetzungsdatum; Revisionsvermerk als neuer Abschnitt vor „## Fassungen“: „## Revisionsverlauf – <Datum>: v1.1 – Realteil §2–3 nach DOC:KUE:KUE-SCI-NNNN-2026-DE ausgelagert (OTA-REQ-20261207-004).“ Nicht stärker kennzeichnen als KUE.

## Nicht Teil dieses Requests

§5 (Verhältnis zu AVI), §6 (Test B), §7 (Beobachtungsmatrix), §8 (offene Fragen), §9 (epistemischer Status) und „Fassungen“ (einschließlich des Hinweises auf CSC-01) bleiben wörtlich. Die Aufnahme von CSC-01 in die AVI-Testmatrix ist weiterhin ein eigener Request.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261207-003 (neues KUE-Dokument Standard-Sirenen).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0093-2026-DE aktualisiert (Gruppe B).
