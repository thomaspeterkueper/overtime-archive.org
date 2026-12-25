# OTA-REQ-20261221-001 – OTA-TEC-0004-2087-DE (GD-9 Seeker): Evidenznotiz zum Stand der Quanten-Gravimetrie, Antrieb als Setzung kennzeichnen

Status: done
Erledigt: 2026-12-25
Datum: 2026-12-21
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-21-OTA-TEC-0004-2087-DE.md`
Zuordnung: bleibt OTA – fiktive Gerätespezifikation; der Realanker (Atom-Interferometrie) ist dienend, ein KUE-Gegenstück gibt es nicht.
Voraussetzung: Punkte A und B sofort umsetzbar (neue Notiz am Dokumentende; B nach Thomas' Regel „Physik und Setzung“ vom 02.12.2026, weil eine Korrektur des Antriebs die Bauform ändern würde). Kein Eingriff in KN-01 bis KN-05, Feldbericht oder AVI-Abschnitt.

## Anlass

- KN-01 nennt die Miniaturisierung auf Drohnengröße „spekulativ, aber plausibel“. Das trifft den Stand 2026 weiterhin; es fehlt aber eine Einordnung der Spezifikation „10⁻⁹ g“. Reale luftgestützte Atom-Gravimetrie (Flugzeug) erreicht rund 1 mGal, also etwa 10⁻⁶ g; auf Drohnen ist bisher nur eine Kaltatomquelle geflogen, eine Schweremessung noch nicht.
- §II nennt „6x Kaltgas-Düsen + 2x Ionentriebwerk“ und 72 h Autonomie für ein Gerät von 32,8 kg Masse. Ionentriebwerke liefern Schub im Millinewton-Bereich und arbeiten im Vakuum, nicht bei rund 6 mbar; Kaltgas trägt ein schwebendes Gerät nur kurz. Reale Flüge in der Marsatmosphäre gab es bisher nur mit Rotoren (Ingenuity).

## Gewünschte Änderung

A. Vor „## Revisionsvermerk“ einfügen:

   > **ARCHIVISCHE EVIDENZNOTIZ (2026)**
   >
   > Stand 2026 \[R\]: Atom-interferometrische Schweremessung aus dem Flugzeug erreicht Fehler von rund 0,6–1,3 mGal (etwa 10⁻⁶ g; Bidel et al., Kampagne 2019). Auf einer Drohne flog bisher nur eine Kaltatomquelle unter 10 kg, ohne Schweremessung (Aquark Technologies, 2023); erste Drohnenmessungen mit Quanten-Gravimetern sind angekündigt (Atomionics und DTU Space, Dezember 2026). Die Auflösung der GD-9 von 10⁻⁹ g liegt rund drei Größenordnungen darüber und ist Weltbau \[F\]. Siehe auch KN-05.

B. Hinter die Tabelle in §II (vor „**2.1 Formfaktor**“) einfügen:

   > *\[F\] Antrieb und Autonomie sind Setzung. Real liefern Ionentriebwerke nur Schub im Millinewton-Bereich und arbeiten im Vakuum; Kaltgas trägt ein schwebendes Gerät nur kurz. Bisher ist in der Marsatmosphäre nur mit Rotoren geflogen worden (Ingenuity, 72 Flüge, gut 128 Minuten Flugzeit, 2021–2024) \[R\].*

Version v1.2; Revisionsvermerk: „v1.2 (<Datum>): Evidenznotiz zum Stand der Quanten-Gravimetrie und \[F\]-Hinweis zum Antrieb ergänzt; Spezifikation, Kuratornotizen, AVI-Abschnitt und Feldbericht unverändert (OTA-REQ-20261221-001).“

## Quellen

- Bidel, Y. et al. (2022): Airborne absolute gravimetry with a quantum sensor, comparison with classical technologies. arXiv:2210.07865 (Flugzeug ATR-42, Flüge April/Mai 2019; Fehler 0,6–1,3 mGal). Zugriff 2026-12-21.
- The Quantum Insider (25.10.2023): Aquark Technologies demonstrates airborne cold atom system on a small drone. https://thequantuminsider.com/2023/10/25/aquark-technologies-demonstrates-airborne-cold-atom-system-on-a-small-drone/
- The Quantum Insider (15.12.2026): Atomionics and DTU Space sign MoU to advance drone-based quantum gravimetry. https://thequantuminsider.com/2026/12/15/atomionics-and-dtu-space-sign-mou-to-advance-drone-based-quantum-gravimetry/
- NASA Science (Stand 10.11.2024): Ingenuity Mars Helicopter by the Numbers. https://science.nasa.gov/resource/ingenuity-mars-helicopter-by-the-numbers/

## Wirkung

Nur OTA-intern. OTA-TEC-0015 und OTA-NAR-0001 verweisen auf die GD-9, stützen sich aber nicht auf Antrieb oder Auflösung.

## Umsetzung

- 2026-12-25 (Claude, Begutachtung nach ECO-ARC-0038 §3b): Punkte A und B umgesetzt in OTA-TEC-0004-2087-DE v1.2 (Frontmatter und Kopfzeile), Wortlaut wie vorgeschlagen; KN-01 bis KN-05, Feldbericht und AVI-Abschnitt unverändert. `npm run verify` grün.
