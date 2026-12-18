# Änderungsverlauf — Prüfprotokoll Elektroprüfung

Alle nennenswerten Änderungen am Programm werden hier festgehalten.
Neueste Version oben. Das Format orientiert sich an
[Keep a Changelog](https://keepachangelog.com/de/), die Versionsnummern folgen
[Semantischer Versionierung](https://semver.org/lang/de/) (`MAJOR.MINOR.PATCH`).

Die aktuelle Version steuert den Auto-Updater: Ist im Programm unter
**„🔑 Lizenz & Updates → Auf Updates prüfen"** eine neuere Version verfügbar, erscheint
oben ein grünes Update-Band. Bei jeder sichtbaren Änderung wird die Versionsnummer erhöht
und hier ein Eintrag ergänzt.

---

## [1.43.0] — 2026-12-18
### Neu
- **RCD Typ B: Gleichfehlerstrom für alle drei Außenleiter erfassbar.** Bei dreiphasigen Stromkreisen (3~) mit
  Typ-B-RCD gibt es in der Aktionsspalte das Häkchen „DC je Außenleiter“. Eingeschaltet ersetzt es die eine Zeile „DC“
  durch drei gleich aufgebaute Zeilen **DC L1**, **DC L2**, **DC L3** (je IΔ [mA] und t_A [ms], positiv und negativ).
  Bewertung je Zeile unverändert: Warnung unter 0,5 · IΔN, Mangel über 2 · IΔN, Auslösezeit wie bisher (S-Typ bis 500 ms),
  nicht-numerische Eingaben werden rot markiert und blockieren „bestanden“. Ausdruck: die Zeilen stehen in derselben
  Tabelle des Anhangs; CSV: je eine Zeile „DC L1“/„DC L2“/„DC L3“ mit denselben Spalten wie bisher.
- Ohne das Häkchen bleibt alles wie bisher (eine Zeile „DC“); ältere Protokolle laden unverändert, fehlende Werte bleiben leer.
  „Kopie darunter“ kopiert die Einstellung, aber wie immer keine Messwerte.

## [1.42.1] — 2026-12-15
### Behoben
- **RCD Typ B, Zeile „DC“: Mindest-Auslösestrom korrigiert.** Für glatten Gleichfehlerstrom gilt nach DIN EN 62423
  der Auslösebereich 0,5…2 · IΔN (nicht 0,35…2 · IΔN – 0,35…1,4 · IΔN gilt für pulsierenden Gleichstrom, also die
  Halbwellen-Zeilen). Ein DC-Wert unter 0,5 · IΔN erzeugt jetzt den Hinweis „löst sehr früh aus“ (bisher erst unter
  0,35 · IΔN); der Höchstwert 2 · IΔN (Mangel) und die Auslösezeit bleiben unverändert. Hinweistext im Programm,
  README und Prüfstand angepasst, neue Probe an der Grenze 0,5 · IΔN.

## [1.42.0] — 2026-12-15
### Geändert
- **RCD Typ B: Gleichfehlerstrom als geteilte Zeile „DC“ in der Stromkreis-Tabelle.** Ist im Feld „Typ“ eines
  Stromkreises ein Typ B eingetragen („B“, „Typ B“, „B+“), bekommt der Stromkreis unter seinen Werten eine zweite
  Zeile **DC** – in denselben Spalten wie die Halbwellen-Messung: **IΔ POS [mA]**, **t_A POS [ms]**, **IΔ NEG [mA]**,
  **t_A NEG [ms]** (bei 3~: nach L1, L2, L3). Die in 1.41.0 eingeführte Zusatztabelle unter der Stromkreisliste, die
  Zusatztabelle im Ausdruck und die zwei Zusatzspalten der CSV entfallen.
- **Grenzwerte werden bewertet.** Auslösestrom DC: 0,35…2 · IΔN (Typ B löst nach DIN EN 62423 bei glattem Gleichfehlerstrom
  zwischen 0,5 und 2 · IΔN aus; unter dem Mindestwert nur Warnung); Auslösezeit wie bei der
  Halbwelle (t_A höchstens 300 ms, S-Typ 500 ms). Verstöße färben das Feld rot, stehen in der Liste der
  Auffälligkeiten und zählen als Mangel; ungültige Eingaben ergeben wie sonst „offen“. Bei „FI einfach“ gilt auch hier
  nur ein Wertesatz (POS).
- **Ausdruck/PDF und CSV:** Zeile „DC“ im Anhang unter den Halbwellen-Werten (Spaltenbild unverändert, 21 Spalten);
  die CSV enthält eine zusätzliche Zeile mit Phase „DC“ je Typ-B-Stromkreis.
- **Bereits erfasste Werte aus 1.41.0** (positiver/negativer Gleichanteil in mA) wandern beim Laden verlustfrei in
  die DC-Zeile (IΔ POS bzw. IΔ NEG). Bei „Kopie darunter“ werden die DC-Messwerte nicht mitkopiert.
### Behoben
- **Karte (seit 1.38.0):** Das Setzfeld der zweiten Markierung ersetzte im selben Rahmen das Kartenbild – man sah nur
  ein Gitter mit den Markierungen „1“ und „2“, aber keine Karte. Das Setzfeld hat jetzt einen eigenen Rahmen unter dem
  Kartenbild; der Knopf **„🗺️ Karte anzeigen“** (vorher „Karte laden“) ist immer sichtbar – auch ohne gültige
  Koordinaten (dann mit Hinweis statt zu verschwinden) – und steht zusätzlich im Setzfeld. Bei zwei Markierungen deckt
  der Kartenausschnitt beide ab. Das Kartenbild wird weiterhin nur auf Knopfdruck von openstreetmap.org geladen.

## [1.41.0] — 2026-12-14
### Neu
- **RCD Typ B: getrennte Felder für den positiven und den negativen Gleichspannungsanteil.** Ist im Feld „Typ"
  eines Stromkreises ein Typ B eingetragen („B", „Typ B", „B+"), erscheint unter der Stromkreisliste (Abschnitt
  „Stromkreise & RCD") je Typ-B-Stromkreis eine Zeile mit zwei Eingabefeldern: **Gleichanteil positiv [mA]** und
  **Gleichanteil negativ [mA]**. Die Werte werden mit dem Protokoll gespeichert (auch im Komplett-Backup und im
  Export), im **Ausdruck** als zusätzliche Tabelle unter dem Anhang ausgegeben und in der **CSV** als zwei
  Spalten am Ende ergänzt – die bisherigen Spalten und Tabellen bleiben unverändert.
- Es gibt **keine automatische Bewertung** dieser Werte (kein Grenzwert hinterlegt); eine Eingabe, die keine Zahl
  ist, wird rot markiert. Ältere Protokolle bleiben unverändert lesbar, fehlende Werte bleiben leer; bei
  „Kopie darunter" werden die Gleichanteile (Messwerte) nicht mitkopiert.

## [1.40.0] — 2026-12-13
### Behoben (sicherheitsrelevant)
- **Ungültiger Messwert ergibt nie mehr „bestanden“.** Früher wurde ein Eintrag, der keine Zahl ist (z. B. „abc“,
  „0,3 Ω“, „-1“ oder ein Tippfehler wie „0,2 0,3“), bei R_PE, R_ISO, I_PE, in den Mess-Schritten und in der
  Stromkreis-Tabelle der Ortsfesten still übergangen – das Gerät blieb auf „bestanden“. Jetzt gilt:
  - Das Feld wird **rot** markiert, darunter steht ein Hinweis (bei Mess-Schritten und Stromkreisen als
    Hinweistext am Feld und in der Liste der Auffälligkeiten).
  - Das Gerät bzw. der Stromkreis zeigt **„⚠ Messwert ungültig“** (Ampel „offen“), nie „bestanden“. Auch ein
    von Hand gesetztes Einzelergebnis „bestanden“ oder Gesamtergebnis „bestanden“ ändert daran nichts, solange
    ein Messfeld ungültig ist. Ein echter Mangel bleibt ein Mangel.
  - **Speichern, Sichern und CSV-Export bleiben möglich**, der Ausdruck/das PDF zeigt das Gerät als
    „Messwert ungültig“ (rot) und das Gesamtergebnis als „UNVOLLSTÄNDIG – ungültige Messwerte“, nie als „BESTANDEN“.
    Die eingegebene Zeichenfolge bleibt im Ausdruck sichtbar.
- **Weiter gültig wie bisher:** Zahlen mit Komma oder Punkt, „≥ 500“ (R_ISO, auch die automatische Kappung am
  Messbereich des Prüfgeräts), „<“/„>“ in der Stromkreis-Tabelle sowie alle Grenzwerte (R_PE ≤ 0,3 Ω, R_ISO ≥ 1 MΩ,
  I_PE ≤ 3,5 mA). Ein Vergleichszeichen in die falsche Richtung (z. B. „≥ 0,2“ bei R_PE) gilt als ungültig.
- Bereits gespeicherte Protokolle werden **nicht verändert**; ein darin gespeicherter ungültiger Wert wird beim
  Öffnen rot angezeigt und das Gerät steht auf „Messwert ungültig“.
- Versteckte Altwerte in den ausgeblendeten NEG-Spalten (Einstellung „FI einfach“) blockieren nichts.

## [1.39.1] — 2026-12-13
### Behoben
- **Ausdruck/PDF, Geräte-Tabelle:** Messwerte für R_PE und I_PE, die mit Dezimalpunkt eingegeben wurden
  (z. B. „0.2“), erscheinen im Ausdruck jetzt mit Dezimalkomma („0,2“) – wie alle übrigen Zahlen.
  Die Bewertung (bestanden / nicht bestanden) bleibt unverändert.

## [1.39.0] — 2026-12-11
### Geändert
- **Reiter „🏭 Ortsfeste“, Abschnitt „Geprüfte Geräte / Betriebsmittel“:** Das Feld **Ex-Kennzeichnung** ist
  entfallen – in der Eingabe und im Ausdruck/PDF. Die Geräte-Tabelle im Ausdruck hat dadurch eine Spalte weniger,
  die übrigen werden breiter. Das Feld **Vorsicherung** bleibt unverändert.
- **Ältere Protokolle bleiben vollständig:** Bereits eingetragene Ex-Kennzeichnungen bleiben im gespeicherten
  Protokoll, im Backup und in der Datei aus „⬇️ Sichern (Datei)“ erhalten, sie werden nur nicht mehr angezeigt
  oder gedruckt.
- Der Reiter „🏭 Ortsfeste EX“ (Ex-Zustandsprüfung nach DIN EN 60079-17), „📋 Ortsveränderlich“ und der
  Geräte-Katalog sind unverändert.

## [1.38.0] — 2026-12-11
### Hinzugefügt
- **Abschnitt 2 „Anlagen-Objekt“ (Reiter „🏭 Ortsfeste“ und „🏭 Ortsfeste EX“): eine zweite Markierung,
  optional.** Zusätzlich zur bestehenden Markierung kann eine **zweite Position** zum Anlagen-Objekt gehören –
  entweder über die neuen Felder **„2. Markierung – Breite (Lat)“ / „– Länge (Lon)“** (Grad-Minuten-Sekunden
  oder dezimal, wie bei der ersten Markierung) oder per **Klick/Tipp** in das **Setzfeld**
  („📍 Auf der Karte setzen“). Das Setzfeld erscheint im vorhandenen Kartenrahmen: Mitte ist die erste
  Markierung, der Ausschnitt ist wählbar (± 10 m bis ± 1 km) und der Maßstab steht im Feld; es rechnet
  ohne Internet. Die zweite Markierung ist in eigener Farbe mit der Ziffer **„2“** gekennzeichnet (die erste
  bleibt „📍“), nennt den Abstand zur ersten Markierung und lässt sich mit **„✕ 2. Markierung löschen“**
  wieder entfernen. **„🗺️ Karte zur Markierung 2“** zeigt sie im selben Kartenrahmen auf der Karte.
- Die zweite Position wird **mit dem Anlagen-Objekt gespeichert** und ist beim nächsten Öffnen wieder da;
  sie steckt auch im **Komplett-Backup** und in der Datei aus „⬇️ Sichern (Datei)“. Ältere Protokolle ohne
  zweite Markierung laden unverändert weiter. Die erste Markierung und ihre Koordinaten-Eingabe bleiben wie
  bisher; wie die Kartenanzeige wird die zweite Markierung nicht mitgedruckt.

### Geändert
- Wird in Abschnitt 2 eine **andere** Anlage aus dem Anlagen-Stamm gewählt und ist bereits eine zweite
  Markierung gesetzt, fragt das Programm nach, ob sie gelöscht werden soll (sie gehört zur vorher
  gewählten Anlage). „Abbrechen“ behält sie. Eingetragene Angaben werden nie ungefragt verworfen; ohne
  Stamm-Auswahl von Hand eingetragene Felder bleiben ohnehin unangetastet.
- Die Reiter „📋 Ortsveränderlich“, „🏭 Ortsfeste“ (Geräte-Felder, Bewertung, Ausdruck) und
  „🏭 Ortsfeste EX“ sind sonst unverändert; die Felder **Ex-Kennzeichnung** und **Vorsicherung** der
  Geräte im Reiter „🏭 Ortsfeste“ bleiben wie bisher in Eingabe und Ausdruck, ebenso die CSV-Ausgabe.

## [1.37.0] — 2026-12-02
### Geändert
- **Reiter „📋 Ortsveränderlich“, Abschnitt 2 „Geprüfte Betriebsmittel“:** Die Felder **Ex-Kennzeichnung** und
  **Vorsicherung** sind entfallen, ebenso die **Mess-Schritte RISO** (Knopf „➕ RISO“) – in der Eingabe und im
  Ausdruck/PDF. Die Geräte-Tabelle im Ausdruck hat dadurch eine Spalte weniger, die übrigen werden breiter.
  Die Messung **Isolationswiderstand R_ISO** im Messwert-Block bleibt unverändert.
- **Ältere Protokolle bleiben vollständig:** Bereits eingetragene Ex-Kennzeichnungen und Vorsicherungen bleiben im
  gespeicherten Protokoll, im Backup und in der CSV-Ausgabe erhalten, sie werden nur nicht mehr angezeigt oder
  gedruckt. Mess-Schritte mit Messwert aus einem älteren Protokoll bleiben sichtbar (als „aus einem älteren
  Protokoll“ gekennzeichnet), werden weiter bewertet und gedruckt, bis man sie mit „✕“ entfernt.
- Die Reiter „Ortsfeste“ und „Ortsfeste EX“ sowie der Geräte-Katalog sind unverändert.

### Hinzugefügt
- **Knopf „🧰 Nächstes Gerät aus dem Katalog“** unter der Geräteliste: öffnet den Geräte-Katalog mit dem Filter
  „ortsveränderlich“ und zeigt dort eine Leiste „↩ Zurück zum Protokoll“, die beim Scrollen durch die Katalogliste fest am unteren Bildrand bleibt. Nach dem Haken springt die Rückkehr
  direkt zur neu angelegten Gerätekarte. Am Handy heißt der Knopf kurz „🧰 Nächstes Gerät“.

### Dokumentation
- README-Bilder aktualisiert (Start, Messwerte mit Knopf „Nächstes Gerät“, PDF, Handy) – ohne Ex-Kennzeichnung,
  Vorsicherung und RISO-Mess-Schritte; Aufnahme-Skript `scripts/readme-bilder.py` (nur erfundene Demo-Daten).

### Behoben
- **Geräte-Katalog am Handy:** Lange Typ- und Ex-Bezeichnungen wurden Wort für Wort untereinander gestapelt, und der
  Knopf 🗑️ ragte über den Rand. Die Katalogzeile ist am Handy jetzt zweizeilig (oben Haken mit Typ und
  Ex-Kennzeichnung, darunter Zuordnung, ✏️ und 🗑️).
- **Ausdruck Geräte-Tabelle:** feste Spaltenbreiten (Bezeichnung, Standort und Typ breiter, Kurzwerte schmaler), damit
  Gerätenamen nicht mehr mitten im Wort umbrechen. Ohne gewähltes Prüfgerät steht im Kopf „—“ statt des Platzhalters
  „— Prüfgerät wählen —“.

## [1.36.2] — 2026-11-29
### Dokumentation
- README mit Screenshots (Demo-Daten): Start, Messwerte, ortsfeste Anlage, PDF, Handy.

### Behoben
- **Druck/PDF:** Die Seiten des Ausdrucks starten ohne Einblend-Animation. Vorher konnte ein PDF, das direkt nach dem Umschalten erzeugt wurde, leere Seiten enthalten. In den Tabellen der ortsfesten Anlagen (Ex-Betriebsmittel, Prüflisten) werden Zeilen nicht mehr über einen Seitenumbruch geteilt, die Kopfzeile wiederholt sich auf jeder Folgeseite. Neuer Test `test-pdf-druck.py` rendert alle drei Protokollarten mit je 40 Zeilen und prüft die Seiten.

## [1.36.1] — 2026-11-28
### Geändert
- **Layout am Handy:** Die Links „Lizenzschlüssel eingeben" und „Rechtlicher Hinweis / Haftungsausschluss" haben jetzt eine Tippfläche von mindestens 44 px. In den Prüflisten der Ortsfesten EX steht der Knopf „✕" am Handy neben der Bemerkung statt allein in einer eigenen Zeile; die Eingabefelder einer Zeile sind am Desktop gleich hoch.

## [1.36.0] — 2026-11-27
### Hinzugefügt
- **Schalter „Automatisch nach Updates suchen“** unter „🔑 Lizenz & Updates“ (Standard: an). Ohne Häkchen
  stellt das Programm keine stille Verbindung zu `api.github.com` her; „Jetzt auf Updates prüfen“ geht weiter.
- **Datenschutz-Abschnitt in der README** (welche Verbindungen es gibt, was gesendet wird, wie man abschaltet).

### Geändert
- **Update-Suche automatisch nur noch beim Start und höchstens 1× pro Tag** (bisher alle 5 Minuten sowie bei
  Wiederverbindung und Tab-Wechsel). Der Hilfetext im Dialog beschreibt jetzt genau dieses Verhalten.

## [1.35.0] — 2026-11-26
### Hinzugefügt
- **Reiter „🏭 Ortsfeste", Abschnitt 7: „FI einfach" gilt jetzt für das ganze Protokoll.** Über der
  Stromkreisliste steht dafür **ein** Häkchen „FI einfach (ein Auslösestrom und eine Auslösezeit je
  Messpunkt)". Gesetzt gilt es für **alle** Stromkreise, einphasig und 3~, auch ohne eingetragenen RCD:
  Je Messpunkt werden nur **ein Auslösestrom** und **eine Auslösezeit** erfasst, die Felder der negativen
  Halbwelle sind gesperrt und bleiben leer, ihr Fehlen ist keine Auffälligkeit. Bei **3~** bleibt es wie
  bisher bei einem Wertesatz **je Außenleiter (L1/L2/L3)**.

### Geändert
- **Beschriftung bei einfacher Prüfung neutral.** Mit gesetztem Häkchen heißen die Spalten in der
  Eingabemaske und im Ausdruck/PDF „IΔ"/„t_A" statt „IΔ POS"/„t_A POS"; die nicht erhobenen Spalten der
  negativen Halbwelle bleiben an ihrem Platz und sind als „entfällt (FI einfach)" gekennzeichnet. Ohne
  Häkchen bleibt alles wie bisher mit „POS"/„NEG".
- **Die Häkchen „FI einfach" in den Stromkreis-Zeilen entfallen** (bis 1.34.0 je Stromkreis). Beim Laden
  älterer Protokolle und Sicherungsdateien gilt: War das Häkchen in mindestens einem Stromkreis gesetzt,
  ist die Protokoll-Einstellung gesetzt, sonst nicht — gespeicherte Messwerte bleiben unangetastet.
- Bewertet wird unverändert mit denselben, in Abschnitt 7 einstellbaren Grenzwerten (0,35–1,4 × IΔN, bei
  IΔN ≤ 10 mA bis 2 × IΔN, t_A höchstens 300 ms bzw. 500 ms bei S-Typen). Der Vermerk „FI einfach geprüft"
  steht im Ausdruck/PDF jetzt einmal in der Kopfzeile des Anhangs (vorher je Stromkreis); Seitenaufbau und
  Spaltenbreiten bleiben unverändert. Die CSV behält alle Spalten in bisheriger Reihenfolge; die Spalte
  „FI einfache Prüfung" trägt in allen Zeilen den Wert der Protokoll-Einstellung, die nicht erhobenen
  NEG-Spalten bleiben leer.
- „🗑️ Neu" im Reiter „Ortsfeste" behält die Einstellung „FI einfach" — wie die Grenzwerte und „2/3 I_k".

### Behoben
- Nichts.

## [1.34.0] — 2026-11-26
### Hinzugefügt
- **Reiter „🏭 Ortsfeste", Stromkreis-Tabelle: Häkchen „FI einfach".** Je Stromkreis (einphasig und 3~)
  lässt sich die RCD-Prüfung auf eine **einfache Prüfung** umschalten: Es werden nur **ein Auslösestrom**
  und **eine Auslösezeit** erfasst (Spalten „IΔ POS"/„t_A POS"); die Felder der negativen Halbwelle sind
  dann gesperrt und bleiben leer, ihr Fehlen wird nicht als Auffälligkeit markiert. Bewertet wird mit
  denselben, in Abschnitt 7 einstellbaren Grenzwerten (0,35–1,4 × IΔN, bei IΔN ≤ 10 mA bis 2 × IΔN,
  t_A höchstens 300 ms bzw. 500 ms bei S-Typen) — Abweichungen wie bisher rot.
  **Standard ist weiterhin die Prüfung mit beiden Halbwellen**, an vorhandenen Protokollen ändert sich nichts.
  Im Ausdruck/PDF steht bei einfacher Prüfung nur der erhobene Wertesatz, dazu der Vermerk „FI einfach geprüft"
  unter der Zielbezeichnung (Seitenaufbau und Spaltenbreiten von Seite 2 bleiben unverändert). Die CSV behält
  alle bisherigen Spalten, die nicht erhobenen NEG-Spalten bleiben leer, und am Ende steht die neue Spalte
  „FI einfache Prüfung" (ja/nein). Beim Kopieren mit ⧉ bleibt die Einstellung erhalten.

### Geändert
- **Kunde und Anlage sind frei eintragbar.** In den Reitern „🏭 Ortsfeste", „🏭 Ortsfeste EX" und
  „📋 Protokoll" ist die Auswahl aus Kundenstamm bzw. Anlagen-Stamm ausdrücklich **optional**: Ohne Auswahl
  („— manuell / keiner —") werden „Auftraggeber / Kunde", „Anschrift / Prüfort", „Ansprechpartner" und
  „Anlage / Objekt" einfach von Hand eingetragen und bleiben unverändert stehen — beim Speichern, Laden,
  im Ausdruck/PDF und in der CSV. Es gibt keine Pflichtauswahl. Wird ein Stamm-Eintrag gewählt, füllt er
  die Felder wie bisher; sie bleiben danach editierbar, und eine Änderung wird **nicht** in den Stamm
  zurückgeschrieben. Auswahl, Reihenfolge und Layout der Stamm-Listen sind unverändert; die Hinweistexte
  unter den Auswahllisten sagen das jetzt deutlich.

### Behoben
- Zeigte die Auswahl auf einen inzwischen gelöschten Kunden- bzw. Anlagen-Eintrag, blieb dessen Kennung
  im Protokoll stehen. Sie wird jetzt verworfen; die eingetragenen Texte bleiben dabei unangetastet.
- Gespeicherte Protokolle und Sicherungsdateien älterer Versionen laden unverändert; „FI einfach" kommt
  dort nicht gesetzt dazu (beide Halbwellen wie bisher).

## [1.33.3] — 2026-11-26
### Behoben
- **Handy/Tablet: Tippflächen mindestens 44 px.** Knöpfe der oberen Leiste (waren 36 px), Eingabefelder,
  Auswahllisten und die Zeilenknöpfe in Tabellen (✏️, 🗑️, ✕, „➜ ins Protokoll“) sind jetzt mindestens 44 px hoch.
  Die obere Leiste bleibt bei breiten Fenstern einreihig.
- Enthält die Korrekturen aus 1.33.1 (Update-Band bricht auf schmalen Bildschirmen um) und
  1.33.2 (Eingabefelder der Anlagen-Reiter mit 16 px, kein Safari-Zoom), die zuvor nicht ausgeliefert wurden.

## [1.33.2] — 2026-11-25
### Behoben
- **Handy (iPhone/Safari):** In den Reitern „Ortsfeste EX“ und „Ortsfeste“ waren Eingabefelder kleiner als 16 px;
  Safari zoomte beim Antippen die Seite heran. Die Felder haben jetzt 16 px (die Stromkreis-Tabelle bleibt kompakt).

## [1.33.1] — 2026-11-23
### Behoben
- **Update-Band auf dem Handy:** Der Knopf „Hier tippen, um zu aktualisieren" wurde bei schmalen
  Bildschirmen (z. B. 390 px) abgeschnitten und verbreiterte die Seite. Er bricht jetzt um.

## [1.33.0] — 2026-11-02
### Hinzugefügt
- **Reiter „🏭 Ortsfeste", Stromkreis-Tabelle: Rechtsdrehfeld.** Jeder Stromkreis vom Typ
  **3~ (L1/L2/L3)** hat ein Häkchen „Rechtsdrehfeld" (einmal je Stromkreis, nicht je Phase);
  einphasige Stromkreise haben es nicht. Im Ausdruck/PDF steht es auf Seite 2 als Vermerk in
  der Stromkreiszeile (unter der Zielbezeichnung, das Layout bleibt unverändert), in der CSV als
  eigene Spalte „Rechtsdrehfeld". Beim Kopieren mit ⧉ wird es zurückgesetzt. Ein nicht gesetztes
  Häkchen wird nicht als Auffälligkeit markiert.

### Geändert
- **R_ISO und Messbereich des Prüfgeräts:** Wird in der Stromkreis-Tabelle ein R_ISO-Wert eingegeben,
  der größer ist als „RISO bis … MΩ" des gewählten Prüfgeräts, setzt das Programm beim Verlassen
  des Felds „≥ <Messbereichsende>" ein (z. B. „≥ 999"). Maske, Ausdruck/PDF und CSV zeigen den Wert so.
  Ohne hinterlegten Messbereich bleibt alles wie bisher; von Hand eingetragene „≥"-/„>"-/„<"-Werte
  werden nicht überschrieben.
- Die Bewertung liest „≥ x" und „>x" als x: Der Wert wird nicht rot markiert, wenn x den
  Mindestwert für R_ISO erreicht.

### Behoben
- Ein R_ISO-Wert mit „>" oder „≥" unterhalb des Mindestwerts (z. B. „>0,5") wurde bisher nicht
  markiert; er wird jetzt als Auffälligkeit angezeigt.
- Gespeicherte Protokolle und Sicherungsdateien älterer Versionen laden unverändert; das
  Rechtsdrehfeld kommt dort nicht gesetzt dazu.

## [1.32.0] — 2026-10-31
### Hinzugefügt
- **Reiter „🏭 Ortsfeste": vollständiges Prüfprotokoll für ortsfeste Anlagen nach
  DIN VDE 0100-600 / DIN VDE 0105-100** im Aufbau des üblichen zweiseitigen Formulars.
  - **Seite 1:** Auftraggeber, Auftragnehmer, Auftrags- und Protokoll-Nr., Anlage, Gebäude,
    Netzspannung, Netzsystem (TN, TN-C, TN-S, TN-C-S, TT, IT), „Prüfung nach" (DGUV V3,
    BetrSichV, ArbStättV, DIN VDE 0100-600, DIN VDE 0105-100), Anlass, **Besichtigung** und
    **Erprobung** als Prüfpunkte (i. O. / Mangel / n. v.) mit Bemerkungen, **Messung**
    (Bedingungen, R_LO, Haupt-/zusätzlicher Potentialausgleich, R_E), Tabelle
    **Potentialausgleich von Gebäudekonstruktionen** (R_PA), zwei Messgeräte mit
    Kalibrierdatum, nächster Prüftermin, „mängelfrei Ja/Nein", Prüfplakette und drei
    Unterschriftsfelder (Prüfer, verantwortlicher Unternehmer, Auftraggeber).
  - **Anhang zum Übergabebericht (Querformat):** je Stromkreis Leitung, Überstromschutz,
    Z_S/I_k (L–PE), Z_I/I_k (L–N), R_PE, RCD (Typ, I_n, IΔN, U_B), **Auslöseprüfung mit
    positiver und negativer Halbwelle** (IΔ und t_A), R_ISO, Differenzstrom und Spannung.
    Mit **3~** bekommt ein Stromkreis eigene Zeilen für **L1, L2, L3**.
  - **Automatische Bewertung** mit anpassbaren Grenzwerten: Abschaltbedingung
    I_k ≥ k · I_n (B 5, C 10, D 20, K 14, Z 3), optional mit 2/3 I_k; RCD-Auslösestrom bei
    Halbwelle 0,35 … 1,4 · IΔN (bis 10 mA: 2 · IΔN); t_A ≤ 300 ms (selektiv ≤ 500 ms);
    U_B ≤ 50 V; R_ISO ≥ 1,0 MΩ. I_k wird aus U_0/Z vorgeschlagen, wenn er nicht eingetragen
    ist. Werte wie „<0,6" oder „>500" sind erlaubt. Auffälligkeiten werden markiert und
    unter der Tabelle aufgelistet.
- Im Reiter „Ortsfeste" sichern **⬇️ Sichern (Datei)** / **⬆️ Laden (Datei)** genau dieses
  Protokoll, **📊 CSV** gibt die Stromkreis-Tabelle aus und **🗑️ Neu** beginnt ein neues
  Protokoll, ohne Prüffirma, Prüfer, Messgeräte und Grenzwerte neu eintippen zu müssen.

### Geändert
- Bereits gespeicherte Eingaben im Reiter „Ortsfeste" bleiben beim Update vollständig
  erhalten; die neuen Felder kommen leer dazu. Die bisherige Norm-Auswahl wird in
  „Prüfung nach" übernommen. Einzeln geprüfte Geräte bleiben als optionaler Abschnitt.
- Ein Ausdruck aus einem Anlagen-Reiter zeigt nicht mehr den Kopf des ortsveränderlichen
  Protokolls.
- Die obere Knopfleiste bleibt jetzt auch bei mittleren Fensterbreiten (ab etwa 1180 px) einreihig.

### Intern
- Update-Weg zusätzlich abgesichert: übernommen wird nur genau die angekündigte, neuere Fassung.

## [1.31.0] — 2026-07-20
### Geändert
- **Update-Hinweis deutlicher.** Findet das Programm beim Start (und danach alle 5 Minuten)
  eine neuere Version, erscheint oben ein **großes, sanft pulsierendes grünes Band**
  („✨ Neue Version vX verfügbar — 👉 Hier tippen, um zu aktualisieren 🔄"). **Das ganze
  Band ist klickbar** und startet den vorhandenen Update-Vorgang (ZIP-Paket laden). Es wird
  **nichts automatisch aktualisiert oder neu geladen** — der Kunde entscheidet per Klick.
  Das Band bleibt sichtbar, bis es weggeklickt (`✕`) oder aktualisiert wird; bei einer noch
  neueren Version taucht es wieder auf. Zusätzlich weiterhin ein kleiner „manuell laden"-Link.

## [1.30.0] — 2026-07-20
### Geändert
- **Reiter-Reihenfolge umsortiert.** Die drei Verwaltungs-Reiter stehen jetzt in der
  Reihenfolge **👥 Kundenstamm · 📇 Anlagen-Stamm · 🧰 Geräte-Katalog** (vorher stand der
  Geräte-Katalog vor dem Anlagen-Stamm). Die drei Prüfprotokoll-Reiter davor bleiben
  unverändert.

## [1.29.0] — 2026-07-20
### Geändert
- **Geräte-Katalog füttert jetzt alle drei Prüfprotokolle.** Bisher gab es nur die Zuordnung
  „ortsveränderlich" und „ortsfest (Anlage)". Neu ist eine dritte Zuordnung
  **„🏭 ortsfest EX (Zustand)"** – Geräte lassen sich damit direkt in das Protokoll
  **„Ortsfeste EX"** (Zustandsprüfung DIN EN 60079-17) übernehmen (Haken setzen → Gerät
  erscheint sofort im richtigen Tab). Auch der Anzeige-Filter im Katalog und der CSV-Import
  („ortsfest EX" / „Zustand") kennen die neue Zuordnung.

## [1.25.0] — 2026-07-20
### Geändert
- **Anlagen-Stamm hat jetzt einen eigenen Reiter in der oberen Leiste** – direkt neben
  „🧰 Geräte-Katalog". Das Verwalten der Standorte (Anlagen mit Koordinaten, NIS-Nr.,
  Kostenstelle) war bisher aufklappbar im Reiter „🏭 Anlagenprüfung" versteckt. Jetzt ist es
  eine eigene Ansicht **„📇 Anlagen-Stamm"** mit Zähler, gleichberechtigt neben Kundenstamm
  und Geräte-Katalog. Anlegen, Bearbeiten, CSV-/Excel-Import und -Export bleiben unverändert;
  „➜ ins Protokoll" übernimmt eine Anlage weiterhin in die Anlagenprüfung.

## [1.24.0] — 2026-07-20
### Geändert
- **Rückmeldung per E-Mail statt GitHub-Konto.** Der Rückmeldung-Knopf öffnet jetzt eine
  vorausgefüllte E-Mail an den Anbieter – kein GitHub-Konto mehr nötig.

## [1.23.0] — 2026-07-20
### Neu
- **Rückmeldung-Knopf** unter „🔑 Lizenz & Updates" für Wünsche/Fehlermeldungen.

## [1.22.0] — 2026-07-19
### Geändert
- **Geräte-Code übersteht jetzt das Löschen des Browser-Speichers.** Bisher war der
  Geräte-Code (an den die Lizenz gebunden ist) eine zufällige ID im Browser-Speicher –
  wurde dieser gelöscht, änderte sich der Code und man brauchte einen neuen Schlüssel.
  Jetzt wird der Code aus **festen Merkmalen des Rechners** berechnet
  (Betriebssystem, CPU-Kerne, Arbeitsspeicher, Grafikkarte/Treiber, Farbtiefe, Sprache).
  Er bleibt dadurch **stabil**, auch wenn der Browser-Speicher geleert wird. Bewusst
  **nicht** einbezogen: Bildschirmauflösung und Browser-Version (ändern sich zu oft) –
  so bleibt der Code auch mit externem Monitor oder nach einem Browser-Update gleich.
### Kompatibilität
- **Bestehende Lizenzen gelten weiter.** Schlüssel, die vor v1.22.0 ausgestellt wurden,
  werden weiterhin akzeptiert, solange die alte (zufällige) ID noch im Browser liegt.
  Wird der Speicher gelöscht, ist **einmalig** ein neuer Schlüssel nötig – dieser übersteht
  danach jedes weitere Löschen dauerhaft.

## [1.21.0] — 2026-07-18
### Geändert
- **Aufräumen: nichts Betriebssystem-Spezifisches mehr.** Das Programm ist und bleibt
  **eine einzige HTML-Datei**, die auf **Windows, macOS und Linux** per Doppelklick im
  Browser läuft.
  - Der **Windows-Starter** (`Start (Doppelklick).cmd`) wurde aus dem Update-/Download-Paket
    **entfernt** – man öffnet einfach die HTML-Datei direkt.
  - Die **Kurzanleitung (LIESMICH.txt)** gilt jetzt ausdrücklich für **alle Systeme**.
  - In der App und in der Doku heißt das Update-Paket neutral **„Update-Paket (ZIP)"**
    statt „Windows-ZIP".
- **Repo verschlankt:** alte Werkstatt-Uploads (`werkstatt-uploads/`) und eine veraltete
  Workflow-Vorlage (`werkzeuge/`) wurden entfernt – sie wurden nicht mehr gebraucht.
- *Hinweis:* Der interne ZIP-Dateiname enthält aus Kompatibilitätsgründen (Veröffentlichungs-
  Workflow + ältere ausgelieferte Programme) noch „Windows"; der Inhalt ist voll systemunabhängig.

## [1.20.0] — 2026-07-18
### Geändert
- **Geräte kommen jetzt ausschließlich aus dem Geräte-Katalog.** In beiden Protokollen
  (**Ortsveränderlich** und **Anlagenprüfung**) wurden die Möglichkeiten entfernt, ein Gerät
  direkt im Protokoll anzulegen:
  - Der Knopf **„➕ Gerät hinzufügen" / „➕ Leeres Gerät"** ist weg (kein leeres Gerät mehr).
  - Die **zweite Katalog-Auswahl** ist weg: weder das Auswahlfeld „🧰 Gerät aus Katalog
    hinzufügen …" über der Liste (Anlagenprüfung) noch das Feld „🧰 Gerät aus Ex-Katalog"
    in jeder Gerätekarte.
- **Ein einziger Weg:** Geräte werden im Tab **„🧰 Geräte-Katalog"** per Haken hinzugefügt und
  landen – je nach Zuordnung (ortsveränderlich / ortsfest) – automatisch im richtigen Protokoll.
  Ein Hinweistext in beiden Protokollen weist darauf hin.

## [1.19.0] — 2026-07-18
### Neu
- **Filter im Geräte-Katalog.** Über der Katalogliste gibt es jetzt drei Knöpfe
  **„Alle" · „📋 ortsveränderlich" · „🏭 ortsfest (Anlage)"**. Damit lässt sich die Liste auf eine
  Prüfart eingrenzen – praktisch bei vielen Geräten. Der Filter wirkt zusammen mit der Suche und mit
  „➜ Alle sichtbaren in Prüfliste" (es werden nur die aktuell angezeigten Geräte übernommen).

---

## [1.18.0] — 2026-07-18
### Neu
- **Geräte-Katalog speist jetzt beide Prüfarten.** Jedes Katalog-Gerät hat eine **Zuordnung**
  (**📋 ortsveränderlich** oder **🏭 ortsfest (Anlage)**). Beim Setzen des Hakens erscheint das Gerät
  **sofort im richtigen Tab** – ortsveränderlich im Tab „Ortsveränderlich", ortsfest in der
  „Anlagenprüfung". So werden beide Tabs zentral und ausschließlich aus dem Gerätekatalog gefüttert.
- **Zuordnung direkt umstellbar** – in jeder Katalogzeile per Auswahl; ist das Gerät bereits in einer
  Prüfliste, wandert es automatisch in den anderen Tab.
- **Import/Export** kennt jetzt die Spalte **„Zuordnung"** (Werte „ortsfest" bzw. „ortsveränderlich";
  ohne Angabe → ortsveränderlich). Die Katalog-Sicherung (CSV) enthält die Zuordnung mit.

## [1.17.4] — 2026-07-17
### Geändert
- **Update lädt jetzt das komplette Paket (Windows-ZIP)** statt nur der HTML-Datei. Der grüne Band-Button
  heißt jetzt **„⬇️ Update-Paket laden"** und lädt das vollständige Release-ZIP
  (`Pruefprotokoll-Elektro-Windows.zip`: Programm-HTML + Starter + LIESMICH + version.json + CHANGELOG +
  LICENSE) in den Download-Ordner. Anleitung im Programm: **1.** entpacken, **2.** Dateien in den
  bisherigen Programm-Ordner kopieren und ersetzen (gleicher Ordner/Pfad → gespeicherte Eingaben/Kunden
  bleiben erhalten), **3.** `Prüfprotokoll Elektroprüfung.html` neu öffnen.
- ZIP-Download-Link wird direkt aus dem GitHub-Release gezogen (Asset `…-Windows.zip`), mit konstruierter
  Fallback-URL. Hinweistexte (Lizenz-Dialog, LIESMICH.txt, öffentliches README) entsprechend angepasst.

---

## [1.17.3] — 2026-07-17
### Geändert
- **„➜ ins Protokoll" gilt jetzt für beide Messarten:** Wenn du im Kundenstamm einen Kunden mit
  **„➜ ins Protokoll"** übernimmst, werden seine Daten (Firma/Name, Adresse, Kontakt, Anlage) sowohl
  ins **ortsveränderliche** Protokoll als auch in die **ortsfeste Anlage** übernommen – nicht mehr nur
  in die ortsveränderliche Seite. Hinweistext im Kundenstamm entsprechend angepasst.

---

## [1.17.2] — 2026-07-17
### Geändert
- **Anlagen-Tab (ortsfest):** Der Button **„➕ Leeres Gerät"** sitzt jetzt **unter** der Geräteliste
  (statt darüber) – genau wie auf der ortsveränderlichen Seite. Der Katalog-Auswahl-Dropdown bleibt
  oben. Reine Anordnungsänderung, keine Auswirkung auf gespeicherte Daten.

---

## [1.17.1] — 2026-07-17
### Behoben
- **Update-Loop behoben** („installiert, findet aber immer wieder dieselbe neue Version"). Ursache: der
  In-App-Updater lud die neue Datei über `raw.githubusercontent.com`, dessen CDN **~5 Minuten veraltet**
  ist und Cache-Buster ignoriert – so wurde bei schnell aufeinanderfolgenden Versionen teils die **alte**
  Datei erneut installiert, während die Update-Prüfung (frische Releases-API) weiter die neue Version fand.
  - Der Updater lädt jetzt über die **GitHub-Contents-API** (immer aktueller Stand), nur als Fallback noch
    über das CDN.
  - **Sicherung gegen Endlos-Update:** Vor dem Ersetzen wird geprüft, dass die geladene Datei **wirklich
    neuer** ist als die laufende. Ist sie es (noch) nicht, bricht das Update mit klarem Hinweis ab
    („Server-Verzögerung – in 1–2 Minuten erneut") statt dieselbe Version wieder einzuspielen.
  - Ein evtl. hängengebliebenes Update-Band verschwindet, sobald die Version aktuell ist.

## [1.17.0] — 2026-07-17
### Geändert
- **Anlagenprüfung (ortsfest) vereinheitlicht.** Der Abschnitt **„Auftrag & Beteiligte" ist jetzt
  identisch** zur ortsveränderlichen Prüfung (gleiche Felder + Reihenfolge, inkl. Kundenstamm-Auswahl
  und Prüfnorm). Die anlagenspezifischen Objektdaten (Art, NIS-Nr., Kostenstelle, Standort, Koordinaten)
  stehen in einem eigenen Block **„Anlagen-Objekt"**.
- **Geräte der Anlage wie bei ortsveränderlich.** Statt fest vorbelegter Pumpen/Messtechnik/Betriebsmittel
  gibt es jetzt eine **generische Geräte-Liste** – **nichts ist mehr vorausgefüllt**. Geräte werden aus dem
  **Geräte-Katalog** ausgewählt (gilt jetzt für **beide** Protokolltypen) oder leer hinzugefügt; jedes Gerät
  wird einzeln geprüft (R_PE · R_ISO · I_PE · Sicht/Funktion · Mess-Schritte). **Bestehende Anlagen-Daten
  (Pumpen etc.) werden beim Update automatisch in die neue Geräte-Liste übernommen.**
- **RISO auf den Geräte-Messbereich begrenzt.** Wird ein Wert **über** dem Messbereich des Prüfgeräts
  eingegeben, zeigt das Protokoll **„≥ <Messbereich>"** (z. B. „≥ 300"), statt einen Wert, den das Gerät
  gar nicht messen kann. Beim Verlassen des Feldes wird der Eingabewert entsprechend gekappt.

## [1.16.0] — 2026-07-17
### Neu
- **Prüfgerät-Auswahl als Dropdown mit Favoriten.** Statt Freitext gibt es jetzt eine Auswahlliste
  gängiger Gerätetester/Prüfgeräte (Gossen Metrawatt SECUTEST/PROFITEST, Benning ST 7xx / IT,
  Fluke 6200/6500/166x, Megger PAT/MFT, Bender, Kyoritsu, Beha-Amprobe, Chauvin Arnoux, HT).
  Über **„🔧 Prüfgeräte verwalten"** lassen sich mit ⭐ **Favoriten** setzen (nur diese erscheinen im
  Dropdown) und **eigene Geräte** ergänzen. Gilt für ortsveränderliche **und** Anlagen-Prüfung.
### Geändert
- **RISO „≥" jetzt geräteabhängig:** Jedes Prüfgerät hat einen hinterlegten **RISO-Messbereich (MΩ)**.
  Das „≥" wird nur noch gesetzt, wenn der Messwert **den Messbereich erreicht/übersteigt** (z. B.
  SECUTEST bis 300 → „≥ 300"; Megger PAT420 bis 2000 → erst ab 2000). Darunter erscheint der **echte
  Messwert** ohne ≥. Ist kein Prüfgerät gewählt, gilt 500 MΩ als Schwelle.
- Die Prüfgeräte-/Favoritenliste wird im **Komplett-Backup** mitgesichert (Rechnerwechsel).

## [1.15.1] — 2026-07-17
### Geändert
- **Isolationswiderstand (R_ISO):** Bei Feldern mit „größer-gleich"-Grenzwert (R_ISO bei
  Geräten und bei Pumpen/Aggregaten der Anlagenprüfung) wird jetzt automatisch das Zeichen
  **„≥"** vor den eingetragenen Wert gestellt — sowohl im Eingabefeld (sobald ein Wert
  eingetragen ist) als auch im gedruckten Protokoll (z. B. „≥ 300 MΩ"). Leere Felder bleiben
  unverändert. Der gespeicherte Zahlenwert und die automatische Grenzwert-Bewertung (Ampel)
  bleiben davon unberührt.

## [1.15.0] — 2026-07-17
### Neu
- **Ortsfeste Anlagenprüfung nach DIN VDE 0105** als eigener Bereich. Oben gibt es jetzt zwei
  getrennte Protokoll-Tabs: **„📋 Ortsveränderlich"** (wie bisher: DGUV V3 · VDE 0701-0702) und
  **„🏭 Anlagenprüfung"** (DIN VDE 0105-100). Beide werden **komplett getrennt** gespeichert und
  gedruckt.
- Die Anlagenprüfung bildet die übliche Prüf-Vorlage ab: **Checklisten** (Dokumentation/Kennzeichnung,
  EVU-Zählung, Erdung/Blitzschutz, Schaltschrank), **Pumpen/Aggregate flexibel** – jedes Gerät
  einzeln, mit Motorschutz, Isolationswert (Riso), Pumpenschaltung und Temperaturüberwachung –
  sowie **Messtechnik** und **Steckdosen/Beleuchtung/sonstige Betriebsmittel**. Alle Bereiche sind
  frei erweiterbar (Positionen/Geräte hinzufügen und entfernen).
- **Anlagen-Stamm mit Standort-Koordinaten:** Standorte (Name, Art, Kostenstelle, NIS-Nr.,
  Koordinaten) lassen sich verwalten und **per CSV/Excel importieren**. Im Protokoll wählt man die
  Anlage aus – Name und Koordinaten werden automatisch übernommen.
- **Mini-Karte** aus den Koordinaten (DMS oder Dezimal): Koordinaten-Anzeige, Links zu
  OpenStreetMap/Google Maps und eine einblendbare Kartenvorschau.
### Geändert
- Bei den **ortsveränderlichen** Betriebsmitteln ist **ZLPE** (Kurzschlussstrom) aus den
  Mess-Schritten entfernt – es gehört zur ortsfesten Anlagenprüfung. Vorhandene RISO-Messungen
  bleiben unverändert.

## [1.14.0] — 2026-07-16
### Neu
- **Zeitlich begrenzte Lizenzen (Miete/Abo möglich).** Im Lizenz-Werkzeug lässt sich jetzt beim
  Erzeugen eines Schlüssels die **Gültigkeitsdauer** wählen: **dauerhaft**, **7 / 30 / 365 Tage**
  oder **frei** (beliebige Anzahl Tage bzw. ein festes Enddatum). Die Dauer steckt fälschungssicher
  im signierten Schlüssel.
- Im Programm zeigt der Bereich **„🔑 Lizenz & Updates → ① Lizenzschlüssel“** jetzt an, bis wann die
  Lizenz gilt (z. B. „gültig bis 31.12.2026“). Läuft die Frist in **21 Tagen oder weniger** ab,
  erscheint ein deutlicher Hinweis mit den verbleibenden Tagen.
- **Nach Ablauf** schaltet die App automatisch wieder in den **Testmodus** und zeigt oben ein
  rotes Band „Lizenz abgelaufen“. Für eine Verlängerung stellt der Anbieter einfach einen neuen
  Schlüssel mit neuem Ablauf aus.
- Bereits ausgegebene, dauerhafte Schlüssel (bisheriges Format) bleiben **unverändert gültig**.

## [1.13.0] — 2026-07-16
### Neu
- **Handy- & Kleinbildschirm-tauglich (responsiv).** Das Programm passt sich jetzt an
  Smartphones und kleine Monitore an: auf schmalen Displays werden die Formulare **einspaltig**
  mit großen Tippfeldern, Kopf- und Kartenränder sind kompakter, und die Werkzeugleiste oben
  **klebt nicht mehr** am Rand (sie scrollt mit), damit sie umgebrochen nicht den halben
  Bildschirm verdeckt. Gespeichert wird ohnehin automatisch. Die Dialoge (Hilfe, Backup,
  Lizenz) passen jetzt sauber auf schmale Bildschirme. Der Druck/PDF bleibt unverändert.

## [1.12.0] — 2026-07-15
### Neu
- **Kompaktes PDF / Druck als Tabelle.** Die geprüften Betriebsmittel werden beim Drucken
  jetzt als **schlanke Tabelle** ausgegeben (eine Zeile pro Gerät) statt als große Karten.
  Damit passen **viele Geräte auf eine Seite** — bei hunderten Geräten wird das Protokoll
  nicht mehr riesig. Mess-Schritte (RISO/ZLPE) erscheinen als kompakte Zusatzzeile unter dem
  jeweiligen Gerät, damit nichts verloren geht. Die Tabellen-Kopfzeile wird auf jeder Seite
  wiederholt; Zeilen brechen nicht mitten über den Seitenrand.
- Am Bildschirm bleibt alles wie gewohnt (bearbeitbare Geräte-Karten) — die kompakte Tabelle
  erscheint **nur** im Druck/PDF.

## [1.11.2] — 2026-07-15
### Behoben
- **PDF robust bei langen Namen/Anschriften.** Lange Kundennamen, Anschriften und
  Bezeichnungen wurden im Druck abgeschnitten; leere Felder zeigten ihren Platzhalter. Jetzt
  werden alle Feldwerte als umbrechender Text gedruckt (leer → „—"), und es druckt nur der
  Protokoll-Tab (Kundenstamm/Katalog bleiben außen vor).

## [1.11.1] — 2026-07-15
### Behoben
- Obere Leiste wieder **einreihig** — Knopf-Label „Hilfe / Rechtliches" auf „Hilfe" gekürzt,
  damit die Leiste bei ~1240 px nicht umbricht.

## [1.11.0] — 2026-07-15
### Neu
- **Ein-Klick-Update in-place** — der Update-Knopf ersetzt die laufende Datei direkt und lädt
  neu; Kundendaten und Gerätebindung bleiben erhalten. Fallback auf Download, falls der
  Browser das direkte Ersetzen nicht kann.
- **Auto-Update-Prüfung alle 5 Minuten** (statt 1×/Tag) plus Sofort-Prüfung, wenn der Rechner
  wieder online geht oder das Tab wieder aktiv wird.
- **Leiser Offline-Hinweis** in der oberen Leiste, verschwindet automatisch bei Verbindung.

## [1.10.0] — 2026-07-15
### Geändert
- **Lizenz v3 — Geräte-Bindung (Node-Lock).** Ein Lizenzschlüssel gilt nur noch auf **dem
  Gerät**, dessen Geräte-Code beim Signieren verwendet wurde. Die App zeigt einen Geräte-Code;
  Kunde schickt Name + Code, erhält einen passenden Schlüssel. Alte v2-Schlüssel (nur Name)
  sind damit ungültig.

## [1.9.1] — 2026-07-15
### Geändert
- **Lizenz nicht mehr im Backup.** Beim Rechnerwechsel muss die Lizenz neu eingegeben werden
  (Vorstufe zum Schutz gegen Doppelnutzung).

## [1.9.0] — 2026-07-15
### Neu
- **Tab-Navigation** statt langer Scroll-Seite: **📋 Protokoll**, **👥 Kundenstamm**,
  **🧰 Geräte-Katalog** — jeweils mit Live-Zähler. Der Druck betrifft weiterhin nur das
  Protokoll.

## [1.8.5] — 2026-07-15
### Geändert
- **Komplett-Backup** wandert in die obere Leiste (Knopf **🗄️ Backup** mit Erklär-Dialog).

## [1.8.4] — 2026-07-15
### Behoben
- Prüffirma war mit einem echten Firmennamen vorbelegt → jetzt leerer Default mit generischem
  Platzhalter (keine Fremd-Daten in der Kundenversion).

## [1.8.3] — 2026-07-15
### Neu
- **Datensicherung (Rechnerwechsel & Backup).** Ein Knopf sichert **alle** Daten (Protokoll,
  Kundenstamm, Katalog) in **eine** Datei und spielt sie auf einem neuen Gerät wieder ein.

## [1.8.2] — 2026-07-15
### Behoben
- **Editions-spezifische Speicher-Schlüssel.** Die Kundenversion nutzt eigene Speicher-Namen
  (`*_kunde_v1`) und startet garantiert leer, statt versehentlich Autor-Altdaten aus dem
  Browser anzuzeigen.

## [1.8.1] — 2026-07-15
### Behoben
- **Geräte-Katalog der Kundenversion startet leer.** Der Autor-Seed (Ex-Beispieltabellen)
  wird beim Bauen der Kundenversion vollständig entfernt; der Kunde füllt seinen Katalog per
  CSV/Excel-Import selbst.

## [1.8.0] — 2026-07-15
### Geändert (Sicherheit) ⚠️
- **Fälschungssichere Lizenz v2 (ECDSA P-256 / Signatur).** Die Kundendatei enthält nur noch
  den **öffentlichen** Schlüssel und kann Lizenzen nur **prüfen**, nicht mehr erzeugen.
  Schlüssel entstehen ausschließlich im separaten Autor-Werkzeug mit dem privaten Schlüssel.
  Die ausgelieferte Kundendatei kann Lizenzen nur **prüfen**, niemals erzeugen.

---

_Ältere interne Stände (< 1.8.0) sind aus Sicherheitsgründen nicht mehr im Umlauf und werden
hier nicht weitergeführt._
