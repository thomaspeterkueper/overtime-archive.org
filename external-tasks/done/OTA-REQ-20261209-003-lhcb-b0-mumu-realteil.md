# OTA-REQ-20261209-003 – OTA-SCI-0120-2026-DE (LHCb: B⁰→μ⁺μ⁻): Realteil auf Verweis nach KUE-SCI-0205 kürzen

Status: done
Datum: 2026-12-09
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-09-OTA-SCI-0120-2026-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – `DOC:KUE:KUE-SCI-0205-2026-DE` (v0.1, §2.3) enthält den Befund mit Verzweigungsverhältnissen. Deutungsgrenzen [I], Abgrenzung zu OTA-SCI-0105 und Projektschnittstellen (AVI-P, Omnizedenz, RTNS, NOXIA) bleiben OTA.
Voraussetzung: sofort umsetzbar (KUE-SCI-0205 v0.1 liegt in `kueper.com/main`). Keine Thomas-Punkte.

## Anlass

Die Angaben stimmen mit der Fachquelle überein (arXiv:2611.00230v1, bei Physical Review X eingereicht). Die offenen Prüfpunkte 1 und 2 sind damit beantwortet: 3,2 σ gilt für Run 1–3 zusammen, Run 3 allein ergibt rund 3,0 σ. Gemessen sind 1,14 (+0,42/−0,39 stat; +0,06/−0,05 syst) × 10⁻¹⁰, vorhergesagt 1,03 ± 0,05 × 10⁻¹⁰. Ein früherer gemeinsamer Hinweis von CMS und LHCb wurde in späteren Analysen nicht bestätigt.

## Gewünschte Änderung

1. Abschnitt „Befund [R]“ (drei Absätze) ersetzen durch:
   > LHCb berichtet die erste Evidenz eines einzelnen Experiments für den sehr seltenen Zerfall **B⁰ → μ⁺μ⁻**: 3,2 σ aus allen Daten (Run 1–3), unterhalb der Entdeckungsschwelle von 5 σ. `[R]` Die gemessene Rate von gut einem Zerfall unter zehn Milliarden stimmt mit dem Standardmodell überein. `[R]` Das Ergebnis ist ein noch nicht begutachteter Preprint. Zahlen und Quellen: `DOC:KUE:KUE-SCI-0205-2026-DE` §2.3.
2. „Provenienz“: als ersten Punkt einfügen „LHCb Collaboration (2026), *Evidence for the decay B⁰→μ⁺μ⁻ and improved measurements of the decay B⁰ₛ→μ⁺μ⁻*, arXiv:2611.00230: https://arxiv.org/abs/2611.00230“. Die übrigen Punkte bleiben.
3. „Offene Prüfpunkte“ 1 → „Begutachtete Fassung nachtragen (arXiv:2611.00230 ist bei Physical Review X eingereicht).“; 2 → „Erledigt 2026-12-09: Verzweigungsverhältnisse und Standardmodell-Vorhersage am Preprint abgeglichen.“
4. Frontmatter `relatedDocuments` unverändert; Version v1.1; am Ende „## Revisionsvermerk – <Datum> (v1.1): Realteil nach DOC:KUE:KUE-SCI-0205-2026-DE ausgelagert (OTA-REQ-20261209-003).“

Alle anderen Abschnitte bleiben wörtlich.

## Erledigt

2026-12-10 (Claude, Ökosystem-Kreislauf).

## Umgesetzt

`src/content/documents/OTA-SCI-0120-2026-DE.md` v1.1: Befund auf Kurzfassung mit Verweis auf `DOC:KUE:KUE-SCI-0205-2026-DE` §2.3 gekürzt, arXiv:2611.00230 als erster Provenienzpunkt, offene Prüfpunkte 1 und 2 angepasst, Revisionsvermerk ergänzt. Übrige Abschnitte wörtlich.
