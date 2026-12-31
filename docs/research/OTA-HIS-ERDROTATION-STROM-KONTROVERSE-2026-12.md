# Strom aus der Erdrotation: Chronologie einer Kontroverse, 2016–2026

**OTA-Forschungsdossier | OTA-HIS-ERDROTATION-STROM-KONTROVERSE-2026-12 | 31.12.2026 | Version 0.1**  
**Typ:** Forschungsdossier zur Wissenschaftschronologie, keine In-universe-Quelle, keine Fiktion  
**Status:** Entwurf, OTA-Review offen; nicht veröffentlicht  
**Prüftiefe:** gemischt, je Quelle im Quellenverzeichnis angegeben  
**Wiedervorlage:** bei einer unabhängigen Wiederholung, spätestens 30.06.2027  
**Anlass:** `EXT-KRES-OTA-20261230-001`, KRES #37

## 1. Stand in Kürze

Eine Arbeitsgruppe um Christopher Chyba (Princeton) berichtet, dass ein hohler Ferritzylinder, der fest auf der Erde steht, eine winzige Gleichspannung zeigt. Sie deutet das als Strom aus der Erdrotation. Andere Physiker halten das für unmöglich.

- **Gemessen** wurde ein Signal von 17,3 ± 1,5 µV [S3].
- **Nicht gezeigt** ist, dass seine Energie aus der Erdrotation stammt.
- **Nicht gefunden** wurde eine Wiederholung durch eine unabhängige Gruppe.

Es gibt damit kein bestätigtes Energieverfahren.

## 2. Lesehilfe

- **Datum:** Erscheinen laut Metadaten, nicht der Tag des Versuchs. Preprints sind eigens genannt.
- **Marker:** `[R]` berichtete Messung oder belegter Vorgang, `[H]` Theorie oder Deutung der jeweiligen Autoren, `[OFFEN]` nicht geklärt. `[R]` heißt, dass das Ergebnis berichtet wurde, nicht, dass die Deutung stimmt.
- **EMK:** elektromotorische Kraft, die Umlaufspannung in einem geschlossenen Stromkreis.
- **Magnetische Reynolds-Zahl:** Verhältnis zweier Zeiten. Ist sie klein, breitet sich ein Magnetfeld im Material schneller aus, als die Bewegung es mitnimmt.

## 3. Chronologie

| Datum | Vorgang | Art | Marker |
|---|---|---|---|
| 29.07.2016 | Chyba und Hand: Der einfache Beweis, dass ein mitrotierender Leiter keinen Strom aus dem achsensymmetrischen Erdfeld ziehen kann, habe eine Lücke. Ein passender Hohlzylinder könne sie nutzen [S1] | Theorie | `[H]` |
| 12.12.2017 | Jeener, Preprint: Kein Gerät dieser Art kann dauerhaft Leistung liefern; die Vorhersage beruhe auf verwechselten Bezugssystemen [S7] | Gegenargument | `[H]` |
| 09.11.2018 | Veltkamp und Wijngaarden prüfen den Vorschlag im Versuch: mehr als drei Größenordnungen weniger Energie als vorhergesagt [S2] | negativer Befund | `[R]` |
| 03.02.2020 | Jeeners Kommentar erscheint in der Zeitschrift [S7] | Gegenargument | `[H]` |
| 03.02.2020 | Chyba und Hand: Jeener unterscheide nicht zwischen dem Feldanteil, der mit der Erde rotiert, und dem, der es nicht tut [S8] | Erwiderung | `[H]` |
| 19.03.2025 | Chyba, Hand und Chyba berichten ein Signal in vorhergesagter Größe und Richtung [S3] | positives Experiment | Messung `[R]`, Deutung `[H]` |
| 19.03.2025 | Begleitbericht der Zeitschrift *Physics*: Yong Zhu ist nicht überzeugt, Carlo Rovelli hält die Frage für offen [S10] | Fachbericht | `[R]` |
| 28.05.2025 | Korrigierte Fassung von S3. Was geändert wurde, nennt sie nicht | Korrektur | `[R]`, Inhalt `[OFFEN]` |
| 29.09.2025 | Brevik, Chaichian und Katsnelson, Preprint (v2: 23.03.2026): Mit Randbedingungen an der bewegten Oberfläche ergeben sich andere Felder und eine Leistung nahe null [S9] | Gegenargument | `[H]` |
| 02.06.2026 | Wijngaarden: Das Gerät sei unmöglich; die Herkunft der Leistung von weniger als einem Billionstel Watt sei nicht gezeigt [S4] | Gegenargument | `[H]` |
| 02.06.2026 | Chyba, Hand und Chyba: Der Einwand gelte nur, wenn die Diffusion des Magnetfelds vernachlässigbar sei [S5] | Erwiderung | `[H]` |
| 29.12.2026 | Deutschsprachiger Medienartikel [S6], Datum nach dem Request | sekundär | nicht geprüft |

