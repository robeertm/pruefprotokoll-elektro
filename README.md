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
> **Vorschläge des Programms:** Alle Werte und Bewertungen, die das Programm aus
> Normen, Tabellen oder Quellen berechnet oder vorbelegt (Grenzwerte, Bewertungen,
> Mängelklassen, Fristen), sind Vorschläge und mit **V** markiert. Normen und
> Quellen können sich ändern; maßgeblich ist der aktuelle Stand der Normen. Vor
> dem Drucken bestätigt die Elektrofachkraft mit ihrem Namen, dass sie die
> Vorschläge geprüft hat und als ihre Entscheidung übernimmt. Ohne Bestätigung
> entsteht nur ein Entwurf mit dem Wasserzeichen „ENTWURF – nicht bestätigt“.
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
- **Ortsveränderliche Betriebsmittel** (DGUV V3 · DIN EN 50678 / 50699, VDE 0701 / 0702): Geräte mit Messwerten,
  Sicht-/Funktionsprüfung und automatischer Bewertung, kompaktes PDF auch bei vielen Geräten. Der **Prüfanlass**
  (Wiederholungsprüfung oder Prüfung nach Instandsetzung/Änderung) bestimmt die Norm im Protokoll; je Gerät wird das
  **Messverfahren** für den Schutzleiter-/Berührungsstrom (direkt, Differenzstrom, Ersatzableitstrom) erfasst und gedruckt.
  Die Grenzwerte richten sich nach **Schutzklasse, Leitungslänge und Heizleistung** (dazu der Berührungsstrom bei SK II);
  „bestanden“ schlägt das Programm erst vor, wenn Sichtprüfung, alle nötigen Messungen und Funktionsprüfung vorliegen.
  Lange Geräteliste (Serienprüfung): **Suche**, Filter **Offen / Mangel / Bestanden** mit Zählern, ab 25 Geräten **eingeklappte Karten** und
  **„Nächstes offenes Gerät“** – auch 500 Geräte bleiben am Tablet flüssig.
  **Unterschrift am Tablet:** Prüfer/in (und optional der Auftraggeber) unterschreiben mit Finger oder Stift direkt im Protokoll; die
  Unterschrift sitzt im Ausdruck auf der Linie. Wird das Protokoll danach geändert, muss sie erneuert werden.
  Die Ausdrucke „Ortsveränderlich“ und „Ortsfeste“ beginnen mit einem **Deckblatt**: Gesamtergebnis, Zahl der geprüften und
  bemängelten Prüfungen, nächste Prüfung, Prüfer/in und Messgerät auf Seite 1. Es sagt,
  ob die Elektrofachkraft bestätigt hat; unterschrieben wird im Protokoll dahinter. Mit dem Häkchen „Deckblatt mitdrucken“ lässt es sich abschalten.
  Beim Drucken oder „Als PDF sichern“ heißt die Datei **„Prüfprotokoll Kunde Anlage Datum“** – ohne Umbenennen verschickbar.
  Jede Druckseite trägt oben eine **Kennzeile** (Protokollart, Anlage, Kunde, Prüfdatum, Nr.) und unten **„Seite X von Y“**
  (Chrome/Edge; in Safari im Druckdialog „Kopf- und Fußzeilen drucken“ einschalten). Geräte und Stromkreise werden nie über zwei Seiten geteilt.
  Für **Serien gleicher Geräte** gibt es „➕ Gerät“, „⧉ Duplizieren“ (die Inventar-Nr. zählt hoch, die Messwerte bleiben leer) und „gleiche
  Geräte anlegen“; mit der Tastatur springt **Enter** von Messfeld zu Messfeld und nach dem letzten ins nächste Gerät. Je Gerät lässt sich
  eine **Einsatzbedingung** wählen: Das Programm schlägt eine Prüffrist vor (Richtwerte nach DGUV Information 203-071, keine Vorgabe)
  und führt das Datum „Nächste Prüfung“ je Gerät, im Ausdruck als eigene Spalte.
