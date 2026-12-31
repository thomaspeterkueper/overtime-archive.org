---
id: EXT-NOXIA-OTA-20260928-QFT-SIMULATION-PATH
title: Quantum Field Simulation technology and learning path
status: done
source: OTA
target: NOXIA
created: 2026-09-28
priority: medium
affects:
  - technology-tree
  - science-simulation
  - learning-paths
  - research-buildings
---

# Auftrag

NOXIA soll einen wissenschaftlich gestuften Technologie- und Lernpfad für **Quantum Field Simulation / Experimental Field-Theory Computing** erhalten.

## Kanonische Leitidee

Nicht als generischer „Quantencomputer-Bonus“ modellieren. Feldtheorie-Simulatoren sind spezialisierte Forschungsinstrumente, deren Hardware-Freiheitsgrade gezielt physikalische Freiheitsgrade eines Modells emulieren.

## Lernpfad

1. klassische Mechanik, Wellen und Felder
2. spezielle Relativität + Elektrodynamik
3. Quantenmechanik
4. Vielteilchenphysik und zweite Quantisierung
5. Quantenfeldtheorie
6. Gitterfeldtheorie / Gittereichtheorie
7. Quanteninformation und Quantensimulation
8. analoge/digitale/hybride Quantensimulatoren
9. Nichtgleichgewichts-QFT und Realzeitdynamik
10. spezialisierte Quantum Field Simulators
11. fortgeschritten: dynamische Eichfelder, Fermion-Boson-Systeme, Hadronisierung/Confinement, frühe kosmologische Feldprozesse.

Jede Stufe braucht Voraussetzungen, Lernziele, mindestens eine Simulation/Interaktion und eine Verbindung zur nächsten Stufe.

## Gameplay/Forschung

Forschungsschleife:

    Theorie -> Modell/Encoding -> Simulator/Compiler
    -> kontrollierte Präparation -> Echtzeitentwicklung
    -> Messung -> Inferenz -> Modellrevision.

Mögliche Instrumentklassen:
- trapped-ion field simulators
- neutral-atom simulators
- superconducting/digital platforms
- hybride diskret-kontinuierliche Simulatoren.

Keine Plattform pauschal als überlegen markieren; Fähigkeiten werden über unterstützte Freiheitsgrade, Skalierung, Fidelity, Kohärenz, Messzugriff und Fehlerbudget beschrieben.

## Gebäude/Orte

Später freischaltbare Einrichtungen:
- Quantum Simulation Laboratory
- Lattice Gauge Theory Lab
- Quantum Field Dynamics Facility
- Experimental Field-Theory Computing Center.

Nicht alle zu Spielbeginn verfügbar machen.

## Forschungsanwendungen

- String breaking / confinement toy models
- Nichtgleichgewichts-Feldtheorie
- Fermion-Boson-Dynamik
- Kern-/Hochenergiephysik
- kontrollierte Modelle früher kosmologischer Prozesse
- methodische Retention-/History-Experimente.

Kosmologische Anwendungen ausdrücklich als Modellierung einzelner Prozesse, nicht als „Simulation eines Universums“ formulieren.

## AVI-P-Grenze

Retention-/History-Protokolle dürfen als methodische Teststände vorkommen. Bekannte Hysterese, Environment-/Korrelationsspeicher und Standard-QFT sind IR-1/IR-2. Keine AVI-Evidenz und kein xi/X/Phi einführen.

## Architektur

Vor Umsetzung vorhandene NOXIA-Systeme für Technologien, Forschung, Gebäude, Skills/Lernen, Experimente und Science-State wiederverwenden. Keine parallelen State-Systeme erzeugen. OTA bleibt Source of Truth für wissenschaftliche Referenzobjekte; NOXIA besitzt Gameplay, Balancing und konkrete Instanzen.

## Abschluss

Status: done
Erledigt: 2027-01-01 (Claude, Ökosystem-Kreislauf)
Umgesetzt: Weitergeleitet, nicht im Spiel gebaut. Dieser Auftrag richtet sich an NOXIA und lag nur versehentlich im Eingang von OTA; in OTA ist nichts zu ändern.

- NOXIA führt ihn bereits in drei internen Aufgaben: `coordination/open/20260928-0345-science-to-core-qft-simulation-unlocks.md`, `20260928-0346-science-to-interiors-qft-research-facilities.md`, `20260928-0347-science-to-graphics-qft-lab-assets.md`. Umsetzung und Status liegen dort.
- Den Lernpfad führt SSF (`EXT-SSF-NOXIA-20260928-QFT-SIMULATION-CURRICULUM`).
- Vorgaben, die in den drei Aufgaben fehlen (Formulierung zur Kosmologie, Grenze zum AVI-Modell, Vergleich der Plattformen), gehen über `.kueper/outbox/20270101-ota-to-noxia-qft-vorgaben.json` an NOXIA.
