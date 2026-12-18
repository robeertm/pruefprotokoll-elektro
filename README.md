# Prüfprotokoll Elektroprüfung – Kundenversion

Fertiges Programm zum Erstellen von **Prüfprotokollen für die Elektroprüfung**.
Eine einzige HTML-Datei – **Doppelklick**, läuft im Browser (Edge/Chrome), **auch ohne Internet**,
keine Installation. Die Kundendatenbank startet **leer**.

> ### ⚠️ Bitte vor dem Einsatz lesen
>
> **Dieses Programm ist weitgehend KI-generiert.** Quelltext und Dokumentation
> sind von einer KI geschrieben und von einem Menschen durchgesehen — nicht
> umgekehrt. Es wird **ohne Gewähr und ohne jede Haftung** bereitgestellt: für
> Fehler, für falsche oder unvollständige Ausgaben, für verlorene Eingaben oder
> für Folgen aus der Nutzung. **Die Verwendung erfolgt auf eigenes Risiko.**
>
> Drei Punkte, die hier besonders zählen:
>
> - **Das Programm prüft nichts — es dokumentiert.** Es nimmt entgegen, was
>   eingegeben wird, und formt daraus ein Protokoll. Ob gemessen, bewertet und
>   dokumentiert wurde, was die geltenden Vorschriften und Normen verlangen,
>   verantwortet allein die prüfende Fachkraft.
> - **Es ersetzt weder Fachkunde noch Messgerät noch Normenwerk.** Eine
>   Plausibilitäts- oder Vollständigkeitsprüfung der Eingaben findet nicht
>   statt; Rechenergebnisse und Bewertungen können falsch sein.
> - **Über die rechtliche Verwendbarkeit eines erzeugten Protokolls** — gegenüber
>   Auftraggebern, Versicherern oder Behörden — entscheidet nicht dieses
>   Programm. Das ist vor dem produktiven Einsatz zu klären.

## Was das Programm kann
- **Ortsveränderliche Betriebsmittel** (DGUV V3 · VDE 0701-0702): Geräte mit Messwerten,
  Sicht-/Funktionsprüfung und automatischer Bewertung, kompaktes PDF auch bei vielen Geräten.