- **Vorlagen** („📑 Vorlagen“): Wiederkehrende Aufbauten – Geräte oder Stromkreise – einmal speichern und mit einem Tipp in ein neues
  Protokoll einfügen. Gespeichert wird nur der Aufbau, nie Messwerte, Standorte oder Kundenangaben. Drei Beispiele liegen bei.
- **Fotos zu Mängeln und Geräten**: Je Mangel und je Gerät bis zu drei Fotos, am Tablet direkt mit der Kamera („📷 Foto aufnehmen“)
  oder aus der Galerie. Das Programm verkleinert die Fotos selbst (höchstens 1600 Pixel, 300 KB). Im Ausdruck stehen sie als
  beschrifteter Foto-Anhang unter der Mängelliste bzw. der Gerätetabelle, und jede Datensicherung enthält sie.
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
  0,5…2 · IΔN (nach DIN EN 62423, glatter Gleichfehlerstrom) und der üblichen Auslösezeit; Ausdruck und CSV tragen die Zeile mit.
  Die **Isolationsprüfspannung** wählst du je Stromkreis: 250 V (SELV/PELV, mindestens 0,5 MΩ), 500 V oder 1000 V (mindestens
  1,0 MΩ, DIN VDE 0100-600 Tab. 6.1); der Ausdruck nennt sie. R_PE, R_LO und Potentialausgleich haben keinen festen Normwert:
  Du bewertest sie von Hand oder trägst einen eigenen Grenzwert ein. Besichtigung, Erprobung und das Gesamtergebnis sind erst
  „i. O.“ bzw. „bestanden“, wenn jeder Punkt und jeder Stromkreis bewertet ist – sonst zeigt das Programm, was noch offen ist.
  Ein **Stromkreis** ist erst „i. O.“, wenn alle zutreffenden Messungen eingetragen sind: Z_S oder I_k je Außenleiter (im TT-System mit
  RCD R_A und IΔN), R_ISO und bei eingetragenem RCD ein Auslösestrom oder eine Auslösezeit (Typ B zusätzlich in der Zeile DC). Du kannst
  ihn trotzdem von Hand auf „i. O.“ setzen; was fehlt, steht dann dabei und im Ausdruck.
  Die **Abschaltbedingung** richtet sich nach dem gewählten **Netzsystem**: Im TN-System prüft das Programm I_k ≥ I_a auch für
  **Schmelzsicherungen gG** (Werte nach DIN VDE 0100-600 Tab. NB.1, je Stromkreis Endstromkreis 0,4 s oder Verteiler 5 s), im
  **TT-System mit RCD** die Bedingung R_A · IΔN ≤ U_L – ein kleiner Kurzschlussstrom ist dort kein Mangel. Fehlen Angaben, gibt es
  einen Hinweis statt eines Mangels. Ohne Netzsystem bleibt die Bewertung wie bisher; alle Werte sind ein Vorschlag, ohne Gewähr.
  Die **RCD-Erprobung** ist vollständig: Neben den Auslösewerten je Halbwelle gibt es die **Auslösezeit bei 5·IΔN** je Außenleiter (Grenzwert 40 ms, änderbar;
  bei selektiven S-Typen wird der Wert nur dokumentiert), und die **Berührungsspannung** U_B wird gegen **U_L 50 V oder 25 V** (Auswahl) bewertet. Zuschaltbar ist
  eine **Mängelliste** (Bezug Anlage oder Stromkreis, Klasse A/B/C, Maßnahme, Frist; ein offener A-Mangel bedeutet „nicht bestanden“; auch im Ausdruck) sowie ein
  **Fristvorschlag für die nächste Prüfung** nach Anlagenart (Richtwert 4 Jahre bzw. 1 Jahr nach DGUV Vorschrift 3) – ein Vorschlag, den Sie jederzeit ändern. Bei dreiphasigen Stromkreisen erfasst das Häkchen **„DC je Außenleiter“** den Gleichfehlerstrom für alle drei Phasen (Zeilen DC L1, DC L2, DC L3, gleich bewertet); er ist bei dreiphasigem Typ B von vornherein gesetzt und die Zeilen stehen phasenweise (L1, DC L1, L2, DC L2, L3, DC L3) in Maske, Ausdruck und CSV.
