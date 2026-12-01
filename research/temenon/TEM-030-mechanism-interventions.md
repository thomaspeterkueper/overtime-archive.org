# TEM-030 – Mechanismusversuch: Gold, Postselektion und Eigenzeit

**01.12.2026 · Vorregistrierungsentwurf v0.1 · nicht kanonisch · nur Forschungs-/NOXIA-Simulation**

## Auftrag und Abgrenzung
TEM-029 zeigte, dass drei replizierende Sensoren durch eine **verdeckte selektive Störung 200/200 falsch-positive Kandidatensignale** liefern können. TEM-031 ergänzt die reale quantenphysikalische Alternative einer *postselektierten effektiven Uhranzeige*. Dieser Versuchsplan unterscheidet **Messselektion**, **materialbedingte Instrumentantwort** und **fiktionale Temenon-Kopplung**.

**Kein physikalisches Forschungsresultat über Gold und Zeit.** Die Publikation von Kaku/Matsumura/Fujita (arXiv:2611.12609, 09.11.2026) untersucht nicht Gold. Ihr effektiver Zeitvorsprung ist eine konditionierte Uhranzeige, keine Änderung der geometrischen Eigenzeit und kein Beleg für biologische Altersänderung.

## Präregistrierte konkurrierende Erklärungen
- **M0 / Quantenmessung:** Postselektion verschiebt den konditionierten Uhrschätzer relativ zum vollständigen Ensemble; unabhängig davon bleibt die geometrische Eigenzeit unverändert. Eine Materialabhängigkeit kann im Standardmodell existieren, wenn sie über bekannte, kalibrierte optische Parameter erklärt wird.
- **M1 / Instrument- und Materialartefakt:** Material und Sensor koppeln über Gütefaktor, Phasenfehler, Temperatur, Drift, Abschirmung oder Selektionsrate; Änderungen verschwinden/werden erklärt, wenn diese Größen kontrolliert werden. Kein zusätzlicher Eigenzeitmechanismus.
- **M2 / fiktionale Temenon-Kopplung:** Eine spezifische Kombination aus Resonator-Geometrie und aktiver Kopplung erzeugt einen vorab definierten Effekt in einem **unabhängigen zweiten Detektor**, der weder durch Auswahl noch bekannte Instrumentparameter erklärt wird. Das ist nur ein Spiel-/Erzählmodell; keine reale Evidenz.

**Kausales Prinzip:** Ein Postselektions-Effekt ist kein M2-Indiz. M2 darf auch bei positivem Ergebnis nur als `mechanism-candidate` erscheinen, nie als Kausalbeweis oder Tech-Unlock.

## Faktoren und blind randomisierte Zuteilung
Jeder vollständige Block ist ein balancierter faktorieller **2×2×2×2-Versuch**:
1. `material`: gold-architecture vs matched-reference; referenzmaterial optisch/elektrisch soweit messbar angepasst, Unterschiede als Kovariaten erfasst.
2. `resonator_geometry`: calibrated-A vs orthogonal-B; zwei vorab definierte Resonatorgeometrien, keine nachträgliche Auswahl.
3. `coupling`: active vs sham; Randomisierung verdeckt und durch getrennten Seed nachvollziehbar.
4. `selection`: unconditional vs preregistered-postselected; **beide Auswertungen stammen aus exakt denselben vollständigen Rohereignissen**, daher ist dieser Faktor nicht unabhängig randomisiert und darf nicht als unabhängige Replikation behandelt werden.

Zusätzlich orthogonale Mechanismusprüfungen in stratifizierten Blöcken:
- `clock_reference`: Taktfrequenz/Phasenreferenz gezielt variieren;
- `shielding`: Sensorabschirmung/Entkopplung variieren;
- `environment`: mindestens zwei Umgebungen, Instrumente wechseln die Umgebungen.

Mindestens **3 unabhängige Instrumente**, zwei Umgebungen, je Instrument beide Materialien und alle Aktiv-/Sham-Bedingungen. Blockreihenfolgen reproduzierbar aus dokumentiertem Seed, vor der Messung fixiert. Verblindung von Material-Labels und Interventionsstatus bei der Auswertung; Entblindung erst nach gesperrtem Auswertecode.

## Ereignis- und Datenvertrag
Ein Rohereignis bewahrt alle Messungen, auch verworfene:
`experiment_id`, `preregistration_id`, `model_version`, `instrument_id`, `environment_id`, `block_id`, `event_id`, `clock_tick`, `t_ref`, `phase`, `sensor_response`, `independent_detector`, `temperature`, `drift`, `noise`, `selection_score`, `selection_pass`, `material_blind_code`, `geometry_blind_code`, `coupling_blind_code`, `selection_rule_hash`, `rng_seed`.

**Invarianten:** Rohereignisse sind append-only; Zeitstempel aufsteigend, IDs eindeutig; kein fehlendes Rohereignis durch Postselektion. `selection_pass` wird aus vorab festgelegter Regel rekonstruiert. Jede Kennzahl führt auf die Menge der `event_id` zurück. Blindcodes werden getrennt verwaltet. `tau_geom` wird nur aus Referenztrajektorie/-metrik abgeleitet, niemals aus der konditionierten Uhranzeige. Biologische Alterung bleibt außerhalb dieses Instrumentversuchs und erfordert eigenen Prüfplan.

