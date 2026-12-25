# OTA-REQ-20261218-003 – OTA-TEC-0003-2087-DE (Surveyor-9 „Spider“): Evidenznotiz zur Tiefentemperatur, Marker der Curatorial Note

Status: open (Punkt A umgesetzt, Punkt B wartet auf Thomas)
Datum: 2026-12-18
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-18-OTA-TEC-0003-2087-DE.md`
Zuordnung: bleibt OTA – fiktive Gerätespezifikation mit Feldnotiz 2087; kein eigener Realteil.
Voraussetzung: Punkt A sofort umsetzbar (neue Notiz am Dokumentende, kein Eingriff in Text oder Werte). Punkt B: **Claude-Status: wartet auf Thomas** (Kennzeichnung einer kuratorischen Notiz).

## Anlass

- Die Feldnotiz nennt −18 °C Umgebung in 802 m Tiefe. OTA-SCI-0004-2087-DE (v1.1, dieselbe Kammer) hält bereits fest, dass das real kein Tiefenwert ist; hier fehlt der Hinweis. Überschlag: Jahresmittel der Oberfläche am InSight-Landeplatz 221,6 K (Spohn et al. 2024), dazu 19 mW/m² mittlerer Wärmefluss bei 2 W/(m·K) (Parro et al. 2017), also rund 9,5 K/km; das ergibt in 802 m etwa 229 K, rund −44 °C.
- Die „CURATORIAL NOTE [R]“ beschreibt ein Binnenereignis von 2087. Nach ECO-ARC-0036 §3 ist das Setzung [F]. In OTA-SCI-0004-2087-DE wurde derselbe Marker am 2026-11-22 von [R] auf [F] geändert (EXT-KG-OTA-20261120-002).

## Gewünschte Änderung

A. **Sofort umsetzbar:** Vor „## Revisionsvermerk“ einfügen:

   > **ARCHIVISCHE EVIDENZNOTIZ (2026)**
   >
   > Die −18 °C in 802 m Tiefe sind Weltbau [F]. Mit realen Mars-Werten (Oberflächenmittel am InSight-Landeplatz rund −52 °C, Wärmefluss rund 19 mW/m² [R]) ergibt ein eigener Überschlag [I] dort etwa −44 °C, je nach Standort. Siehe auch die Evidenznotiz in OTA-SCI-0004-2087-DE.

   Version v1.2; Revisionsvermerk: „v1.2 (<Datum>): Evidenznotiz zur Tiefentemperatur ergänzt; Spezifikation und Feldnotiz unverändert (OTA-REQ-20261218-003 A).“

B. **Claude-Status: wartet auf Thomas** – „CURATORIAL NOTE [R]“ → „CURATORIAL NOTE [F]“, wie in OTA-SCI-0004-2087-DE. Derselbe Marker steht auch in OTA-TEC-0015-2082-DE.

- Ergänzung 2026-12-21 (Begutachtung OTA-TEC-0015-2082-DE): Punkt B gilt gleichlautend für die „CURATORIAL NOTE \[R\]“ in OTA-TEC-0015-2082-DE (Binnenereignis nach der Flucht 2087, also Setzung). Bei der Entscheidung beide Dokumente zusammen umsetzen (OTA-TEC-0015: Version v1.5 bzw. die dann nächste).

## Quellen

- Spohn, T. et al. (2024): Mars Soil Temperature and Thermal Properties From InSight HP3 Data. *Geophys. Res. Lett.* 51, e2024GL108600, DOI 10.1029/2024GL108600.
- Parro, L. M. et al. (2017): Present-day heat flow model of Mars. *Sci. Rep.* 7, 45629, DOI 10.1038/srep45629.

## Wirkung

Nur OTA-intern.

## Umsetzung

- 2026-12-25 (Claude, Begutachtung nach ECO-ARC-0038 §3b): **Punkt A umgesetzt** in OTA-TEC-0003-2087-DE v1.2, Wortlaut wie vorgeschlagen; Spezifikation, Feldnotiz und CURATORIAL NOTE unverändert. Offen bleibt B (**Claude-Status: wartet auf Thomas**, gilt auch für OTA-TEC-0015-2082-DE).