- **Ortsfeste Ex-Anlagen**: Zustandsprüfung nach DIN EN IEC 60079-17. Ex-Kennzeichnung strukturiert (Gruppe/Kategorie, Zündschutzart, Explosionsgruppe, Temperaturklasse, Geräteschutzniveau) und Zone je Betriebsmittel; bei unstimmigen Kombinationen gibt das Programm einen **Hinweis** (kein Mangel, Entscheidung durch die Prüfperson). Der bisherige Freitext bleibt erhalten. Dazu **Prüfanlass** und **Prüfgrad** (Sicht, Nah, Detail) je Betriebsmittel sowie zuschaltbare **Prüflisten je Zündschutzart** nach DIN EN IEC 60079-17; jeder Punkt wird mit i. O., n. i. O. oder n/v bewertet, der Zustand des Betriebsmittels wird nur vorgeschlagen. Zuschaltbar: **Mängelliste** mit Klasse, Maßnahme und Frist (die Mängel entstehen aus den n. i. O.-Punkten), **nächste Prüfung** mit Vorschlag und Warnung bei Überschreiten der Höchstfrist (BetrSichV Anhang 2 Abschnitt 3: 6, 3 und 1 Jahr), **optionale Messwerte** (ein ungültiger Wert gilt nie als bestanden) sowie eigene Ex-Datei und Ex-CSV. Der **Ausdruck** (A4 hoch, als PDF speicherbar) hat auf jeder Seite eine Kopfzeile mit Seitenzahl, eine Geräte-Tabelle mit Geräteschutzniveau und Prüfgrad, die Mängelliste und Unterschriftsfelder für Prüfer/in und Betreiber.
- **Etiketten und Prüfplaketten:** „🏷️ Etiketten“ druckt je Gerät (Ortsveränderlich), Verteiler (Ortsfeste) oder Betriebsmittel (Ex) ein Etikett mit Inventar-Nr., Bezeichnung,
  Prüfdatum, nächster Prüfung, Ergebnis, Prüffirma (aus „Eigene Firma“) und QR-Code. Der QR-Code enthält nur Text, keinen Link. Wählbar: alle, nur markierte oder nur bestandene,
  A4-Bogen (z. B. 3 × 8 oder 2 × 7, Rand und erstes freies Etikett einstellbar) oder Einzeletikett 50 × 25 mm. Drucken geht mit dem Modul des Protokolls, in der Testversion nicht.
  Plaketten druckt das Programm erst, wenn die Elektrofachkraft das Protokoll bestätigt hat (kein Entwurf auf einer Plakette).
- Kundenstamm (Bestandskunden per Excel/CSV übernehmen: Spaltenzuordnung, Vorschau, Dubletten, Rückgängig), Anlagen-Stamm und Geräte-Katalog (Import per CSV/Excel), Komplett-Backup. Im Katalog entfernt das Wegnehmen eines Hakens
  Geräte mit Eingaben nie mehr still: erst eine Rückfrage mit Anzahl und Namen, danach 10 Sekunden „Rückgängig“; ein Umstellen der Zuordnung behält alle Werte.
  Kunde und Anlage lassen sich auch **ohne Stamm-Auswahl von Hand** eintragen.
- **Protokollarchiv**: Am Ende jedes Protokolls legt **„✅ Protokoll abschließen“** eine unveränderliche Kopie ab – mit Kunde,
  Anlage, Prüfdatum und Ergebnis. Im Kundenstamm findest du alle abgeschlossenen Protokolle je Kunde und Anlage: **öffnen**
  (nur Ansicht, zum Nachlesen und Nachdrucken), **als neues Protokoll** für die nächste Prüfung übernehmen oder **löschen**
  (10 Sekunden „Rückgängig“). Dein Arbeitsstand bleibt dabei, wie er ist.
- **Sammelbericht je Prüftermin**: Alle Protokolle eines Kunden vom selben Tag kommen in **einen Ausdruck** – Deckblatt mit
  Gesamtergebnis und Inhaltsverzeichnis, danach die gewohnten Protokolle. Im Kundenstamm, Karte „Protokollarchiv“.
