# OTA-REQ-20261207-003 – OTA-SCI-0092-2026-DE (Fast Radio Bursts – Baryonenverteilung): Realteil auf Verweis nach KUE-SCI-0192 kürzen

Status: done
Erledigt: 2026-12-08 (Claude, Ökosystem-Kreislauf)
Umgesetzt: OTA-SCI-0092-2026-DE v1.1, Punkte 1–4; Kurzfassung als [R/T] statt [R] gekennzeichnet (nicht stärker als KUE), Legende in §1 entsprechend ergänzt; §6–10 und §12 unverändert.
Datum: 2026-12-07
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-07-OTA-SCI-0092-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – die Abschnitte 2–5 (Sharma et al. 2026) sind in `DOC:KUE:KUE-SCI-0192-2026-DE` (v0.2, Abschnitte X und XI, in `kueper.com/main`) enthalten. Die Abschnitte 6–8 (AVI-Evidenzgrenze, Test B, Beobachtungsmatrix), 9 (offene Prüfungen für die AVI-Nutzung), 10 (OTA-Entscheidung) und 12 (Kanonregel) bleiben OTA. Zwei Punkte, die KUE noch fehlen, per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261207-002.md`.
Voraussetzung: sofort umsetzbar (KUE-SCI-0192 v0.2 liegt in `kueper.com/main`). Keine Thomas-Punkte; die AVI-Abschnitte bleiben wörtlich.

## Anlass

Der Realteil ist korrekt (Nature Astronomy, 08.09.2026; arXiv:2604.17162 mit 109 FRBs, Druckfassung mit 114 FRBs; k ≈ 0,1–3 h/Mpc; Halos 10¹³–10¹⁵ M☉; z ≲ 0,3), steht aber vollständig auch in KUE-SCI-0192. Nach ECO-ARC-0038 §3a bleibt in OTA nur die Grundinformation, die zum Verständnis der AVI-Abschnitte nötig ist.

## Gewünschte Änderung

1. Abschnitte „## 2. Beobachtungsbasis“ bis einschließlich „## 5. Perspektive kommender FRB-Stichproben“ (bis vor „## 6. Verhältnis zu AVI“) ersetzen durch einen Abschnitt „## 2. Realgrundlage (Kurzfassung)“:
   > **[R]** Sharma et al. (Nature Astronomy, 08.09.2026) nutzen die Dispersionsmaße von 114 lokalisierten Fast Radio Bursts, um räumliche Schwankungen der Baryonendichte zu bestimmen. Die Stichprobe ist vor allem bei niedriger Rotverschiebung (z ≲ 0,3) empfindlich und schränkt die durch Feedback verursachte Unterdrückung der Materieclusterung auf Skalen von etwa k ≈ 0,1–3 h Mpc⁻¹ sowie die Gasanteile massereicher Halos ein. FRB-Dispersionsmaße messen die integrierte freie Elektronensäule entlang der Sichtlinie und sind damit ein von Supernovae, BAO, CMB und Lensing physikalisch verschiedener Kanal. Belege, Kennwerte und Grenzen: `DOC:KUE:KUE-SCI-0192-2026-DE`.
   
   Abschnittsnummern 6–12 bleiben unverändert (die Lücke 3–5 wird hingenommen, weil §7 und §8 auf „Test B“ und die Matrix verweisen, nicht auf Nummern).
2. §1 „Zweck“ bleibt; im zweiten Satz nach „Sharma et al.“ ergänzen: „ – ausführlich in `DOC:KUE:KUE-SCI-0192-2026-DE`“.
3. §11 Quellen: vor dem ersten Eintrag ergänzen „Realgrundlage: `DOC:KUE:KUE-SCI-0192-2026-DE`.“ Den zweiten Eintrag präzisieren: „Sharma, K. et al. (2026): arXiv:2604.17162 (v1, 18.04.2026; 109 FRBs). Frühere Preprint-Fassung; die publizierte Version verwendet eine aktualisierte Stichprobe (114 FRBs).“
4. `relatedDocuments` im Frontmatter bleibt; Versionssprung auf v1.1 (Frontmatter und Kopfzeile „**Version:**“), Kopfzeile „**Stand:**“ auf das Umsetzungsdatum. Revisionsvermerk als neuer Abschnitt am Ende: „## Revisionsverlauf – <Datum>: v1.1 – Realteil §2–5 nach DOC:KUE:KUE-SCI-0192-2026-DE ausgelagert (OTA-REQ-20261207-003).“ Nicht stärker kennzeichnen als KUE (dort [R/T]).

## Nicht Teil dieses Requests

§6 (Verhältnis zu AVI), §7 (Test B), §8 (OBS-06), §9 (offene Prüfungen), §10 (OTA-Entscheidung) und §12 (Kanonregel) bleiben wörtlich. Die Aussage in §3, die Robustheitstests beträfen u. a. Host-DM-Evolution und die Stellar-to-Halo-Mass-Relation, geht mit der Kürzung in OTA verloren und ist deshalb per EXT-OTA-KUE-20261207-002 zur Prüfung nach KUE gemeldet.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261207-002 (Ergänzung KUE-SCI-0192: z-Bereich und Systematiken).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0092-2026-DE aktualisiert (Gegenstück KUE-SCI-0192).