## Primäre Auswertungen (ohne versteckte Optimierung)
- `D_selection = mean(t_clock | pass) - mean(t_clock | all)` je Block, samt `n_total`, `n_pass`, `selection_rate`.
- `D_material = D_selection(gold) - D_selection(reference)`, paarweise über Instrument/Umgebung/Block.
- `D_active = [mean(detector | gold,active) - mean(detector | gold,sham)] - [mean(detector | ref,active) - mean(detector | ref,sham)]` auf **allen** Ereignissen, nicht nur den postselektierten. Das ist das bevorzugte fiktionale M2-Diagnostikum.
- `D_clock, D_shield, D_geom`: vorab definierte Interaktionen mit Takt-, Abschirm- und Geometrievariation. M2 muss sich vom gemessenen Uhrdrift- und Kopplungsmodell unterscheiden lassen.
- Reportiere Konfidenzintervalle per **cluster-/block-respektierendem Bootstrap** oder vordefiniertem hierarchischem Modell; nie einzelne Ereignisse als unabhängige Instrument-Replikate zählen.

**Fiktive Simulations-Schwellen (v0.1, keine Naturkonstanten):** `abs(D_active) >= 0.25` normierte Detektoreinheiten und gleichgerichteter Effekt in mindestens 3 Instrumenten über 2 Umgebungen; Störkontraste `<= 0.10`. Solche Schwellen sind zunächst nur Software-Akzeptanzkriterien und bedürfen vor einer wissenschaftlichen Interpretation begründeter Effekt-/Varianzannahmen.

## Fallzahl, Power und Stop-Regel
- **Pilot nur zur Varianzkalibrierung:** je 3 Instrumente × 2 Umgebungen × 16 Bedingungskombinationen × 20 vollständige Ereignisse = **1.920 Rohereignisse**; dabei sind `selection`-Auswertungen derselben Ereignisse nicht doppelt zu zählen. Hinweis: Der 16er Faktor beschreibt die vier Manipulationen Material×Geometrie×Kopplung×eine Referenz-/Abschirmvariante; Postselektion ist ausdrücklich nur Auswerteoperation. Die konkrete Zuordnung zu Uhr-/Abschirmvariation ist vor Umsetzung als vierter **experimenteller** Faktor festzuschreiben.
- Unabhängige instrumentübergreifende Replikation bleibt N=3, nicht N=1.920. Eine belastbare Power-Zahl ist ohne Streuungs-/ICC-Schätzungen **nicht seriös angebbar**. Nach dem Pilot mit eingefrorenem Analyseplan Power via clusterbasierter Simulation bestimmen; bestätigende Studie auf unabhängigem Holdout planen.
- Kein vorzeitiges Abbrechen bei positivem Signal, kein nachträglicher Seed-/Schwellenwechsel. Abbruch nur bei technischen Sicherheits-/Qualitätsfehlern, immer mit dokumentiertem Grund.

## Synthetische Negativ-/Positivkontrollen für die Spielsimulation
1. Nullmodell: keine Gold- und keine Aktivwirkung => `not-established`.
2. Reiner Postselektionseffekt: `D_selection` verändert, `D_active≈0` => `selection-explained`.
3. Goldabhängiger Detektor-Bias: `D_material` verändert, unabhängiger Detektor stabil => `instrument-confounded`.
4. Gemeinsamer Referenztakt: Phasenverschiebung folgt `clock_reference` auch bei Sham => `clock-confounded`.
5. Selektiv korrelierter verborgener Störfaktor: kann M2 nachahmen => `ambiguous-unobserved-confounder`, niemals sichere Mechanismuszuschreibung.
6. Simulierte M2-Interaktion: unabhängiger Detektor reagiert bei Gold×aktiv×passender Geometrie auch **unbedingt**, stört sich unter orthogonaler Kontrolle nicht => höchstens `mechanism-candidate`.
7. Ausfall/fehlende Selektion/geringe `selection_rate`: `inconclusive`, niemals fehlende Ereignisse stillschweigend entfernen.

## Implementationsgrenze und nächster Engineering-Schritt
- Forschungsentwurf ist **kein** bereits durchgeführter Experimentlauf. Noch keine neuen Simulations-Tests und keine gemessenen Effekte.
- Nächste getrennte Umsetzung in NOXIA-Forschungsbranch: deterministischer Generator mit vollständigen Rohereignissen; `ExperimentPlan`, `ObservationSet`, `ResearchFinding`; Modellvergleich auf unabhängigen Kanälen; Seed-Holdout und Tests für alle sieben Szenarien; keine DB-Migration, kein Live-Betrieb.
- OTA-Einordnung: TEM-029 Replikation -> TEM-030 Mechanismusplan -> TEM-031 physikalischer Postselektions-Kontext. Ältere Kanontexte unverändert.

## Quellen
- Kaku, Matsumura, Fujita: https://arxiv.org/abs/2611.12609
- TEM-029: [Mehrgeräte-Replikation](TEM-029-replicated-contrasts.md)
- TEM-031: [Quantenuhren und GOLD-AVI](TEM-031-quantenuhren-postselektion-gold-eigenzeit.md)
- OTA EIGENZEIT/Gold: https://github.com/thomaspeterkueper/overtime-archive.org/issues/59