- Im Abschnitt **„Anlagen-Objekt“** der ortsfesten Protokolle gehören Koordinaten zur Anlage
  (Grad-Minuten-Sekunden oder dezimal) – optional dazu eine **zweite Markierung** („2“, eigene Farbe,
  löschbar): per Klick/Tipp in ein maßstäbliches Setzfeld oder als Zahlenwerte. Der Knopf
  „🗺️ Karte anzeigen“ zeigt eine OpenStreetMap-Karte mit **beiden Markierungen**; auf Wunsch liegt das
  Kartenbild auch unter dem Setzfeld, sodass die zweite Markierung direkt auf der Karte gesetzt wird. Sie wird
  mit dem Anlagen-Objekt gespeichert und im Komplett-Backup mitgesichert.
- **Hilfe am Grenzwert:** Das **ℹ** neben jedem bewerteten Messfeld zeigt den Grenzwert, woher er kommt (Schutzklasse, Netzsystem, Prüfspannung, Fundstelle als Nummer) und warum ein Feld rot ist. In der Stromkreis-Tabelle erscheint es am angetippten Feld und am Zeilenende. Angaben ohne Gewähr, die Entscheidung trifft die Elektrofachkraft.
- **Eigene Firma**: Im Reiter „🏢 Eigene Firma“ stehen Firmenname, Anschrift, Kontakt und das **Logo**
  (PNG, JPG oder SVG). Sie erscheinen als **Firmenkopf oben auf jeder Seite** des Ausdrucks in allen drei
  Protokollen, bleiben nur auf diesem Rechner und sind im Komplett-Backup enthalten.

## Screenshots
Alle Bildschirmfotos zeigen ausschließlich erfundene Beispieldaten (keine echten Kunden, Personen oder Firmen).

**Ortsveränderliche Betriebsmittel** – Auftragsdaten und geprüfte Geräte (DGUV V3 · DIN EN 50678 / 50699):

![Startseite mit Auftragsdaten und dem ersten geprüften Gerät](screenshots/01-portable-start.png)

**Messwerte** werden automatisch bewertet; ein Wert außerhalb des Grenzwerts wird rot markiert, das Gerät gilt als nicht bestanden:

![Geräte mit Messwerten, ein Gerät nicht bestanden](screenshots/02-measurements.png)

**Ortsfeste Anlagen** – Stromkreistabelle mit Schleifenimpedanz, Kurzschlussstrom, RCD- und Isolationswerten (DIN VDE 0100-600 / 0105-100):

![Stromkreistabelle einer ortsfesten Anlage](screenshots/03-fixed-installation.png)

**PDF-Ausgabe** – kompaktes Prüfprotokoll und der Anhang im Querformat mit allen Stromkreisen:

![PDF-Prüfprotokoll](screenshots/04-pdf-protocol.png)

![PDF-Anhang mit Stromkreisen](screenshots/06-pdf-appendix.png)

In der Stromkreis-Tabelle lassen sich Stromkreise mit der Tastatur erfassen: Enter springt ins nächste Messfeld, ↑/↓ wechseln in der Spalte, Strg+Enter kopiert den Stromkreis (ohne Messwerte, Nr. zählt hoch) und „gleiche Stromkreise“ legt n Kopien auf einmal an.

**Ortsfeste Ex-Anlagen** – Prüfanlass und Prüfgrad, Mängelliste mit Frist und die Höchstfristen der nächsten Prüfung (alles zuschaltbar):
Die Mängelliste (Klasse A/B/C, Maßnahme, Frist, erledigt) ist ab 1.64.0 ein gemeinsamer Baustein des Programms; Eingaben und Ausdruck bleiben unverändert. Ab 1.86.0 sind alle Eingabefelder beschriftet: Ein Tipp auf die Beschriftung setzt den Cursor ins Feld, und Vorlesehilfen sagen Feldname, Einheit, Pflichtfeld und Fehler an. Ab 1.84.0 gibt es zusätzlich den Knopf „Mängelbericht“: ein eigener Ausdruck nur mit den offenen Mängeln (Ort, Mangel, Maßnahme, Frist, Foto, „Erledigt am“ zum Abhaken), sortiert nach Frist – zum Weitergeben an Hausmeister oder Elektriker.

