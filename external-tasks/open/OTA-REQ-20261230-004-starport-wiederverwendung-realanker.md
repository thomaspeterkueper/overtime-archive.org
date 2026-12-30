# OTA-REQ-20261230-004 – OTA-TEC-0083-2026-DE (Starport-Launcher): Wiederverwendungs-Realanker aktualisieren

Status: open
Datum: 2026-12-30
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-30-OTA-TEC-0083-2026-DE.md`
Zuordnung: bleibt OTA – NOXIA-Fahrzeugdossier; Orbitalbezug und SSTO-Schließbedingung sind kurze, dienende Prüfgrenzen (Tsiolkovsky/Hydrolox in `DOC:KUE:KUE-SCI-0173/0179-2026-DE`, wie bei OTA-SCI-0029).
Voraussetzung: sofort umsetzbar – betrifft nur den realen Vergleichssatz in §5 (Turnaround) und eine [R]-Ergänzung; Turnaround-Setzung 24–72 h [F/H], Nutzlasten und SSTO/TSTO-Status bleiben. Keine Thomas-Punkte.

## Anlass

- §5 nennt als schnellsten dokumentierten Falcon-9-Wiederflug „rund 13,5 Tage“. Seit März 2025 liegt der Rekord bei rund neun Tagen (B1088: SPHEREx/PUNCH am 11./12.03.2025, NROL-57 am 21.03.2025); die 13,5 Tage waren der vorherige Wert.
- Neu seit v1.1: Am 14.11.2026 wurde erstmals eine Starship-Oberstufe nach einem Orbitalflug vom Startturm gefangen (Flug 15, rund 14 Erdumläufe); der Booster brach den Fang ab und ging verloren. Eine vollständige Wiederverwendung beider Stufen ist damit noch nicht demonstriert.
- Nachgerechnet und stimmig: 7,67 km/s bei 400 km, Massenverhältnis ≈ 9 (Hydrolox) bzw. ≈ 16 (Methalox) bei 9,5 km/s, 6–11 % Nicht-Treibstoff-Anteil, 465 m/s Äquator-Rotationsvorteil.

## Gewünschte Änderung

A. §5, Absatz „Reale Vergleichssysteme …“: „Selbst sehr häufig wiederverwendete Falcon-9-Erststufen erreichten dokumentiert einen Wiederflug in rund 13,5 Tagen;“ ersetzen durch:
   > Die schnellste dokumentierte Wiederverwendung einer Falcon-9-Erststufe lag bei rund neun Tagen (März 2025);
   Rest des Satzes unverändert.

B. Nach dem Absatz einen Satz anfügen:
   > Bei Starship wurde am 14.11.2026 erstmals die Oberstufe nach einem Orbitalflug vom Startturm gefangen; der Booster ging auf diesem Flug verloren. Eine vollständige, schnelle Wiederverwendung beider Stufen ist damit noch nicht demonstriert. `[R]`

C. Version v1.2; Versionshistorie: „v1.2 (2026-xx-xx): Falcon-9-Wiederflugrekord und Starship-Fang 2026 als Realanker aktualisiert (OTA-REQ-20261230-004); kanonische Werte unverändert.“

## Quellen

- UPI via Yahoo News (21.03.2025): SpaceX sets rocket re-use record with a nine-day turnaround: https://www.yahoo.com/news/spacex-sets-rocket-record-friday-125613104.html
- BGR (14.03.2026): How quickly can SpaceX's Falcon 9 rocket be ready to relaunch? https://bgr.com/2120409/how-fast-spacex-rocket-ready-for-relaunch
- Nature World News (17.11.2026), Al Jazeera (15.11.2026) zu Starship Flug 15: https://www.natureworldnews.com/articles/73881/20261117/half-double-catch-worked-starship-flight-15-brings-ship-home-from-orbit-for-the-first-time.htm · https://www.aljazeera.com/news/2026/11/15/spacexs-starship-captured-by-launchpad-arms-in-dramatic-first

## Wirkung

Keine neue KUE-Aufgabe; Raumfahrt-Realstand allgemein in `DOC:KUE:KUE-SCI-0242-2026-DE`.
