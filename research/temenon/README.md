# TEM – Forschungsregister / Research Index
Stand: 2026-11-24 · Status: **Arbeitsfassungen / nicht-kanonisch**

## Identität und Regeln
- `TEM-###` ist die stabile, **repoübergreifende Forschungskennung** für Temenon-Arbeiten. Keine OTA-Signatur, keine automatische Tech-/Product-Freigabe.
- OTA-MON-0002, OTA-SCI-0084-2163-EN, OTA-SCI-0085-2164-EN und OTA-SCI-0121/0122 sind eigenständige Archivsignaturen; niemals aus `TEM-###` ableiten oder umbenennen.
- Versionsgeschichte und Widersprüche erhalten; keine stillschweigende Überschreibung historischer Editionen.
- OTA owns archival research copies; noχ¹ᐃ owns executable simulation/Runtime; KG owns shared knowledge records. Reviews/external tasks statt cross-repository direkten Änderungen.
- **Forschung ist nicht Kanon.** Alle experimentellen Temenon-Modelle beschreiben eine fiktive Wechselwirkung; Tests sind Simulationsverifikation, keine reale Physik.

## Forschungsdossiers (GitHub-Branch `research/temenon-tem-dossiers-20261124`)
| Kennung | Thema | Drive |
|---|---|---|
| TEM-001 | Kanonabgleich, FTB-Audit, Editionsanomalien | https://docs.google.com/document/d/1VTCXuIm96ydaTUOr8WWqDgVKWb5lusSyJV1gwESWibU/edit |
| TEM-002 | Physikalisch-biologisches Tiefenmodell v0.1 | https://docs.google.com/document/d/1EmpoF_ty5G4iKayo61IAOLJG1mdIrZfT4EtK5PC7g6I/edit |
| TEM-003 | Materialforschung v0.2 | https://docs.google.com/document/d/1t8c1g1tmDcRNKt-vHaiqBPFcSNVSS5_HVT8v-8Rgulc/edit |
| TEM-025 | Resonanz-Feldsensor, isolierter Prototyp | https://docs.google.com/document/d/1ewRWHTZaIa_iJV9P-5rhSBqVMLORruuZQnTtagCaj2o/edit |
| TEM-026 | Blindmessung / Forschungsfortsetzung | https://docs.google.com/document/d/1J5hLsngfHb8BZO6hCdGlcSgo8-0n3cXxM9h1QhN4x1s/edit |
| TEM-027 | Scheinkorrelation bei gemeinsamem Zeitgeber | https://docs.google.com/document/d/1tp-ZgJO6n4FvUFLS0h9YDSnQdn2jGh5ijNtAqIZqABo/edit |
| TEM-028 | Zweikanal-Intervention, gemeinsame Störursachen | https://docs.google.com/document/d/13rcUZ5AMTaYFqZ2CiyyE60x9VYgS_Djt1oJNekGwlsY/edit |

Drive-Sammelordner: https://drive.google.com/drive/folders/1NTHoNwJboWQiDur6BDoGp-VtEEoxA-Zm

## Code und Testreferenzen
- noχ¹ᐃ Draft-PR #921: https://github.com/thomaspeterkueper/noxiagame/pull/921 — tatsächlicher TEM-026 Schätzer und Tests + TEM-027 Forschungsnotiz.
- noχ¹ᐃ Issue #920: https://github.com/thomaspeterkueper/noxiagame/issues/920 — Temenon-Institut, Wissenschaftler-/Erfinder-/Techniker-NPCs, TEM-025 Spezifikation und Produkt-Pipeline.
- TEM-025-Quellcode und Tests sind auf NOXIA-Forschungsbranch PR #921 gesichert.
- TEM-SIM-v0.1-Quellcode ist als eigenständiger Forschungsprototyp auf NOXIA PR #921 gesichert. Die vollständigen ZIP-Snapshots von TEM-025, TEM-SIM-v0.1 und TEM-028 liegen im Drive-Sammelordner.
- TEM-028 Code und Tests liegen auf NOXIA PR #921; lokale Testserie: 13/13 bestanden, 400 Fälle über vier synthetische Klassen, darunter 100/100 falsche positive bei gekoppeltem Störmechanismus.
- Keine Fertigungs- oder Live-Freigabe, keine DB-Migration.

## Schutz vor Doppellungen
- Bestehende OTA-Monographie und Word-Referenzen in Drive nicht duplizieren oder ersetzen.
- Bestehende Arbeiten `OTA-SCI-0084-2163-EN`, `OTA-SCI-0085-2164-EN`, `OTA-SCI-0121`, `OTA-SCI-0122` nur referenzieren.
- TEM-001/002/003 sind **neue Registerkennungen für bestehende November-Entwürfe**, keine rückdatierte offizielle OTA-Klassifikation.

## Offene Arbeit
1. Die gebackupten Quellcodes und ZIPs in PR #921 auf Build- und Review-Kompatibilität prüfen.
2. OTA-Originalfassungen/FTB- und Editionsfehler G1 vollumfänglich abgleichen.
3. TEM-029: verblindete Mehrgeräte-Interventionen, Sham-Kontrollen und unabhängig variierte gemeinsame Störursachen.
4. NOXIA Core G0: Inventar/Prototypherstellung/Forschung/NPC-Rollen/Autorität und Persistenz integrieren, erst danach produktives Gerät.

