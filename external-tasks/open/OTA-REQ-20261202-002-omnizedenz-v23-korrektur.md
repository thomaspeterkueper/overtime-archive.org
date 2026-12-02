# OTA-REQ-20261202-002 – OTA-SCI-0036-2026-DE (OMNIZEDENZ v2.3): Realanker korrigieren und belegen, Modellpunkte mit Thomas klären

Status: open
Datum: 2026-12-02
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-02-OTA-SCI-0036-2026-DE.md`
Zuordnung: Entscheidung Thomas – Formelsammlung des eigenen Modells (Omnizedenz/AVI, R(a)-Feld, χ). Die Realanker haben KUE-Gegenstücke: `DOC:KUE:KUE-SCI-0191-2026-DE` (DESI/Dunkle Energie, v0.4) und `DOC:KUE:KUE-SCI-0177-2026-DE` §VI a (Tageslänge, v0.4). Kein KUE-Request.
Voraussetzung: Punkt A sofort umsetzbar (nur Realaussagen, Literatur, Metadaten). Punkte B und C: **Claude-Status: wartet auf Thomas**.
Erfasst die beiden Einträge zu OTA-SCI-0036-2026 aus `OTA-REQ-20261106-quellenpruefung.md` / `status/quellenpruefung-2026-11.md` (2 zu ungenau: DESI, Escolà-Gascón) und Punkt C4 aus OTA-REQ-20261126-001 (Verweise auf „OTA-SCI-0038-2026-DE“).

## Anlass

Abgleich am 2026-12-02 (Belege im Prüfbericht): Die als „DESI Best-Fit (März 2025)“ angegebenen Werte w₀ = −0,827 ± 0,063, w_a = −0,75 stammen aus DESI DR1 (April 2024, Pantheon+, 2,5σ); die 4,2σ gehören zu DR2 (März 2025) mit DES-SN5YR. Die ZPF-Spektraldichte ist um den Faktor 2 zu groß angegeben. Rubin LSST begann erst 2026. Das Dokument hat kein Literaturverzeichnis; die Zwillingsstudie (Escolà-Gascón 2025) ist ohne Titel und Fundstelle zitiert. Mehrere Querverweise (OTA-SCI-0037 bis -0040, OTA-FND-0008) zeigen auf Dokumente mit anderem Inhalt oder ins Leere. Modell, Vorhersagen und Bewertungen werden hier nicht geändert.

## Gewünschte Änderung

A. **Korrekturen an Realaussagen und Literatur (sofort umsetzbar):**
   1. Executive Summary, Nr. 1: „1. **Dunkle Energie ist nicht konstant** (DESI: 4.2σ Präferenz für Evolution)“ → „1. **Hinweise auf zeitlich veränderliche Dunkle Energie** (DESI DR2 2025: 2.8–4.2σ Präferenz gegenüber ΛCDM je nach Supernova-Stichprobe; nicht gesichert)“.
   2. 1.4, Block „**DESI Best-Fit (März 2025):**“ mit den drei Zeilen „- w₀ = -0.827 ± 0.063“, „- w_a = -0.75 ± 0.29“, „- 4.2σ Abweichung von ΛCDM (w = -1)“ ersetzen durch:
      „**DESI DR2 (März 2025), w₀w_aCDM, DESI-BAO + CMB + Supernovae** [R, nicht gesichert]:
      - mit DES-SN5YR: w₀ = -0.752 ± 0.057, w_a = -0.86 (+0.23/−0.20), 4.2σ
      - mit Union3: w₀ = -0.667 ± 0.088, w_a = -1.09 (+0.31/−0.27), 3.8σ
      - mit Pantheon+: w₀ = -0.838 (+0.055/−0.064), w_a = -0.62 (+0.22/−0.19), 2.8σ
      - ohne Supernovae (DESI + CMB): 3.1σ
      (w₀ = -0.827 ± 0.063, w_a = -0.75 ist das DR1-Ergebnis von 2024 mit Pantheon+, dort 2.5σ.) Stand 2026: Die Präferenz hängt von Datensatz, Priors und Analyse ab; die Lyα-Full-Shape-Analyse (Juli 2026) liegt näher an ΛCDM. Einzelheiten: `DOC:KUE:KUE-SCI-0191-2026-DE`.“
   3. VI.1, ΛCDM: „- ✗ Dunkle-Energie-Evolution (DESI 4.2σ Spannung)“ → „- (✗) Spannung mit Hinweisen auf Dunkle-Energie-Evolution (DESI DR2: 2.8–4.2σ je nach SN-Stichprobe, nicht gesichert)“.
   4. VI.1, Modifizierte Gravitation: „- ✓ Erklären Galaxienrotationskurven ohne DM“ → „- ✓ MOND/TeVeS: beschreiben Galaxienrotationskurven ohne DM; f(R) zielt vor allem auf die beschleunigte Expansion“ und nach „- ✗ CMB, BAO nicht konsistent“ einfügen: „- ✗ TeVeS durch GW170817 (gleiche Ausbreitungsgeschwindigkeit von Gravitationswellen und Licht) weitgehend ausgeschlossen“.
   5. 1.3, ZPF-Kopplung: „- ρ_ZPF(f) = ℏω³/(π²c³) (Nullpunkt-Energiedichte) [R]“ → „- ρ_ZPF(f) = ℏω³/(2π²c³) mit ω = 2πf (spektrale Nullpunkt-Energiedichte pro Einheit ω; pro Einheit f zusätzlich Faktor 2π) [R]“.
   6. 4.2: „**Zeitraum:** 2026-2035 (DESI laufend, Rubin LSST ab 2025)“ → „**Zeitraum:** 2026-2035 (DESI laufend, Rubin LSST seit Mitte 2026)“.
   7. 4.5: „**Ereignis:** GW231123 (massivstes Merger)“ → „**Ereignis:** GW231123 (massivstes bis 2025 berichtetes Schwarzloch-Merger, Gesamtmasse 190–265 M☉)“.
   8. Neuer Abschnitt vor „## IX. REVISIONSVERLAUF“: „## VIII a. REALANKER (QUELLEN)“ mit:
      - DESI Collaboration, Adame, A. G. et al. (2025): DESI 2024 VI: Cosmological Constraints from the Measurements of Baryon Acoustic Oscillations. *JCAP* 02 (2025) 021. DOI 10.1088/1475-7516/2025/02/021. arXiv:2404.03002.
      - DESI Collaboration, Abdul-Karim, M. et al. (2025): DESI DR2 Results II: Measurements of Baryon Acoustic Oscillations and Cosmological Constraints. *Phys. Rev. D* (2025), DOI 10.1103/tr6y-kpc6. arXiv:2503.14738.
      - Stand der Debatte 2026: `DOC:KUE:KUE-SCI-0191-2026-DE`; Tageslänge: `DOC:KUE:KUE-SCI-0177-2026-DE` §VI a.
      - Ryu, S. & Takayanagi, T. (2006): Holographic derivation of entanglement entropy from AdS/CFT. *Phys. Rev. Lett.* 96, 181602.
      - Escolà-Gascón, Á. (2025): Evidence of quantum-entangled higher states of consciousness. *Computational and Structural Biotechnology Journal* 30, 21–40. DOI 10.1016/j.csbj.2025.03.001.
      - Babcock, N. S., Montes-Cabrera, G., Oberhofer, K. E., Chergui, M., Celardo, G. L. & Kurian, P. (2024): Ultraviolet Superradiance from Mega-Networks of Tryptophan in Biological Architectures. *J. Phys. Chem. B* 128(17), 4035–4046. DOI 10.1021/acs.jpcb.3c07936.
      - Scognamiglio, D. et al. (2026): An ultra-high-resolution map of (dark) matter. *Nature Astronomy* 10, 573. DOI 10.1038/s41550-025-02763-9.
      - LIGO Scientific, Virgo and KAGRA Collaborations (2025): GW231123: a Binary Black Hole Merger with Total Mass 190–265 M☉. *Astrophys. J. Lett.*, DOI 10.3847/2041-8213/ae0c9c. arXiv:2507.08219.
      - Keppler (ZPF), Mikrotubuli-/Xenon-Studien: [Angaben fehlen – vom Kurator zu ergänzen].
   9. Metadaten: im `summary` „und empirische Verankerung im Protonenradius-Rätsel“ ersetzen durch „, Kopplungen an Dunkle Energie und Tageslänge sowie testbare Vorhersagen 2026–2032“ (das Protonenradius-Rätsel kommt im Text nicht vor). Bereits bei der Begutachtung am 2026-12-02 direkt korrigiert (ECO-ARC-0037 §4, Metadaten): `epistemicStatus` um „S“ ergänzt, Tabelle 8.2 „OTA-FND-0001“ → „OTA-FND-0001-2025-DE“, `review`-Block.
   Versionssprung Frontmatter `version: "v1.1"` (die Modellversion „2.3.0“ im Kopf bleibt). Revisionsvermerk in IX: „2026-xx-xx | v1.1: DESI-Werte korrigiert (DR1/DR2 getrennt, Spannweite 2.8–4.2σ), ZPF-Spektraldichte (Faktor ½), Rubin LSST, GW231123 und Modified-Gravity-Zeilen präzisiert; Realanker-Quellen ergänzt; Metadaten korrigiert (OTA-REQ-20261202-002 A).“ Modell, Vorhersagen, Bewertungen und Kuratorische Anmerkung bleiben unverändert.

B. **Claude-Status: wartet auf Thomas** – Kürzung nach ECO-ARC-0038 §3a (KUE-Gegenstücke liegen bereits in `kueper.com/main`; da es Thomas' Modelldokument ist, nur nach seiner Entscheidung):
   1. 1.4: den DESI-Block nach A2 auf „DESI DR2 (2025) bevorzugt in Kombination mit CMB und Supernovae eine zeitlich veränderliche Zustandsgleichung gegenüber ΛCDM mit 2.8–4.2σ je nach Supernova-Stichprobe; der Befund ist 2026 datensatz- und analyseabhängig und nicht gesichert [R]. Einzelheiten: `DOC:KUE:KUE-SCI-0191-2026-DE`.“ kürzen.
   2. 1.5 „Validierungsstatus“ und 4.1 „Status“: realen Teil als Grundinformation „Am 5. Juli 2024 war der Tag etwa 1.66 ms kürzer als 86 400 s, der kürzeste seit Beginn der Atomuhrmessung; 2025 und 2026 wurde dieser Wert nicht wieder erreicht [R]. Einzelheiten: `DOC:KUE:KUE-SCI-0177-2026-DE` §VI a.“ führen, die Bewertung als Reversal getrennt als [H].
   3. Nicht stärker kennzeichnen als KUE. Versionssprung v1.2, Revisionsvermerk „<Datum> | v1.2: Realanker DESI und Tageslänge auf Verweis nach DOC:KUE:KUE-SCI-0191-2026-DE und DOC:KUE:KUE-SCI-0177-2026-DE gekürzt (OTA-REQ-20261202-002 B).“

C. **Claude-Status: wartet auf Thomas** – Modell, Argumentation, Bewertungen, Querverweise:
   1. **Bewertungen „BESTÄTIGT/BEOBACHTET“ (1.5, 4.1, Executive Summary Nr. 2, X.1) und Tabelle 3.2 „LOD-Reversal Beobachtung [R] E2“:** Beobachtet ist nur, dass seit dem 5. Juli 2024 kein kürzerer Tag gemessen wurde (2025 ≈ −1.38 ms, 2026 laut IERS-Projektion ≈ −0.65 ms, Sekundärquelle). Die Deutung als Reversal ist [H]. Vorschlag: „Peak Juli 2024 (Rekord) [R]; seither keine neuen Rekorde [R]; Deutung als Beginn des Reversals [H]“, in 3.2 „[H] E3“. Hinweis: Die reale Beschleunigung seit 2020 und die diskutierte negative Schaltsekunde um 2028/29 fallen ins Prognosefenster 2028–2032 (wie OTA-REQ-20261127-001 B5).
   2. **Tabelle 3.2 „DESI Dunkle-Energie-Evolution [R] E1 F1“:** nach KUE-SCI-0191 „Hinweis, nicht Nachweis“; Vorschlag „[R, nicht gesichert] E2“.
   3. **Executive Summary Nr. 3–5 und X.2–X.4:** „Quantenbewusstsein experimentell unterstützt“ – Babcock et al. 2024 zeigen UV-Superradianz in Tryptophan-Netzwerken, ohne Bewusstseinsbezug; „Holographie-Durchbrüche“ und „JWST-DM-Kartierung zeigt Informationsgeometrie“ sind Deutungen. Vorschlag: als [H] kennzeichnen oder abschwächen („Befunde, die das Modell als Stütze deutet“).
   4. **Axion-Fenster (1.2, 4.2, 5.1):** ADMX/HAYSTAC suchen im µeV-Bereich (ADMX 2025: 4.54–5.41 µeV); 10⁻³³ eV liegt bei der Hubble-Skala (ultraleichte Felder) und ist mit Haloskopen nicht nachweisbar. „Axion-Skala“, „ADMX/HAYSTAC sollten Signale finden“ und Roadmap-Zeile „ADMX Axion | Signal bei 10⁻³³ eV“ sind so nicht testbar. Thomas entscheidet über Umbenennung (z. B. „ultraleichtes Skalarfeld“) und einen anderen Test.
   5. **1.4 und 4.2:** „dΛ_eff/dt ≈ −1.33 × 10⁻¹⁸ s⁻¹ … entspricht der beobachteten DESI/DES Rate“ – Einheit passt nicht zu Λ [m⁻²], DESI misst keine Rate dΛ/dt; Entsprechung unbelegt. „Δw ≥ 0.15 bis 2030“ ist bei den DR2-Zentralwerten (w₀ + 1 ≈ 0.16–0.33) schon erfüllt, also kein trennscharfer Test. Außerdem kreuzen die CPL-Bestfits in die Phantomzone (vgl. KUE-REQ-20261110-001 zu KUE-SCI-0001).
   6. **Zwillings-Verschränkung (2.2, 4.4, 5.1):** Die Escolà-Gascón-Studie misst keine Verschränkung zwischen Zwillingen und keine Distanzabhängigkeit; sie berichtet eine Überschreitung von 2√2 (Tsirelson-Schranke), ist Einzelautor-Studie und nicht repliziert. Thomas entscheidet, ob sie als „Datenbasis“ bleibt; Vorschlag: „Datenbasis: neu zu erheben (Escolà-Gascón 2025 als Anregung, ohne Distanzvariable)“. Ein reiner Sachhinweis wäre z. B. in 2.2 hinter „**Testbar mit Escolà-Gascón Zwillingsdaten (2025)**“: „– Hinweis: Die Studie (106 Paare) variiert einen verschränkten Qubit-Schaltkreis als Reizkonfiguration; eine Distanzvariable zwischen Zwillingen enthält sie nicht.“ (bei der Begutachtung aus A herausgenommen, weil er die Testbarkeitsaussage des Modells berührt).
   7. **Markerschema III.1:** [T] = „To Be Tested“ kollidiert mit [T] = Theorie im Ökosystem (ECO-ARC-0036) und mit `epistemicStatus`/`summary`. Vorschlag: im Dokument anderes Kürzel für Prognosen (z. B. [P]) oder Hinweis auf die abweichende Bedeutung; `summary` „Theoretisches Framework [T]“ entsprechend. Ebenso: `summary` nennt „Frequenzvektor-Theorie“ und „χ (Kopplungsstärke 0–1)“, die im Text so nicht vorkommen.
   8. **Querverweise (I, 1.1–1.3, 2.2, IV, VIII; zugleich OTA-REQ-20261126-001 C4):** OTA-SCI-0037-2026-DE ist ein Dokument zur STAR-Λ-Antiλ-Spinkorrelation; OTA-SCI-0038 gibt es nur als -EN (LQG, ohne Bewusstseinsbezug); OTA-SCI-0039/-0040 existieren nicht; OTA-FND-0008-2025-DE ist „Solares Finanzsystem“, nicht „Omnizedenz: Epistemologie“; OTA-FND-0028-2026-DE (relatedDocuments) ist geplant. Umlenken, streichen oder Signaturen neu vergeben. Status-Angaben abgleichen: OTA-OBS-0005 führt 0036 als „Geplant“.
   9. **Glossar:** „S_ent … [R]“ für Gehirne und „f_bio … Glutamat-Resonanzen [R+H]“ (1.3) – für Glutamat-Resonanzen wurde kein realer Beleg gefunden; Vorschlag [H].
   10. **Folge von A5:** Der Faktor ½ in ρ_ZPF ändert g_ZPF; ob β_ZPF angepasst wird, entscheidet Thomas.
   11. **Verhältnis zu KUE-SCI-0001 und omnizedenz.org:** kueper.com führt „AVI – Axiomatisches Vakuum-Integral“ (KUE-SCI-0001 v1.4.1) ohne R(a), χ und LOD-Mechanismus; omnizedenz.org ist nach ECO-ARC-0010 Source of Truth für den philosophischen Begriff „Omnizedenz“. Thomas entscheidet, wie „Omnizedenz v2.3 (AVI-Modell)“ zu beiden steht (Querverweis, Abgrenzung, langfristiger Ort nach ECO-ARC-0038 offene Punkte).

## Wirkung

- `kueper.com`: kein Request; KUE-SCI-0191 und KUE-SCI-0177 sind aktuell genug. Bezug zu KUE-REQ-20261110-001 (KUE-SCI-0001, DESI DR2) – nur bei C5/C11.
- `overtime-archive.org`: OTA-REQ-20261126-001 C4 wird hier mit C8 aufgenommen; OTA-REQ-20261127-001 B5 und OTA-REQ-20261127-003 (Abgleich mit Punkt B) sind abgeglichen – kein weiterer Bedarf. `OTA-OBS-0005-2026-DE` (Status „Geplant“ für 0036) bei dessen Begutachtung angleichen.
- `omnizedenz.org`: nur Hinweis (C11), keine Änderung ohne Entscheidung von Thomas.
- `status/ota-kue-zuordnung.md` (kueper-ecosystem): Zeile OTA-SCI-0036-2026 aktualisiert.