## 4. Die Positionen

| Streitpunkt | Gruppe um Chyba | Gegenseite |
|---|---|---|
| Kann ein ruhendes Gerät auf der Erde dauerhaft Strom liefern? | Ja, als Hohlzylinder aus weichmagnetischem Material mit kleiner Reynolds-Zahl [S1, S3] | Nein, unabhängig von Form und Größe [S7]; das Gerät ist unmöglich [S4] |
| Bewegt sich das Feld der Hülse mit ihr? | Nicht starr, weil es zugleich diffundiert [S5] | Ja, dann ist die EMK null (so gibt S5 das Modell aus S4 wieder) |
| Was zeigt der Versuch von 2018? | Der Aufbau war ungeeignet: Hülse zu kurz, um eine andere Achse gedreht, Temperatur nicht berichtet [S3] | Weit weniger Energie als vorhergesagt [S2]. Gemessen wurden 1,5 µV, die die Autoren nach Darstellung von S3 auf Thermospannung zurückführten |
| Was zeigt der Versuch von 2025? | Den vorhergesagten Effekt [S3, S5] | Nicht, dass die Leistung aus der Erdrotation stammt [S4] |

**Widerspruch, nicht aufgelöst.** Die technische Prüfung liegt bei den zuständigen Projekten. Zwei interne Entwürfe vom 31.12.2026, beide ohne Zweitprüfung, stützen eher die Gegenseite: Sind alle Felder im mitrotierenden Labor zeitlich konstant, ist die EMK nach dem Induktionsgesetz null (`avi-modell`, `docs/rotational-emf-reference-note-v0.1.md`; `kueper-engineering`, `docs/research/rotational-emf-model-comparison-20261231.md`). Woher das gemessene Signal dann kommt, erklärt das nicht.

## 5. Der Versuch von 2025

### 5.1 Kontrollen

| Prüfung in S3 | Ergebnis |
|---|---|
| Drehung um 180° | Vorzeichen kehrt sich um |
| Drehung um 90° und 270° | kein Zusatzsignal |
| Vollzylinder aus gleichem Material | kein Zusatzsignal |
| Hülse aus MuMetal, große Reynolds-Zahl | 0,019 ± 0,099 µV |
| 60 Hz und Hochfrequenz | gemessen, als zu klein eingeschätzt |
| zweiter Ort, 5,5 km entfernt | Effekt wieder gefunden, durch dieselbe Gruppe |

### 5.2 Fehlerhypothesen

| Hypothese | Stand |
|---|---|
| **Thermospannung.** Der Ferrit erzeugt rund 417 µV je Kelvin [S3]. 17,3 µV entsprechen damit etwa 41 mK Temperaturunterschied | S3 korrigiert dafür. Laut S5 können auch Thermospannungen beim Drehen das Vorzeichen wechseln. Ob die Korrektur genau genug ist: `[OFFEN]` |
| **Streukapazität und Wirbelströme** als weitere Quellen von Mikrovolt-Signalen, genannt von Zhu [S10] | `[OFFEN]` |
| **Vergleich mit der Vorhersage.** Die Leitfähigkeit wurde aus dem Verhältnis der gemessenen Spannung zum gemessenen Strom bestimmt [S3] | Die Übereinstimmung mit −13,7 ± 7,2 µV ist deshalb kein völlig unabhängiger Beleg |

### 5.3 Größenordnung und Skalierung

Spannung (17,3 µV) und Strom (25,4 ± 1,5 nA) wurden in getrennten Betriebsarten gemessen. Ihr Produkt, rund 0,44 Billionstel Watt, ist deshalb **keine gemessene Leistung**.

Zur Vergrößerung nennt S3 dünnere, längere oder in Reihe geschaltete Hülsen und besseres Material, ausdrücklich als offene Frage und erst nach einer Bestätigung. S5 hält mit gebohrten Ferriten etwa 100 µV für erreichbar. Ein Nachweis fehlt für beides.

