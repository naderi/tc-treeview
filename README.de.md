# TreeView

[English](README.md) | **Deutsch**

Ein XML-, JSON- und YAML-Betrachter (Lister-Plugin) für den [Total Commander](https://www.ghisler.com), 32 und 64 Bit.
F3 auf einer Datendatei zeigt sie in drei Ansichten: als Baum (wie XML Notepad), als verschachteltes Raster (wie XMLSpy) und als formatierten, farbigen Quelltext.
Große Dateien öffnen sich schnell, fehlerhafte Dateien zeigen trotzdem alles bis zum Fehler. Nativ, keine Laufzeitumgebung, nichts zu installieren außer dem Plugin.

![TreeView zeigt eine JSON-Datei in der Quelltext-Ansicht mit Minimap](docs/screenshot.de.png)

## Unterstützte Dateien

- **XML** und seine Dialekte: `.xml`, `.xsd`, `.xsl`, `.xslt`, `.svg`, `.config`, `.csproj`, `.vbproj`, `.vcxproj`, `.fsproj`, `.props`, `.targets`, `.nuspec`, `.resx`, `.plist`, `.rss`, `.atom`, `.wsdl`, `.kml`, `.gpx`, `.xaml`, `.manifest`, `.xlf`, `.xliff`, `.fb2`, `.rdf`, `.owl`, `.opml`, `.gml`, `.graphml`, `.bpmn`, `.wxs`, `.wxi`, `.wxl`, `.appxmanifest`, `.vsixmanifest`, `.vstemplate`, `.pubxml`, `.runsettings`, `.ruleset`, `.slnx`, `.user`, `.rdl`, `.rdlc`, `.dtsx`, `.tmx`, `.xbrl`, `.xmi`, `.dae`, `.xib`, `.storyboard`, `.musicxml`, `.opf`, `.ncx`, `.xspf`
- **JSON:** `.json`, `.jsonc`, `.json5`, `.geojson`, `.topojson`, `.webmanifest`, `.har`, `.arb` – tolerant: Kommentare, Kommas am Ende, einfache Anführungszeichen
- **JSON Lines:** `.jsonl`, `.ndjson`
- **YAML:** `.yaml`, `.yml` – Anker und Aliase, Merge-Keys, Tags, mehrere Dokumente in einer Datei
- **TOML:** `.toml`
- **Windows-Registrierungsexporte:** `.reg`
- **INI-Dateien:** `.ini`, `.inf` – Sektionen und Schlüssel als Baum; doppelte Sektionen und Schlüssel werden alle angezeigt, `;` und `#` leiten nur am Zeilenanfang einen Kommentar ein

## Funktionen

- ***Baum***: Namen und Werte nebeneinander, Typ-Kennzeichen (Text, Zahl, Bool, Null, Objekt, Array), auf Wunsch mit Anzahl der Unterknoten
- ***Raster***: verschachtelte Tabellen; Arrays gleichartiger Objekte werden zu einer Tabelle mit einer Spalte pro Schlüssel; Spaltenbreiten lassen sich an den Inhalt anpassen
- ***Quelltext***: formatiert und farbig; der ausgewählte Knoten bleibt beim Wechsel der Ansicht ausgewählt
- **Text im Quelltext markieren und kopieren** wie in einem Text-Viewer: mit der Maus ziehen, Doppelklick markiert ein Wort, Umschalt+Klick erweitert, Strg+A markiert alles, Strg+C oder Strg+Einfg kopiert. Ohne Markierung kopiert Strg+C den Wert des ausgewählten Knotens
- **Textcursor** im Quelltext (Kontextmenü > *Textcursor*, `Cursor=0` in `TreeView.ini`): Die Pfeiltasten bewegen ihn, Umschalt markiert, Strg+Pfeile springen wortweise, Pos1/Ende und Strg+Pos1/Ende wie in einem Editor. Nur die Cursor-Zeile wird hervorgehoben; die Statusleiste zeigt Zeile, Spalte und die Größe der Markierung (Zeichen und Zeilen)
- **Minimap** im Quelltext: eine farbige Übersicht des gesamten Textes am rechten Rand; per Klick oder Ziehen wird gescrollt. Umschalten mit dem Icon am rechten Ende der Leiste (dasselbe Icon wie in [Synta](https://digitalent.dev/de/projekte/synta/)), im Kontextmenü oder mit `Minimap=0` in `TreeView.ini`
- **Zeilenumbruch** und **Formatiert anzeigen** als Icon-Knöpfe in der Leiste des Quelltexts (dieselben Icons wie in [Synta](https://digitalent.dev/de/projekte/synta/)): *Zeilenumbruch* (Taste W, `Wrap=1` in `TreeView.ini`) bricht lange Zeilen an der Fensterbreite um; *Formatiert anzeigen* (Strg+Umschalt+B, `Formatted=0` in `TreeView.ini`) zeigt XML und JSON neu eingerückt oder genau so, wie sie in der Datei stehen, z. B. minifiziertes JSON
- **Werte direkt bearbeiten**: Doppelklick auf einen Wert (im Quelltext markiert ein Doppelklick ein Wort), Strg+E oder F4 (Text, Zahlen, Booleans, XML-Attribute und Elementtext) – nur diese Stelle der Datei wird geändert, Kommentare und Formatierung bleiben erhalten (nicht bei `.reg`-Dateien). In INI-Dateien lassen sich Werte ändern und Schlüssel und Sektionen umbenennen (F2 oder Kontextmenü > *Umbenennen*); Schlüssel und Sektionen können nicht hinzugefügt oder entfernt werden. Geschrieben wird erst beim Speichern mit Strg+S; beim Schließen einer geänderten Datei wird nachgefragt
- **Suchfeld** (optional, standardmäßig aus): *Suchfeld in der Leiste* im Kontextmenü oder `Search=1` in `TreeView.ini` (`Search=2` zeigt nur einen Such-Knopf, der das Feld öffnet; *Suchfeld als Overlay (oben rechts)* oder `Search=3` zeigt es als kleines Feld über der Ansicht in der oberen rechten Ecke – Esc schließt es zuerst, ein zweites Esc den Lister). Eingabe = nächster Treffer, Umschalt+Eingabe = vorheriger, Esc = zurück zur Ansicht; alle Treffer werden markiert, der aktuelle hebt sich ab. Der Knopf `.*` sucht mit einem regulären Ausdruck. In der Quelltext-Ansicht werden die Treffer einzeln durchlaufen, auch mehrere in einer Zeile. Strg+Umschalt+F springt ins Feld (`SearchKey=F` macht Strg+F daraus, leer = kein Kurzbefehl). Neben dem Feld stehen die Nummer des aktuellen Treffers und die Zahl aller Treffer („3 / 12“, rot „Nicht gefunden“); der Suchtext der Total-Commander-Suche (F7 / Strg+F) wird ins Feld übernommen.
- **Farbschemata**: Ayu, GitHub, Solarized, One, Catppuccin, Gruvbox, Tokyo Night, Rosé Pine und Visual Studio, jeweils hell und dunkel (Kontextmenü > *Farbschema*, getrennt für helles und dunkles Design); *Standard* behält die ursprünglichen Farben. Es sind VS-Code-Farbschemata, eigene `*.json`-Dateien kannst du in den Ordner `Themes` neben dem Plugin legen
- Strg+E / F4 auf einem Element oder Container ohne eigenen Wert bearbeitet den ersten Wert darin
- **Immer öffnen** (Kontextmenü): *Zugeklappt* (Standard) oder *Aufgeklappt* – ob Dateien komplett aufgeklappt geöffnet werden; steht als `Expanded=0` / `Expanded=1` in `TreeView.ini`. *Alle aufklappen* / *Alle zuklappen* wirken nur auf die geöffnete Datei
- Wert, Name, Pfad (XPath bei XML, JSONPath bei JSON, `Sektion\Schlüssel` bei INI) oder einen ganzen Knoten als XML/JSON/YAML über das Kontextmenü kopieren
- Pfad des ausgewählten Knotens in der Statusleiste, dazu Format, Kodierung und Anzahl der Knoten
- Syntaxfehler werden mit Zeilennummer gemeldet; alles bis zum Fehler wird trotzdem angezeigt
- Wählbare Schriftart; helles und dunkles Design (automatisch wie Windows, wie Total Commander oder fest) im Windows-11-Look
- Kodierungen: UTF-8, UTF-16 (mit oder ohne BOM), Windows-1252 und die Kodierungsangabe in XML
- Oberfläche auf Deutsch und Englisch (richtet sich nach der Windows-Sprache)

## Download und Installation

1. **`TreeView.zip`** aus der [neuesten Version](https://github.com/naderi/tc-treeview/releases/latest) herunterladen.
2. Die ZIP-Datei im Total Commander öffnen (Enter auf der Datei) und die Frage nach der Installation des Plugins bestätigen.

Die Einstellungen liegen in `TreeView.ini` neben dem Plugin.

## Tasten

| Taste | Aktion |
|---|---|
| Strg+1 / Strg+2 / Strg+3 | *Baum* / *Raster* / *Quelltext* |
| Strg+Tab / Strg+Umschalt+Tab | Nächste / vorherige Ansicht |
| Strg+Plus / Strg+Minus | *Alle aufklappen* / *Alle zuklappen* |
| * | Unterknoten aufklappen, oder zuklappen, wenn schon vollständig offen |
| Strg+E / F4 / Doppelklick | *Wert bearbeiten* |
| W / Strg+Umschalt+B | Quelltext: *Zeilenumbruch* / *Formatiert anzeigen* |
| Strg+A | Quelltext: alles markieren |
| Strg+S | *Änderungen speichern* |
| Strg+C | *Wert kopieren*, im Quelltext die markierte Stelle |
| Strg+Umschalt+C | *XPath kopieren* / *JSONPath kopieren* |
| Strg+Umschalt+F | Ins Suchfeld springen (wenn aktiviert) |
| F7 | Suchen (Suche des Total Commander) |
| F1 | Info |

Weitere Optionen – *Design*, *Farbschema*, *Knöpfe*, *Suchfeld in der Leiste*, *Suchfeld als Overlay (oben rechts)*, *Schriftart…*, *Spaltenbreiten zurücksetzen* – stehen im Kontextmenü (Rechtsklick).

## Sprachen

TreeView gibt es auf Englisch, Deutsch, Spanisch, Französisch, Russisch, Ukrainisch, Chinesisch (vereinfacht und traditionell), Hindi, Portugiesisch und Persisch. Es folgt der Windows-Anzeigesprache; eine andere Sprache wählst du über das Rechtsklick-Menü (*Sprache der Oberfläche*) oder mit `Language=<Name oder Kürzel>` in der `TreeView.ini` (zum Beispiel `Persian` oder `fa`; `auto` folgt Windows, `tc` der Sprache von Total Commander – auch als Eintrag *Wie Total Commander*).

Die Texte stehen in einfachen `.lng`-Dateien im Ordner `Languages`. Für eine neue Sprache kopierst du `Languages\Template.lng`, übersetzt die rechten Seiten und speicherst sie unter einem neuen Namen – sie erscheint dann in der Sprachliste.

Korrekturen und neue Übersetzungen von Muttersprachlern sind sehr willkommen – schick sie bitte als [Issue](https://github.com/naderi/tc-treeview/issues) in diesem Repository.

## Lizenz

Freeware – kostenlos nutzbar, aber **nicht verkäuflich**. Siehe [LICENSE](LICENSE).

## Unterstützung

Wenn TreeView dir Zeit spart, kannst du die Entwicklung auf Ko‑fi unterstützen. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/de/)
