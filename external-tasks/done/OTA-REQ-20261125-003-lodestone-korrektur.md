# OTA-REQ-20261125-003 – OTA-SCI-0119-2026-DE (Lodestone: Magnetit-Eisenstein): Quellen und Realteil korrigieren, danach Realteil auf Verweis nach KUE kürzen

Status: done
Datum: 2026-11-25
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-25-OTA-SCI-0119-2026-DE.md`
Zuordnung: Teile nach KUE – I, II, III, 4.1–4.2, 6.1–6.2 und 7.1–7.2 sind werkneutraler Realteil. Werkbezug: 4.3 (letzter Absatz, Halsband/Mittelhirn), 6.3 (Satz zum „Hör-Stein“, [T→F]), V („Die drei Sauerland-Magnetit-Träger“) vollständig, 7.3 („[R-Anker für F]“), in VIII die Zeilen zu Kette, Sediment und Sauerland, außerdem der Dreier-Cluster in der Vorbemerkung. Neues KUE-Dokument „Lodestone“ per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261125-002.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261125-002 in `kueper.com/main` gemergt ist (Signatur dort vergeben: `KUE-SCI-0226-2026-DE`, im Folgenden `KUE-SCI-NNNN`). Punkt C wartet auf Thomas.
Claude-Status: entschieden – Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0)
Erfasst den Eintrag zu OTA-SCI-0119 aus `OTA-REQ-20261106-quellenpruefung.md` (fehlerhaft, nicht auffindbar, zu ungenau).

## Anlass

Abgleich am 2026-11-25 (Belege im Prüfbericht): Wasilewski-Angaben vermischt, Vredefort-Quelle falsch zugeordnet, Banfield-Zitat entgegen Revisionsvermerk v1.2 noch in der Liste, chinesische Kompassgeschichte ungenau, Sauerland-Aussage zu Magnetit überzogen (Erze dort überwiegend Roteisenstein/Hämatit), thermische Stabilität nicht erwähnt (NRM bei etwa 300 °C weitgehend verloren, Umwandlung γ→α-Fe₂O₃). Neu: Raketen-Blitzversuch 2015 erzeugte lodestone-artige Magnetisierung (MRS Bulletin).

## Gewünschte Änderung

A. **Korrekturen im Realteil (sofort umsetzbar):**
   1. 1.2, Zeile unter der Tabelle: „(Wasilewski 1999; Wasilewski & Kletetschka 1977, 1979)“ → „(Wasilewski & Kletetschka 1999; Wasilewski 1977, 1979)“.
   2. QUELLEN: „Wasilewski, P.J. (1977). Lodestone: Nature's own permanent magnet. *NASA Technical Report*, NASA TM X-73635.“ ersetzen durch „Wasilewski, P. (1976). Lodestone: Nature's own permanent magnet. NASA-TM-X-71145 (X-691-76-110), NASA Goddard Space Flight Center. https://ntrs.nasa.gov/citations/19760021632“. Ergänzen: „Wasilewski, P. (1977). Magnetic and microstructural properties of some lodestones. *Physics of the Earth and Planetary Interiors*, 15(4). DOI 10.1016/0031-9201(77)90097-8.“ und „Wasilewski, P.J. (1979). Lodestone – explanation for magnetic properties and characterization of the source of magnetic hardening. https://ntrs.nasa.gov/citations/19790054423“. Beim GRL-Eintrag 1999 die DOI 10.1029/1999GL900496 ergänzen.
   3. QUELLEN: „Kletetschka, G. et al. (2013). Lightning-induced remanent magnetization — the Vredefort impact structure …“ ersetzen durch „Carporzen, L., Weiss, B.P., Gilder, S.A., Pommier, A. & Hart, R.J. (2012). Lightning remagnetization of the Vredefort impact crater: No evidence for impact-generated magnetic fields. *Journal of Geophysical Research: Planets*, 117(E1). DOI 10.1029/2011JE003919.“ Gleiche Korrektur an jeder Fließtextnennung „Kletetschka et al. 2013“.
   4. QUELLEN: Banfield et al. (1994) streichen und durch „Biogenes Magnetit: siehe OTA-SCI-0060-2026-DE“ ersetzen (wie im Revisionsvermerk v1.2 beschlossen, aber nicht ausgeführt).
   5. QUELLEN, Pockels: Zusatz „Fundstelle (Zeitschrift, Band) noch nicht ermittelt“ anfügen; Eintrag nicht streichen.
   6. QUELLEN ergänzen: „Ramirez, A. (2015). Zapping stones. *MRS Bulletin*, 40(5), 455–456. DOI 10.1557/mrs.2015.111 (Bericht über erzeugte Lodestone-Magnetisierung im Raketen-Blitzversuch).“ und „CIGRE Working Group C4.407 (2013). Lightning Parameters for Engineering Applications. Technical Brochure 549.“
   7. 3.2: „ein Prozess, der als Isotherme Remanente Magnetisierung bekannt ist“ → „eine IRM-artige, durch Blitz erzeugte Remanenz (lightning-induced remanent magnetization, LRM)“. „Typischer Blitzstrom: 30.000–300.000 Ampere“ → „Scheitelstrom: Median etwa 30.000 A (negativer Erstblitz), Werte über 200.000 A sind selten (CIGRE TB 549)“. Nächste Zeile „Magnetfeld in 1 m Entfernung: ~6–60 mT“ → „Magnetfeld in 1 m Entfernung (B = μ₀I/2πr): ~6 mT beim Medianstrom, bis ~40–60 mT bei seltenen Extremblitzen; in cm-Nähe zum Blitzkanal entsprechend mehr“. Die Folgezeile zur Sättigung bleibt.
   8. 4.2, Tabelle: Zeile „Stabilität bei Raumtemperatur | Hoch (Jahrtausende) | `[R]`“ → „Stabilität bei Raumtemperatur | hoch (Zeitskala nicht gemessen) | `[T]`“; neue Zeile „Thermische Stabilität | NRM bei etwa 300 °C weitgehend verloren (Umwandlung γ-Fe₂O₃ → α-Fe₂O₃), deutlich unter der Curie-Temperatur | `[R]` – Wasilewski 1979“.
   9. 6.2: „Cedar City (Utah, USA), Kiruna (Schweden)“ → „Cedar City (Utah, USA) und Kiruna (Schweden) als Magnetit-Lagerstätten; Lodestone-Funde dort nicht belegt `[OFFEN]`“.
   10. 6.3: „Magnetit-haltige Formationen sind in dieser Region geologisch nachgewiesen. `[R]`“ → „Die devonischen Erze sind überwiegend Roteisenstein (Hämatit); Magnetit tritt in Lahn-Dill-Erzen nur untergeordnet auf (Schmitt et al. 2024, *Mineralium Deposita* 59(8), 1777–1801, DOI 10.1007/s00126-023-01218-3). `[R]`“ – Quelle in die Liste aufnehmen. Der folgende Satz zum „Hör-Stein“ ([T→F]) bleibt unverändert.
   11. 7.1: „**China (~3. Jh. v. Chr.):** Erste Kompassvorläufer (南針, *nán zhēn*) aus Lodestone-Löffel auf Bronzeplatte“ → „**China (Han-Zeit, spätestens 1. Jh. n. Chr.):** Der „Südweiser“ (司南, *sīnán*) – ein Löffel auf Bronzeplatte, im *Lunheng* (um 70–80 n. Chr.) beschrieben; ob er magnetisch war, ist umstritten“. Zeile „**Indus-Zivilisation (~2500 v. Chr.):** …“ streichen (nicht belegt).
   12. 7.2: „Lodestone-Nadel auf Wasser oder Kork“ → „mit Lodestone magnetisierte Eisennadel auf Wasser oder Kork“; ergänzen: „China: Nadelkompass bei Shen Kuo (1088), Seefahrt bei Zhu Yu (1111–1117); Europa: Alexander Neckam (um 1190), Petrus Peregrinus, *Epistola de magnete* (1269)“.
   13. 4.3, Satz „EEG-Experimente zeigen, dass das menschliche Gehirn auf µT-Modulationen reagieren kann `[R]`“ → „EEG-Experimente zeigen bei einem Teil der Versuchspersonen Reaktionen auf Rotationen eines erdstarken Magnetfelds (Wang et al. 2019; unabhängige Replikation steht aus) `[R]`; Einordnung: `DOC:KUE:KUE-SCI-0170-2026-DE`“. Rest von 4.3 unverändert.
   Versionssprung v1.4, Revisionsvermerk: „2026-xx-xx | v1.4: Quellen (Wasilewski 1976/1977/1979, Carporzen 2012) und Realteil korrigiert, Banfield nach OTA-SCI-0060 verwiesen, Thermik, Sauerland-Erze und Kompassgeschichte präzisiert (OTA-REQ-20261125-003 A).“

B. **Mit KUE-Dokument (ECO-ARC-0038 §3a):** Abschnittsüberschriften I–VIII bleiben (Querverweise aus OTA-TEC-0123/0124). Ersetzen:
   - I und II durch: „Lodestone ist natürlich stark remanent magnetisierter Magnetit (Fe₃O₄); seine Koerzitivfeldstärke von etwa 10–30 mT beruht auf Verwachsungen mit Maghemit. `[R]` Einzelheiten und Quellen: `DOC:KUE:KUE-SCI-NNNN`.“
   - III durch: „Als Ursache der starken Magnetisierung gilt das Magnetfeld von Blitzströmen nahe der Oberfläche; das Erdfeld allein reicht dafür nicht aus. `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“
   - 4.1–4.2 durch: „Kennwerte nach Wasilewski & Kletetschka (1999): Hc 10–30 mT, SIRM 8–18 Am²/kg; die natürliche Remanenz ist thermisch empfindlich und bei etwa 300 °C weitgehend verloren. `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“ 4.3 bleibt.
   - 6.1–6.2 durch: „Lodestone kommt lokal und oberflächennah vor, etwa in Magnet Cove (Arkansas, USA). `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“ 6.3 bleibt.
   - 7.1–7.2 durch: „Lodestone ist seit der Antike bekannt; Nadelkompasse sind in China ab dem 11. Jahrhundert, in Europa um 1190 und 1269 belegt. `[R]` → `DOC:KUE:KUE-SCI-NNNN`.“ 7.3 bleibt.
   - VORBEMERKUNG: „ausschließlich realwissenschaftlich“ (bzw. gleichbedeutende Formulierung) ersetzen durch „Der realwissenschaftliche Teil liegt in `DOC:KUE:KUE-SCI-NNNN`; dieses Dokument hält Kurzfassung und Werkbezüge.“
   - QUELLEN auf „Realgrundlage: `DOC:KUE:KUE-SCI-NNNN`“ plus Wasilewski & Kletetschka 1999 kürzen. V und VIII bleiben wörtlich.
   - Versionssprung v1.5, Revisionsvermerk „<Datum>: Realteil nach DOC:KUE:KUE-SCI-NNNN ausgelagert (OTA-REQ-20261125-003 B).“ Nicht stärker kennzeichnen als KUE.

