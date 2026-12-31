# TEM-033 – Seltene B-Meson-Zerfälle als indirekte Sonden neuer Physik

**02.12.2026 · Forschungsnotiz · nicht kanonisch · keine Temenon-/Eigenzeit-Evidenz**

## Originalbefund [R]
Die LHCb-Kollaboration berichtete am **03.11.2026** den ersten über 3 Sigma hinausgehenden Hinweis **eines einzelnen Experiments** auf den hochseltenen Zerfall
`B^0 → μ^+ μ^−` (neutrales B-Meson zu Myon und Antimyon).

- LHCb: *Evidence for the decay B^0 → μ+ μ− and improved measurements of the decay B_s^0 → μ+ μ−*, arXiv:2611.00230 (v1 datiert 30.10.2026). https://arxiv.org/abs/2611.00230
- CERN, **03.11.2026**: https://home.cern/lhcb-finds-evidence-of-one-in-ten-billion-particle-decay
- Cambridge, **03.11.2026**: https://www.cam.ac.uk/stories/zeptoverse
- Sekundärbericht vom **01.12.2026**: https://www.forschung-und-wissen.de/nachrichten/physik/wissenschaftler-am-cern-finden-signale-aus-dem-zeptoverse-133716524

Verwendet wurden LHCb-Daten von 2024/25 und ältere Stichproben von 2011–2018. Die kombinierte Signifikanz des `B^0`-Kanals beträgt **3,2 σ**: **Evidenz, keine 5-σ-Entdeckung**. Die gemessene Verzweigungswahrscheinlichkeit beträgt ungefähr **(1,14 +0,42/−0,39 [stat.] +0,06/−0,05 [syst.])×10⁻¹⁰** und ist mit dem Standardmodell (ungefähr **1,03±0,05 ×10⁻¹⁰**) vereinbar. Der `B_s^0 → μ+ μ−`-Zerfall ist ein verwandter, bereits früher beobachteter Kanal und darf nicht verwechselt werden.

„Zeptoverse“ bezeichnet hypothetische Physik auf Längenskalen um **10⁻²¹ m**, nicht einen neuen Raum, ein Universum oder ein beobachtetes zusätzliches Teilchen. Der Zerfall ist ein **indirekter Präzisionskanal**: schwere, direkt unzugängliche Teilchen könnten in Quanten-Schleifen die Zerfallsamplitude verändern; die aktuellen Daten **belegen keine Abweichung** vom Standardmodell.

## Relevanz für TEM-025–032 [H]
**Methodentransfer, keine Mechanismusübertragung:** Seltene Ereignisse, die empfindlich auf kleine Modifikationen einer bekannten Theorie reagieren, können zur **indirekten Suche** dienen. Genau dies ist für einen fiktiven Temenon-Forschungszweig nützlich, auch wenn Teilchenzerfall, Postselektion, Eigenzeit und Resonanzphysik verschiedene Größen sind.

- TEM-029: unabhängige Replikation plus Störursachenprüfung; seltene Signale erhöhen die Gefahr von Selektions- und Hintergrundartefakten.
- TEM-030: vorab definierte M0/M1/M2-Modelle, Blindung, Holdout und unabhängige Detektoren; eine Modellabweichung allein identifiziert keine Temenon-Wechselwirkung.
- TEM-031/032: quantenmechanische **Postselektion** verändert konditionierte Observablen. **Hier dagegen geht es um das statistische Auffinden eines seltenen Teilchenzerfalls**, nicht um die gleiche postselektierte Quantenmechanik. Diese Vorgänge dürfen nicht begrifflich vermischt werden.
- Gold / Au₂Hₓ / GOLD-AVI: **kein direkter Bezug** der LHCb-Studie zu Gold, geometrischer Eigenzeit oder biologischer Synchronisation. Eine Anknüpfung wäre ausschließlich ein separat prüfbares fiktionales Modell.

## Forschungsdesign: Rare-Event-Sensor für NOXIA [H]
Synthetische Modellstudie als **separates** TEM-034-Kandidatenexperiment, nicht ohne Review in den bestehenden TEM-030-Simulator mischen:

1. Definiere Standardmodell-/Nullrate `p0`, untersuchte Alternativrate `p1`, Sensoreffizienz, Background-Falschpositivrate, Exposition `n_total`, Ereignisse `n_candidates`, erwartetes Hintergrundniveau und Kalibrationsunsicherheit.
2. Generiere Signal- und Hintergrundereignisse **getrennt**, einschl. Seeds und Detektor-/Zeitepochen. Niemals beobachtete Kandidaten mit physikalischen Zerfällen gleichsetzen.
3. Verwende vorab spezifizierte Likelihood mit Nuisance-Parametern; `3σ` bedeutet weder posterior 99,7 % Wahrscheinlichkeit für die Hypothese noch eine Entdeckung.
4. Überprüfe Null-Verteilungen per Pseudoexperiment und halte einen blinden Holdout zurück; berücksichtige Trials-Faktor und systematische Modellfehler.
5. Tests: `null`, `signal-compatible`, `background-drift`, `selection-bias`, `hidden-correlated-source`, `low-power`, `independent-replication`.
6. Persistiere Rohzahlen, Kalibrationsversion, Datenintervalle, Unsicherheiten und Modellkonkurrenten. Signal >3σ => maximal `evidence-candidate`; 5σ plus robuste Prüfungen => ggf. `discovery-candidate` (kein Automatismus); keine Tech-Freigabe.

**Wichtig:** Die LHCb-Daten selbst werden nicht reproduziert, ein NOXIA-Simulator wäre nur ein didaktisches Modell und keine LHCb-Analyse.

## Verknüpfungen
- [TEM-029 Replikation](TEM-029-replicated-contrasts.md)
- [TEM-030 Mechanismusprüfung](TEM-030-mechanism-interventions.md)
- [TEM-031 Quantenuhr-Postselektion](TEM-031-quantenuhren-postselektion-gold-eigenzeit.md)
- [TEM-032 Gravitations-Postselektion](TEM-032-quantum-gravity-postselection.md)
- https://github.com/thomaspeterkueper/noxiagame/issues/920

## Befund- und Kanonstatus
**Real:** 3,2σ-Evidenz für extrem seltenen Standardmodell-kompatiblen Zerfall. **Offen:** Präzisere Messung und potenzielle neue Physik. **Fiktional:** Temenon-Sensorik als methodische Analogie. Keine neue Gravitation, keine Veränderung der Eigenzeit, keine neue physikalische Behauptung und keine Kanonfreigabe.
