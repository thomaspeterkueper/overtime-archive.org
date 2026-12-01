# OTA-REQ-20261130-003 – OTA-SCI-0096-2026-DE (Magnetobiologie künstlicher Habitate): Autorennamen und Befundangaben korrigieren, Quellen ergänzen, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-11-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-30-OTA-SCI-0096-2026-DE.md`
Zuordnung: ganz nach KUE. Das Dokument ist ein reines Realdossier ohne Setzung [F]/[W]: §1–§6, §8 und §9 sind werkneutral (Marker R/T/H/OFFEN). Ein KUE-Gegenstück gibt es nicht. `KUE-SCI-0170-2026-DE` (menschliche Magnetorezeption) und `KUE-SCI-0223-2026-DE` (Schumann-Resonanzen, biologische Wirkung) dienen nur als Querverweise. Das neue Dokument wird per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261130-002.md` angelegt. Die OTA-Fassung wird danach zum schlanken Brückendokument nach §3a. §7 (KG- und NOXIA-Nutzung) und der Abgrenzungsblock zu „X-Technologie“ bleiben.
Voraussetzung:
- Punkte A1–A4, A6 und A7 sind sofort umsetzbar (bibliographisch, Präzisierung nach Primärquelle, Metadaten).
- Punkt A5 erst nach Abgleich mit dem Volltext von Reed et al., der in diesem Lauf nicht abrufbar war.
- Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261130-002 in `kueper.com/main` gemergt ist. Die Signatur wird dort vergeben und heißt im Folgenden `KUE-SCI-NNNN` (vergeben: `KUE-SCI-0234-2026-DE`).
- Kein Punkt berührt Kanon, Weltlogik oder Thomas' eigene Modelle.
Teilweise erledigt: 2026-12-01 – Punkte A1–A4, A6 und A7 umgesetzt in OTA-SCI-0096-2026-DE v1.0.1 (Claude, Ökosystem-Kreislauf), Wortlaut wie vorgeschlagen. Punkt B umgesetzt in OTA-SCI-0096-2026-DE v1.1 (Ökosystem-Kreislauf, Claude, 2026-12-01, Branch `claude/OTA-REQ-20261130-003-B`; `KUE-SCI-NNNN` = `KUE-SCI-0234-2026-DE`). A5 ist in OTA gegenstandslos: Die betroffenen Sätze in §2 sind mit B entfallen. Der Volltext von Reed et al. war auch am 01.12.2026 nicht abrufbar; die Wildtyp-Aussage ist in KUE-SCI-0234 (Abschnitt I) als strittig geführt und wird dort beim nächsten Review geklärt.
Erfasst den Eintrag zu OTA-SCI-0096-2026-DE aus `OTA-REQ-20261106-quellenpruefung.md`. Beide „weiter_offen“-Punkte aus `kueper-ecosystem/status/quellenpruefung-2026-11-offen.json` sind geklärt, beide Angaben sind korrekt.

## Anlass

Abgleich am 2026-11-30 (Belege im Prüfbericht):

- **Reed et al. 2026** ist bibliographisch korrekt: *Aging* 18:1316–1330, DOI 10.18632/aging.206424, PMID 42804655. Belegt durch den MitoFit-Literatureintrag und die Pressemitteilung der Universität Nottingham vom 23.09.2026.
  - Zur Lebensdauer des Wildtyps widersprechen sich die Sekundärberichte. Pressemitteilung und Space.com schreiben „kürzer“. Brighter Side und StudyFinds geben die Statistik der Arbeit als nicht signifikant wieder.
  - Laut Sekundärquellen wurden die freien Radikale mit NV-Nanodiamanten und der Sonde TEMPOL erfasst, nicht gezielt als Superoxid.
- **Rishabh et al. 2026** ist korrekt: *PNAS Nexus* 5(5):pgag152, DOI 10.1093/pnasnexus/pgag152, PMID 42169768, PMC13189398.
  - Die Vornamen in §3 sind falsch. Richtig sind **Jana** Vučković und **Hadi** Zadeh-Haghighi.
  - Das Modell nimmt ein Flavin-Superoxid-Paar als Platzhalter an. Die Autoren halten eine direkte Beteiligung von Superoxid wegen der schnellen Spinrelaxation selbst für unwahrscheinlich.
- **§6** nennt keine Quelle. Gemeint ist ein bioRxiv-Preprint, nicht begutachtet: Yang et al. 2026, DOI 10.64898/2026.09.10.750628.

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar, außer A5):**
   1. §3, erster Absatz: „Jelena Vučković, Hamidreza Zadeh-Haghighi“ → „Jana Vučković, Hadi Zadeh-Haghighi“. Die Quellenzeile in §8 bleibt (Initialen korrekt).
   2. §3, zweiter Absatz, Satz „Die Arbeit verwendet eine geomagnetische Kontrolle um 45 µT und weitere Feldbedingungen einschließlich hypomagnetischer und höherer Feldstärken.“ ersetzen durch: „Die Arbeit vergleicht eine geomagnetische Kontrolle (45 µT) mit 0, 200, 500, 700 und 900 µT; gemessen wurde Superoxid zwei Stunden nach Amputation.“
   3. §3, dritter Absatz ersetzen durch: „**[R]** Die Superoxidantwort war magnetfeldabhängig und nichtmonoton: bei 200 µT verringert, bei 0, 500, 700 und 900 µT erhöht. Eine Vorarbeit derselben Gruppe fand bei 200 und 500 µT veränderte Superoxid-, aber unveränderte H₂O₂-Werte (Kinsey, Van Huizen & Beane 2023).“
   4. §3, [T]-Absatz: am Ende anfügen: „Das Modell setzt ein Flavin-Superoxid-Paar als Platzhalter an; die Autoren halten wegen der schnellen Spinrelaxation von Superoxid dessen direkte Beteiligung selbst für unwahrscheinlich und benötigen zur Erklärung der Effektgröße einen zusätzlichen Verstärkungsschritt.“ Der [OFFEN]-Absatz bleibt wörtlich.
   5. **Erst nach Abgleich am Volltext** (https://www.aging-us.com/article/206424/text):
      - §2, dritter Absatz, Satz „Beim Wildtyp sank die Lebensdauer, während sich die Lokomotionsleistung verbesserte.“ ersetzen durch: „Beim Wildtyp war die Lebensdauer in der Tendenz kürzer, der Unterschied war in der Auswertung der Arbeit jedoch nicht signifikant; die Kletterleistung verbesserte sich.“
      - Die Ersetzung gilt nur, wenn der Volltext keine signifikante Verkürzung ausweist; sonst bleibt der Satz unverändert.
      - Im selben Absatz „stieg die Lebensdauer unter Hypomagnetfeld um etwa 20 %“ → „stieg die Lebensdauer bei Abschirmung ab dem 20. Lebenstag um etwa 20 %“, falls der Volltext die Gruppenzuordnung so bestätigt.
      - §2, vierter Absatz, zweiter Satz ersetzen durch: „Freie Radikale wurden mit fluoreszierenden Nanodiamanten (NV-Zentren) und der Sonde TEMPOL erfasst; abgeschirmte Pink1-Fliegen zeigten bei Routineatmung höhere Radikalsignale.“ Nur nach Bestätigung am Volltext.
   6. §6, nach „Ein separater 2026er Forschungsstrang untersucht mögliche kollektive Licht-Materie-Zustände in mitochondrialen Cristae.“ einfügen: „Grundlage ist ein nicht begutachtetes Preprint (Yang et al. 2026, bioRxiv, DOI 10.64898/2026.09.10.750628); der postulierte Zustand ist aus einem Modell erschlossen, nicht direkt beobachtet.“ Der Abgrenzungsblock bleibt wörtlich.
   7. §8 Quellen um diese Zeilen ergänzen:
      - Bei 1. anfügen: „PMID 42804655.“
      - Bei 2. anfügen: „PMID 42169768, PMC13189398.“
      - Neu: „3. Kinsey LJ, Van Huizen AV, Beane WS. *Weak magnetic fields modulate superoxide to control planarian regeneration*. Front. Phys. 2023;10:1086809. DOI: 10.3389/fphy.2022.1086809.“
      - Neu: „4. Yang et al. 2026, bioRxiv-Preprint (nicht begutachtet), DOI: 10.64898/2026.09.10.750628.“

   Versionssprung v1.0 → v1.0.1, „Stand“ auf das Umsetzungsdatum. Revisionsvermerk am Dokumentende: „<Datum> | v1.0.1: Autorennamen Rishabh et al. korrigiert, Feldprofil und Modellannahme der Planarienarbeit präzisiert, Quelle für §6 ergänzt (OTA-REQ-20261130-003 A).“ Nach A5 den Vermerk um „Wildtyp-Lebensdauer und Radikalmessung Reed et al. nach Volltext präzisiert“ ergänzen.

B. **Nach KUE-Merge (ECO-ARC-0038 §3a, Brückendokument):**
   - §2 bis §5 durch einen Abschnitt „2. Reale Basis (Kurzfassung)“ ersetzen:
     „**[R]** Zwei Arbeiten aus dem Jahr 2026 zeigen, dass die magnetische Umgebung in Modellorganismen messbare biologische Wirkungen haben kann:
     - In männlichen Taufliegen (*Drosophila*) veränderte ein auf wenige Nanotesla abgeschirmtes Feld Lebensdauer, Bewegungsleistung und mitochondriale Atmung. Die Richtung hing vom Genotyp ab (Pink1-Modell vs. Wildtyp; Reed et al., *Aging* 2026).
     - In regenerierenden Planarien hing die Superoxidmenge am Wundort nichtmonoton von der Feldstärke ab (Rishabh et al., *PNAS Nexus* 2026).
     **[T]** Ein Radikalpaar-Mechanismus ist Kandidat, die beteiligten Radikale sind nicht identifiziert.
     **[OFFEN]** Ein gemeinsamer Mechanismus, eine Übertragbarkeit auf Menschen und ein Bedarf an künstlichen Magnetfeldern in Habitaten sind nicht belegt.
     Einzelheiten, Säugetierbefunde und Raumfahrt-Feldwerte: `DOC:KUE:KUE-SCI-NNNN`.“
   - Der Abgrenzungsblock aus §4 („magnetfeldabhängiger biologischer Effekt != …“) bleibt wörtlich hinter der Kurzfassung.
   - §6 bleibt in der Fassung nach A6. §7 (KG- und NOXIA-Nutzung) bleibt wörtlich.
   - §8 Quellen kürzen auf: „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`; Preprint zu §6: Yang et al. 2026, DOI 10.64898/2026.09.10.750628.“
   - §9 „Offene Prüfungen“ entfällt (geht nach KUE). §1, „Zweck“, zweiter Satz: „Es dient als Realwissenschaftsanker …“ → „Es verbindet den in `DOC:KUE:KUE-SCI-NNNN` geführten Forschungsstand mit KUEPER Knowledge Graph und NOXIA, ohne Befunde aus Modellorganismen als menschliche Raumfahrtphysiologie zu behandeln.“
   - Frontmatter: `relatedDocuments` um `DOC:KUE:KUE-SCI-NNNN` ergänzen, sofern das Schema KUE-Ziele zulässt (sonst nur im Text). `epistemicStatus` auf ["R", "T", "H"] (den nicht standardisierten Marker „OFFEN“ entfernen, die [OFFEN]-Absätze im Text bleiben).
   - Versionssprung v1.1, Revisionsvermerk: „<Datum> | v1.1: Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert, Brückendokument nach ECO-ARC-0038 §3a (OTA-REQ-20261130-003 B).“ Nicht stärker kennzeichnen als KUE.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261130-002 (neues KUE-Dokument, Querverweise KUE-SCI-0170, KUE-SCI-0223, KUE-SCI-0204).
