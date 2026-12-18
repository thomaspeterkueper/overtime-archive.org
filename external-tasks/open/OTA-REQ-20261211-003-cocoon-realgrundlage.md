# OTA-REQ-20261211-003 – OTA-TEC-0033-2026-DE (Cocoon-System): Vibrationswerte nachrechnen, Evidenzlage nennen, später auf KUE verweisen

Status: open (Punkt A umgesetzt; B wartet auf Thomas, C auf KUE-Merge)
Datum: 2026-12-11
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-11-OTA-TEC-0033-2026-DE.md`
Zuordnung: Teile nach KUE – das Gerätekonzept, die Presets und Teil VIII bleiben OTA; die Evidenzlage zu Ganzkörpervibration, Photobiomodulation und Flotation gehört als Übersicht nach kueper.com (`kueper.com/external-tasks/open/EXT-OTA-KUE-20261211-001.md`, schließt OTA-LSC-0006/0007 ein).
Voraussetzung: Punkt A sofort umsetzbar (nur Quellen und Evidenzsatz). Punkt B: **Claude-Status: wartet auf Thomas** (Geräteparameter und Kennzeichnung des Konzepts). Punkt C erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261211-001 in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN`).

## Anlass

- **Rechenfehler:** Der eigene Kalibrieranker (3.3, a_peak = (2πf)² · A) ist richtig, die Presets halten ihn aber nicht ein. Mit A = 0,5 mm ergeben 6–8 Hz nur 0,07–0,13 g (Preset 1 Phase B und Woche 1–2 nennen 0,3–0,4 g); 8–10 Hz bei 1 mm ergeben 0,26–0,40 g (Woche 3–4 nennt 0,5–0,6 g). Für 0,3 g bei 6 Hz wären rund 2 mm Amplitude nötig. Unklar ist außerdem, ob A die Amplitude oder Spitze-Spitze ist (3.1 nennt „mm p-p“, das Beispiel rechnet mit 1 mm als A).
- **Evidenz Vibration:** Cochrane-Review (Bidonde et al. 2017): 4 RCTs, 150 Frauen mit Fibromyalgie, Evidenz sehr niedrig, Nutzen unsicher. Metaanalyse Chang et al. 2025 (*Sci. Rep.* 15, 32918): 7 RCTs, kleine Verbesserung im FIQ, beim Schmerz kein signifikanter Effekt, GRADE niedrig. Die Studien nutzten 12,5–40 Hz und 2–4 mm – nicht das Band 5–20 Hz bei 0,5–2 mm, das hier als [R→T] erscheint. Petrigna et al. (2024) nennt Parameter nur als zu prüfende Hypothese; unter 20 Hz können Beschwerden an Brust, Kopf und Kiefer auftreten.
- **Evidenz PBM:** Systematische Übersicht Ferreira et al. 2026 (*Front. Integr. Neurosci.* 20, 1717372): 14 RCTs zu chronischem Schmerz, wegen heterogener Parameter keine Metaanalyse; analgetisches Potenzial, geringe Nebenwirkungen, aber keine Standardprotokolle.
- Teil IV–VI lesen sich wie Behandlungsanleitungen. Für OTA-LSC-0007 hat Thomas am 02.12.2026 einen Hinweiskasten („keine Therapieempfehlung“) und die Kennzeichnung der Parameter als [T] entschieden; für dieses Dokument fehlt beides.

## Gewünschte Änderung

A. **Sofort umsetzbar:**
   1. Teil IV, unter der Überschrift neu: „*Evidenzlage [R]: Für Ganzkörpervibration bei Fibromyalgie ist die Evidenz niedrig bis sehr niedrig (Bidonde et al. 2017, Cochrane CD011755; Chang et al. 2025, Sci. Rep. 15, 32918); die Studien nutzten 12,5–40 Hz. Für Photobiomodulation bei chronischem Schmerz zeigen RCTs analgetisches Potenzial bei uneinheitlichen Parametern (Ferreira et al. 2026, Front. Integr. Neurosci. 20, 1717372). Eine Kombination der drei Modalitäten ist nicht untersucht.*“
   2. Neuer Abschnitt „Quellen“ vor den Querverweisen mit den drei genannten Arbeiten (DOIs 10.1002/14651858.CD011755.pub2, 10.1038/s41598-025-18282-6, 10.3389/fnint.2026.1717372) und Petrigna et al. (2024), *J. Funct. Morphol. Kinesiol.* 9(2), 100.
   3. Version v1.2 (Frontmatter und Kopf); Revisionsverlauf: „v1.2 | <Datum> | Evidenzlage und Quellen ergänzt (OTA-REQ-20261211-003 A).“

B. **Claude-Status: wartet auf Thomas:**
   1. Vibrationswerte konsistent machen: festlegen, ob A die Amplitude ist (dann 3.1 „0,25–1,0 mm Amplitude“ statt „0,5–2,0 mm p-p“), und entweder die g-Werte oder die mm-Werte in 4.2, 4.4, 4.5 und Teil V nachrechnen. Vorschlag bei festen g-Werten: Preset 1 Phase B „6–8 Hz, ~1,5–2 mm, ~0,3 g“; Woche 1–2 „6–8 Hz · 1,5–2 mm · 0,3 g“; Woche 3–4 „8–10 Hz · 1,5–2 mm · 0,5–0,6 g“. Das übersteigt teils den Max. Hub 1–2 mm (3.3) – dann eher die g-Werte senken.
   2. Teil I, IV und V: Marker „[R→T]“ → „[T]“ (Konzept auf Basis von Einzelbefunden), analog OTA-LSC-0007 Punkt 1.
   3. Hinweiskasten im Kopf analog OTA-LSC-0007: „Gerätekonzept und In-universe-Protokolle; keine Therapieempfehlung. Ganzkörpervibration und Lichttherapie nur nach ärztlicher Abklärung.“

C. **Nach KUE-Merge:** Den Evidenzsatz aus A.1 auf einen Satz kürzen und mit „Stand und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`“ ergänzen. Presets, Ökonomie, Teil VIII und Querverweise bleiben. Versionssprung mit Vermerk.

## Erledigt direkt (2026-12-11)

Frontmatter `version` auf v1.1 (wie Kopf und Revisionstabelle), `title` von der Signatur auf den Dokumenttitel gesetzt.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261211-001 (Evidenzübersicht).

## Umsetzungsstand

- 2026-12-18 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A umgesetzt** in OTA-TEC-0033-2026-DE v1.2. Offen bleiben B (**Claude-Status: wartet auf Thomas**) und C (KUE-Dokument aus EXT-OTA-KUE-20261211-001 liegt noch nicht in `kueper.com/main`).