## TEM-029 – Stand 28.11.2026
- **Replikation und Störkanäle:** 3 Instrumente, Sham-/Aktiv-Kontraste und 1 Störkanal; 1000 synthetische Testfälle (5 × 200). Eine verborgene selektive Störung führt weiterhin zu **200/200 falsch-positiven Ursachenzuschreibungen**. Das Ergebnis ist ausdrücklich **kein kausaler Temenon-Nachweis**.
- Forschungsdossier: [TEM-029](TEM-029-replicated-contrasts.md)
- Drive: https://docs.google.com/document/d/14CcyvJSeOktEXSrLPISuMDVKmwwWl-qMgeUOZLC8-nU/edit
- Code/Tests: NOXIA Draft-PR #921; **nicht nach main gemergt**.
- Nächste Hypothesenprüfung: TEM-030 mit orthogonalen Mechanismus-Interventionen und konkurrierenden Kausalmodellen.

## TEM-031 – Quantenuhr-Postselektion und GOLD-AVI/EIGENZEIT (01.12.2026)
- Neue Forschungsnotiz: [TEM-031 – Quantenuhren, Postselektion und Gold/Eigenzeit](TEM-031-quantenuhren-postselektion-gold-eigenzeit.md).
- Drive-Dossier: https://docs.google.com/document/d/1VggsX8cEJUSb1ABuIyvkwUrQttgUzGR5mDL7KobxK0g/edit
- Originalpreprint: https://arxiv.org/abs/2611.12609 (Kaku/Matsumura/Fujita, 09.11.2026).
- Querbezug: OTA-Issue #59 (Gold / EIGENZEIT), OTA-NAR-0002 (GOLD-AVI), OTA-SCI-0017 und TEM-003 (Chiralgold/Materialresonanz); TEM-030 bleibt mechanismusorientierter Experimentplan.
- Evidenzgrenze: Postselektion kann nur eine **konditionierte effektive Uhranzeige** scheinbar vorauseilen lassen; kein Beleg, dass Gold oder Au₂Hₓ die geometrische Eigenzeit bzw. das biologische Altern beeinflusst.
- Ohne Kanon- oder Produktfreigabe; keine Migration, keine Änderungen an NOXIA-Runtime.

## TEM-030 – Mechanismusorientierte Versuchspräregistrierung (01.12.2026)
- [TEM-030 – Gold, Postselektion und Eigenzeit](TEM-030-mechanism-interventions.md): balancierter Material-/Geometrie-/Kopplungs-/Referenztaktversuch mit drei Instrumenten und zwei Umgebungen; unbedingte und postselektierte Anzeige werden nur aus denselben Rohdaten ausgewertet.
- Google Drive: https://docs.google.com/document/d/12z6OzXs0XrSBBsLLHgowjzpbF0Zrst2h-rNuyqpR8XI/edit
- Enthält M0-Standardquantenmessung, M1-Instrumentartefakt, M2-fiktionale Temenon-Kopplung; sieben Simulations-Kontrollszenarien; noch **keine gemessenen Ergebnisse oder ausgeführten Tests**.

## TEM-030 – NOXIA-Simulator (01.12.2026)
- Umsetzung auf isoliertem Branch `research/tem-030-mechanism-simulator-20261201`: https://github.com/thomaspeterkueper/noxiagame/tree/research/tem-030-mechanism-simulator-20261201
- Quellcode, Tests und Forschungsprotokoll in `lib/game/temenon/tem030Mechanism.ts`, `lib/game/temenon/tem030Mechanism.test.ts`, `docs/research/temenon/TEM-030-mechanism-simulator.md`.
- Lokaler Entstehungstest: 13/13 bestanden, 100 Seeds × 7 Fallklassen. Synthesegenerator, **kein** Nachweis von Zeitphysik oder Goldkopplung; verborgen selektive Störung bleibt falsch-positiv (`mechanism-candidate` mit Warnflag).
- Noch kein PR, kein Merge, keine Migration oder Live-Integration; vollständige Repo-CI ausstehend.

## TEM-032 – Postselektierte gravitative „Abstoßung“ als Messkontrolle (02.12.2026)
- [TEM-032 – Quantengravitation und Postselektion](TEM-032-quantum-gravity-postselection.md): Saldanha/Marletto/Vedral, *Physical Review A* 114 (2026), DOI 10.1103/df22-8kb6.
- Relevanz für TEM-030/031: konditionierte Impulsanzeige und konditionierte Uhrenanzeige sind getrennte Größen; beide erfordern Kontrolle der Erfolgsraten und der unbedingten Gesamtdaten.
- 10⁻⁴ Postselektionsquote im Modellbeispiel → TEM-030-Pilot mit 1.920 Rohereignissen nicht als Test dieses seltenen Effekts geeignet. Keine bestätigte Antigravitation, keine Gold-/Eigenzeit-Kausalbeziehung und kein Tech-Unlock.

## TEM-033 – LHCb / seltene B-Zerfälle als indirekte Präzisionssonde (02.12.2026)
- [TEM-033 – Zeptoverse, seltene B-Meson-Zerfälle und indirekte Sensorik](TEM-033-zeptoverse-rare-decays.md).
- Google Drive: https://docs.google.com/document/d/1ZVPFNoCBSSpq4boKLreDKwFhOUl3mFnVSHT8HvlVsQ0/edit
- Originalbefund (CERN 03.11.2026; arXiv:2611.00230): 3,2σ-Evidenz für `B⁰→μ⁺μ⁻`, mit Standardmodell konsistent, **keine neue Naturkraft entdeckt**.
- Methodischer Transfer: streng getrennter Rare-Event-Sensor für künftige NOXIA-Forschung (Hintergrundmodell, Effizienz, Likelihood, Blind-Holdout, Replikation); keine Vermischung mit TEM-031/032-Postselektion, kein Zusammenhang mit Gold/Eigenzeit nachgewiesen.
