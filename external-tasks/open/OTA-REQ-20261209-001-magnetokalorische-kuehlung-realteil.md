# OTA-REQ-20261209-001 – OTA-SCI-0121-2026-DE (Magnetokalorische Kühlung): Anwendungsstand korrigieren, später zum Brückendokument kürzen

Status: open (Punkt A umgesetzt; B wartet auf KUE-Merge, C auf Thomas)
Datum: 2026-12-09
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-09-OTA-SCI-0121-2026-DE.md`
Zuordnung: ganz nach KUE – reines Realdossier ohne KUE-Gegenstück (`KUE-SCI-0189-2026-DE` behandelt magnetische Werkstoffe, nicht Magnetokalorik). Neues KUE-Dokument gemeinsam mit OTA-SCI-0122 per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261209-001.md`.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261209-001 in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN`). Punkt C: **Claude-Status: wartet auf Thomas**.

## Anlass

- Die Anlagen brauchen kein Kältemittelgas, aber weiterhin eine umgepumpte Wärmeträgerflüssigkeit auf Wasserbasis. Das Leckage- und Nachschubproblem entfällt also nicht „vollständig“.
- Konventionelle Kühlung nutzt nicht nur fluorierte Gase. Der Vergleich im Supermarkt lief gegen Propan-Kühlmöbel (R290).
- Magnotherm/REWE: elfwöchiger Test 2025 mit einem 0,4-kW-Gerät bei 4–5 °C. Firma und Händler nennen 15 % weniger Energie als bei Propan-Kühlmöbeln; ein unabhängiger Prüfbericht ist nicht veröffentlicht. Für 2026 sind rund zehn Märkte angekündigt.
- Magnotherm verwendet beschichtetes La-Fe-Si, nicht Gadolinium.
- Die TU-Mitteilung vom 09.02.2026 betrifft Gd₅Ge₄ mit Zinn für rund 40–160 K, also Gasverflüssigung.

## Gewünschte Änderung

A. **Realteil (sofort umsetzbar):**
   1. II, Tabelle, Zeile „Kältemittel“, letzte Spalte: „Fluorierte Gase (klimaschädlich bei Leckage)“ → „Fluorierte Gase (klimaschädlich bei Leckage) oder natürliche Kältemittel wie Propan und CO₂“.
   2. II, letzter Satz → „Da kein Kältemittel komprimiert und expandiert wird, entfällt die Leckage von Kältemittelgas. Eine Wärmeträgerflüssigkeit auf Wasserbasis muss weiterhin umgepumpt werden.“
   3. III, Absatz „Kommerzialisierung“ → „**Kommerzialisierung:** Das TU-Darmstadt-Spin-off **Magnotherm** testete 2025 elf Wochen lang ein Kühlmöbel bei REWE. Firma und Händler berichten von 15 % weniger Energieverbrauch als bei Propan-Kühlmöbeln; ein unabhängiger Prüfbericht liegt nicht vor. Für 2026 ist der Einsatz in rund zehn Märkten angekündigt. Als Kühlmaterial dient beschichtetes La-Fe-Si.“
   4. III, Absatz „Zusätzliches Anwendungsfeld“ am Ende ergänzen: „Beispiel: Gd₅Ge₄ mit teilweise durch Zinn ersetztem Germanium erreicht zwischen rund 40 und 160 K eine umkehrbare Temperaturänderung von 8 statt 3,8 K (Tang et al. 2025).“
   5. V: ergänzen „Tang, X. et al. (2025). Control of Covalent Bond Enables Efficient Magnetic Cooling. *Advanced Materials*. DOI 10.1002/adma.202514295“ und „naturalrefrigerants.com (19.01.2026 und 01.04.2026); station-frankfurt.de (08.04.2026); EIT RawMaterials (09.06.2026): Magnotherm/REWE“.
   6. Version v1.2 (Frontmatter und Kopf); Revisionsverlauf: „v1.2 | <Datum> | Anwendungsstand und Wärmeträger korrigiert (OTA-REQ-20261209-001 A).“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):** I–IV ersetzen durch:
   > Manche Stoffe erwärmen sich im Magnetfeld und kühlen ab, wenn es wegfällt. Daraus lässt sich ein Kühlkreislauf ohne Kältemittelgas bauen; eine Wärmeträgerflüssigkeit ist weiterhin nötig. `[R]` Erste Geräte werden seit 2025 in Supermärkten erprobt. Bei tiefen Temperaturen kommt das Verfahren für die Verflüssigung von Wasserstoff in Frage. `[R]` Stand, Zahlen und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.

   Anmerkung des Kurators, Querverbindungen und Revisionsverlauf bleiben. Versionssprung mit Vermerk „Realteil nach DOC:KUE:… ausgelagert“.

C. **Claude-Status: wartet auf Thomas** – Anmerkung des Kurators: „relevant für jedes geschlossene technische System, in dem Leckage, Nachschub oder bewegte Fluide ein Problem darstellen“. Bewegte Fluide bleiben nötig. Vorschlag: „… in dem Leckage oder Nachschub von Kältemittel ein Problem darstellt“.

## Umsetzungsstand

- Festgestellt 2026-12-11 (Claude, Begutachtung nach ECO-ARC-0038 §3b): Punkt A ist bereits am 2026-12-09 in OTA-SCI-0121-2026-DE v1.2 umgesetzt (Commit 78f11ca, „Revisionsnachtrag v1.2“); hier nur nachgetragen.
- Punkt B offen: KUE-Dokument aus EXT-OTA-KUE-20261209-001 liegt noch nicht in `kueper.com/main`. Punkt C wartet auf Thomas.