- **Ortsfeste Anlagen** (DIN VDE 0100-600 / 0105-100): zweiseitiges Prüfprotokoll mit
  Besichtigung, Erprobung, Messung, Potentialausgleich und Unterschriften, dazu der
  **Anhang zum Übergabebericht** im Querformat mit allen Stromkreisen – Schleifenimpedanz und
  Kurzschlussstrom, R_PE, RCD mit Auslöseprüfung der positiven und negativen Halbwelle je
  L1/L2/L3, R_ISO, Differenzstrom und Spannung. R_ISO-Werte über dem Messbereich des gewählten
  Prüfgeräts erscheinen als „≥ Messbereichsende"; 3~-Stromkreise haben ein Häkchen „Rechtsdrehfeld".
  Mit dem Häkchen **„FI einfach"** über der Stromkreisliste wird im **ganzen Protokoll** nur einfach
  geprüft: ein Auslösestrom und eine Auslösezeit je Messpunkt (bei 3~ je Außenleiter) statt beider
  Halbwellen, Spalten dann neutral „IΔ"/„t_A", bewertet mit denselben Grenzwerten.
  Bei **RCD Typ B** (Typ-Feld „B", „Typ B" oder „B+") bekommt der Stromkreis unter seinen Werten eine
  zweite Zeile **„DC“** für den Gleichfehlerstrom – in denselben Spalten wie die Halbwellen-Werte
  (Auslösestrom [mA] und Auslösezeit [ms], je **positiv** und **negativ**). Bewertet wird mit
  0,5…2 · IΔN (nach DIN EN 62423, glatter Gleichfehlerstrom) und der üblichen Auslösezeit; Ausdruck und CSV tragen die Zeile mit. Bei dreiphasigen Stromkreisen erfasst das Häkchen **„DC je Außenleiter“** den Gleichfehlerstrom für alle drei Phasen (Zeilen DC L1, DC L2, DC L3, gleich bewertet).
- **Ortsfeste Ex-Anlagen**: Zustandsprüfung nach DIN EN 60079-17.
- Kundenstamm, Anlagen-Stamm und Geräte-Katalog (Import per CSV/Excel), Komplett-Backup.
  Kunde und Anlage lassen sich auch **ohne Stamm-Auswahl von Hand** eintragen.
- Im Abschnitt **„Anlagen-Objekt“** der ortsfesten Protokolle gehören Koordinaten zur Anlage
  (Grad-Minuten-Sekunden oder dezimal) – optional dazu eine **zweite Markierung** („2“, eigene Farbe,
  löschbar): per Klick/Tipp in ein maßstäbliches Setzfeld oder als Zahlenwerte. Der Knopf
  „🗺️ Karte anzeigen“ ist immer da und zeigt die OpenStreetMap-Karte auch zusammen mit dem Setzfeld. Sie wird mit dem
  Anlagen-Objekt gespeichert und im Komplett-Backup mitgesichert.

## Screenshots
All screenshots show invented demo data only (no real customers, people or companies).
The program itself is in German.

**Portable equipment** – order data and tested devices (DGUV V3 · VDE 0701-0702):

![Start screen with order data and the first tested device](screenshots/01-portable-start.png)

**Measured values** are rated automatically; a value outside its limit is marked red and the device fails:

![Devices with measured values, one failed device](screenshots/02-measurements.png)

**Fixed installations** – circuit table with loop impedance, short-circuit current, RCD and insulation values (DIN VDE 0100-600 / 0105-100):

![Circuit table of a fixed installation](screenshots/03-fixed-installation.png)

**PDF output** – compact test report and the landscape appendix with all circuits:

![PDF test report](screenshots/04-pdf-protocol.png)

![PDF appendix with circuits](screenshots/06-pdf-appendix.png)

**On a phone** the form stacks into a single column:

<img src="screenshots/05-mobile.png" alt="Device card on a phone" width="320">

## Herunterladen
- Neueste **Windows-Version (ZIP)**: siehe **[Releases](../../releases/latest)**.
- Oder die Datei `Prüfprotokoll Elektroprüfung.html` hier direkt speichern und öffnen.

## Lizenz
Ohne Lizenzschlüssel läuft das Programm als **Testversion** (Ansehen/Eingeben; Drucken,
Speichern und Export gesperrt). Den Schlüssel bekommst du vom Anbieter. Oben im Programm
unter **„🔑 Lizenz & Updates"** Namen + Schlüssel eintragen → alle Funktionen frei.

## Updates
Im Programm auf **„🔑 Lizenz & Updates" → „Auf Updates prüfen"**. Ist eine neue Version da,
erscheint oben ein grünes Band **„⬇️ Update-Paket laden"** – es lädt das komplette ZIP.
Danach entpacken und die Dateien in den bisherigen Programm-Ordner kopieren/ersetzen
(gleicher Ordner → gespeicherte Eingaben bleiben erhalten).

## Datenschutz und Netzwerkverbindungen
Alle Eingaben (Protokolle, Kunden, Geräte-Katalog, Lizenz) bleiben **nur lokal im Browser** dieses
Rechners gespeichert; es gibt keinen Server des Anbieters, kein Konto, keine Telemetrie und keine
Nutzungsstatistik. Die Lizenzprüfung läuft komplett lokal. Das Programm lädt keine Skripte,
Schriften oder Bilder von fremden Servern nach.

Es gibt genau diese Verbindungen ins Internet:
- **Update-Prüfung (GitHub).** Das Programm fragt die öffentliche GitHub-Schnittstelle
  (`api.github.com`) nach der neuesten Version des Kunden-Repositorys: **automatisch** beim Start und danach höchstens einmal pro Tag (abschaltbar), sowie auf Knopfdruck unter „🔑 Lizenz & Updates → Jetzt auf Updates prüfen“.
  Gesendet wird eine einfache Abfrage ohne Inhalt, mit den üblichen Browser-Angaben (IP-Adresse,
  Browserkennung); es werden **keine Kundendaten, keine Protokolle, keine Lizenzdaten und nicht
  einmal die installierte Version** gesendet – der Versionsvergleich passiert lokal. Das Update-Paket
  (ZIP) wird nur geladen, wenn du „⬇️ Update-Paket laden“ anklickst. **Unter „🔑 Lizenz & Updates“ schaltet das Häkchen „Automatisch nach Updates suchen“ die
  automatische Prüfung ab** (Standard: an); ohne Internet (oder bei gesperrtem
  `api.github.com`) läuft das Programm normal weiter und zeigt nur einen leisen Hinweis.
- **Kartenanzeige (OpenStreetMap).** Nur nach Klick auf „🗺️ Karte anzeigen“ (bzw. „🗺️ Karte zur
  Markierung 2“) bei einer Anlage mit Koordinaten wird eine Karte von `openstreetmap.org`
  eingebettet; dabei erfährt der Kartendienst die angezeigten Koordinaten und deine IP-Adresse.
  Die Links „OpenStreetMap ↗“ und „Google Maps ↗“
  öffnen nur beim Anklicken einen neuen Tab, die Koordinaten stehen dann in der Adresse.
  Das **Setzfeld** für die zweite Markierung („📍 Auf der Karte setzen“) rechnet im Programm und
  stellt **keine** Verbindung her.
- **Rückmeldung per E-Mail** öffnet auf Knopfdruck eine vorausgefüllte Nachricht (nur mit der
  Programm-Version) in deinem Mail-Programm; abgeschickt wird sie nur von dir.

© 2026 Robert Manuwald · Version 1.43.0

---
*Automatisch veröffentlichte Kundenversion. Dieses Repo enthält bewusst nur die
Kundendateien – keine Kundendaten und keine Entwickler-Werkzeuge.*
