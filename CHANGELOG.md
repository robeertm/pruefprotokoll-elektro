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

## [1.76.0] — 2026-12-26
### Hinzugefügt
- **Rückweg auf die vorherige Fassung.** Beim Update legt das Programm – wo der Browser das Lesen der eigenen Datei erlaubt – eine Kopie
  `…_vorherige-Fassung-v1.x.html` in den Download-Ordner. Erlaubt der Browser das nicht (bei Doppelklick-Dateien häufig), sagt das Programm
  ehrlich, die alte Datei **umzubenennen statt zu überschreiben**. In der neuen Fassung steht unter „Lizenz & Updates“ der Hinweis
  **„Zurück zu v1.x?“** mit Link zum Paket dieser Fassung (solange sie veröffentlicht ist).
- Daten werden beim Zurückgehen nie umgebaut oder zurückgeschrieben: Die ältere Fassung liest nur die ihr bekannten Felder, Neueres bleibt stehen.
  Neu gespeichert wird nur die Nummer der vorherigen Fassung (ein Merker, kein Kundendatenfeld). Prüfstand `test-updater.mjs` Abschnitt 6.
## [1.75.0] — 2026-12-26
### Geändert
- **Verständliche Meldungen.** Fehler- und Hinweistexte stehen jetzt an einer Stelle (`src/kern/meldungen.js`) – je Fall ein kurzer Satz und ein Schritt, was zu tun ist.
  Rohe Browser-Meldungen (zum Beispiel zu vollem Speicher oder unlesbaren Dateien) erscheinen nicht mehr im Programm; technische Einzelheiten stehen nur noch
  in der Konsole des Browsers. Umgestellt sind das Einspielen von Sicherungen, die Wahl des Sicherungsordners sowie das Einlesen von Excel-/CSV-Dateien
  (Kunden, Geräte-Katalog, Anlagen), Firmenlogo und Kundenliste laden. Gespeicherte Daten und Schlüssel bleiben unverändert.
- Neuer Prüfstand `test-meldungen.mjs` (keine rohe Fehlermeldung im Nutzertext, jede Kennung angelegt).

## [1.74.0] — 2026-12-26
### Hinzugefügt
- **Hilfe bei Problemen ohne Datenabfluss.** In der Datensicherung gibt es den Abschnitt **„④ Hilfe bei Problemen“** mit dem Knopf
  **„🩺 Diagnose-Datei speichern“**. Die Datei enthält nur Technik: Fassung, Browser und Bildschirm, Speichergrößen je Gruppe und die
  letzten Fehler dieser Sitzung (höchstens 50, nur Art, Zeit, gekürzte Meldung ohne Anführungstexte und Pfade, Zeile/Spalte).
  **Nie enthalten:** Kundennamen, Adressen, Messwerte, Firmendaten, Lizenzschlüssel. Was drinsteht, zeigt der Dialog schon beim Öffnen als Liste;
  der genaue Dateiinhalt lässt sich dort ansehen. Das Programm sendet nichts selbst; die Datei wird von Hand weitergegeben. Der Knopf ist nie lizenz-gesperrt.
- **Speicherbalken.** Die Datensicherung zeigt, wie voll der Browser-Speicher ist. **Ab 80 %** erscheint ein ruhiger Hinweis (im Dialog und einmal je Sitzung
  als Band mit Knopf zur Datensicherung), noch bevor nichts mehr gespeichert werden kann.
- Daten, Schlüssel (`*_kunde_v1`) und Lizenzprüfung bleiben unverändert. Prüfstand `test-diagnose.mjs` (Tor-Punkt 5q3).

---

