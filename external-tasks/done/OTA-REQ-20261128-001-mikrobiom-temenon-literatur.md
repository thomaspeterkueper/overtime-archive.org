# OTA-REQ-20261128-001 – OTA-SCI-0084-2163-EN (The Microbiome-Temenon Paradox): reale Referenzen korrigieren und vervollständigen

Status: done
Datum: 2026-11-28
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-28-OTA-SCI-0084-2163-EN.md`
Zuordnung: bleibt OTA – fiktiver Fachartikel im Temenon-Universum [F]; der Realteil besteht nur aus „historical reference“-Einträgen [R] in der Referenzliste, die die Dysbiose-Biologie stützen. Kein abtrennbarer Realtext.
Voraussetzung: Punkt A sofort umsetzbar (rein bibliographisch, nur Einträge mit Marker [R]). Fiktive Referenzen (2142–2162), Manuskripttext, KN-0.1 und alle Temenon-Aussagen bleiben unverändert.
Erfasst den Eintrag zu OTA-SCI-0084-2163-EN aus `OTA-REQ-20261106-quellenpruefung.md` (2 fehlerhaft).

Bereits direkt korrigiert (Metadaten/Links nach ECO-ARC-0037 §4, 2026-11-28): Verweis auf die Folgestudie `OTA-SCI-0084-2164-EN` → `OTA-SCI-0085-2164-EN` (Frontmatter und Kopf).

## Anlass

Quellenprüfung 2026-11 (Folgelauf 2026-11-07) und Abgleich am 2026-11-28: Zwei [R]-Referenzen sind falsch zugeordnet, die übrigen [R]-Referenzen tragen Paraphrasen statt Originaltitel und keine Fundstelle.

## Gewünschte Änderung

A. **REFERENCES, nur [R]-Einträge (sofort umsetzbar).** Zusatz „(historical reference …)“ und Marker **[R]** jeweils beibehalten; Titel und Fundstelle ersetzen:
   1. Nr. 11 „Stefka AT et al. (2014). Altered Schaedler Flora and gnotobiotic model systems“ ist falsch zugeordnet (Stefka et al. 2014 ist eine PNAS-Arbeit zu Nahrungsmittelallergie). Ersetzen durch: Wymore Brand M et al. (2015). The Altered Schaedler Flora: Continued Applications of a Defined Murine Microbial Community. *ILAR J* 56(2):169–178.
   2. Nr. 12 „Shin NR et al. (2015). Proteobacteria: a common factor in human diseases“ vermischt zwei Arbeiten. Ersetzen durch: Shin NR, Whon TW, Bae JW (2015). Proteobacteria: microbial signature of dysbiosis in gut microbiota. *Trends Biotechnol* 33(9):496–503. – Optional zusätzlich: Rizzatti G, Lopetuso LR, Gibiino G, Binda C, Gasbarrini A (2017). Proteobacteria: A Common Factor in Human Diseases. *Biomed Res Int* 2017:9351507.
   3. Nr. 4 → Sender R, Fuchs S, Milo R (2016). Revised Estimates for the Number of Human and Bacteria Cells in the Body. *PLoS Biol* 14(8):e1002533.
   4. Nr. 7 → Cryan JF et al. (2019). The Microbiota-Gut-Brain Axis. *Physiol Rev* 99(4):1877–2013.
   5. Nr. 8 → Sharon G, Sampson TR, Geschwind DH, Mazmanian SK (2016). The Central Nervous System and the Gut Microbiome. *Cell* 167(4):915–932.
   6. Nr. 13 → Koh A, De Vadder F, Kovatcheva-Datchary P, Bäckhed F (2016). From Dietary Fiber to Host Physiology: Short-Chain Fatty Acids as Key Bacterial Metabolites. *Cell* 165(6):1332–1345.
   7. Nr. 14 → Cani PD et al. (2007). Metabolic endotoxemia initiates obesity and insulin resistance. *Diabetes* 56(7):1761–1772.
   8. Nr. 15 → Quirós PM, Mottis A, Auwerx J (2016). Mitonuclear communication in homeostasis and stress. *Nat Rev Mol Cell Biol* 17(4):213–226.
   9. Nr. 17 → Nguyen TL, Vieira-Silva S, Liston A, Raes J (2015). How informative is the mouse for human gut microbiota research? *Dis Model Mech* 8(1):1–16.

   Prüfstand: Nr. 11 und 12 (inkl. Rizzatti 2017) online bestätigt (Titel, Zeitschrift, Jahr); Band/Seiten von Nr. 3–9 und Nr. 11/12 nach Fachwissen – vor Übernahme an PubMed bestätigen, unbestätigte Angaben ohne Band/Seiten übernehmen.

   Revisionsverlauf: „2026-xx-xx | Reale Referenzen 4, 7, 8, 11–15, 17 korrigiert bzw. mit Originaltitel und Fundstelle vervollständigt (OTA-REQ-20261128-001 A).“ Kein Versionssprung nötig, wenn nur die Referenzliste geändert wird; sonst v1.0 → v1.0.1.

## Wirkung

- `OTA-SCI-0085-2164-EN` (Folgestudie) hat laut Quellenprüfung ebenfalls eine fehlerhafte [R]-Angabe; bei seiner Begutachtung dieselbe Referenzliste abgleichen.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0084-2163-EN ergänzt.

## Erledigt

2026-11-30 – Ökosystem-Kreislauf (Claude), Branch `claude/OTA-REQ-20261128-001`.

## Umgesetzt

- A: [R]-Referenzen 4, 7, 8, 11–15, 17 in `OTA-SCI-0084-2163-EN` mit Originaltitel und Fundstelle ersetzt; Zusatz „(historical reference …)“ und Marker [R] beibehalten.
- Nr. 11: Stefka et al. 2014 → Wymore Brand et al. 2015 (*ILAR J* 56(2):169–178, PMC4554250); Nr. 12: Shin, Whon & Bae 2015 (*Trends Biotechnol* 33(9):496–503, PMID 26210164), Rizzatti et al. 2017 als „See also“ ergänzt.
- Titel und Zeitschrift von Nr. 11, 12, 15, 17 online bestätigt (PMC/PubMed/Nature); Band und Seiten der übrigen nach Standardzitat, unverändert gegenüber dem Vorschlag.
- Revisionsverlauf ergänzt, kein Versionssprung (nur Referenzliste geändert). Fiktive Referenzen, Manuskripttext und Temenon-Aussagen unverändert.
- Offen außerhalb dieses Requests: `OTA-SCI-0085-2164-EN` (Folgestudie) bei seiner Begutachtung abgleichen; `kueper-ecosystem/status/ota-kue-zuordnung.md` dort pflegen.