**Hilfe je Reiter:** Die Hilfe („❓ Hilfe“ oben bzw. „❓ Hilfe zu diesem Reiter“ am Kopf jedes Reiters) erklärt jeden Reiter, Serienprüfung, Protokollarchiv, Etiketten, Module und Lizenz sowie die Datensicherung Schritt für Schritt und hat ein Suchfeld.

**Erste Schritte (ab 1.66.0):** Beim ersten Start zeigt das Programm oben eine Karte „In 4 Schritten zum ersten Protokoll“ (Firma, Prüfer/in und Prüfgerät, Kunde, erstes Gerät). Mit „Später“ blenden Sie sie aus; über „❓ Hilfe“ holen Sie sie zurück.

Für das Lesen ohne Programm und zum Ausdrucken liegt im Programm-Ordner die `Kurzanleitung.html` (mit Bildern, A4).


![Ex-Reiter mit Prüfanlass, Prüfgrad, Mängeln und Fristen](screenshots/07-ex-tab.png)

Der **Ex-Ausdruck** (A4 hoch) hat auf jeder Seite eine Kopfzeile mit Seitenzahl; die Geräte-Tabelle zeigt Zone, Kennzeichnung, Geräteschutzniveau und Prüfgrad:

![PDF des Ex-Protokolls](screenshots/08-pdf-ex.png)

**Am Handy** ordnet sich das Formular in einer einzigen Spalte an:

<img src="screenshots/05-mobile.png" alt="Gerätekarte am Handy" width="320">

## Systemvoraussetzungen
- **Windows, macOS, Linux** mit einem aktuellen Browser (Edge, Chrome, Firefox, Safari). Kein Internet, keine Installation, kein Server.
- **iPad und iPhone: derzeit nicht unterstützt.** Die Dateien-App öffnet die HTML-Datei nur in der Schnellansicht und führt ihre Skripte
  nicht aus – man sähe eine leere Seite. Die Oberfläche selbst ist für Touch und Tablet-Größen gebaut und in einem Prüfbrowser
  (WebKit mit iPad-/iPhone-Profil) gemessen; ein Betrieb auf Apple-Geräten ist aber **nicht an einem echten Gerät geprüft** und wird
  nicht zugesagt. Wer es dennoch probiert: Sicherungsdatei regelmäßig anlegen (siehe unten).

## Herunterladen
- Neueste **Windows-Version (ZIP)**: siehe **[Releases](../../releases/latest)**.
- Oder die Datei `Prüfprotokoll Elektroprüfung.html` hier direkt speichern und öffnen.

## Lizenz
Ohne Lizenzschlüssel läuft das Programm als **Testversion** (Ansehen/Eingeben; Drucken,
Speichern und Export gesperrt). Den Schlüssel bekommst du vom Anbieter.
**Beispielprotokoll und Muster-PDF:** Im gelben Testversion-Band zeigt „📄 Beispielprotokoll und Muster-PDF“ ein fertig
ausgefülltes Beispiel (ortsveränderlich und ortsfest, erfundene Daten) und druckt es als Muster mit dem Wasserzeichen
„MUSTER — nicht gültig“. Deine eigenen Eingaben bleiben dabei unberührt; „✕ Beispiel schließen“ zeigt sie wieder. Oben im Programm
unter **„🔑 Lizenz & Updates"** Namen + Schlüssel eintragen → die gekauften Module sind frei.

**Module.** Das Programm hat drei Module, die pro Gerät einzeln oder kombiniert freigeschaltet werden:
**Ortsveränderlich**, **Ortsfeste** und **Ortsfeste EX**. Reiter ohne Modul bleiben sichtbar (🔒) –
ansehen und ausprobieren geht, Drucken und Sichern sind dort gesperrt. Unter „🧩 Module freischalten“
kannst du weitere Module anfragen; deine Eingaben bleiben beim Freischalten vollständig erhalten.
Bisherige Schlüssel (`PPE2-…`, `PPE4-…`) gelten weiter für alle Module.

