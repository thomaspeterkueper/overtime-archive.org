# OTA-REQ-20261101-001 – OTA-BIO-0022-2026-DE (Lilith Adar): Realgrundlage und Marker schärfen

Status: done
Datum: 2026-11-01
Quelle: Begutachtung nach ECO-ARC-0037 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-11-01-OTA-BIO-0022-2026-DE.md`
Claude-Status: entschieden – Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0)
Betrifft: [R]-Aussagen in 3.2 und 4.2, Marker in 4.2, Metadaten. Biografie, Genealogie, Miriam-Fragment und alle [F]-Setzungen bleiben unberührt.

## Befunde und Änderungsvorschlag

1. **4-AcO-DiPT (3.2) – Wikipedia als einzige Quelle ersetzen:** Für die Klasse der 4-Acetoxy-N,N-dialkyltryptamine zeigen Klein et al., „Investigation of the Structure–Activity Relationships of Psilocybin Analogues“, *ACS Pharmacol. Transl. Sci.* 4(2) (2021, online 14.12.2020): O-Acetylierung senkt die 5-HT2A-Potenz in vitro etwa 10- bis 20-fach bei gleicher Wirksamkeit, die Kopfzuck-Antwort der Maus bleibt fast unverändert – vereinbar mit Deacetylierung in vivo (Prodrug). Die Aussage im Dokument ist damit gedeckt; Vorschlag: Quelle ersetzen, Herkunftsebene `forschung`, Formulierung „vermutlich Prodrug von 4-HO-DiPT“. [R]
2. **Synästhesie-Prävalenz (4.2) „ca. 3–4 %“:** Die belastbarste Erhebung (Simner et al. 2006, *Perception* 35, 1024–1033) nennt 4,4 % über alle getesteten Formen; Einzelformen sind deutlich seltener (Graphem-Farbe 1,39 % laut Simner & Carmichael 2015, *Cognitive Neuroscience* 6, 68–76). Vorschlag: „rund 4 % über alle Formen zusammen, einzelne Formen meist unter 2 %“ mit beiden Quellen. [R], `forschung`
3. **Marker in 4.2 „[R/S] Die Verbindung zum Λ-System“:** Λ-piRNAs und ihre Wirkung auf Kalziumkanäle sind OTA-Konstrukt (Teil X führt dasselbe Profil korrekt als [S/F]). Vorschlag: auf **[S/F]** setzen; real ist nur, dass Synästhesie neurobiologisch verankert und teilweise erblich ist. – Entscheidung Thomas.
4. **Metadaten:** `knowledge.domains` enthält nur `KD:GEO-PLANET:N1`; für eine Biografie mit Pharmakologie- und Neuro-Bezug passt das nicht. Vorschlag: passende KG-Domain(s) aus dem KG-Katalog wählen (nicht lokal neu definieren).
5. **Redaktion:** doppelter Kopf-/Steckbriefblock direkt nach dem Frontmatter (Teil I erscheint zweimal); Kopftabelle sagt „Status: Kanonisch (Freigabe ausstehend)“, Frontmatter `AKTIV`; Tippfehler „das größte Leerstelle“ (KN-03), „Serotoninerge“, „einer Schwangeren Λ-Trägerin“ (3.2). Nicht direkt korrigiert, weil im Setzungstext.
6. **Kanon-Hinweis (keine Änderung vorgeschlagen):** 6.1 stützt Liliths Frequenzwaffe auf die χ-Feld-Hypothese (OTA-SCI-0023) als wirksame OTA-Physik, während OTA-LSC-0001-2048-DE dasselbe Forschungsprogramm als 2085–2096 gescheitert und falsifiziert beschreibt. Ob das gewollte Spannung (unterschiedliche Perspektiven) oder Widerspruch ist – Entscheidung Thomas, ggf. Eintrag im Widerspruchsregister.

## Wirkung

OTA-intern: Punkt 6 betrifft OTA-SCI-0023, OTA-LSC-0001-2048-DE, OTA-LSC-0006-2026-DE. Keine Wirkung auf andere Repositories.

Teilweise erledigt: 2026-12-02 (Claude, mit Thomas) – In `OTA-BIO-0022-2026-DE` v1.1:
- Punkt 1: Wikipedia-Quelle zum 4-AcO-DiPT-Derivat durch Klein et al. (2021, ACS Pharmacol. Transl. Sci. 4(2)) ersetzt, Formulierung „vermutlich Prodrug von 4-HO-DiPT“, Herkunftsebene Forschung.
- Punkt 2: Synästhesie-Prävalenz auf „rund 4 % über alle Formen, einzelne Formen meist unter 2 %“ mit Simner et al. 2006 und Simner & Carmichael 2015.
- Punkt 3: Marker der Λ-Verbindung in 4.2 von [R/S] auf [S/F] gesetzt, mit Hinweis, was daran real ist.
- Punkt 4: `knowledge.domains` von `KD:GEO-PLANET:N1` auf `KD:BIO:N1` aus dem KG-Katalog umgestellt.
- Punkt 5: Status-Kopf auf AKTIV angeglichen (ein doppelter Kopfblock war nicht mehr vorhanden); Tippfehler „das größte Leerstelle“, „Serotoninerge“, „einer Schwangeren Λ-Trägerin“ korrigiert. Offen: Kanon-Spannung χ-Feld (6.1) gegen OTA-LSC-0001-2048-DE (wartet auf Thomas).

## Erledigt

Status: done
Erledigt: 2026-12-02 (Claude, mit Thomas; Thomas-Entscheidung 02.12.2026 (OTA-Grundsatzregeln, claude-laeufe.md 2.5.0))

## Umgesetzt

- `OTA-BIO-0022-2026-DE` v1.2: Punkt 6 χ-Feld-Perspektiven – Kuratornote KN-10 in 6.1 und Zeile in 11.2 mit Verweis auf OTA-LSC-0001-2048-DE; die Differenz (χ-Feld als wirksame OTA-Physik hier, Forschungsprogramm 2085–2096 dort gescheitert) ist als gewollte In-World-Perspektivdifferenz benannt.
- Gegennote in `OTA-LSC-0001-2048-DE` v1.2 (Request OTA-REQ-20261101-002 Punkt 4).
- Statt Widerspruchsregister (existiert nicht): KG-Umschlag `.kueper/outbox/20261202-ota-to-kg-chi-feld-perspektive.json`, die Perspektivdifferenz als Relation/Vermerk zu erfassen.