C. **Claude-Status: wartet auf Thomas** – V („Die drei Sauerland-Magnetit-Träger“, `[R/T/F]`) setzt Lodestone als einen der Sauerland-Träger. Nach Schmitt et al. 2024 ist Magnetit in den Sauerland-Erzen nur untergeordnet, natürliche Lodestones aus dem Sauerland sind nicht belegt. Vorschlag: in V den Lodestone-Träger ausdrücklich als `[F]` (Setzung) oder als „importiert“ kennzeichnen. Entscheidung über die Weltlogik bei Thomas.

## Wirkung

- `kueper.com`: EXT-OTA-KUE-20261125-002 (neues KUE-Dokument Lodestone).
- `OTA-TEC-0123-2026-DE` (Hör-Stein), `OTA-TEC-0124-2026-DE`, `OTA-TEC-0035-2026-DE` nutzen die Kennwerte; bei ihrer nächsten Begutachtung den KUE-Anker mitprüfen.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0119 ergänzt.

## Umgesetzt

2026-11-30, Claude (Ökosystem-Kreislauf), auf Anstoß von `EXT-KUE-OTA-20261127-002`:

- **Punkt A** vollständig: OTA-SCI-0119 v1.4 (Quellen Wasilewski 1976/1977/1979/1999 mit DOI, Carporzen et al. 2012 statt „Kletetschka 2013“, Banfield verwiesen, Pockels-Fundstelle offen, Ramirez 2015 und CIGRE TB 549 ergänzt, Blitzstrom und Feld, Thermik, Fundorte, Sauerland-Erze nach Schmitt et al. 2024, Kompassgeschichte, EEG-Satz).
- **Punkt B** vollständig mit `KUE-SCI-0226-2026-DE`: OTA-SCI-0119 v1.5, Abschnitte I–III, 4.1–4.2, 6.1–6.2 und 7.1–7.2 auf die Kurzfassungen gekürzt, Vorbemerkung und Quellen angepasst; Überschriften I–VIII bleiben. Abweichung: Quellen behalten neben Wasilewski & Kletetschka 1999 auch Schmitt et al. 2024, weil 6.3 (bleibt) daraus zitiert. In VIII ist die REM-Zeile von `[R]` auf `[OFFEN]` gesetzt, weil KUE-SCI-0226 den REM-Bereich der Lodestones bis zur Volltextprüfung nicht übernimmt (Hinweis aus EXT-KUE-OTA-20261127-002: nicht stärker kennzeichnen als KUE); V und VIII sonst wörtlich.
- **Punkt C** offen, wartet auf Thomas.

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

- C: In V den Lodestone-Träger (Hör-Stein) als Setzung `[F]` gekennzeichnet und eine Kuratornote zum realen Stand ergänzt (Schmitt et al. 2024: Sauerland-Erze überwiegend Hämatit, natürliche Lodestones dort nicht belegt); Setzung wörtlich erhalten. OTA-SCI-0119-2026-DE v1.6, Revisionsverlauf ergänzt.