**Gerätebindung.** Ein Schlüssel gilt für **genau ein Gerät** (einen Rechner): Er gehört zu deinem
Firmennamen und zum **Geräte-Code** dieses Rechners (unter „🔑 Lizenz & Updates“ → „Dein Geräte-Code“).
Auf einem anderen Rechner gilt er nicht; jeder Rechner braucht einen eigenen Schlüssel.


## Update ohne Datenverlust

Wenn eine neue Version bereitsteht, zeigt das Programm zuerst **„Was ist neu“**. Beim Klick auf **„Sichern und Update laden“** legt es
**zuerst eine Sicherungsdatei** in Ihren Download-Ordner und lädt danach das Update-Paket. Die neue Datei gehört in **denselben Ordner**
wie die alte. Liegt sie an einem anderen Ort, ist das Programm zunächst leer, weil der Browser die Daten nach dem Speicherort trennt –
dann die Sicherung einspielen („Sicherung wiederherstellen“ oder die Datei ins Fenster ziehen).

## Prüfer und Messgeräte einmal anlegen (ab 1.86.0)
Im Protokollkopf öffnet „👤 Prüfer verwalten …“ den Prüferstamm (Name, Qualifikation), „🔧 Prüfgeräte verwalten …“ den Gerätestamm
(Hersteller/Typ, Serien-Nr., Kalibrierdatum, nächste Kalibrierung). Beim Wählen übernimmt das Protokoll eine Kopie; der Ausdruck nennt Prüfer mit
Qualifikation und Gerät mit Kalibrierstand. Ist die Kalibrierung zum Prüfdatum abgelaufen, erscheint ein Hinweis – gesperrt wird nichts.
Bereits gespeicherte Protokolle behalten ihren Text. Der Stamm ist in der Datensicherung enthalten.

## Daten sichern – damit beim Löschen der Browserdaten nichts verloren geht
Deine Daten liegen nur im Browser dieses Rechners. Löscht jemand dort die **Browserdaten bzw. Websitedaten**
(„Cookies und Websitedaten“), sind sie weg – auch die Lizenz. Nur den Cache (Bilder und Dateien) zu leeren, schadet nicht.
Darum gibt es unter **„🗄️ Backup“** die Datensicherung:
- **Automatisch (Chrome, Edge):** einmal „📁 Sicherungsordner wählen“, z. B. auf dem Netzlaufwerk oder USB-Stick. Das
  Programm legt seine Sicherung dann selbst dort ab – nach jedem fertigen Protokoll und spätestens alle 7 Tage.
- **Andere Browser:** Ein Band oben erinnert dich; „💾 Jetzt sichern“ legt die Datei in den Download-Ordner.
- **Wiederherstellen:** Sicherungsdatei einfach ins Programmfenster ziehen oder „♻️ Datei wählen“. Startet das Programm
  ohne Daten, bietet es das von selbst an. Alles kommt genau so zurück: Protokolle, Protokollarchiv, Kunden, Katalog, Anlagen,
  Prüfgeräte, Firmendaten mit Logo, Fotos, Einstellungen und Lizenz. Mit vielen Fotos wird die Sicherungsdatei größer;
  wie groß sie ungefähr ist, steht unter „🗄️ Backup“.
- **Beschädigte Sicherung:** Stimmt die Prüfsumme der Datei nicht, warnt das Programm in Rot. Eingespielt wird sie nur, wenn du
  ausdrücklich bestätigst, dass Daten fehlen oder falsch sein können. Vorher legt das Programm eine Sicherung des jetzigen Stands in den
  Download-Ordner; unter „🗄️ Backup“ bleibt ein Vermerk stehen.
- **Zwei Fenster:** Ist das Programm zweimal offen (zweiter Tab, Doppelklick), warnt das zweite Fenster, sobald im anderen
  gespeichert wurde („In einem anderen Fenster wurde gespeichert“), und speichert erst nach „🔄 Neu laden“ wieder – so überschreibt
  kein Fenster still die Eingaben des anderen. Am besten nur in einem Fenster arbeiten.
