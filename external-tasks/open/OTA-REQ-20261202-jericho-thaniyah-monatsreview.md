# OTA-REQ-20261202 – Jericho, Khirbet Thaniyah: Methodikabgleich und monatlicher Review

**Status:** open · **Angelegt:** 2026-12-02 · **Rhythmus:** monatlich als Dokumentmetadatum, nicht als eigene Automation. **Fälligkeit:** `src/content/documents/OTA-SCI-0010-2025-DE.md` → `review.next: 2027-01-02`. Der vorhandene zentrale Review-Prozess muss fällige Dokumente einsammeln; diese Kopplung ist bislang nicht nachgewiesen.

## Kontext
Sapienza Rom / palästinensisches Ministerium meldeten drei monumentale Felsgräber der späthasmonäisch/frührömischen Zeit bei Khirbet Thaniyah, nordwestlich Tell es-Sultan. Quelle: https://www.uniroma1.it/en/node/558258 . Ausgrabung läuft; Sozialzuweisung an Jerusalemer Aristokratie bleibt Interpretation.

## Auftrag
1. Bestehende OTA-Archäologie-/Archäometrie-/Chronologie-Texte (insb. OTA-SCI-0010-2025-DE) daraufhin **prüfen**, ob der Fund tatsächlich eine methodisch relevante Ergänzung begründet. **Kein** automatisches neues OTA-Narrativ und keine falsche Überführung einer Primärmeldung in wissenschaftlichen Konsens.
2. Werkneutralen Realteil über KUEPER-Dokumentation referenzieren statt duplizieren; falls eine methodische Ergänzung erforderlich ist, markierte Grenzen zwischen Grabungsbefund, Datierungsannahme, prosopographischer Interpretation und fiktionalem Transfer.
3. Monatlicher Abgleich: Erstpublikation, Inventare/Pläne, anthropologische Materialprüfung, Radiokarbon/Stratigrafie, offene Widersprüche, mögliche Auswirkungen auf OTA-/KUE-Dokumente.
4. Jeden Review mit Datum, Quellen und **Änderung oder Nullbefund** dokumentieren; Querverweise an KUEPER/NOXIA/KG zurückmelden.

**Kanonregel:** Ohne Primärpublikation keine individuellen Grabinhaber oder konkrete Koordinaten behaupten. Keine Datenbankmigration.

## Review-Orchestrierung (Präzisierung 03.12.2026)

Der Auftrag ist ein einmaliger Arbeitsauftrag zur fachlichen Zuordnung und Integrationsprüfung. Der wiederkehrende Review wird **nicht** als Einzelaufgabe pro Fund, Dokument oder Themenakte modelliert. Stattdessen gilt:

1. Die Dokumente tragen `review.last`, `review.next`, `review.reason`, `review.abgeschlossen` (bestehendes Schema).
2. Ein zentraler Review-Lauf soll alle fälligen Dokumente anhand von `review.next <= heute` einsammeln, priorisieren und anhand neuer Primärquellen prüfen.
3. Nach jedem ausgeführten Review muss ein datierter Änderungs- oder Nullbefund entstehen und `review.last`/`review.next` im betroffenen Dokument aktualisiert werden. Für den Jericho-Fund: Folgedatum jeweils um einen Kalendermonat, sofern redaktionell nicht ausdrücklich neu bewertet.
4. Kein separates ChatGPT-Reminder, kein Doppelscheduler; bestehende Ökosystem-Verarbeitung prüfen und dort bei Bedarf Fälligkeitslogik ergänzen. Ein eingetragenes `review.next` allein ist kein Nachweis einer aktiven automatisierten Verarbeitung.
5. KUEPER-Artikel bekommen nach tatsächlicher Erstellung ihren eigenen dokumentlokalen Monatsreview. Bis dahin bleibt die KUEPER-Anforderung ein einmaliger Erstellungsauftrag.
