# OTA-BIO: Personenregister und Lebensdossiers – v1.0 (Vorschlag)

Stand: 2026-12-14. Ergänzung der bestehenden BIO-Reihe, keine neue Dokumentenserie.

## Zuständigkeit
OTA pflegt das biografische Archivdokument. Die projektübergreifende Personenidentität und semantischen Relationen liegen im KUEPER Knowledge Graph. Bücherwelten bleibt maßgeblich für Manuskriptwortlaut, Werkentwicklung und Figurenwissen; universumsweite Fakten bleiben beim zuständigen Universums-Repository. ChronoMaps kann freigegebene Ereignis- und Ortsreferenzen projizieren. Kein zweiter Identitätsmaster.

## Dossier
Eine Person hat eine stabile, vom Namen und Werk unabhängige Identität. Eine OTA-BIO-Hauptbiografie wird fortgeschrieben; Übersetzungen, Varianten und ergänzende Dokumente referenzieren dieselbe Identität. Die OTA-Signatur ist eine Dokument-ID, keine Personen-ID. Bestehende BIO-Dokumente behalten ihre Signaturen; Dubletten erst nach Prüfung auflösen. KG-IDs ausschließlich nach bestätigter Zuordnung.

Empfohlene Abschnitte:
1. Identität, Namensvarianten, fiktionale/historische Einordnung, Kontinuität/Universum.
2. Lebensdaten mit Genauigkeit und offenem Ende; Erscheinung und Erkennungsmerkmale.
3. Herkunft, Familie, Bildung, Beruf, Wohnorte, Besitz, Fähigkeiten, Gewohnheiten.
4. Chronik (Ereignis-ID, Datum oder Intervall/Genauigkeit, Ort-Ref, Teilnehmer-Refs, Zustand davor/danach, Quelle).
5. Beziehungen (Personen-Ref, Typ, Richtung, Beginn/Ende, Status).
6. Wissen, Erinnerungen, Vermutungen und Irrtümer (Zeitpunkt, Wissensquelle, subjektiv vs. objektiv).
7. Auftritte (Werk-ID, Fassung, Kapitel/Szene, Referenz, erzählerische Perspektive).
8. Offene Entwicklung, Varianten, Revisionshistorie.

## Drei getrennte Zeitachsen
Lebenszeit (auch relative/ungefähre Ereignisse), Werk-/Erzählzeit, tatsächliche Archiv-/Revisionszeit. Das Dokumentjahr nicht als Geburts- oder Veröffentlichungsdatum interpretieren. Alter aus Geburtsdatum und Bezugszeit ableiten; bei unbekanntem Datum keine künstliche Präzision.

## Status und Veröffentlichung
Pro Aussage unterscheiden: bestätigt, im Werk belegt, Entwurf, offen, verworfen. Fiktionalität ist davon unabhängig; auch bestätigte fiktive Aussagen bleiben fiktiv. Keine Übernahme realer Vorbilder als Identität, keine Kontaktanzeigen, Originalbilder, Handles oder Kontaktdaten. Private Autorennotizen, nicht freigegebene Biografie und Spoiler bleiben in privater Authoring-Stufe. Öffentliches Git ist öffentlich, auch bei ENTWURF oder accessLevel > 0. Nur ausdrücklich freigegebene Inhalte in die öffentliche Archivprojektion.

## Vorgemerkte Dokumente
`publicationStatus: RESERVED` ist unabhängig vom redaktionellen `status`. Signatur, Titel und ausdrücklich freigegebene Metadaten bleiben öffentlich auffindbar. Die öffentliche Datei enthält keinen Volltext; die Website zeigt eine neutrale Vormerkungsnachricht und der Suchindex keinen Dokumenttext. Freigabe erfordert einen bewussten Export; das öffentliche Repository ist keine Zugriffskontrolle. Weitere Publikationszustände (EMBARGOED, RESTRICTED, REDACTED) bleiben ein getrennt zu prüfender Ausbau; bestehendes redacted bleibt unverändert. Pilot: OTA-BIO-0039-2026-DE.

## Rollout
- Bestehende BIO-Reihe inventarisieren, Identitäten und Alias-/Variantenkandidaten zur KG-Prüfung vorbereiten.
- Private Personendossiers als OTA-Exportentwürfe vorbereiten; nach Freigabe eindeutige BIO-Signatur, KG-Mapping und Archivaufnahme.
- Später additive strukturierte Felder in Astro und Validator; keine Pflichtmigration von Legacy-BIOs vor Pilotprüfung.
- Registeransicht aus bestätigten Personen- und Dokumentreferenzen ableiten; Suche nach Alias, Werk, Ort, Zeitraum; Zugriff und Spoiler beachten.
- Keine automatische Bestätigung von erfundenen Lücken oder Gleichsetzung namensgleicher Figuren.

## Abnahme
Eine Person mit mehreren Auftritten und Namensvarianten wird einmal identifiziert; ihre Biografie kann ohne Manuskriptduplikat wachsen. Eine Änderung am Werk löst eine Quellenprüfung aus, kein stilles Überschreiben. Widersprüche, fehlende IDs und unbekannte Daten bleiben sichtbar. Kein privater Inhalt gelangt in öffentliche Indizes.