## 6. Offene Punkte

- **Replikation:** S3 und S5 nennen sie selbst als nächsten Schritt. Unter den neun Arbeiten, die laut OpenAlex S3 zitieren, war am 31.12.2026 keine erkennbar.
- **Herkunft der Energie:** Eine Bilanz an einer echten Last, die andere Quellen ausschließt, liegt nicht vor.
- **Inhalt der Korrektur** vom 28.05.2025.
- **Volltexte** von S1, S2, S4 und S8.

## 7. Schichtentrennung und Ablage

- **Real:** alles in den Abschnitten 1 bis 6.
- **Modell:** Rechnungen und Versuchsentwürfe führen `kueper-engineering` und `avi-modell`, Quellen und Claims der Knowledge Graph (`RES-20261231-CE3289AB`).
- **Fiktion:** keine. Das Dossier begründet keine Technik im OTA-Kanon.

Kein vorhandenes OTA-Dokument behandelt das Thema. `OTA-OBS-0005-2026-DE` und `OTA-SCI-0042-2026-DE` nennen die Erdrotation nur im Zusammenhang mit der Tageslänge. Das Dossier bleibt unter `docs/research/`. Eine Signatur kommt erst nach OTA-Review und Registry-Prüfung in Frage.

## 8. Ideen für eigene Illustrationen

Keine fremden Grafiken übernommen. Möglich wären:

1. Zeitstrahl 2016–2026 mit zwei Spuren, Befund und Gegenargument.
2. Hülse in den vier Stellungen 0°, 90°, 180° und 270° mit dem jeweils berichteten Vorzeichen.
3. Leiter der Nachweise: Signal, Ausschluss von Störungen, Wiederholung, Energiebilanz. Markiert ist, was erreicht ist.

## Quellen

Metadaten über OpenAlex und arXiv, Abruf 31.12.2026. S1 bis S6 nach dem Request, S7 bis S10 ergänzt.

| Kürzel | Quelle | Gelesen | Rechte laut OpenAlex |
|---|---|---|---|
| S1 | Chyba, Hand 2016, *Phys. Rev. Applied* 6, 014017, `10.1103/PhysRevApplied.6.014017` | Abstract | geschlossen |
| S2 | Veltkamp, Wijngaarden 2018, *Phys. Rev. Applied* 10, 054023, `10.1103/PhysRevApplied.10.054023` | Abstract; Aufbau nach S3 | geschlossen |
| S3 | Chyba, Hand, Chyba 2025, *Phys. Rev. Research* 7, 013285, `10.1103/PhysRevResearch.7.013285`, arXiv:2503.15790v2 | Volltext in Auszügen, korrigierte Fassung | CC BY |
| S4 | Wijngaarden 2026, *Phys. Rev. Research* 8, 028001, `10.1103/6qlw-cjr2` | Abstract; Volltext nicht zugänglich | CC BY |
| S5 | Chyba, Hand, Chyba 2026, *Phys. Rev. Research* 8, 028002, `10.1103/fwtw-h9xd` | Abstract; Volltext über eine maschinelle Zusammenfassung | CC BY |
| S6 | forschung-und-wissen.de, [Artikel 133718430](https://www.forschung-und-wissen.de/nachrichten/physik/physiker-erzeugen-erstmals-strom-aus-der-erdrotation-133718430) | nicht zugänglich; trägt hier keine Aussage | ungeklärt |
| S7 | Jeener 2020, *Phys. Rev. Applied* 13, 028001, `10.1103/PhysRevApplied.13.028001`, arXiv:1712.04283 | Abstract von Preprint und Zeitschrift | Preprint frei lesbar, Lizenz nicht geprüft |
| S8 | Chyba, Hand 2020, *Phys. Rev. Applied* 13, 028002, `10.1103/PhysRevApplied.13.028002` | Abstract | geschlossen |
| S9 | Brevik, Chaichian, Katsnelson 2025/2026, arXiv:2510.00066v2 | Volltext in Auszügen, Preprint | CC BY 4.0 (arXiv) |
| S10 | Schirber 2025, *Physics* 18, 62, `10.1103/Physics.18.62` | über eine maschinelle Zusammenfassung | geschlossen |

## Änderungsverlauf

| Datum | Version | Änderung |
|---|---|---|
| 31.12.2026 | 0.1 | Erstfassung (`EXT-KRES-OTA-20261230-001`) |