- **Hilfe bei Problemen:** „🩺 Diagnose-Datei speichern“ legt eine Datei nur mit Technik an (Fassung, Browser, Speichergrößen, letzte Fehler) – ohne Kunden-, Firmen- oder Messdaten, ohne Lizenzschlüssel. Das Programm sendet nichts; du gibst die Datei nur weiter, wenn du danach gefragt wirst. Ein Balken zeigt, wie voll der Browser-Speicher ist; ab 80 % erscheint ein ruhiger Hinweis.
- **Dauerhafte Ablage:** Das Programm bittet den Browser nach dem ersten fertigen Protokoll um dauerhaften Speicher (ohne eigenen Dialog). Im Fenster „Datensicherung“ siehst du, ob er zugesagt wurde; wenn nicht, steht dort „Sicherung empfohlen“. Vor dem Löschen der Browserdaten von Hand schützt nur die Sicherungsdatei.
- **Lizenz:** steckt in jeder Sicherung, lässt sich als Lizenzdatei speichern und steht in der E-Mail, mit der du ihn bekommen hast.
  Firmenname und Schlüssel erneut eintragen genügt – auf demselben Rechner gilt der Schlüssel weiter.

## Updates
Im Programm auf **„🔑 Lizenz & Updates" → „Auf Updates prüfen"**. Ist eine neue Version da,
erscheint oben ein grünes Band **„⬇️ Update-Paket laden"** – es lädt das komplette ZIP.
Danach entpacken und die Dateien in den bisherigen Programm-Ordner kopieren/ersetzen
(gleicher Ordner und gleicher Dateiname → gespeicherte Eingaben bleiben erhalten).

**Heißt deine Programmdatei „Pr├╝fprotokoll Elektropr├╝fung.html“?** Bis 1.97.4 hat Windows den Namen beim Entpacken falsch
angezeigt; in neuen Downloads stimmt er. Behalte beim Update trotzdem deinen bisherigen Dateinamen: Firefox
speichert die Daten je Dateiname, unter einem anderen Namen startet das Programm dort zunächst leer. Speichere vorher über
„🗄️ Backup“ eine Sicherung; die Schritte stehen in der `LIESMICH.txt`.

## Datenschutz und Netzwerkverbindungen
Alle Eingaben (Protokolle, Kunden, Geräte-Katalog, Lizenz) bleiben **nur lokal im Browser** dieses
Rechners gespeichert; es gibt keinen Server des Anbieters, kein Konto, keine Telemetrie und keine
Nutzungsstatistik. Die Lizenzprüfung läuft komplett lokal. Das Programm lädt keine Skripte,
Schriften oder Bilder von fremden Servern nach. Sicherungs- und Lizenzdateien schreibt das Programm nur
dorthin, wo du es festlegst (Download-Ordner oder der gewählte Sicherungsordner).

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
  Markierung 2“) bei einer Anlage mit Koordinaten lädt das Programm Kartenbilder von
  `tile.openstreetmap.org`; dabei erfährt der Kartendienst den angezeigten Ausschnitt und deine IP-Adresse.
  Die Links „OpenStreetMap ↗“ und „Google Maps ↗“
  öffnen nur beim Anklicken einen neuen Tab, die Koordinaten stehen dann in der Adresse.
  Das **Setzfeld** für die zweite Markierung („📍 Auf der Karte setzen“) rechnet im Programm und
  stellt ohne eingeschaltetes Kartenbild **keine** Verbindung her.
- **Firmendaten und Logo** („🏢 Eigene Firma“) bleiben im Browser dieses Rechners und werden nirgends hin
  gesendet.
- **Rückmeldung per E-Mail** öffnet auf Knopfdruck eine vorausgefüllte Nachricht (nur mit der
  Programm-Version) in deinem Mail-Programm; abgeschickt wird sie nur von dir.

© 2026 Robert Manuwald · Version 1.104.1

---
*Automatisch veröffentlichte Kundenversion. Dieses Repo enthält bewusst nur die
Kundendateien – keine Kundendaten und keine Entwickler-Werkzeuge.*
