# OTA-REQ-20261230-001 – OTA-TEC-0038-2026-DE (Tharsis Hub): Evidenzrahmen um KUE-Verweise ergänzen

Status: open
Datum: 2026-12-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-30-OTA-TEC-0038-2026-DE.md`
Zuordnung: bleibt OTA – Architekturentwurf der Kolonie (Setzung [F], Engineering-Envelopes [H/F]); der Evidenzrahmen in §2 referenziert die SSF-Studie und formuliert keine eigenen Naturdaten. Werkneutrale Grundlagen dazu liegen bereits in kueper.com, werden aber nicht genannt.
Voraussetzung: sofort umsetzbar – die genannten KUE-Dokumente liegen in `kueper.com/main` (KUE-SCI-0208 v0.1, KUE-SCI-0172, KUE-SCI-0186, KUE-SCI-0181). Keine Thomas-Punkte; Setzung, Zahlen und Nachtrag v0.3 bleiben wörtlich.

## Anlass

§2 stützt sich nur auf `docs/research/minimum-viable-mars-colony-497.md` der SSF. Nach ECO-ARC-0038 §1 werden reale Grundlagen in OTA über `DOC:KUE:…` referenziert. Die Pro-Kopf-Werte in §2 (O₂ ≈ 0,82 kg, CO₂ ≈ 1,04 kg pro Person und Tag) sind mit den üblichen NASA-Auslegungswerten stimmig; eine Änderung der Zahlen ist nicht nötig.

## Gewünschte Änderung

A. In §2 nach dem Absatz „Diese Werte werden hier **nicht zu neuen OTA-Naturdaten erklärt**. …“ einen Absatz einfügen:

   > Werkneutrale Realgrundlage: `DOC:KUE:KUE-SCI-0208-2026-DE` (Mars-Siedlungen als Stoffstromsystem – Closure, Nahrung, ISRU, Energie, Wartung), `DOC:KUE:KUE-SCI-0172-2026-DE` (regenerative Lebenserhaltung), `DOC:KUE:KUE-SCI-0186-2026-DE` (Perchlorate), `DOC:KUE:KUE-SCI-0181-2026-DE` (medizinische Autonomie).

B. Version v0.4 (Frontmatter); Revisionsvermerk am Dokumentende: „2026-xx-xx: v0.4 – KUE-Verweise im Evidenzrahmen ergänzt (OTA-REQ-20261230-001); Architektur und Werte unverändert.“

## Nicht Teil dieses Requests

§§ 1, 3–17 und der Nachtrag v0.3 (ENG-SYS-THARSIS-RES-0001) bleiben unverändert. Die Fußzeile „Architekturentwurf v0.2 · 6. September 2026“ bleibt als historische Zeile.

## Wirkung

Keine neue KUE-Aufgabe.
