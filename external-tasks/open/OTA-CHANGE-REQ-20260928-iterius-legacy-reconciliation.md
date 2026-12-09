# OTA-CHANGE-REQ-20260928 — Iterius Legacy Reconciliation

Status: open
Created: 2026-09-28
Trigger: OTA-META-0005, 0007, 0008, 0009
Priority: high

## Reason

The Iterius Prime spatial audit found contradictions between older OTA documents and the current Generation Mars Band 1 manuscript / consolidated OTA chronology. Legacy documents may remain historical sources, but obsolete assertions must not continue to propagate as current canon.

## Rule

For each affected assertion:
- CORRECT when current canon directly contradicts it.
- DOWNGRADE when it is now provisional/open.
- QUARANTINE when spatial information remains useful but chronology is obsolete.
- KEEP when the current primary source confirms it.
- Preserve historical versions where useful, but mark superseded/deprecated explicitly.

## OTA-ORG-0002-2091-DE

CORRECT / DEPRECATE:
- 2091 population 30,000 conflicts with current manuscript value about 5,000.
- fixed Valles Marineris location -> downgrade to open/conflicted; Iterius location is not finally canonized.
- old chain "lava tubes discovered 2069, systematically settled 2072" -> do not propagate. Current manuscript supports lava-tube use and states discovery of natural cavities in 2072, but not the old 2069/2072 chain.
- 70/20/10 geothermal/solar/nuclear mix -> not current canon.
- three active landing pads -> insufficiently supported.
- blanket maglev network -> insufficiently supported.
- Medical Center in a dome -> insufficiently supported.
- blanket 60 Hz station/ventilation statement -> re-audit against current manuscript markers.

KEEP / RE-EVALUATE:
- strong underground structure;
- lava-tube/basalt integration;
- deep special/research areas;
- individual spatial claims only where independently confirmed.

## OTA-BIO-0009 — Dr. Tayo Dela Cruz

REVIEW:
- old "psychiatrist / Sektor-7-Tief observatory" role against current manuscript.
- current manuscript: physician; 2091 workplace Mars Council – Medical Division, Omega-7.
- historical Sektor-7-Tief/observatory link may remain only if biographically and temporally consistent; do not equate it with the 2091 workplace without evidence.

## OTA-BIO-0010 — Keiko Nakamura

KEEP:
- B-12 is supported by current manuscript.

OPTIONAL UPDATE / REFERENCE:
- B-12 approx. 420 m below surface;
- communications-history database in basement;
- B-12 to C-7/Level 14 approx. 15 min walking through connecting tunnels.
Prefer referencing Spatial Graph if these details are not biographically necessary.

## OTA-RED-0017 and related older Great Silence versions

QUARANTINE:
- older June 2087 / 72-hour chronology conflicts with current Great Silence canon.
- spatial statements about Sektor-7-Tief, observatory, relays and later Omega-7 reclassification may remain usable.
- obsolete dates/duration must not propagate.

## OTA-TEC-0025 and dependent arrival/transport documents

REVIEW:
- references to OTA-ORG-0002 must not inherit its obsolete population, geography or infrastructure.
- Iterius Prime Alpha / Landing Pad 3 can remain as technical arrival anchors where independently supported.
- do not inherit extra pads or transport systems solely from ORG-0002.

## Source priority

1. current Generation Mars Band 1 manuscript;
2. consolidated current OTA-HIS/META documents;
3. older BIO/RED/TEC/ORG dossiers as legacy sources.

An older document labelled canonical does not automatically override a newer primary source.

## Acceptance criteria

1. all affected legacy documents identified;
2. each contradictory assertion gets an explicit correction, downgrade or superseded marker;
3. 30,000 cannot overwrite the current 5,000 population anchor;
4. Valles Marineris cannot propagate as fixed location while site remains open;
5. obsolete Great Silence dates cannot enter new documents/KG projections;
6. still-useful spatial legacy assertions are preserved;
7. every material change records reason and source.

## Standing process

Whenever a future audit discovers a material inconsistency in an older document, create a concrete change request for that legacy document in addition to documenting the new target state.


## Zwischenstand 2026-12-09

ORG-0002 v1.3 (761949e4), BIO-0009 v1.1 (fdba1037), RED-0017 v1.4 (c4706e4c), TEC-0025-2091 v1.1 (839b1815): Altwerte quarantänisiert bzw. Gültigkeitshinweise ergänzt. BIO-0010 bereits ARCHIVIERT; aktiver Nachfolger BIO-0037-2092 setzt Iteratio Prime Alpha, Sektor B, SYELP 2092 und anderen Vater; B-12/2091-Audit darf nicht ungeprüft auf diese jüngere Biografie übertragen werden. TEC-0025-2050 enthält lediglich einen ORG-0002-Verweis und eigenständige 72-h-Angaben (Transit/Wartung/Streik), nicht die Dauer der Großen Stille. Weitere Abhängigkeiten und NXU-Identitäts-/Epochenabgleich offen. Originalmanuskript nicht erneut eingesehen. Request bleibt offen.