- `OTA-SCI-0102-2026-DE` (Autophagie) verweist auf dieses Dokument (Mitochondrien, ROS). Keine Änderung nötig, der Verweis bleibt gültig.
- KUEPER Knowledge Graph: §7 bleibt in OTA, die Regel „EXTRAPOLATED_TO vererbt keinen Evidenzstatus“ gilt unverändert. Die Domänen `KD:BIO`, `KD:PHYS-EM` und `KD:PHYS-QM` sind durch die Korrekturen nicht berührt.
- `noxiagame`: keine konkrete Wirkung festgestellt. §7 verbietet hart codierte Gesundheitsmodifikatoren; die Befunde ändern daran nichts.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0096 ergänzen.

## Erledigt

2026-12-01 – Ökosystem-Kreislauf (Claude), Branch `claude/OTA-REQ-20261130-003-B`.

## Umgesetzt

- A1–A4, A6, A7: OTA-SCI-0096-2026-DE v1.0.1 (Begutachtung 2026-12-01).
- B: OTA-SCI-0096-2026-DE v1.1 – §2–§5 durch „2. Reale Basis (Kurzfassung)“ mit Verweis auf `DOC:KUE:KUE-SCI-0234-2026-DE` ersetzt, Abgrenzungsblock wörtlich dahinter, §6 und §7 unverändert, §8 auf Realgrundlage und Preprint gekürzt, §9 entfallen, §1 Zweck angepasst, `relatedDocuments` um KUE-SCI-0234 (relation `basis`) ergänzt, `epistemicStatus` ["R", "T", "H"].
- A5: gegenstandslos in OTA (siehe oben), Klärung in KUE-SCI-0234.
