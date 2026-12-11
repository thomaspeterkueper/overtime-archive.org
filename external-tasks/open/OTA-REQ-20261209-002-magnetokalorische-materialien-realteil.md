# OTA-REQ-20261209-002 – OTA-SCI-0122-2026-DE (Magnetokalorische Materialien): Kennwerte und Quellen korrigieren, später zum Brückendokument kürzen

Status: open (Punkt A umgesetzt; B wartet auf KUE-Merge, C auf Thomas)
Datum: 2026-12-09
Quelle: Begutachtung nach ECO-ARC-0037, Zuordnung nach ECO-ARC-0038 §2 (Claude)
Prüfbericht: `kueper-ecosystem/reviews/2026-12-09-OTA-SCI-0122-2026-DE.md`
Zuordnung: ganz nach KUE (I–IV) – gemeinsam mit OTA-SCI-0121 per `kueper.com/external-tasks/open/EXT-OTA-KUE-20261209-001.md`. Die offene Temenon-Frage (V) ist Werkbezug und bleibt OTA.
Voraussetzung: Punkt A sofort umsetzbar. Punkt B erst, wenn das KUE-Dokument aus EXT-OTA-KUE-20261209-001 in `kueper.com/main` liegt (im Folgenden `KUE-SCI-NNNN`). Punkt C: **Claude-Status: wartet auf Thomas**.

## Anlass

- **Hysterese:** Die Legierung mit 425,4 J/kg und 52 K (Niu, Zheng & Wang 2026, bei 5 T) hat laut deren Tabelle 2 rund 30 K thermische Hysterese. Die 0,6 K gehören zu einer anderen, vanadiumhaltigen Legierung. Der Vorteil „geringere Hysterese bei vergleichbarer Kühlleistung“ folgt daraus nicht.
- **Gadolinium** ist Vergleichsmaßstab, nicht Höchstwert: FeRh erreichte 12,9 K bei 1,95 T, allerdings in einer Einzelmessung, nicht im Dauerbetrieb (Gutfleisch et al., arXiv:1604.08487).
- **3D-Druck:** Poröse La-Ce-Fe-Mn-Si-Strukturen aus dem Laser-Pulverbett gibt es mindestens seit 2022 (*Additive Manufacturing* 51, 102620). „Erstmals“ ist falsch. Die Werte 210 W, 450 mm/s und 1,04 Vol.-% ließen sich keiner Studie zuordnen.
- **Mechanik:** 3–6 GPa und die {111}/{001}-Aussage stammen aus Wang et al. 2022. Die Bruchzähigkeit nennen die Autoren selbst eine grobe Schätzung.
- Nicht am Original bestätigt: 4,7 K, 4,3 K und 3,0 K (vermutlich Gottschall et al. 2019, Volltext nicht abrufbar) sowie 21,1/21,2 J/kg·K.

## Gewünschte Änderung

A. **Realteil (sofort umsetzbar):**
   1. II.1, Zeile ΔT_ad: „bester bekannter Referenzwert“ → „üblicher Vergleichsmaßstab, nicht der höchste bekannte Wert“.
   2. II.3, Zeile „Effektive Kühlkapazität“: Wert ergänzen um „, bei 5 T; thermische Hysterese dieser Legierung rund 30 K“. Zeile „Mit V-Substitution“: „Thermische Hysterese nur 0,6 K – sehr niedrig“ → „Thermische Hysterese 0,6 K (andere Legierung als oben; Quelle nachzutragen)“.
   3. II.3, Absatz „Vorteil gegenüber La(Fe,Si)₁₃“ → „**Einordnung:** Niedrige Hysterese und hohe Kühlkapazität sind hier an verschiedenen Legierungen gemessen. Ein allgemeiner Vorteil gegenüber La(Fe,Si)₁₃ ist damit nicht belegt. [OFFEN]“
   4. II.4, FeRh → „**FeRh** – 12,9 K bei 1,95 T in einer Einzelmessung, der bis dahin höchste Wert bis 2 T; im Dauerbetrieb nicht gleichzusetzen“.
   5. III, Zeile Bruchzähigkeit, rechte Spalte: „Vier-Punkt-Biegetests“ → „Vier-Punkt-Biegetests, laut Autoren grobe Schätzung“.
   6. IV, Tabelle, Zeile LPBF: vor den Parametern „[Quelle nicht auffindbar]“ einfügen. Absatz „Bedeutung des LPBF-Verfahrens“: „erlaubt erstmals komplexe, optimierte Geometrien“ → „erlaubt komplexe Geometrien, gezeigt mindestens seit 2022,“.
   7. VI: Wang-Einträge ersetzen durch „Wang, S. et al. (2023). Fracture properties of La(Fe,Mn,Si)₁₃ magnetocaloric materials. *Materials Letters* 338, 134034.“ und „Wang, S. et al. (2022). The effect of hydrogen on the multiscale mechanical behaviour of a La(Fe,Mn,Si)₁₃-based magnetocaloric material. *Journal of Alloys and Compounds* 906, 164274.“; der Eintrag „Environment-assisted crack nucleation …“ bleibt. Pecharsky & Gschneidner: „*Physical Review Letters* 78 (23), 1997“ ergänzen. Neu: „Niu, J., Zheng, Z. & Wang, H. (2026). *Magnetochemistry* 12(2), 17. DOI 10.3390/magnetochemistry12020017“ und „Gutfleisch, O. et al. Mastering hysteresis in magnetocaloric materials. arXiv:1604.08487“. LPBF-Eintrag → „*Additive Manufacturing* 51, 102620 (2022); Sun, K. et al. (2025), *Journal of Materials Research and Technology* 34, 297–310. Die im Text genannten Laserparameter sind keiner Studie zugeordnet.“
   8. Version v1.2 (Frontmatter und Kopf); Revisionsverlauf: „v1.2 | <Datum> | Hysterese, Vergleichswerte und Quellen korrigiert (OTA-REQ-20261209-002 A).“

B. **Nach KUE-Merge (ECO-ARC-0038 §3a):** I–IV ersetzen durch:
   > Magnetokalorische Stoffe werden nach Entropie- und Temperaturänderung im Magnetfeld verglichen. Gadolinium ist der Maßstab, aber teuer. La-Fe-Si-Legierungen kommen mit häufigeren Elementen aus, sind jedoch spröde; große Effekte gehen oft mit Hysterese und Rissbildung einher. `[R]` Kennwerte, Fertigung und Quellen: `DOC:KUE:KUE-SCI-NNNN-2026-DE`.

   Anmerkung des Kurators, V (Temenon), Querverbindungen und Revisionsverlauf bleiben wörtlich. Versionssprung mit Vermerk.

C. **Claude-Status: wartet auf Thomas** – V sagt, Temenon sei nur als Begriff bekannt. Mit OTA-SCI-0084-2163-EN und OTA-SCI-0085-2164-EN liegen inzwischen Temenon-Dokumente im Archiv. Soll die Verbindung geprüft oder der Abschnitt gestrichen werden?

## Umsetzungsstand

- Festgestellt 2026-12-11 (Claude, Begutachtung nach ECO-ARC-0038 §3b): Punkt A ist bereits am 2026-12-09 in OTA-SCI-0122-2026-DE v1.2 umgesetzt (Commit 34e7280, „Revisionsnachtrag v1.2“); hier nur nachgetragen.
- Punkt B offen: KUE-Dokument aus EXT-OTA-KUE-20261209-001 liegt noch nicht in `kueper.com/main`. Punkt C wartet auf Thomas.
