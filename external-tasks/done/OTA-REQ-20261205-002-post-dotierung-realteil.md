# OTA-REQ-20261205-002 – OTA-TEC-0028-2048-DE (Post-Dotierungs-Halbleitertechnologie): Realteil §1.1/§1.2 nach KUE-Merge auf Grundinformation und Verweis kürzen

Status: done
Erledigt: 2026-12-07 (Claude, Ökosystem-Kreislauf)
Umgesetzt: Punkt A am 2026-12-06; Punkt B in OTA-TEC-0028-2048-DE v1.2 mit `DOC:KUE:KUE-SCI-0255-2026-DE` als Realgrundlage.
Datum: 2026-12-05
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-05-OTA-TEC-0028-2048-DE.md`
Zuordnung: Teile nach KUE – §1.1 (Co₃Sn₂S₂-Helices, Birch et al. 2026) und §1.2 (Einmaterial-Diode Ag₁₈Cu₃Te₁₁Cl₃, Vogel et al. 2023) sind werkneutrale Realdossiers ohne KUE-Gegenstück. §1.3, die fiktive 2048er-Technologiefamilie, Part II (AVI-Integration, Kontrollhypothesen, AVI-LOD-Index) und Glossar bleiben OTA. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261205-001.md`.
Voraussetzung: Punkt A sofort umsetzbar (nur ein Quellenzusatz). Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261205-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Keine Thomas-Punkte; AVI-Teil und Kontrollhypothesen bleiben unverändert.
Erfasst den Eintrag zu OTA-TEC-0028-2048-DE aus `OTA-REQ-20261106-quellenpruefung.md` (1 im Browser zu prüfen: Vogel et al. 2023). Abgleich 2026-12-05: Titel, Zeitschrift (Advanced Materials, Wiley 2022/2023) und Raumtemperatur-Schaltverhalten über PubMed 36284487 und die TUM-Pressemitteilung bestätigt; Band/Artikelnummer weiter nur nach Standardzitat.

## Anlass

Der Realteil ist sauber belegt und bereits vom Werk getrennt (Evidenzrevision 2026-09-06). Er beschreibt aber zwei reale Befunde ausführlich, die nach ECO-ARC-0038 in kueper.com gehören.

## Gewünschte Änderung

A. **Quellenzusatz (sofort umsetzbar):** Literatur Nr. 1 am Ende ergänzen: „Preprint: arXiv:2506.17023.“ Revisionsvermerk in „EVIDENZANWENDUNG“ bzw. neue Zeile: „2026-xx-xx – Preprint Birch et al. ergänzt (OTA-REQ-20261205-002 A).“ Kein Versionssprung.

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):**
   1. §1.1 (ab „**Epistemischer Status:**“ bis einschließlich „**Offene Realfragen:** …“) und §1.2 ersetzen durch einen gemeinsamen Abschnitt „### 1.1 Realgrundlage (Kurzfassung)“:
      > **[R]** Per fokussiertem Ionenstrahl aus dem magnetischen Weyl-Halbmetall Co₃Sn₂S₂ geschnitzte Mikrometer-Helices zeigen bei tiefen Temperaturen schaltbaren nichtreziproken Elektronentransport ohne äußeres Magnetfeld (Birch et al. 2026). Unabhängig davon wechselt das Einzelmaterial Ag₁₈Cu₃Te₁₁Cl₃ bei Raumtemperatur thermisch zwischen p- und n-Leitung, sodass lokale Erwärmung eine Diode im selben Material erzeugt (Vogel et al. 2023). Beide Mechanismen sind verschieden und bestätigen einander nicht. Belege, Kennwerte und Grenzen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.
      
      Der Absatz „**Nicht als reale Birch-Kennwerte geführt werden:** …“ bleibt wörtlich direkt darunter stehen (Schutz gegen Aufwertung).
   2. §1.3 wird zu §1.2, Text wörtlich.
   3. Zusammenfassung (Part I): Satz „Zwei reale Forschungsanker werden bewusst getrennt geführt:“ und die beiden Punkte bleiben; nach Punkt 2 ergänzen: „Einzelheiten: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“
   4. Literatur: Nr. 1 und 2 bleiben als Herkunftsnachweis; davor „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“
   5. Versionssprung auf v1.2 (Frontmatter) mit Revisionsvermerk: „<Datum> – v1.2: Realteil §1.1/§1.2 nach DOC:KUE:KUE-SCI-NNNN-2026-DE ausgelagert (OTA-REQ-20261205-002 B).“ Nicht stärker kennzeichnen als KUE.

## Nicht Teil dieses Requests

Part II (AVI-Modell-Integration [H]), Kontrollhypothesen, Rauschbudget, AVI-LOD-Index, fiktive Metadaten (Dr. Elena Voss, SSF Tsukuba, Peer Review 2048) und die interne Versionszählung „2.1“ bleiben unverändert. Der offene Engineering-Request `EXT-ENG-OTA-20261018-geometric-diode-canonicalization.md` wird hier nicht bearbeitet.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261205-001 (neues KUE-Dokument).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0028-2048-DE aktualisiert (Gruppe B).

## Bearbeitungsstand

- 2026-12-06 (Claude, Ökosystem-Kreislauf): **Punkt A umgesetzt** in `OTA-TEC-0028-2048-DE` (Literatur Nr. 1 um „Preprint: arXiv:2506.17023.“ ergänzt, Vermerk in „Evidenzanwendung“, kein Versionssprung).
- Der in „Zuordnung“ genannte KUE-Request `EXT-OTA-KUE-20261205-001` existierte nicht; als Umschlag nachgereicht: `.kueper/outbox/20261206-ota-to-kue-geometrische-nichtreziprozitaet.json`.
- **Punkt B** bleibt offen, bis das KUE-Dokument mit Signatur auf `kueper.com/main` liegt.
- 2026-12-07 (Claude, Ökosystem-Kreislauf): **Punkt B umgesetzt** (B1–B5). Der KUE-Request `EXT-OTA-KUE-20261205-001` lag doch vor, aber nur auf einem nicht gemergten Branch in `kueper.com`; der Umschlag vom 2026-12-06 ist erfüllt und entfernt. Maße und Messbereich der Helices (3–14 µm, 1–4 µm, 10–190 K) führt KUE als offene Volltextprüfung.
