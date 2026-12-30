# Planetare Prospektion und Sensorverfahren – OTA-Referenzanker

**OTA-EVIDENCE-PROSPEKTION-SENSORIK-2026-12 | Evidenzindex | 30.12.2026**  
**Status:** Arbeitsindex, nicht kanonisch. Er setzt weder Kanon noch Spielwerte.  
**Anlass:** [Issue #1](https://github.com/thomaspeterkueper/overtime-archive.org/issues/1)  
**Review:** nächste Prüfung spätestens 30.12.2027 oder wenn das bei KUE angefragte Grundlagendokument vorliegt (§5).

## 1. Zweck und Grenzen

Der Index nennt je Messverfahren: Messgröße, Beobachtung, zulässige Deutung, Mehrdeutigkeit, Einsatzbeispiel und Quelle. Die ausführliche reale Grundlage gehört nach ECO-ARC-0038 zu `kueper.com` (KUE). Deshalb entsteht hier kein neues `OTA-SCI`-Dokument; der Index verweist auf vorhandene KUE-Dokumente und benennt Lücken.

Nicht enthalten: Spielwerte und Discovery-Logik (NOXIA), Lernziele (SSF), Begriffe und Relationen (KG), Gerätekennwerte (Engineering).

Durchgängige Kette:

`Messverfahren → Messgröße → Beobachtung → zulässige Deutung (+ Unsicherheit) → Quelle`

Eine Beobachtung ist noch keine Deutung, und eine Deutung noch keine Lagerstätte.

## 2. Referenzanker je Verfahren

### 2.1 Radar und Bodenradar

- **Messgröße:** Laufzeit und Amplitude reflektierter elektromagnetischer Wellen.
- **Beobachtung:** Reflektoren, ihre Neigung und Stärke, Dämpfung.
- **Zulässige Deutung:** Kontraste der dielektrischen Eigenschaften, Schichtgrenzen. Eine Tiefe folgt erst aus einer angenommenen oder gemessenen Wellengeschwindigkeit.
- **Mehrdeutigkeit:** Ein Reflektor benennt kein Material.
- **Beispiele:**
  - RIMFAX (Perseverance) zeigt geneigte Schichten bis etwa 15 m Tiefe. Die Autoren lassen magmatische und sedimentäre Entstehung offen. [1] Gerätebeschreibung: [2]
  - Zhurong zeigt im Süden von Utopia Planitia eine etwa 70 m mächtige, mehrlagige Struktur unter weniger als 10 m Regolith; auch hier nennen die Autoren alternative Modelle. [3]
  - Helle MARSIS-Reflexionen unter dem Südpoleis wurden als salziges Wasser gedeutet [4], später als kalte, tonreiche Ablagerungen. [5] Gleiche Messung, zwei Deutungen.
- **KUE:** `KUE-SCI-0233-2026-DE` (Untergrundeis in Utopia Planitia). Eine Methodengrundlage fehlt.

### 2.2 Magnetometrie

- **Messgröße:** Stärke und Richtung des Magnetfelds am Messort.
- **Beobachtung:** räumliche Anomalien, zeitliche Schwankungen.
- **Zulässige Deutung:** magnetisiertes Gestein in der Umgebung, Hinweise auf einen früheren Dynamo, Ströme in der Ionosphäre.
- **Mehrdeutigkeit:** Tiefe, Ausdehnung und Magnetisierung der Quelle lassen sich aus dem Feld allein nicht eindeutig trennen. Das Mineral bleibt ebenfalls offen.
- **Beispiele:**
  - Mars Global Surveyor fand streifenförmige Magnetisierung in alter Hochlandkruste. [6]
  - InSight maß am Boden ein zehnmal stärkeres Feld, als Satellitenmodelle vorhersagten. [7] Der Abstand zur Quelle begrenzt, was sichtbar wird.
- **KUE:** nur archäologische Prospektion auf der Erde in `KUE-SCI-0252-2026-DE`. Planetare Grundlage fehlt.

### 2.3 Seismik

- **Messgröße:** Bodenbewegung über die Zeit.
- **Beobachtung:** Laufzeiten, Wellenformen, Frequenzgehalt.
- **Zulässige Deutung:** Geschwindigkeitsprofile, Schichtgrenzen, Ort einer Quelle.
- **Mehrdeutigkeit:** Das Ergebnis hängt vom angenommenen Modell des Untergrunds ab.
- **Beispiele:**
  - Aktive Seismik an den Landestellen von Apollo 14, 16 und 17 ergab Geschwindigkeitsprofile des oberflächennahen Mondes. [8]
  - InSight lieferte Dicke und Aufbau der Marskruste. [9]
  - Für den Marskern ergab die erste Auswertung einen Radius von 1.830 ± 40 km. [10] Mit einer geschmolzenen Silikatschicht über dem Kern sind es 1.650 ± 20 km [11] oder 1.675 ± 30 km. [12] Die angegebenen Fehlerbalken der ersten Lösung enthalten die späteren Werte nicht: Sie beschreiben die Unsicherheit innerhalb eines Modells, nicht die des Modells.
- **KUE:** kein Dokument zur Methode. Seismische Befunde stehen in Fachdokumenten zur Erde.

### 2.4 Raman- und Infrarotspektroskopie

- **Messgröße:** Raman misst die Frequenzverschiebung gestreuten Lichts, Infrarot die Absorption oder Emission je Wellenlänge.
- **Beobachtung:** Lage, Breite und Stärke von Banden.
- **Zulässige Deutung:** Mineral- und Molekülgruppen; eine sichere Bestimmung nur bei ausreichender Datenqualität.
- **Mehrdeutigkeit:** Mischungen, Fluoreszenz, Staub und Fehler der Datenverarbeitung.
- **Beispiele:**
  - SHERLOC [13] fand in Jezero Karbonate, ein Sulfat-Perchlorat-Gemisch und Fluoreszenz, die zu aromatischen organischen Verbindungen passt. [14] „Passt zu“ ist kein Nachweis von Leben.
  - In CRISM-Daten [15] erzeugte ein Verarbeitungsschritt scheinbare Mineralbanden. Von den veröffentlichten Perchlorat-Nachweisen aus dem Orbit hielten nach der Prüfung wenige bis keine stand. [16]
- **KUE:** `KUE-SCI-0184-2026-DE` deckt Raman ab und ordnet weitere Verfahren in einer Tabelle ein. Zu Infrarot fehlt eine eigene Grundlage.

### 2.5 Neutronenspektrometrie

- **Messgröße:** Fluss thermischer, epithermischer und schneller Neutronen.
- **Beobachtung:** verminderter Fluss epithermischer Neutronen.
- **Zulässige Deutung:** Wasserstoff im obersten Meter. Wassereis ist eine Folgerung aus Wasserstoff, Temperatur und Umgebung.
- **Mehrdeutigkeit:** Wasserstoff kann auch in Mineralen gebunden sein. Eine trockene Deckschicht und die grobe räumliche Auflösung verändern das Signal.
- **Beispiele:**
  - Lunar Prospector maß an den Mondpolen einen um 4,6 % (Nord) und 3,0 % (Süd) verminderten Fluss, vereinbar mit Eis unter bis zu 40 cm trockenem Regolith. [17]
  - Mars Odyssey fand polwärts von ±60° wasserstoffreiches Gelände, in niedrigeren Breiten Hinweise auf gebundenes H₂O oder OH. [18]
  - DAN auf Curiosity misst vom Rover aus. [19]
- **KUE:** nur Einordnung in `KUE-SCI-0184-2026-DE` §VII und `KUE-SCI-0171-2026-DE`. Eine Methodengrundlage fehlt.

### 2.6 Mehrere Verfahren zusammen

- **Zulässige Deutung:** Unabhängige Messgrößen können Deutungen ausschließen, die ein Verfahren allein offenlässt.
- **Mehrdeutigkeit:** Gemeinsame Fehler oder ein gemeinsames falsches Modell lassen Ergebnisse sicherer aussehen, als sie sind. Zehnmal dieselbe Messung ist keine unabhängige Bestätigung.
- **Beispiel:** An Merkurs Nordpol waren helle Radarflächen mit Eis vereinbar, aber auch anders erklärbar. MESSENGERs Neutronendaten stützten dann zusammen mit Wärmemodellen Wassereis. [20]
- **Direkter Befund:** Auf dem Mond wies LCROSS Wasser in der Auswurfwolke eines gezielten Einschlags spektroskopisch nach. [21] Er gilt für diese Stelle, nicht für den ganzen Pol.
- **KUE:** `KUE-SCI-0184-2026-DE` §VII–VIII (Sensorfusion, von der Detektion zur Ressource).

## 3. Unsicherheit: was jede Angabe mitführen soll

| Angabe | Frage |
|---|---|
| Auflösung | Wie groß ist die kleinste trennbare Fläche oder Schicht? |
| Eindringtiefe | Aus welcher Tiefe stammt das Signal? |
| Nachweisgrenze | Ab wann hebt sich das Signal vom Rauschen ab? |
| Modellannahme | Was wurde vorausgesetzt, um aus der Messung eine Deutung zu machen? |
| Alternative | Welche andere Erklärung passt ebenfalls? |

„Nicht nachgewiesen“ heißt „unter der Nachweisgrenze“, nicht „nicht vorhanden“.

## 4. Werkbezug

`OTA-TEC-0129-2026-DE` (Deep Scanner, Entwurf) nennt diese Verfahren als mögliche Nutzlasten und schließt einen Universalsensor aus. Das stimmt mit §2 überein; eine Änderung ist nicht nötig.

## 5. Lücken und Weitergabe

Bei KUE angefragt (`.kueper/outbox/20261230-ota-to-kue-geophysikalische-prospektion.json`): eine werkneutrale Grundlage zu Radar, Magnetometrie, Seismik, Neutronen- und Infrarotspektroskopie. Bis dahin können KG und SSF die Quellen aus §6 verwenden.

## 6. Quellen

Bibliografische Angaben am 30.12.2026 über OpenAlex und Crossref geprüft. Inhaltliche Aussagen beruhen auf den Zusammenfassungen, nicht auf den Volltexten. Bei [9], [13], [15] und [19] wurden nur die bibliografischen Angaben geprüft, bei [20] und [21] lag statt der Zusammenfassung ein Redaktionstext der Zeitschrift vor. Messgrößen und allgemeine Mehrdeutigkeiten in §2 sind Fachgrundwissen ohne Einzelbeleg; sie sind im KUE-Dokument zu belegen.

1. Hamran et al. (2022), Science Advances 8, eabp8564. https://doi.org/10.1126/sciadv.abp8564
2. Hamran et al. (2020), Space Science Reviews 216, 128. https://doi.org/10.1007/s11214-020-00740-4
3. Li et al. (2022), Nature 610, 308–312. https://doi.org/10.1038/s41586-022-05147-5
4. Lauro et al. (2021, online 2020), Nature Astronomy 5, 63–70. https://doi.org/10.1038/s41550-020-1200-6
5. Smith et al. (2021), Geophysical Research Letters 48, e2021GL093618. https://doi.org/10.1029/2021GL093618
6. Connerney et al. (1999), Science 284, 794–798. https://doi.org/10.1126/science.284.5415.794
7. Johnson et al. (2020), Nature Geoscience 13, 199–204. https://doi.org/10.1038/s41561-020-0537-x
8. Cooper, Kovach & Watkins (1974), Reviews of Geophysics 12, 291–308. https://doi.org/10.1029/RG012i003p00291
9. Knapmeyer-Endrun et al. (2021), Science. https://doi.org/10.1126/science.abf8966
10. Stähler et al. (2021), Science 373, 443–448. https://doi.org/10.1126/science.abi7730
11. Samuel et al. (2023), Nature 622, 712–717. https://doi.org/10.1038/s41586-023-06601-8
12. Khan et al. (2023), Nature 622, 718–723. https://doi.org/10.1038/s41586-023-06586-4
13. Bhartia et al. (2021), Space Science Reviews. https://doi.org/10.1007/s11214-021-00812-z
14. Scheller et al. (2022), Science 378, 1105–1110. https://doi.org/10.1126/science.abo5204
15. Murchie et al. (2007), Journal of Geophysical Research. https://doi.org/10.1029/2006JE002682
16. Leask et al. (2018), Geophysical Research Letters 45, 12180–12189. https://doi.org/10.1029/2018GL080077
17. Feldman et al. (1998), Science 281, 1496–1500. https://doi.org/10.1126/science.281.5382.1496
18. Feldman et al. (2002), Science 297, 75–78. https://doi.org/10.1126/science.1073541
19. Mitrofanov et al. (2012), Space Science Reviews 170, 559–582. https://doi.org/10.1007/s11214-012-9924-y
20. Lawrence et al. (2013, online 2012), Science 339, 292–296. https://doi.org/10.1126/science.1229953
21. Colaprete et al. (2010), Science 330, 463–468. https://doi.org/10.1126/science.1186986
