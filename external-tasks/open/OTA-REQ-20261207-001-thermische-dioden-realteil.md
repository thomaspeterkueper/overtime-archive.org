# OTA-REQ-20261207-001 – OTA-TEC-0029-2026-DE (Thermische Dioden und nichtreziproke Wärmeströme): Realteil korrigieren, später auf Verweis nach KUE kürzen

Status: open (Punkte A und B umgesetzt, C wartet auf Thomas)
Datum: 2026-12-07
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-07-OTA-TEC-0029-2026-DE.md`
Zuordnung: Teile nach KUE – Abschnitte I (Kirchhoff, Lorentz-Reziprozität), II (Experimente) und III (Mechanismus) sind ein werkneutrales Realdossier ohne KUE-Gegenstück. Neues KUE-Dokument per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261207-001.md`. IV (Roadmap [S]), V (AVI/χ-Feld [T]), VI, VIII ([F]), VII ([R/S]-Tabelle) und Kernaussagen 4–7 bleiben OTA. AVI und χ-Feld wandern nicht nach KUE.
Voraussetzung: Punkt A sofort umsetzbar (nur [R]-Abschnitte und Quellen). Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261207-001 in `kueper.com/main` gemergt ist (Signatur dort vergeben, im Folgenden `KUE-SCI-NNNN`). Punkt C: **Claude-Status: wartet auf Thomas** (kuratorische Anmerkung und KN-02).
Teilweise erledigt: 2026-12-08 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – Punkt A (1–7) umgesetzt in OTA-TEC-0029-2026-DE v1.2; KN-02 und Kurator-Anmerkung unverändert. Offen: B (KUE-Dokument aus EXT-OTA-KUE-20261207-004 noch nicht in `kueper.com/main`) und C (wartet auf Thomas).
Teilweise erledigt: 2026-12-10 (Claude, Begutachtung nach ECO-ARC-0038 §3b) – Punkt B (1–4) umgesetzt in OTA-TEC-0029-2026-DE v1.3; Voraussetzung KUE-SCI-0257-2026-DE v0.1 in `kueper.com/main` erfüllt (KUE-SCI-NNNN = 0257). KN-01 wörtlich übernommen; IV–IX, Anmerkung des Kurators und KN-02 unverändert. Offen: C (wartet auf Thomas).
Erfasst den Eintrag zu OTA-TEC-0029-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md` (1 ungeprüft: Ingenieur.de 2026) – am 2026-12-07 bestätigt.

## Anlass

Der Realteil vermischt zwei Arbeiten der Gruppe Bo Zhao (University of Houston) und führt einen theoretischen Entwurf als Experiment:

- Jafari Ghalekohneh & Zhao, *Physical Review Research* (2025), DOI 10.1103/7p58-n6yv (arXiv:2510.13124), ist eine **theoretische Arbeit** (nichtreziprokes Raytracing mit idealisierten, materialunabhängigen Oberflächen). Sie zeigt rechnerisch nahezu perfekte Gleichrichtung und einen Dreiflächen-Zirkulator. Es gibt keine Messung und kein InAs-Bauteil. Das ist der Gegenstand der UH-Mitteilung vom 29.01.2026.
- Experimentell gemessen ist starke nichtreziproke Wärmestrahlung an n-dotiertem InAs bei 1 T bis rund 600 K (Nabavi et al., *ACS Photonics* 12, 2767, 2025; arXiv:2502.07245), mit Maxima im mittleren Infrarot bei etwa 13–20 µm. Frühere Messungen lagen nahe Raumtemperatur.
- Die Tabelle „Messung (Zhao et al. 2025) – Repräsentative Werte“ (ε ~ 0,85, α ~ 0,40) lässt sich keiner der zitierten Arbeiten zuordnen.

## Gewünschte Änderung

A. **Realteil korrigieren (sofort umsetzbar):**
   1. Abschnitt II, Kennzeile „**[R] Real – University of Houston, Physical Review Research**“ → „**[R] Real – Experiment: Nabavi et al. 2025 (ACS Photonics); Entwurf: Jafari Ghalekohneh & Zhao 2025 (Physical Review Research)**“.
   2. §2.1: Die Zeilen „**Bedingung:** Externes Magnetfeld (0,3–1,0 Tesla)“ → „**Bedingung:** Externes Magnetfeld bis 1 Tesla“. Die Zeile „**Messung (Zhao et al. 2025) – Repräsentative Werte:**“, die folgende Tabelle und der Absatz „**Interpretation:** Typische Kontraste …“ werden ersetzt durch:
      > **Messung (Nabavi et al. 2025):** An n-dotiertem InAs (zwei Dotierungen) wurde bei 1 T und Temperaturen bis rund 600 K eine deutliche Differenz zwischen Emissivität und Absorptivität gemessen, mit Maxima im mittleren Infrarot (etwa 13–20 µm, je nach Dotierung). Der Kontrast nimmt mit steigender Temperatur allmählich ab. Frühere Experimente lagen nahe Raumtemperatur. Ein Material, das mehr abstrahlt als es aus derselben Richtung absorbiert, ist die Grundlage einer radiativen thermischen Diode.
   3. §2.2, erster Satz „Neben der Diode entwickelte Zhaos Team einen **thermischen Zirkulator** – ein Dreieck-System, das Wärme nur gegen den Uhrzeigersinn leitet:“ → „Neben der Diode schlagen Jafari Ghalekohneh & Zhao (2025) theoretisch einen **thermischen Zirkulator** vor – eine Dreieck-Anordnung nichtreziproker Oberflächen, in der Strahlungswärme vorzugsweise in einer Umlaufrichtung fließt (berechnet, nicht gebaut):“. Die Zeile „**Anwendung:** Geschlossene Kühlkreisläufe ohne mechanische Pumpen – rein radiativ.“ bleibt.
   4. METADATA-Tabelle: „**Primärquelle** | University of Houston (Bo Zhao et al.)“ → „**Primärquelle** | Jafari Ghalekohneh & Zhao 2025 (PRR, Theorie); Nabavi et al. 2025 (ACS Photonics, Experiment)“; „**Technologie-Readiness-Level** | TRL 3–4 (2026), TRL 9 (2091)“ → „TRL 2–3 (2026: Konzept und Labormessung), TRL 9 (2091, Setzung)“.
   5. Kernaussage 1: „(2026, University of Houston)“ → „(experimentell an InAs bis ~600 K: Nabavi et al. 2025; Diode und Zirkulator theoretisch: Jafari Ghalekohneh & Zhao 2025)“.
   6. QUELLEN: Nr. 4 → „University of Houston (29.01.2026): *University of Houston Researchers Bring the Heat* (Mitteilung zu Nr. 1). https://www.uh.edu/news-events/stories/2026/january/01292026-heat-regulating-technology.php“; Nr. 5 → „Ingenieur.de (31.01.2026): *Physiker knacken ein Grundproblem moderner Elektronik*. https://www.ingenieur.de/technik/fachbereiche/elektronik/physiker-knacken-ein-grundproblem-moderner-elektronik/“; Nr. 1 ergänzen: „arXiv:2510.13124 (theoretisch)“; Nr. 3 ergänzen: „arXiv:2502.07245 (experimentell)“.
   7. Versionssprung auf v1.2 (Frontmatter) mit Zeile im REVISIONSVERLAUF: „<Datum> | Version 1.2: Realteil II korrigiert – Experiment (Nabavi et al. 2025) und theoretischer Entwurf (Jafari Ghalekohneh & Zhao 2025) getrennt, nicht belegte Messtabelle ersetzt, Quellen präzisiert (OTA-REQ-20261207-001 A).“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):**
   1. Abschnitte I bis III (ab „## **I. PHYSIKALISCHE GRUNDLAGEN**“ bis vor „## **IV. TECHNOLOGIE-ENTWICKLUNG**“) ersetzen durch „## **I. REALGRUNDLAGE (Kurzfassung)**“ mit:
      > **[R]** Nach dem Kirchhoffschen Strahlungsgesetz sind Emissivität und Absorptivität eines Körpers gleich, solange die Lichtausbreitung reziprok ist. Ein Magnetfeld (oder eine innere magnetische Ordnung, etwa in Weyl-Halbmetallen) bricht diese Lorentz-Reziprozität; dann kann ein Material in eine Richtung mehr abstrahlen, als es aus ihr absorbiert. An dotiertem InAs wurde das bei 1 T bis rund 600 K gemessen (Nabavi et al. 2025); radiative thermische Dioden und einen Dreiflächen-Zirkulator haben Jafari Ghalekohneh & Zhao (2025) theoretisch entworfen. Die Maxwell-Gleichungen und der zweite Hauptsatz bleiben unberührt. Belege, Kennwerte und Grenzen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.
      Die Kuratornotiz [KN-01] bleibt wörtlich direkt darunter stehen.
   2. Abschnittsnummern IV–IX bleiben (nur die Überschrift von I ändert sich; II und III entfallen). Verweise im Text auf II/III gibt es nicht.
   3. QUELLEN: vor „**Primärliteratur:**“ ergänzen „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.“
   4. Versionssprung auf v1.3 mit Revisionsvermerk: „<Datum> | Version 1.3: Realteil I–III nach DOC:KUE:KUE-SCI-NNNN-2026-DE ausgelagert (OTA-REQ-20261207-001 B).“ Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: wartet auf Thomas** – kuratorische Texte, die den Realbefund überzeichnen:
   1. „Anmerkung des Kurators“, erster Absatz: „demonstrierte ein Team … eine technologische Durchbruch“ – Grammatik („einen technologischen Durchbruch“) und Sache: im Januar 2026 wurde ein theoretischer Entwurf vorgestellt. Vorschlag: „Im Januar 2026 stellte ein Team der University of Houston unter Leitung von Bo Zhao den Entwurf einer **thermischen Diode** vor – einer Anordnung, die Wärmestrahlung nur in eine Richtung durchlässt –, gestützt auf Messungen derselben Gruppe an InAs.“
   2. Ebd.: „Thermische Dioden brechen ein fundamentales Prinzip der klassischen Thermodynamik: die **Lorentz-Reziprozität**.“ – Die Lorentz-Reziprozität ist ein Satz der Elektrodynamik, nicht der Thermodynamik. Vorschlag: „… brechen ein Grundprinzip der Elektrodynamik, die **Lorentz-Reziprozität**, und damit die klassische Form von Kirchhoffs Strahlungsgesetz.“
   3. Ebd.: „der erste experimentell realisierte **Energiepfeil**“ – Festkörper-Wärmegleichrichter gibt es experimentell seit mindestens 2006 (Chang et al., Science 314, 1121). Vorschlag: „ein besonders klares Beispiel eines **Energiepfeils**“.
   4. [KN-02]: „Kontraste von Δ ~ 0,4–0,5 sind rekordverdächtig … Frühere Experimente erzielten Δ ≈ 0,2 … mehr als verdoppelt“ – Die Zahlen sind nicht belegt (siehe A.2). Vorschlag: KN-02 ersetzen durch „*Neu ist weniger die Stärke als die Temperatur: Die Messungen reichen bis rund 600 K, frühere Experimente lagen nahe Raumtemperatur. Für Batterien und Abwärme ist genau dieser Bereich interessant.* — T.P.K.“

## Nicht Teil dieses Requests

IV (Roadmap, Prozentangaben [S]), V (AVI-Theorie, χ-Dioden [T]), 5.2 (Baumeister [F]), VI (HTD/TRTZ-Spezifikationen [F]), VII (Vergleichstabelle [R/S]), VIII (Szenen) und KN-03 bleiben unverändert. Die VERWANDTE-DOKUMENTE-Tabelle und die Kopfzeile „Klassifikation“ werden nicht angefasst.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261207-001 (neues KUE-Dokument „Nichtreziproke Wärmestrahlung und radiative thermische Dioden“).
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-TEC-0029-2026-DE ergänzt (Gruppe B).

## Hinweis zur Nummer (2026-12-07)

Der KUE-Request zu diesem Dokument liegt in `kueper.com` als `EXT-OTA-KUE-20261207-004`, nicht `-001`: Die Nummer `-001` war dort schon für KUE-SCI-0179 vergeben.