## [1.73.0] — 2026-12-26
### Neu
- **Zwei offene Fenster überschreiben nichts mehr.** Wer das Programm zweimal öffnet (Doppelklick auf die Datei, zweiter Tab), arbeitet
  in beiden Fenstern auf demselben Browser-Speicher. Bisher überschrieb das Fenster, in dem zuletzt gespeichert wurde, still die neueren
  Eingaben des anderen. Jetzt merkt sich jedes Fenster je Datenbereich (Protokoll, Ortsfeste, Ortsfeste EX, Kunden, Katalog, Prüfgeräte,
  Anlagen-Stamm, Firma) den Stand, den es gelesen oder selbst gespeichert hat, und vergleicht ihn vor jedem Speichern. Hat das andere
  Fenster inzwischen gespeichert, erscheint **„In einem anderen Fenster wurde gespeichert“**: dieses Fenster speichert nicht mehr, bis
  du entscheidest – **„🔄 Neu laden“** holt den neueren Stand, **„👁 Nur ansehen“** lässt das Fenster offen (oben ein Band „Nur Ansicht“
  mit „Neu laden“, weiter ohne Speichern). Der Hinweis kommt sofort, wenn das andere Fenster speichert, spätestens beim Zurückwechseln
  oder beim nächsten Speicherversuch; dann steht dabei, dass die letzte Änderung nicht gespeichert wurde. Gilt auch beim Öffnen als
  Datei (file://) in Safari, Chrome und Edge. Merker wie der aktive Reiter lösen nichts aus, Öffnen und Neuladen auch nicht. Es gibt
  keinen neuen Speicherschlüssel; Sicherungsdateien und gespeicherte Altstände bleiben unverändert.
  Prüfstände: `test-zwei-fenster.mjs` (Tor 5x), `test-zwei-fenster-browser.py` (WebKit/Chromium, file:// und http://, Abnahme).


---

## [1.72.0] — 2026-12-26
### Hinzugefügt
- **Sicher aktualisieren.** Beim Klick auf das grüne Update-Band zeigt das Programm zuerst **„Was ist neu“** (Änderungstext der neuen Fassung aus
  dem Release, sonst aus dem CHANGELOG). Der Knopf **„🛡️ Sichern und Update laden“** legt erst eine Sicherungsdatei
  (`…_vor-Update-v…`) in den Download-Ordner – bei eingerichtetem Sicherungsordner zusätzlich dort – und lädt danach das Update-Paket.
  Misslingt die Sicherung, wird das Paket nicht geladen (nur ausdrücklich über „Update trotzdem laden“). Ohne gespeicherte Daten entfällt die Sicherung.
- **Hinweis zum Speicherort.** Der Update-Dialog sagt, dass die neue Datei in denselben Ordner gehört; an einem anderen Ort ist das Programm
  zunächst leer. Der Start-Dialog für leere Browser erklärt das ebenfalls und bietet – wenn der Sicherungsordner noch bekannt ist – die neueste
  Sicherung daraus mit einem Knopf zum Einspielen an; sonst „Sicherung wiederherstellen“ bzw. Ziehen ins Fenster.
- Lizenzprüfung und Datenformat der Sicherung bleiben unverändert. Prüfstand `test-update-sicher.mjs` (Tor-Punkt 5d3).

---

## [1.71.0] — 2026-12-25
### Neu
- **Tablet-Feinschliff beim Messen.** Die Bildschirm-Tastatur und die klebende obere Leiste verdecken das angetippte Feld nicht mehr:
  das Programm schiebt es in den freien Bereich und lässt die Seite so weit scrollen, dass auch das letzte Feld frei steht.
- **Keine Zoom-Sprünge am iPad.** Alle Eingabefelder haben auf Touch-Geräten mindestens 16 Punkt (bisher nur bis 640 px Breite),
  auch in der Stromkreistabelle der Ortsfesten Anlagen.
- **Stromkreistabelle am Tablet.** Die Spalte „Nr.“ bleibt beim seitlichen Wischen stehen; am Touch-Gerät ist die Tabelle für die
  größere Schrift breiter. Eingaben, Berechnung und Ausdruck sind unverändert.

## [1.70.0] — 2026-12-25
### Neu
- **Bestandskunden übernehmen: Kundenliste aus Excel oder CSV einlesen.** Im Kundenstamm gibt es den Knopf **„📥 Kundenliste importieren (Excel/CSV)“**.
  Gelesen werden **.xlsx**, **.csv**, **.txt** und **.tsv**: der Trenner (Semikolon, Komma, Tabulator) wird erkannt, Umlaute bleiben heil – Dateien
  in UTF-8 genauso wie das typische Windows-Format von Excel („CSV“, Windows-1252). Die **Spalten** (Firma/Name, Kundennummer, Straße, PLZ, Ort,
  Ansprechpartner, Telefon, E-Mail) werden aus den Kopfzeilen **vorgeschlagen** und lassen sich je Feld ändern; ohne Kopfzeile geht es nach fester
  Reihenfolge. Die **Vorschau** zeigt die ersten 10 Kunden mit Status „neu“ oder „Dublette“. **Dubletten** erkennt das Programm an der
  Kundennummer, sonst an Name + PLZ (Groß-/Kleinschreibung und Umlaute egal, auch doppelte Zeilen in der Datei); bei Dubletten wählst du
  **überspringen** (Bestand bleibt unverändert) oder **aktualisieren** (nur gefüllte Felder der Datei überschreiben; Notiz und Anlage bleiben).
  Erst „Importieren“ ändert den Kundenstamm; **„↩ Rückgängig“** nimmt den ganzen Import zurück (Kundenstamm wieder byte-gleich wie vorher).
  Postleitzahlen, bei denen Excel die führende Null abgeschnitten hat (1139), werden auf fünf Stellen ergänzt (01139). Neues Feld **Kundennummer** im
  Kundenformular. Der bisherige Weg „Kunden laden (Datei)“ mit der programmeigenen Datei bleibt unverändert; das Archiv wird nicht verändert.
  Prüfstände: `test-kunden-import.mjs` (Tor 5u), `test-kunden-import-browser.py` (WebKit/Chromium, Abnahme), Beispieldateien unter `testdaten/`
  (erfundene Daten).

---

## [1.69.1] — 2026-12-25
### Intern
- **Altdaten-Prüfstand als festes Tor.** Gespeicherte Stände und Sicherungsdateien der Fassungen 1.40, 1.50, 1.56 und 1.60 müssen in jeder
  neuen Fassung verlustfrei öffnen (Ortsveränderlich, Ortsfeste, Ex, Kunden, Katalog, Prüfgeräte, Eigene Firma): jeder Wert des Datensatzes ist
  danach gleich da, nichts verschwindet, Laden → Speichern → Laden ändert nichts. Die Prüfdaten liegen unter `tests/altdaten/` (erfundener
  Datensatz, aus den Git-Ständen erzeugt, keine Kundendaten); Prüfstand `test-altdaten.mjs`, Tor-Punkt 5d2. Am Programm ändert sich nichts.

---

## [1.69.0] — 2026-12-25
### Geändert
- **Kundenpaket ehrlich zum iPad.** Die LIESMICH im Paket und die Kundenbeschreibung haben jetzt den Abschnitt „Systemvoraussetzungen“:
  Windows, macOS und Linux mit aktuellem Browser; am iPad/iPhone öffnet die Dateien-App die Datei ohne Skripte (leere Seite) – dort
  derzeit keine Unterstützung, ohne Versprechen. Am Programm selbst ändert sich nichts außer der Tippfläche unten.
- **Sicherungsdialog:** der Link „Mehr in der Hilfe“ ist am Touch-Gerät und in schmalen Fenstern jetzt mindestens 44 px hoch.

---

## [1.68.0] — 2026-12-25
### Neu
- **Lange Gerätelisten bleiben bedienbar (Ortsveränderlich).** Ab 6 Geräten erscheint über der Liste eine **Suche** (Inventar-Nr., Bezeichnung, Ort –
  mehrere Wörter, Groß-/Kleinschreibung egal) und **Filter „Alle / Offen / Mangel / Bestanden“** mit Zählern. Ab 25 Geräten sind die Karten
  **eingeklappt** (eine Zeile: Nr., Ergebnis, Inventar-Nr. · Bezeichnung · Ort); ein Klick auf die Zeile oder auf „Gerät Nr.“ öffnet bzw. klappt ein,
  „Alle einklappen“ räumt auf. Nur geöffnete Karten werden voll gezeichnet – 300 bis 500 Geräte bleiben auch am Tablet flüssig.
  **„⏭ Nächstes offenes Gerät“** springt zum nächsten noch nicht fertig geprüften Gerät, öffnet es und setzt den Cursor ins erste Messfeld.
  Die Schnellerfassung per Enter öffnet beim Weiterspringen die nächste eingeklappte Karte selbst. Suche und Filter blenden nur aus: Reihenfolge,
  Lfd. Nr., Messwerte und Druck bleiben unverändert, nichts wird zusätzlich gespeichert. Kleine Listen sehen aus wie bisher.
  Prüfstand: `test-liste-browser.py` (400 Geräte, WebKit und Chromium, Klickzeit unter 300 ms).

---

## [1.67.0] — 2026-12-25
### Neu
- **Jede Druckseite ist zuordenbar.** In allen drei Protokollen (Ortsveränderlich, Ortsfest, Ex) steht oben auf **jeder** Seite eine
  Kennzeile mit Protokollart, Anlage, Kunde, Prüfdatum und Dokumenten- bzw. Protokoll-Nr. (unter dem Firmenkopf, falls eingeschaltet).
  Lose Blätter eines langen Protokolls bleiben so zuordenbar. Fehlende Angaben fallen weg, nie „· ·“.
- **„Seite X von Y“ in allen Protokollen.** Bisher hatte nur das Ex-Protokoll Seitenzahlen; jetzt stehen sie in allen drei Ausdrucken
  unten rechts im Seitenrand (Chrome, Edge). Safari setzt diese Randfelder nicht: dort trägt die Kennzeile jede Seite, die Seitenzahl
  liefert im Druckdialog „Kopf- und Fußzeilen drucken“.
### Verbessert
- **Saubere Seitenumbrüche.** Ein Gerät bleibt mit seinen Zusatzzeilen (Mess-Schritte, Grenzwerte, Hinweis) auf einer Seite, ein
  Stromkreis im Anhang mit allen Außenleitern (L1–L3, DC) ebenso; Überschriften stehen nie allein unten auf einer Seite, Unterschriften
  und die Hinweiszeile werden nie geteilt. Der Tabellenkopf wiederholt sich wie bisher auf jeder Folgeseite.
- Der Ex-Ausdruck nutzt dieselbe Kennzeile wie die anderen Protokolle; sein Inhalt bleibt unverändert.
  Prüfstand: `test-pdf-druck.py` prüft Kennzeile und Seitenzahl auf jeder Seite aller drei Protokolle und dass kein Stromkreis und
  kein Gerät über einen Umbruch geteilt wird.

## [1.66.0] — 2026-12-25
### Neu
- **Erststart: „In 4 Schritten zum ersten Protokoll“.** Solange noch etwas fehlt, zeigt das Programm oben eine Karte mit vier Schritten:
  ① eigene Firma, ② Prüfer/in und Prüfgerät, ③ erster Kunde, ④ erstes Gerät. Jeder Schritt hat einen Knopf, der direkt an die richtige
  Stelle springt. Die Häkchen werden bei jedem Zeichnen aus den vorhandenen Daten abgeleitet und nie gespeichert – nach einer
  Wiederherstellung aus der Sicherungsdatei stimmen sie sofort. Mit „Später“ wird die Karte ausgeblendet; über die Hilfe
  („Erste Schritte anzeigen“) und den Willkommen-Dialog beim ersten Start ist sie wieder da. Sind alle Schritte erledigt, verschwindet sie von selbst.
  Sie erscheint nie im Ausdruck. Die Erklärungen stehen weiter nur in der Hilfe; die Karte verlinkt dorthin.
- **Leere Listen mit Knopf:** Kundenstamm, Geräte-Katalog und die Stromkreise der Ortsfesten zeigen bei leerer Liste neben dem Hinweis
  gleich den Knopf zum ersten Eintrag.
- Neuer Prüfstand `test-erststart.mjs` (Tor 5u2).

## [1.65.0] — 2026-12-25
### Neu
- **Ortsfeste: Abschaltbedingung nach Netzsystem.** Das in Abschnitt 3 gewählte Netzsystem (TN-C, TN-S, TN-C-S, TT, IT) fließt
  jetzt in die Bewertung der Stromkreise ein:
  - **TN-System:** I_k ≥ I_a wie bisher für Leitungsschutzschalter B/C/D/K/Z, neu auch für **Schmelzsicherungen gG** (Art „gG“,
    „gG16“, „NH gG“, „gL/gG“). Die Abschaltströme stammen aus DIN VDE 0100-600 Anhang NB, Tabelle NB.1 (U₀ 230 V), z. B. gG 16 A:
    107 A bei 0,4 s und 65 A bei 5 s. Je Stromkreis wählbar: Endstromkreis 0,4 s oder Verteiler 5 s; automatisch gilt bis 63 A
    die kurze Zeit (über 32 A mit Hinweis), darüber 5 s.
  - **TT-System mit RCD:** geprüft wird R_A · IΔN ≤ U_L (R_A = Erdungswiderstand R_E aus Abschnitt 6). Ein kleiner Kurzschlussstrom
    macht den Stromkreis nicht mehr rot, denn abschalten muss hier die RCD; I_k gegen I_a steht nur noch als Information da.
    Ohne RCD gilt I_k ≥ I_a mit 0,2 s bzw. 1 s (gG nach Tabelle NB.2).
  - **Fehlende Angaben** (Art, Nennstrom, Betriebsklasse, Tabellenwert, IΔN, R_A) ergeben einen Hinweis statt eines Mangels; der
    Wert zählt dann nicht als bewertet. RCD im TN-C-System wird als Warnung genannt.
  - Der Ausdruck nennt unter dem Anhang die Abschaltbedingung des Netzsystems; IΔN ist rot, wenn R_A · IΔN zu groß ist.
  - Alle Werte sind ein Vorschlag der Software, ohne Gewähr; im Einzelfall gilt die Kennlinie des Herstellers.
### Unverändert
- Protokolle **ohne gewähltes Netzsystem** und im **IT-System** werden genau wie bisher bewertet (nur Leitungsschutzschalter,
  Schmelzsicherungen unbewertet). Gespeicherte Protokolle öffnen ohne Verlust; die Bewertung der RCD-Typ-B-Zeilen (DC) bleibt gleich.

## [1.64.0] — 2026-12-25
### Neu
- **Mängelverwaltung im Kern.** Die Mängelliste mit Klasse A/B/C, Beschreibung, Maßnahme, Frist und „erledigt am/durch“ steht jetzt
  als gemeinsamer Baustein im Kern des Programms (`src/kern/maengel.js`, `src/kern/maengel-ui.js`) und nicht mehr im Ex-Teil. Jedes Modul
  kann sie nutzen: Ein Mangel hängt an einem Gerät, Stromkreis oder Betriebsmittel (und optional an einem Prüfpunkt) und liefert
  Zähler, Gesamtfrist, Hinweise (offener A-Mangel, ohne Frist, überfällig), Oberfläche und einen Druckblock „Mängelliste“.
  Die Module melden dem Kern nur ihre Haken (woher kommen automatische Mängel, wie wird gespeichert und neu gezeichnet).
- **Ex nutzt den Kern unverändert.** Der Reiter „Ortsfeste EX“ arbeitet mit dem Kern-Baustein; Daten, Dateien, Ausdruck und CSV bleiben
  Zeichen für Zeichen gleich, gespeicherte Altprotokolle (mit und ohne Mängel) öffnen verlustfrei. Der Schalter „Mängelliste, Fristen und
  Messwerte verwenden“ bleibt in der Vorgabe aus. Das Gesamtergebnis ist unverändert: Nur ein offener A-Mangel macht ein Betriebsmittel
  „nicht bestanden“.
- **Noch nicht in Ortsveränderlich und Ortsfeste eingebaut.** Dort kommt die Mängelliste mit einem späteren Eintrag (Ortsfeste); bis
  dahin ändert sich an diesen beiden Protokollen nichts.
- Prüfstände: neu `test-maengel-kern.mjs` (Kern ohne Ex und Vergleich Ex-Ausgaben gegen die Fassung 1.63.0), Grenzprüfer Regel R5
  „Mängel-Code nur im Kern“ (`scripts/modul-grenzen.py`, Prüfstand `test-modul-grenzen.py`).

## [1.63.0] — 2026-12-25
### Neu
- **PDF heißt sinnvoll.** Beim Drucken oder „Als PDF sichern“ schlägt der Browser jetzt **„Prüfprotokoll <Kunde> <Anlage oder Ort> <Prüfdatum>“**
  als Dateinamen vor (statt des Programmnamens), gleich für Ortsveränderlich, Ortsfest und Ex. Umlaute bleiben erhalten, Zeichen, die in
  Dateinamen nicht erlaubt sind, fallen weg; fehlende Angaben fehlen auch im Namen. Nach dem Druck steht wieder der normale Titel.
  Prüfstand: `test-druck-titel.mjs`.

## [1.62.0] — 2026-12-25
### Neu
- **„🗑️ Neu“ behält im Protokoll Ortsveränderlich die Prüferdaten.** Wie in den Protokollen Ortsfeste und Ex bleiben
  Prüffirma, Prüfer/in, Prüfgerät sowie Prüfanlass und Prüfnorm stehen; Kunde, Anlage, Datum, Bemerkung und alle Geräte
  beginnen leer. Wer viele Protokolle am Tag anlegt, tippt den Prüferkopf nicht mehr jedes Mal neu. Die Rückfrage nennt,
  was stehen bleibt, danach zeigt die Leiste „✓ Prüferdaten übernommen“. Der Kundenstamm bleibt wie bisher erhalten;
  gespeicherte Daten und Schlüssel sind unverändert.

## [1.61.0] — 2026-12-25
### Neu
- **Speicherfehler überall sichtbar.** Alle Eingaben (Protokolle Ortsveränderlich, Ortsfeste und Ex, Kundenstamm, Katalog,
  Prüfgeräte, Anlagen-Stamm, Firmendaten) werden über eine gemeinsame Speicherfunktion abgelegt. Wird nicht mehr gespeichert
  (Browser-Speicher voll, privater Modus, Speicher gesperrt), erscheint **einmal je Sitzung** ein ruhiges Band
  „Ihre Eingaben werden gerade nicht gespeichert“ mit dem Knopf **„Jetzt sichern“** (Datensicherung als Datei). Bisher meldete das nur der
  Reiter Ortsveränderlich. Die Ortsfeste- und Ex-Protokolle zeigen zusätzlich „⚠ nicht gespeichert“ in der Leiste. Gespeicherte
  Daten und Schlüssel bleiben unverändert.

## [1.60.0] — 2026-12-25
### Neu
- **Serienprüfung (Ortsveränderlich).** Neuer Knopf **„➕ Gerät“** legt ein leeres Gerät an (der Cursor steht in der Bezeichnung).
  **„⧉ Duplizieren“** an jeder Gerätekarte kopiert Bezeichnung, Standort, Typ, Schutzklasse, Leitungslänge, Leistung, Messverfahren
  und Einsatzbedingung hinter das Gerät; Sichtprüfung, Messwerte, Funktionsprüfung und Ergebnis bleiben leer. Die
  **Inventar-Nr. zählt hoch** (C0001 → C0002, führende Nullen bleiben, auch mitten im Text „H-07-X“ → „H-08-X“; ohne Ziffern
  kommt „-2“ dazu) und ist in der Liste nie doppelt. **„Anzahl gleicher Geräte“** legt n Kopien des letzten Geräts auf einmal an
  (bis 500).
- **Schnellerfassung per Tastatur.** **Enter** springt von Messfeld zu Messfeld (Sichtprüfung, R_PE, R_ISO, I_PE, Berührungsstrom,
  Funktionsprüfung; nicht verlangte Felder „n. v.“ werden übersprungen), nach dem letzten Feld ins nächste Gerät und nach dem
  letzten Gerät auf „➕ Gerät“. **Umschalt+Enter** geht zurück, **Strg+Enter** dupliziert das Gerät. Auswahlfelder
  (Sichtprüfung, Funktion, Schutzklasse …) behalten nach der Auswahl den Cursor; bisher sprang er aus der Karte.
- **Prüffrist je Gerät.** Je Gerät eine **Einsatzbedingung** (Büro/Verwaltung, Gewerbe/Handel/Schule, Werkstatt/Fertigung,
  Baustelle/Außeneinsatz). Daraus schlägt das Programm eine Frist als **Vorschlag** vor (Richtwerte nach DGUV Information 203-071,
  als Daten mit Fundstelle; keine Vorgabe – die Frist legt die verantwortliche Elektrofachkraft fest). Das Feld **„Nächste Prüfung“**
  je Gerät ist frei änderbar; ein von Hand gesetztes Datum überschreibt das Programm nie. „Übernehmen“ setzt den Vorschlag wieder ein.
  Ändert sich das Prüfdatum, ziehen nur Datumswerte nach, die das Programm selbst vorgeschlagen hatte.
- **Datum „Nächste Prüfung fällig“ im Kopf** ist der Vorschlag „frühestes Gerätedatum“ und bleibt änderbar; ein von Hand
  eingetragenes Datum bleibt stehen, der Vorschlag steht dann als Hinweis mit Knopf „Übernehmen“ darunter.
- **Ausdruck und CSV:** Spalte „Nächste Prüfung“ im Ausdruck, sobald ein Gerät ein Datum hat (mit Hinweis, dass Fristvorschläge
  Richtwerte sind); die CSV bekommt hinten die Spalten „Einsatzbedingung“ und „Nächste Prüfung“, die bisherigen Spalten bleiben an ihrer Stelle.
- **Gespeicherte Protokolle** öffnen unverändert: ohne Einsatzbedingung und ohne Gerätedatum bleibt alles wie bisher, auch der Ausdruck
  (keine neue Spalte) und das von Hand eingetragene Datum „Nächste Prüfung fällig“.

## [1.59.1] — 2026-12-25
### Geändert
- **Hinweistexte ohne einzelne Restwörter:** Kurze Hinweise werden am Bildschirm gleichmäßig auf ihre Zeilen verteilt, so dass keine
  Zeile nur aus ein, zwei Wörtern besteht (zum Beispiel das letzte „an.“ im Hinweis unter „Nächstes Gerät“).
- **Prüfnorm am Handy nicht mehr abgeschnitten:** Bei schmalen Bildschirmen (bis 560 Punkte) bricht der Normtext im Auswahlfeld
  „Prüfnorm / Grundlage“ auf zwei oder drei Zeilen um, statt am Rand abgeschnitten zu werden. Der gespeicherte Wert bleibt der volle Normtext.
### Unverändert
- Druck, PDF und alle gespeicherten Daten.

## [1.59.0] — 2026-12-25
### Geändert
- **Ortsveränderliche Betriebsmittel: Grenzwerte je Schutzklasse.** Die automatische Bewertung berücksichtigt jetzt die Schutzklasse.
  Isolationswiderstand R_ISO: SK I ≥ 1 MΩ, SK I mit Heizelementen ≥ 0,3 MΩ, SK II ≥ 2 MΩ, SK III ≥ 0,25 MΩ. Bisher galt für alle
  Geräte 1 MΩ; ein Gerät der SK II mit 1,5 MΩ galt dadurch fälschlich als bestanden, eines der SK III mit 0,5 MΩ als nicht bestanden.
- **Schutzleiterwiderstand nach Leitungslänge:** R_PE ≤ 0,3 Ω bis 5 m Leitung, je weitere volle 7,5 m + 0,1 Ω, höchstens 1 Ω
  (neues Feld „Leitungslänge“ in der Gerätekarte; leer = bis 5 m).
- **Schutzleiterstrom nach Heizleistung:** I_PE ≤ 3,5 mA, bei Heizgeräten über 3,5 kW 1 mA je kW, höchstens 10 mA
  (neues Feld „Heizleistung“; leer = ohne Heizelemente).
- **„bestanden“ nur bei vollständiger Prüfung:** Der Vorschlag „bestanden“ erscheint erst, wenn Sichtprüfung und Funktionsprüfung
  i. O. sind und alle für die Schutzklasse nötigen Messungen gültig im Grenzwert liegen (SK I: R_PE, R_ISO, I_PE; SK II: R_ISO und
  Berührungsstrom; SK III: R_ISO). Bisher ergab schon „Sicht i. O.“ allein „bestanden (Vorschlag)“. Unter jeder Gerätekarte steht,
  was noch fehlt; ein von Hand gewähltes Ergebnis bleibt die Entscheidung der Prüfperson und bekommt bei unvollständiger Prüfung
  einen Hinweis (auch im Ausdruck). Ein ungültiger Wert ergibt weiterhin nie „bestanden“.
- Die Geräte im Reiter „Ortsfeste“ werden unverändert bewertet.
### Neu
- **Berührungsstrom I_B** als Messfeld (≤ 0,5 mA): nötig bei SK II, bei SK I bewertet, wenn eingetragen. Bei SK II gibt es im Feld
  das Häkchen „keine berührbaren leitfähigen Teile“; dann gilt der Berührungsstrom als nicht verlangt.
- **Messungen, die für die Schutzklasse nicht gelten** (R_PE und I_PE bei SK II, zusätzlich der Berührungsstrom bei SK III),
  sind ausgegraut und als „n. v.“ gekennzeichnet; sie werden nicht bewertet, eingetragene Werte bleiben gespeichert.
- **Ausdruck:** neue Spalte „I_B (mA)“, „n. v.“ in nicht verlangten Spalten, eine Zusatzzeile mit den Grenzwerten des Geräts,
  wenn Leitungslänge oder Heizleistung sie verschieben, und eine Legende aller Grenzwerte mit Fundstelle.
- **CSV:** zusätzliche Spalten Leitungslänge, Heizleistung, Berührungsstrom und Hinweis zur Bewertung (hinten angefügt,
  die bisherigen Spalten bleiben an ihrer Stelle).
- **Gespeicherte Protokolle** öffnen unverändert. Ändert sich durch die neuen Regeln das automatische Ergebnis eines Geräts, nennt ein
  Hinweis-Band diese Geräte (vorher/jetzt) und die Geräte mit Handergebnis, deren Prüfung unvollständig ist. Messwerte und von Hand
  gewählte Ergebnisse ändert das Programm nie; der Knopf „Neue Bewertung übernehmen“ blendet den Hinweis aus.
- Mess-Schritte RISO aus dem Geräte-Katalog mit eigenen Grenzen gehen weiter vor.

## [1.58.0] — 2026-12-25
### Geändert
- **Ortsveränderliche Betriebsmittel: gültige Normen.** Das Protokoll nannte bisher die zurückgezogene DIN VDE 0701-0702:2008-06.
  Jetzt gelten **DIN EN 50699 (VDE 0702):2021-06** für die Wiederholungsprüfung und **DIN EN 50678 (VDE 0701):2021-02** für die Prüfung
  nach Instandsetzung oder Änderung. Die Prüfnorm-Auswahl, der Satz unter den Geräten, die Hinweiszeile am Ende des Ausdrucks,
  die Hilfe und die Fundstellen an den Messfeldern nennen die gültigen Ausgaben (nur Fundstelle und Ausgabe, keine Normtexte).
  Die Grenzwerte selbst bleiben in dieser Fassung unverändert; sie werden gesondert an die neuen Ausgaben angepasst.
### Neu
- **Prüfanlass je Protokoll** (Reiter „Ortsveränderlich“): „Wiederholungsprüfung“ oder „Prüfung nach Instandsetzung/Änderung“.
  Die Wahl bestimmt die Normzeile im Protokoll und im Ausdruck (Kopf mit Prüfanlass). Ein neues Protokoll beginnt mit
  „Wiederholungsprüfung“. Eine bewusst gewählte andere Grundlage (z. B. VDE 0100-600) wird vom Prüfanlass nie überschrieben.
- **Messverfahren je Gerät** für den Schutzleiter- bzw. Berührungsstrom: direkt, Differenzstrom oder Ersatzableitstrom (Auswahl in der Gerätekarte,
  zunächst „offen“). Das Verfahren steht als eigene Spalte „Verfahren I_PE“ im Ausdruck und als Spalte in der CSV-Datei. Es verändert keine Bewertung.
- **Altprotokolle behalten ihren Text.** Ein gespeichertes Protokoll mit der alten Normangabe öffnet unverändert und zeigt den Hinweis „Die Normangabe
  ist veraltet“ mit dem Knopf „Neuen Text übernehmen“ (ohne gespeicherten Prüfanlass je ein Knopf für beide Anlässe). Erst der Klick ändert die Normzeile;
  Geräte und Messwerte bleiben unberührt. Der Prüfanlass wird für Altprotokolle nie geraten.

## [1.57.0] — 2026-12-25
### Geändert
- **Ortsfeste: „i. O.“ nur bei vollständiger Prüfung.** Besichtigung und Erprobung zeigen erst „✅ i. O.“, wenn **jeder** Punkt
  bewertet ist („n. v.“ zählt als bewertet); vorher machte schon ein einziger Haken die ganze Liste „i. O.“. Solange Punkte fehlen,
  steht dort „– offen (n von 20)“. Ein Mangel gilt wie bisher sofort.
- **Gesamtergebnis „bestanden“ erst, wenn alles bewertet ist:** jeder Punkt von Besichtigung und Erprobung und **jeder Stromkreis**.
  Sonst bleibt es „noch nicht vollständig geprüft“ mit Zähler (z. B. „nicht bewertet: 2 von 12 Stromkreisen“), auch im Ausdruck.
  Ein von Hand gewähltes Gesamtergebnis bleibt wie bisher die Entscheidung der Prüfperson.
- **Isolationsprüfspannung je Stromkreis** (DIN VDE 0100-600, Tab. 6.1): unter R_ISO wählbar **250 V** (SELV/PELV, Mindestwert
  0,5 MΩ), **500 V** (Nennspannung bis 500 V, 1,0 MΩ) oder **1000 V** (über 500 V, 1,0 MΩ); Vorgabe 500 V. Bewertet wird mit dem
  Mindestwert der gewählten Spannung, alle drei Mindestwerte sind in Abschnitt 7 änderbar. Der Ausdruck nennt die gewählte Spannung
  (im Spaltenkopf, bei gemischten Spannungen je Zeile unter dem Messwert), die CSV hat dafür eine eigene letzte Spalte.
- **R_PE, R_LO und Potentialausgleich (R_PA) werden nur noch bewertet, wenn es eine Bewertung gibt:** Für diese Werte gibt es keinen
  festen Normwert. Ein eingetragener Wert wird dokumentiert; bewertet wird gegen einen selbst eingetragenen Grenzwert (Abschnitt 7,
  Vorschlag, leer = keine automatische Bewertung) oder von Hand. Ein R_PE-Wert allein macht einen Stromkreis deshalb nicht mehr
  „i. O.“ (ebenso Spannung oder Differenzstrom allein). Je Stromkreis gibt es dafür die Auswahl **„i. O. (von Hand)“ / „Mangel (von
  Hand)“**, im Abschnitt Messung eine Bewertung für Durchgängigkeit und Potentialausgleich. Werte über dem Grenzwert sind in Maske und
  Ausdruck rot markiert.
- **Gespeicherte Protokolle** öffnen verlustfrei: Stromkreise ohne Angabe gelten als 500 V geprüft (so wurden sie bisher gedruckt),
  ein selbst geänderter R_ISO-Grenzwert gilt weiter für 500 V. Ausdruck älterer Protokolle unverändert, auch die Zeilen für RCD Typ B
  (DC, DC je Außenleiter). Weil die Bewertung jetzt Vollständigkeit verlangt, kann ein älteres Protokoll mit unbewerteten Punkten
  oder Stromkreisen beim Öffnen „noch nicht vollständig geprüft“ zeigen statt „bestanden“.

## [1.56.4] — 2026-12-24
### Geändert
- **Das Programm nutzt immer die volle Fensterbreite.** Die bisherige Begrenzung bei 1560 Bildpunkten ist weg: Auf großen Monitoren
  (1920 Punkte und mehr) bleibt rechts und links kein leerer Streifen mehr, Kopfzeile, Werkzeugleiste, Reiter, Karten und Fußzeile
  füllen die ganze Breite. Alle fünf Bereiche haben jetzt denselben Seitenrand (mitwachsend von 12 bis 32 Punkten) und damit **eine
  gemeinsame linke und rechte Kante**; vorher saßen die Reiter wegen eines doppelten Randes weiter innen als die Karten.
- **Werkzeugleiste und Reiter bleiben ab 1200 Punkten Fensterbreite einzeilig.** Die sieben Reiter und alle Knöpfe der Leiste
  passen auch bei 1280 Punkten in eine Zeile; der Speicherstand kürzt sich notfalls mit „…“, statt umzubrechen.
- **Auswahlfeld „Prüfnorm / Grundlage“** hat jetzt genug Platz (eigene Rasterzeile, ab 1100 Punkten drei Spalten breit) und wird bei
  den langen Normtexten nicht mehr abgeschnitten; das Raster der Eingabefelder richtet sich nach der Fensterbreite aus, die Felder einer
  Reihe fluchten bündig. Die Kopfzeile hält ihren Untertitel auf lesbarer Zeilenlänge.
- **Hinweistexte besser lesbar:** mindestens 12,8 Punkte Schriftgröße und höchstens etwa 90 Zeichen je Zeile (vorher bis zu 280 Zeichen
  bei 11,5 Punkten). Der Fehlertext zu einem ungültigen Messwert belegt zwei Spalten und ist damit statt sechs bis sieben Zeilen nur
  noch zwei bis drei Zeilen hoch.
- **Stromkreis-Tabelle (Ortsfeste):** Wo sie breiter als das Fenster ist (unter etwa 1420 Punkten), steht jetzt ein Hinweis über der Tabelle
  („seitlich wischen bzw. scrollen“) und ein Schatten am Rand zeigt, dass weitere Spalten folgen; vorher scrollte sie ohne Hinweis.
  Die Listen der Prüfpunkte darüber laufen in frei fließenden Spalten, ohne halbleere letzte Reihe.
- **Ex-Prüflisten** laufen ab etwa 1700 Punkten Fensterbreite in zwei Spalten, Überschriften und Hinweise über die ganze Breite.
- **Hilfe- und Dialogfenster** sind bis 900 Punkte breit (vorher fest 680).
### Unverändert
- Ausdruck/PDF, gespeicherte Daten und alle Funktionen bleiben unverändert; geändert ist nur die Bildschirmdarstellung.

## [1.56.3] — 2026-12-24
### Intern
- **Module melden sich an einem Register an, das Programm bleibt gleich.** Jedes der drei Module (Ortsveränderlich, Ortsfeste,
  Ortsfeste EX) trägt sich jetzt selbst in ein gemeinsames Register ein: seinen Zustand, Speichern, Zeichnen, Drucken, Sichern,
  Laden, CSV, Neu, seinen Reiter, sein Lizenz-Modul und seine Besonderheiten (z. B. Ex-Kennzeichnung oder Vorsicherung auf der
  Gerätekarte). Der gemeinsame Teil fragt nur noch dieses Register, statt an vielen Stellen nach dem Protokoll zu verzweigen.
  Die Knöpfe der oberen Leiste (Drucken, Sichern, Laden, CSV, Neu) und die Hinweiszeile im Ausdruck laufen ebenfalls darüber.
  Am Programm, an den gespeicherten Daten und am Ausdruck ändert sich nichts.
### Geprüft
- Neuer Prüfpunkt im Tor „Modul-Grenzen“: Er wird rot, wenn ein Modul Teile eines anderen Moduls benutzt, der gemeinsame Teil
  ein Modul am Register vorbei aufruft, eine Verzweigung nach dem Protokoll außerhalb des Registers steht oder Drucken,
  Sichern bzw. CSV ohne Lizenzprüfung des eigenen Moduls laufen. Dazu ein eigener Prüfstand mit Gegenproben je Regel.
- Neuer Browser-Prüfstand (Chromium und WebKit) für alle drei Protokolle: Reiter, Gerätekarten, Kunde und Prüffirma,
  Drucken, Sichern, Laden, CSV und Neu je Reiter – mit gleichem Ergebnis wie in der Vorversion. Die Ausdrucke aller drei
  Protokolle sind Seite für Seite gleich geblieben.

## [1.56.2] — 2026-12-24
### Intern
- **Quelltext nach Modulen getrennt, das Programm bleibt gleich.** Der Quelltext liegt jetzt in Teildateien für den Kern und die
  drei Module (Ortsveränderlich, Ortsfeste, Ortsfeste EX), jeweils mit eigenen Dateien für Gestaltung, Seitenaufbau und Programmlogik.
  Daraus wird beim Bauen wieder genau die eine HTML-Datei zusammengesetzt, die offline per Doppelklick läuft. Am Programm, an den
  gespeicherten Daten und am Ausdruck ändert sich nichts: Die zusammengesetzte Datei ist Zeichen für Zeichen dieselbe wie vorher
  (bis auf die Versionsnummer).
### Geprüft
- Neuer Prüfpunkt im Tor „Quelle = Zusammensetzung“: Er wird rot, wenn die Programmdatei nicht genau aus den Teildateien entstanden ist.
  Dazu ein eigener Prüfstand mit Gegenproben (von Hand geänderte Datei, verwaiste oder doppelte Teildatei, falsch einsortierte Teile).

## [1.56.1] — 2026-12-24
### Behoben
- **Geräte-Katalog: kein stilles Löschen von Eingaben mehr.** Wer im Katalog den Haken eines Geräts wegnahm (oder bei einer Gruppe
  „alle aus“ drückte), entfernte bisher **alle Geräte dieses Typs samt Messwerten** aus der Prüfliste – ohne Rückfrage, in allen drei
  Listen (Ortsveränderlich, Ortsfeste, Ortsfeste EX). Jetzt gilt: Geräte **ohne Eingaben** gehen weiter ohne Rückfrage. Hat mindestens ein
  betroffenes Gerät Eingaben (Messwert, Bewertung, Bemerkung, Prüfliste, Mangel, Mess-Schritt, geänderte Bezeichnung …), fragt das Programm
  vorher mit **Anzahl und Namen** nach; **„Abbrechen“ ändert nichts**. Nach dem Entfernen steht **10 Sekunden lang ein Band „Rückgängig“**
  bereit, das die Geräte samt Werten an ihre alte Stelle zurückholt (auch mehrere Schritte hintereinander).
- **Zuordnung umstellen verliert keine Werte mehr:** Wechselt ein Katalog-Gerät die Zuordnung (ortsveränderlich, ortsfest, ortsfest EX) –
  in der Auswahl der Karte oder im Bearbeiten-Formular –, wandern **alle** zugehörigen Geräte samt allen Eingaben in die neue Liste.
  Bisher entstand dort ein leeres neues Gerät, und mehrere gleiche Geräte schrumpften auf eines.
### Geprüft
- Neuer Prüfstand `test-katalog-geraete.mjs` (Tor 5s, 61 Proben): jede Art von Eingabe löst die Rückfrage aus, Abbrechen lässt alle drei Listen
  byte-gleich, Rückgängig stellt sie byte-gleich her, Umzug behält die Werte; Gegenprobe mit der alten Funktion und fünf weiteren beschädigten
  Kopien wird rot.

## [1.56.0] — 2026-12-23
### Neu
- **Datensicherung: Beim Löschen der Browserdaten geht nichts mehr verloren – auch nicht die Lizenz.** Alle Daten liegen nur im
  Browser dieses Rechners; „Cookies und Websitedaten löschen“ entfernte bisher alles. Unter „🗄️ Backup“ gibt es jetzt:
  - **Automatisch sichern in einen Ordner** (Chrome und Edge am Rechner): einmal einen Ordner wählen, z. B. auf dem Netzlaufwerk
    oder USB-Stick. Das Programm legt seine Sicherung dann selbst dort ab – nach jedem fertigen Protokoll (Drucken bzw. „🗑️ Neu“)
    und spätestens alle 7 Tage, je Tag eine Datei. Beim „🗑️ Neu“ wird der Stand vor dem Leeren als eigene Datei abgelegt.
  - **Erinnerung in allen anderen Browsern:** Ein Band oben meldet „Datensicherung fällig“ nach jedem fertigen Protokoll und
    spätestens alle 7 Tage; „💾 Jetzt sichern“ legt die Datei in den Download-Ordner. Ein Punkt am Knopf „🗄️ Backup“ zeigt dasselbe.
  - **Wiederherstellen per Ziehen und Ablegen** (Datei einfach ins Programmfenster ziehen) oder per Dateiwahl. Alles kommt genau so
    zurück, wie es gesichert wurde: Protokolle, Kundenstamm, Geräte-Katalog, Anlagen, Prüfgeräte, Firmendaten mit Logo,
    Einstellungen und Lizenz. Ein Speicherfehler beim Einspielen ändert nichts.
  - **Erster Start ohne Daten:** Das Programm bietet freundlich „Sicherung wiederherstellen“ oder „Lizenz erneut eintragen“ an.
  - **Dauerhafte Ablage:** Das Programm bittet den Browser, die Daten nicht von selbst zu löschen (z. B. bei Speichermangel), und
    zeigt an, ob er das zusagt.
- **Lizenz überlebt das Löschen:** Sie steckt in jeder Sicherungsdatei, lässt sich als **Lizenzdatei** speichern und laden und steht
  in der E-Mail, mit der er kam. Firmenname und Schlüssel erneut eintragen genügt – auf demselben Rechner gilt der Schlüssel weiter. In das
  Schlüsselfeld darf auch der ganze Mail-Text eingefügt werden; das Programm findet den Schlüssel selbst. Eine Lizenz aus einer
  Sicherung wird nur übernommen, wenn sie auf diesem Rechner gilt.
- **Hilfe:** neuer Abschnitt „Daten sichern und wiederherstellen“.
### Geändert
- Die Sicherungsdatei enthält jetzt die Lizenz (bisher bewusst nicht). Weitergeben lässt sie sich damit nicht, denn jeder Schlüssel
  gilt nur auf dem Rechner, für den er ausgestellt ist. Ältere Sicherungsdateien lassen sich weiter einspielen.
### Geprüft
- Neuer Prüfstand `test-datensicherung.mjs` (Tor 5r): byte-genaue Sicherung und Wiederherstellung, anderer Rechner, Bestandslizenzen,
  Speicher voll, kaputte Dateien, Schlüssel aus Mail-Text, Lizenzdatei, Erinnerung; dazu `test-datensicherung-browser.py` in echten
  Browsern (Chromium und WebKit): Daten anlegen, Lizenz eintragen, Websitedaten löschen, aus der Datei wiederherstellen – alles
  byte-gleich.

## [1.55.1] — 2026-12-23
### Neu
- **Vorbereitung für weitere Lizenzschlüssel:** Das Programm kann ab dieser Fassung Lizenzschlüssel eines zweiten, getrennten Ausstellers
  (Schlüssel-Nr. 1) prüfen. Dafür wird beim Erstellen der Kundendatei nur der **öffentliche** Teil des zweiten Schlüssels eingesetzt;
  die Fassung verlässt sich nie auf einen privaten Teil. Bisherige Lizenzschlüssel bleiben unverändert gültig, eine unbekannte
  Schlüssel-Nr. wird weiterhin abgelehnt. Sichtbar ändert sich im Programm nichts.

## [1.55.0] — 2026-12-23
### Neu
- **Eigene Firma: Firmendaten und Logo im Ausdruck.** Neuer Reiter „🏢 Eigene Firma“ mit Firmenname, Zusatz, Anschrift, Telefon, E-Mail,
  Internet, einer freien Zeile und dem **Logo** (PNG, JPG oder SVG; große Bilder verkleinert das Programm selbst). Daraus entsteht ein
  **Firmenkopf oben auf jeder Seite** des Ausdrucks bzw. PDFs – in allen drei Protokollen (Ortsveränderlich, Ortsfeste, Ortsfeste EX).
  Eine Vorschau zeigt den Kopf vorab; ein Schalter nimmt ihn aus dem Druck. Die Angaben bleiben nur auf diesem Rechner und sind im
  Komplett-Backup enthalten. Ein Knopf trägt den Firmennamen auf Wunsch als „Prüffirma“ in alle drei Protokolle ein.
  Ohne Firmendaten sieht der Ausdruck aus wie bisher.
### Behoben
- **Karte mit zweiter Markierung:** Die eingebettete Karte konnte nur eine Stecknadel zeigen; die zweite Markierung stand nie auf der Karte,
  bei breitem Fenster war der Ausschnitt mehrere Kilometer groß, und das Setzfeld darunter zeigte nur ein Raster ohne Kartenbild.
  „🗺️ Karte anzeigen“ setzt die Karte jetzt aus OpenStreetMap-Kartenbildern selbst zusammen: **beide Markierungen (1 und 2) liegen
  metergenau auf der Karte**, der Ausschnitt passt sich an (Auswahl ± 10 m bis ± 5 km, Mitte auf beide, 1 oder 2). Auf Wunsch liegt
  dasselbe Kartenbild unter dem Setzfeld – ein Klick setzt die zweite Markierung dann direkt auf der Karte. Ohne Internet bleibt
  das Setzfeld wie bisher ein maßstäbliches Raster.
- **Ortsfeste EX, Ausdruck:** Fiel bei langen Protokollen nur noch die Hinweiszeile auf die letzte Seite, fehlte dort der Seitenkopf.
  Die Hinweiszeile steht jetzt im Seitenrahmen, jede Seite trägt den Kopf.
### Geprüft
- Neuer Prüfstand `test-firma.mjs` (Tor 5q): Maskierung, nur geprüfte Bilddaten als Logo, Druck-Rahmen, Backup, Kartenrechnung.
  Der PDF-Test (`PDF_FIRMA=1 test-pdf-druck.py`) prüft den Firmenkopf auf jeder Seite aller drei Ausdrucke.

## [1.54.0] — 2026-12-23
### Neu
- **Ortsfeste EX: Ex-Modul fertig.** Mit dieser Fassung ist der Ex-Reiter vollständig: strukturierte Kennzeichnung mit Zone, Prüfanlass und Prüfgrad,
  Prüflisten je Zündschutzart, Mängelliste mit Frist, nächste Prüfung, optionale Messwerte, eigene Ex-Datei und der Ausdruck für die Abgabe
  (A4 hoch, Kopfzeile und Seitenzahl auf jeder Seite, Tabellenzeilen brechen nie über eine Seite). Die Zusatzfunktionen sind zuschaltbar
  und standardmäßig aus; ein Ex-Protokoll ohne sie sieht aus und rechnet wie vorher.
- **Hinweis bei Ex o (Flüssigkeitskapselung):** Die Norm führt dafür in der Ausgabe 2023 eine eigene Tabelle (Tab. 4). Die Prüfliste zeigt dafür die
  allgemeinen Punkte und weist darauf hin, sie nach der Norm zu ergänzen. Der Hinweis ist nie ein Mangel.
- Neue Bilder in der Kundenbeschreibung: Ex-Reiter und Ex-Ausdruck.
### Geprüft
- Die Begriffe Sicht-, Nah- und Detailprüfung stimmen mit den Begriffsbestimmungen der Norm überein. Die Zuordnung der Prüfgrade je Prüfpunkt bleibt als
  Vorschlag gekennzeichnet („ohne Gewähr“), weil der Wortlaut der Tabellen nicht frei zugänglich ist; die Prüfperson entscheidet.

## [1.53.1] — 2026-12-23
### Behoben
- **Ortsfeste EX, Ausdruck:** In der Tabelle „Bereiche“ bricht der Stoff (zum Beispiel „Lösemitteldämpfe“) nicht mehr mitten im Wort um. Die Spalte „Stoff“ ist breiter.

## [1.53.0] — 2026-12-23
### Neu
- **Ortsfeste EX: Ausdruck / PDF fertig für die Abgabe.** Das Ex-Protokoll druckt auf A4 hoch mit einer **Kopfzeile auf jeder Seite**
  (Anlage, Auftraggeber, Prüfdatum, Dokumentnummer) und der Seitenzahl „Seite x von y“ unten. Tabellenzeilen brechen nie über zwei Seiten,
  die Tabellenköpfe wiederholen sich, Überschriften bleiben bei ihrer Tabelle.
- **Geräte-Tabelle mit Geräteschutzniveau (EPL) und Prüfgrad** neben Zone und Kennzeichnung. Ist das Geräteschutzniveau aus Kategorie oder
  Zündschutzart errechnet statt aus der Kennzeichnung gelesen, steht „abgeleitet“ dabei; kommt der Prüfgrad aus dem Prüfanlass, steht
  „laut Anlass“ dabei.
- **Auftraggeber und Anschrift** stehen jetzt im Kopf des Ex-Ausdrucks.
- **Unterschriftsfelder:** Sind keine Rollen eingetragen, druckt das Protokoll Felder für Prüfer/in und Betreiber (je „Datum · Unterschrift“);
  mit eingetragenen Rollen bleibt es bei der Rollen-Tabelle. Die allgemeine Unterschriftszeile entfällt im Ex-Ausdruck, damit nichts doppelt steht.
- Die Rechtszeile am Ende steht jetzt auf der letzten Inhaltsseite statt allein auf einer eigenen Seite.
### Hinweis
- Gespeicherte Ex-Protokolle ändern sich nur im Ausdruck. Bewertung und Daten bleiben unberührt.

## [1.52.0] — 2026-12-23
### Neu
- **Ortsfeste EX: Mängelliste, Fristen und nächste Prüfung** (zuschaltbar, Vorgabe aus). Neue Karte „Mängel, Fristen & nächste Prüfung“.
  Ist sie eingeschaltet, sammeln sich die **Mängel** je Betriebsmittel automatisch aus den n. i. O.-Punkten der Prüfliste (bei fehlender
  Prüfliste aus einem n. i. O.-Zustand); der Text bleibt änderbar, ein von Hand angefasster Mangel bleibt immer stehen. Je Mangel gibt es
  Klasse (A Gefahr · B mit Frist · C Hinweis), Maßnahme, Frist, „erledigt am“ und „erledigt durch“. Vorschläge: A = Prüftag, B = vier Wochen,
  C = keine Frist. Die **Gesamtfrist** ist die früheste Frist der offenen A- und B-Mängel. Ein offener A-Mangel zählt als nicht bestanden;
  B- und C-Mängel ändern die Bewertung nicht.
- **Nächste Prüfung mit Vorschlag nach BetrSichV Anhang 2 Abschnitt 3:** 6 Jahre (Gesamtanlage), 3 Jahre (Geräte), 1 Jahr (Lüftung, Gaswarn-
  und Inertisierungseinrichtungen), gerechnet ab dem Prüfdatum; der Vorschlag lässt sich mit einem Klick übernehmen und füllt nie von selbst.
  Liegt die eingetragene nächste Prüfung auch nur einen Tag nach der Höchstfrist, erscheint eine **Warnung**; genau am letzten Tag ist sie
  erlaubt (Schaltjahre sind berücksichtigt). Mit „Instandhaltungskonzept liegt vor“ entfallen die 3- und 1-Jahres-Vorschläge. Zusätzliche
  Hinweise bei Intervallen über drei Jahre, bei Terminen vor dem Prüfdatum, bei Mängeln ohne Frist und bei abgelaufenen Fristen. Alle Hinweise
  sind Vorschläge der Software und nie ein Mangel.
- **Messwerte je Betriebsmittel (optional, Detailprüfung):** Isolationswiderstand, Potentialausgleich/Schutzleiter, Schleifenimpedanz,
  Bemessungsstrom, Einstellwert des Motorschutzes und t_E-Zeit. Bewertet wird nur der Isolationswiderstand (Grenzwert 1 MΩ wie bei den
  ortsfesten Anlagen; darunter n. i. O. samt Mangel). **Ein ungültiger Wert gilt nie als bestanden** – auch nicht, wenn der Zustand oder das
  Gesamtergebnis von Hand auf „bestanden“ steht.
- **Eigene Ex-Datei und Ex-CSV:** „Sichern (Datei)“ und „CSV“ im Reiter Ortsfeste EX sichern jetzt das Ex-Protokoll (bisher das ortsveränderliche)
  und brauchen nur das Modul Ortsfeste EX. Die Ex-Datei lässt sich über „Laden“ wieder einlesen. „Neu“ im Ex-Reiter beginnt ein neues
  Ex-Protokoll und lässt das ortsveränderliche Protokoll unberührt.
- **Ausdruck:** Mängelliste (nach Klasse und Frist sortiert, mit Spalte „erledigt“ zum Abhaken), Prüffristen mit Hinweisen, Messwerte, bei leerem
  Feld „Nächste Prüfung“ der Vorschlag mit Kennzeichnung.
### Hinweis
- Gespeicherte Ex-Protokolle werden nur ergänzt: Ohne den Schalter bleiben Bewertung, Gesamtergebnis und Ausdruck wie bisher.
- Die Höchstfristen und die Hinweise zu Prüfintervallen sind Vorschläge ohne Gewähr; maßgeblich sind die gültige Verordnung und Normausgabe.

## [1.51.0] — 2026-12-23
### Neu
- **Ortsfeste EX: Prüfanlass und Prüfgrad.** Neue Karte „Prüfanlass & Prüfgrad“: Prüfung vor Inbetriebnahme, nach Änderung, nach
  Instandsetzung, wiederkehrend (Gesamtanlage, Geräte, Lüftung/Gaswarnung), Stichprobe oder ständige Überwachung – jeweils mit
  Fundstelle. Der Prüfgrad (Sichtprüfung, Nahprüfung, Detailprüfung) gilt für das Protokoll und lässt sich je Betriebsmittel
  überschreiben, ebenso der Prüfanlass. Bei Erst-, Änderungs- und Instandsetzungsprüfung ist die Detailprüfung vorgegeben.
  Hinweise erscheinen, wenn Prüfanlass, Prüfgrad oder Rolle nicht zusammenpassen; sie sind nie ein Mangel.
- **Prüflisten je Zündschutzart** (zuschaltbar, Vorgabe aus). Je Betriebsmittel stehen die Prüfpunkte der DIN EN IEC 60079-17 in der
  Gliederung Gerät · Installation · Umgebung zur Wahl – für druckfeste Kapselung, erhöhte Sicherheit, Typ n, Eigensicherheit,
  Überdruckkapselung, Staubschutz durch Gehäuse sowie Verguss-, Flüssigkeits- und Sandkapselung. Bei mehreren Zündschutzarten
  werden die Listen vereinigt, jeder Punkt erscheint einmal. Der Prüfgrad bestimmt, welche Punkte zu sehen sind (Sicht: nur die
  Sichtpunkte, Nah: dazu die Nahpunkte, Detail: alle). Jeder Punkt wird mit i. O., n. i. O. oder n/v bewertet und hat eine
  Bemerkung. Die Listen sind Daten im Programm, nicht im Programmcode verstreut.
- **Vorschlag für den Zustand:** Solange der Zustand eines Betriebsmittels leer ist, gilt der schlechteste Punkt der Prüfliste als
  Vorschlag der Software (im Ausdruck so benannt). Ein von Hand gesetzter Zustand bleibt immer die Entscheidung der Prüfperson; stehen
  dann n. i. O.-Punkte in der Liste, weist das Programm darauf hin.
- **Ex-Unterlagen** (Explosionsschutzdokument, Zonenplan, Bescheinigungen, letzte Prüfberichte, Instandhaltungskonzept, Dokumentation
  eigensicherer Stromkreise, Kennzeichnung der Bereiche) als zusätzliche Prüfgruppe, solange die Prüflisten an sind. Die bisherigen
  Gruppen (Dokumentation, EVU-Zählung, Erdung, Schaltanlage) bleiben unverändert.
- **Prüfende und Beteiligte** mit Rolle (befähigte Person nach Nr. 3.1, 3.2, 3.3, Überwachungsstelle, Elektrofachkraft, Betreiber),
  Name und Nachweis; im Ausdruck mit Zeile für Datum und Unterschrift. Das Programm prüft keine Befähigung.
- **Ausdruck:** Prüfanlass und Prüfgrad im Kopf, je Betriebsmittel eine Übersicht der Prüfliste, dazu nur die abweichenden Punkte
  und Bemerkungen.
### Hinweis
- Die Zuordnung der Prüfgrade je Prüfpunkt ist noch nicht gegen die gekaufte Normausgabe abgeglichen; das Programm weist
  darauf hin („ohne Gewähr“).
- Gespeicherte Ex-Protokolle werden beim Laden nur ergänzt: Ohne Prüfanlass und Prüfgrad sieht alles aus wie bisher, die Prüflisten sind
  aus, das Gesamtergebnis bleibt gleich.

## [1.50.0] — 2026-12-23
### Neu
- **Ortsfeste EX: Ex-Kennzeichnung strukturiert.** Je Betriebsmittel gibt es unter „Kennzeichnung strukturiert · Zone“ die Felder
  Gruppe, Kategorie, Atmosphäre (Gas/Staub), Zündschutzart, Explosionsgruppe, Temperaturklasse, höchste Oberflächentemperatur und
  Geräteschutzniveau (EPL). Das Programm **schlägt sie aus dem Freitext vor** (auch alte Schreibweisen wie „EEx“, Klammern für
  zugehörige Betriebsmittel, Staub-Angaben, Bescheinigungsnummern mit X/U und mehrere Kennzeichnungen in einer Zeile).
  Der Freitext bleibt unverändert erhalten; von Hand geänderte Felder werden nie wieder überschrieben (Knopf „Neu aus Freitext vorschlagen“).
- **Zone je Betriebsmittel** (0, 1, 2, 20, 21, 22), vorgeschlagen aus „Zone n“ im Standort. Optional **Ex-Bereiche** aus dem
  Explosionsschutzdokument (Zone, geforderte Explosionsgruppe und Temperaturklasse, Zündtemperatur des Stoffs).
- **Hinweise bei unstimmigen Angaben:** Geräteschutzniveau passt nicht zur Zone, Gas-Kennzeichnung in einer Staub-Zone und umgekehrt,
  Explosionsgruppe zu niedrig, Temperaturklasse heißer als gefordert oder nicht unter der Zündtemperatur, zugehöriges Betriebsmittel
  in einer Zone, Bescheinigung mit „X“ oder „U“, fehlende Kennzeichnung. Die Hinweise sind **Vorschläge der Software** – sie setzen nie
  von selbst „n. i. O.“ und ändern kein Gesamtergebnis. Im Ausdruck stehen Zone, Bereiche und die Hinweise mit.
- Der Katalog-Eintrag mit Zuordnung „ortsfest EX“ füllt die neuen Felder beim Einfügen mit.
### Geändert
- **Prüfgrundlage korrigiert:** Die Vorgabe nennt jetzt „TRBS 1201 Teil 1“ (Prüfung von Anlagen in explosionsgefährdeten Bereichen) und
  „DIN EN IEC 60079-17“; „Teil 3“ gilt nur nach einer Instandsetzung und ist als eigener Eintrag wählbar. Ein bereits gespeicherter Text
  bleibt unverändert; das Protokoll zeigt einen Hinweis mit dem Knopf „Neuen Text übernehmen“. Die Quellenzeile nennt die Ausgabe 2024-10.
- Gespeicherte Ex-Protokolle werden beim Laden nur ergänzt (neue Felder leer bzw. als Vorschlag), nichts geht verloren.

## [1.49.0] — 2026-12-22
### Neu
- **RCD Typ B, dreiphasig: „DC je Außenleiter“ ist von vornherein gesetzt.** Sobald bei einem 3~-Stromkreis als RCD-Typ B
  gewählt wird (oder ein Typ-B-Stromkreis auf 3~ umgestellt wird), sind die Zeilen DC L1, DC L2 und DC L3 sofort da. Das Häkchen
  lässt sich jederzeit abwählen (mit der bisherigen Rückfrage, wenn in DC L2 oder DC L3 schon Werte stehen). Bereits gespeicherte
  Protokolle bleiben unverändert: Beim Laden gilt weiter der gespeicherte Zustand.
- **Zeilen phasenweise angeordnet.** Bei Erfassung je Außenleiter stehen die Zeilen jetzt in der Reihenfolge L1, DC L1, L2, DC L2,
  L3, DC L3 – einheitlich in der Eingabetabelle, im Ausdruck/PDF und in der CSV.
- Unverändert: Bezeichnungen, Bewertung und Grenzwerte (Warnung unter 0,5 · IΔN, Mangel über 2 · IΔN, Auslösezeit inkl. S-Typ bis
  500 ms), Rotmarkierung nicht-numerischer Eingaben, CSV-Spalten, „Kopie darunter“ und einphasige Typ-B-Stromkreise (eine Zeile „DC“).

## [1.48.0] — 2026-12-22
### Neu
- **Abnahme der Modul-Lizenzen.** Jede Kombination (Testversion, Ortsveränderlich, Ortsfeste, Ortsfeste EX, zwei Module,
  alle Module, Entwicklungslizenz) wurde im Browser durchgespielt: Drucken, Sichern und CSV sind genau für die freigeschalteten
  Reiter möglich, 🔒 und Band erscheinen genau an den gesperrten.
- **Update ohne Datenverlust.** Beim Wechsel von Version 1.43 auf diese Version bleiben Protokolle, Kunden, Katalog, Anlagen und
  Stammdaten unverändert; bisherige Schlüssel (`PPE2-…`, `PPE4-…`) gelten weiter für alle Module.

### Geändert
- Kunden-README: Module und Gerätebindung erklärt.
- README-Bilder mit erfundenen Beispieldaten neu aufgenommen.



## [1.45.0] — 2026-12-22
### Neu
- **Klare Rollen auf jedem Ausdruck.** Am Ende jedes Protokolls (ortsveränderlich, Ortsfeste, Ortsfeste EX) steht dezent:
  „Messung, Bewertung und Unterschrift: verantwortliche Elektrofachkraft. Grenzwerte nach … – im Einzelfall prüfen.
  Automatische Bewertungen der Software sind Vorschläge.“ Die Fundstelle passt zum gedruckten Reiter
  (Geräte: DIN VDE 0701-0702:2008-06; Ortsfeste: DIN VDE 0100-600:2017-06 und DIN VDE 0105-100:2015-10, RCD nach
  DIN EN 61008-1/61009-1, Typ B nach DIN EN 62423; Ortsfeste EX: die Normangabe des Protokolls). Die bisherige Zeile
  „Rechtlicher Hinweis … Erstellt ohne Gewähr“ entfällt dafür.
- **Grenzwerte mit Quelle.** Unter der Geräteliste und bei den Grenzwerten der ortsfesten Anlage steht die Fundstelle
  (Norm und Ausgabestand) als kleine Quellenzeile; die Messfelder R_PE, R_ISO und I_PE zeigen Grenzwert und Fundstelle
  als Tooltip. Es werden nur Werte und Fundstellen genannt, keine Normtexte.
- **Automatische Bewertung = Vorschlag.** Ein automatisch ermitteltes „bestanden“ heißt jetzt „✅ bestanden (Vorschlag)“;
  die Auswahl heißt „Automatisch (Vorschlag)“. Der Gesamt-Hinweis sagt „Vorschlag der Software – Entscheidung durch
  Prüfer/in“, bis „bestanden“ aktiv gewählt ist. Bewertungslogik und Ausdruck der Ergebnisse bleiben unverändert.
- **Lizenzbedingungen im Dialog „🔑 Lizenz & Updates“.** Neuer Abschnitt mit der Kurzfassung der bisherigen
  Lizenz (Nutzungsrechte, Beschränkungen, Gerätebindung, Rollen); ausführliche Bedingungen folgen.
- **Gesamtergebnis-Auswahl kürzer.** Der Eintrag „Automatisch (Vorschlag)“ in der Auswahl des Gesamtergebnisses passt jetzt auch auf schmalen Bildschirmen (390 px) ohne Abschneiden.

### Geändert
- Alle öffentlichen Texte sind jetzt durchgehend deutsch: Bildunterschriften und Alt-Texte der Screenshots in der README, Hinweis zur Lizenz.
- Neuer Sprachprüfer findet englische Sätze in README, CHANGELOG und Lizenz, damit nichts Englisches zurückschleicht.

## [1.44.0] — 2026-12-20
### Neu
- **Module je Gerät.** Das Programm besteht jetzt aus drei Modulen, die einzeln oder beliebig kombiniert pro
  Gerät freigeschaltet werden: **Ortsveränderlich**, **Ortsfeste** und **Ortsfeste EX**. Es gibt weiterhin nur
  **einen** Download für alle; der Lizenzschlüssel entscheidet, welche Module auf diesem Gerät frei sind.
- Neues Schlüsselformat `PPE5-…` mit Modulen, Lizenz-Nummer und Kaufdatum. Der Schlüssel ist weiterhin
  fälschungssicher signiert und an Firmennamen und Geräte-Code gebunden; veränderte Module, Nummern oder Daten
  machen ihn ungültig.
- **Reiter ohne Modul bleiben sichtbar** (mit 🔒): Ansehen, Eingeben und Ausprobieren gehen, Drucken/PDF,
  Sichern (Datei) und CSV dieses Reiters sind gesperrt. Ein Band über dem Reiter sagt, welches Modul fehlt, und
  „🔑 Modul freischalten“ öffnet direkt den Lizenz-Dialog.
- **Lizenz-Dialog:** zeigt die freigeschalteten Module, die Lizenz-Nummer und das Kaufdatum. Neuer Abschnitt
  „🧩 Module freischalten“: gewünschte Module ankreuzen, eine vorausgefüllte E-Mail mit dem Geräte-Code öffnet sich.
- **Seitenkopf** zeigt „lizenziert für … · Nr. … · Module …“, der Fuß des Ausdrucks „Lizenz: … · Nr. …“.
- Kundenstamm, Anlagen-Stamm und Geräte-Katalog sichern geht mit jedem freigeschalteten Modul; das
  Komplett-Backup bleibt wie bisher immer möglich.

### Geändert
- **Bisherige Schlüssel (`PPE2-…`, `PPE4-…`) bleiben gültig** und schalten als Entwicklungslizenz **alle Module**
  frei. Wer schon eine Lizenz hat, muss nichts tun.
- **Beim Freischalten bleiben alle Daten erhalten:** Es wird nur der neue Schlüssel gespeichert; Protokolle,
  Kunden, Katalog und Anlagen bleiben unverändert.

### Behoben
- Im Fenster „🔑 Lizenz & Updates“ stand in der Kundenversion ein Hinweis, der nur für die Autor-Version gedacht
  war („Bei dir sind immer alle Funktionen frei“). Er erscheint jetzt nur noch dort.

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
