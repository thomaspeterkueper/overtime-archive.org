# OTA-REQ-20261205-004 – OTA-TEC-0031-2150-DE (Vakuumresonanz-Synthese): Realanker §1.1 korrigieren und auf KUE-SCI-0168 verweisen

Status: open (Punkt A umgesetzt, Punkt B wartet auf Thomas)
Datum: 2026-12-05
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-05-OTA-TEC-0031-2150-DE.md`
Zuordnung: KUE-Gegenstück vorhanden – der STAR-Anker ist in `KUE-SCI-0168-2026-DE` (v0.3, in `kueper.com/main`) vollständig und genauer dargestellt. Die übrigen Anker in §1.1 (dynamischer Casimir-Effekt, Schwinger-Effekt, Protonenmasse) und E = mc² in §2.2/§5.1 sind kurz und dienend und bleiben in OTA. VRS-Architektur, Betriebsmodi, Materie-Derivate, Szenen, Zwischenfall-Protokoll und die Omnizedenz-Deutung (§1.2) bleiben OTA.
Voraussetzung: Punkt A sofort umsetzbar (KUE-SCI-0168 v0.3 liegt in `kueper.com/main`; betrifft nur [ESTABLISHED]-Aussagen und Metadaten). Punkt B: **Claude-Status: wartet auf Thomas** (berührt die Omnizedenz-Deutung).
Erfasst den Eintrag zu OTA-TEC-0031-2150-DE aus `OTA-REQ-20261106-quellenpruefung.md` (1 im Browser zu prüfen: STAR-DOI; über KUE-SCI-0168 bestätigt: Nature 650, 65–71, 04.02.2026).

## Anlass

§1.1 und die Status-Legende führen drei Aussagen stärker, als die Belege tragen:
- Die STAR-Korrelation wird als „aus Strange-Quark-Paaren des Vakuums“ unter [ESTABLISHED] geführt. Gemessen ist eine Spinkorrelation von Hadronen; die Vakuum-Herkunft ist die Modelldeutung der Autoren, in KUE-SCI-0168 als [T] geführt. Eine vorläufige CMS-Messung (2026) findet bei LHC-Energien keine entsprechende Korrelation. OTA darf nicht stärker kennzeichnen als KUE (ECO-ARC-0036 §5.1).
- Der Schwinger-Effekt wird in der Legende als „experimentell bestätigt“ geführt. Paarerzeugung aus dem Vakuum durch starke Felder ist bisher nicht beobachtet; nachgewiesen sind nur Analoga in Festkörpern (Graphen-Übergitter, Science 2022) und Quantensimulatoren (Kaltatom-Gittereichtheorie, PRL 137, 141601, 2026).
- Protonenmasse: Die Gitter-QCD-Zerlegung schreibt die Masse Quark- und Gluonenergie sowie der Spuranomalie zu, nicht „Vakuumfluktuationen“.

## Gewünschte Änderung

A. **Realanker korrigieren (sofort umsetzbar):**
   1. Status-Legende, Zeile **[ESTABLISHED]**: „Experimentell bestätigt (RHIC, Casimir, Schwinger)“ → „Experimentell bestätigt (RHIC-Messung, Casimir-Effekt, dynamischer Casimir-Effekt)“.
   2. §1.1, Satz „RHIC/STAR (2026): (18 ± 4)% Spinkorrelation zwischen Λ/Λ̄ aus Strange-Quark-Paaren des Vakuums. DOI: 10.1038/s41586-025-09920-0.“ → 
      > RHIC/STAR (2026): positive Spinkorrelation kurzreichweitiger Λ/Λ̄-Paare in Proton-Proton-Kollisionen bei 200 GeV, P = 0,181 ± 0,035 (stat) ± 0,022 (sys), 4,4σ (Nature 650, 65–71; DOI 10.1038/s41586-025-09920-0). Dass die Korrelation aus spinkorrelierten Strange-Quark-Paaren des QCD-Vakuums stammt, ist die Modelldeutung der Autoren **[T]**; eine vorläufige CMS-Messung bei LHC-Energien (2026) findet keine entsprechende Korrelation. Einzelheiten: `DOC:KUE:KUE-SCI-0168-2026-DE`.
   3. §1.1, „Schwinger-Effekt (e⁺e⁻-Paare aus Feldern > E_crit ≈ 10¹⁸ V/m).“ → „Schwinger-Effekt (e⁺e⁻-Paare aus Feldern > E_crit ≈ 10¹⁸ V/m) – theoretisch vorhergesagt **[T]**, im Vakuum bisher nicht beobachtet; nachgewiesen sind Analoga in Graphen-Übergittern (Science 2022) und in einem Kaltatom-Quantensimulator (Zhu et al., PRL 137, 141601, 2026).“
   4. §1.1, „Über 90% der Protonenmasse entsteht aus Gluonenfeld-Energie und Vakuumfluktuationen, nicht aus nackten Quarkmassen (Lattice-QCD, Yang et al. 2018).“ → „Über 90 % der Protonenmasse stammen nicht aus den Quarkmassen, sondern aus Bewegungsenergie von Quarks und Gluonen, Gluonenfeldenergie und der QCD-Spuranomalie (Gitter-QCD, Yang et al. 2018, PRL 121, 212001).“ Den folgenden Satz „**Masse ist emergent.**“ belassen.
   5. Frontmatter: `epistemicStatus` von ["F", "T", "S"] auf ["R", "T", "H", "S", "F"] (die Kopfzeile führt [R+H+S+F], §1.1 enthält [ESTABLISHED]-Aussagen); `version` auf „v1.1“; Kopftabelle „Version: 1.0“ → „1.1“.
   6. Revisionsverlauf, neue Zeile: „2026-xx-xx | v1.1: Realanker §1.1 und Legende korrigiert (STAR-Wert und Deutung nach KUE-SCI-0168, Schwinger-Effekt als nicht beobachtet, Protonenmasse präzisiert), Verweis DOC:KUE:KUE-SCI-0168-2026-DE (OTA-REQ-20261205-004 A).“

B. **Claude-Status: wartet auf Thomas** – §1.2 [INTERPRETATION]: „Die RHIC-Spinkorrelationen zeigen: Information aus dem virtuellen Zustand geht in reale Materie über.“ KUE-SCI-0168 (§6.2) hält fest, dass STAR keine virtuellen Teilchen beobachtet hat. Die Aussage ist als Omnizedenz-Deutung gekennzeichnet und bleibt, bis Thomas entscheidet. Vorschlag: „zeigen“ durch „lassen sich in der Omnizedenz so lesen:“ ersetzen. Alternative: unverändert lassen, weil die Kennzeichnung [INTERPRETATION] genügt.

## Nicht Teil dieses Requests

Kuratornotizen KN-0.1 bis KN-6.2, die VRS-Architektur, Betriebsmodi, Materie-Derivate, Szenen und das Zwischenfall-Protokoll bleiben wörtlich. E = mc² (1 kg ≈ 9 × 10¹⁶ J ≈ 21,5 Mt TNT) ist korrekt. Wilson et al. 2011 (dynamischer Casimir-Effekt) ist korrekt angegeben.

## Wirkung

- `kueper.com`: keine Abweichung, die KUE-SCI-0168 fehlt; kein Request.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0031-2150-DE ergänzt.

## Bearbeitungsstand

- 2026-12-07 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A (1–6) umgesetzt** in OTA-TEC-0031-2150-DE v1.1, Wortlaut wie vorgeschlagen; Voraussetzung KUE-SCI-0168 v0.3 in `kueper.com/main` erfüllt.
- **Punkt B** bleibt offen (wartet auf Thomas, Omnizedenz-Deutung §1.2).
