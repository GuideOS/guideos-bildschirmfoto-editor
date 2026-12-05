# GuideOS Bildschirmfoto-Editor

Ein benutzerfreundliches Werkzeug zum Erstellen, Bearbeiten und Speichern von Bildschirmfotos unter Linux. Der GuideOS Bildschirmfoto-Editor basiert auf Python, GTK4 und libadwaita und bietet neben verschiedenen Aufnahmeoptionen auch praktische Werkzeuge zur nachträglichen Bearbeitung.

## Version: 3.2-0

## Entwickler: evilware666 & Helga (KI Assistent)

## Lizenz: GPLv.3

## Funktionen

Der Bildschirmfoto-Editor bietet drei Aufnahmemöglichkeiten:

- **Bereich auswählen:** Einen beliebigen Bildschirmbereich mit der Maus markieren.
- **Ganzer Bildschirm:** Den gesamten Bildschirm aufnehmen.
- **Aktives Fenster:** Das nach dem Ausblenden des Editors fokussierte Fenster inklusive Fensterdekoration aufnehmen (unter X11 und GNOME Wayland).

Zusätzlich steht ein Timer mit folgenden Verzögerungen zur Verfügung:

- Sofort
- 3 Sekunden
- 5 Sekunden
- 10 Sekunden

### Bildschirmfotos bearbeiten

Nach der Aufnahme wird das Bild automatisch im integrierten Editor geöffnet.

Folgende Werkzeuge stehen zur Verfügung:

| Werkzeug | Funktion |
|---|---|
| Auswahl | Vorhandene Elemente auswählen und verschieben |
| Linie | Gerade Linien zeichnen |
| Rechteck | Rechtecke einzeichnen |
| Kreis | Ellipsen und Kreise zeichnen |
| Pfeil | Pfeile zur Hervorhebung einfügen |
| Text | Text an beliebiger Stelle einfügen |
| Marker | Bereiche farblich hervorheben |
| Freihand | Freihändig zeichnen |
| Verpixeln | Bildbereiche verpixeln |
| Lupe | Bildbereiche vergrößert darstellen |

Weitere Bearbeitungsfunktionen:

- Individuelle Farbauswahl inklusive Transparenz
- Anpassbare Strichstärken
- Einstellbare Schriftgrößen
- Unterschiedliche Lupenvergrößerungen
- Einstellbare Pixelgröße beim Verpixeln
- Rückgängig und Wiederholen
- Elemente nachträglich auswählen und verschieben
- Ausgewählte Elemente mit der Entf-Taste löschen
- Zoomfunktion mit Strg + Mausrad

### Speichern und Weiterverarbeiten

Bearbeitete Bildschirmfotos können:

- Als PNG-Datei gespeichert werden.
- Direkt in die Zwischenablage kopiert werden.
- Mit einem anderen installierten Bildbearbeitungsprogramm geöffnet werden.

Der Editor erkennt unter anderem folgende Programme:

- GIMP
- Krita
- Pinta
- Inkscape
- Shotwell
- GNOME Bildbetrachter
- LibreOffice Draw
- KolourPaint
- MyPaint
- Firefox
- Google Chrome
- Chromium
- ImageMagick

Das zuletzt verwendete externe Programm wird gespeichert.

## Unterstützte Displaysysteme

### X11

Unter X11 werden die Bildschirmaufnahmen über ImageMagick (`import`) erstellt.

Für die Aufnahme des aktiven Fensters werden zusätzlich `xdotool` und `xwininfo` verwendet.

### Wayland

Unter Wayland verwendet das Programm mehrere Aufnahmewege mit automatischer Rückfallmöglichkeit:

1. GNOME-Shell-Screenshot über D-Bus
2. XDG Desktop Portal
3. `grim`
4. `gnome-screenshot`

Für die Aufnahme des fokussierten Fensters wird zuerst GNOME Shells
`ScreenshotWindow`-D-Bus-Methode verwendet. Falls sie nicht verfügbar ist,
wird `gnome-screenshot -w` versucht. Als weitere Rückfallmöglichkeit öffnet
sich das interaktive XDG Screenshot-Portal, über das das Fenster ausgewählt
werden kann.

## Einstellungen

Der Bildschirmfoto-Editor speichert seine Einstellungen automatisch.

Dazu gehören:

- Zuletzt verwendeter Speicherordner
- Timer-Einstellung
- Werkzeugfarbe
- Individuelle Strichstärken der Werkzeuge
- Schriftgröße
- Lupenvergrößerung
- Pixelgröße
- Zoomstufe
- Fenstergrößen und Fensterzustände
- Zuletzt verwendetes externes Programm

Die Konfigurationsdatei befindet sich hier:

```text
~/.config/guideos-screenshot-editor.json
```

## Voraussetzungen

- Linux
- Python 3
- GTK 4
- libadwaita
- PyGObject
- Pycairo
- GdkPixbuf

Zusätzliche Programme für die Bildschirmaufnahme:

| Programm | Verwendung |
|---|---|
| ImageMagick | Bildschirmaufnahmen unter X11 |
| xdotool | Ermitteln des aktiven Fensters unter X11 |
| xwininfo | Ermitteln der Fenstergeometrie unter X11 |
| gdbus | GNOME-Shell-Aufnahmen unter Wayland |
| grim | Optionaler Wayland-Fallback |
| gnome-screenshot | Optionaler Wayland-Fallback und Fensteraufnahme |

## Installation unter Debian

Die benötigten Python- und GTK-Komponenten können unter Debian beispielsweise mit folgendem Befehl installiert werden:

```bash
sudo apt install python3 python3-gi python3-cairo \
gir1.2-gtk-4.0 gir1.2-adw-1 imagemagick \
xdotool x11-utils
```

Für die optionalen Wayland-Fallbacks können zusätzlich installiert werden:

```bash
sudo apt install grim gnome-screenshot
```

Die Verfügbarkeit einzelner Pakete hängt von der verwendeten Debian-Version und den aktivierten Paketquellen ab.

## Starten

Nach Installation der Abhängigkeiten kann das Programm direkt gestartet werden:

```bash
python3 guideos-screenshot-editor.py
```

## Bedienung

1. Programm starten.
2. Gewünschte Aufnahmeart auswählen.
3. Bei Bedarf einen Timer einstellen.
4. Bildschirmfoto erstellen.
5. Aufnahme im Editor bearbeiten.
6. Ergebnis speichern, kopieren oder mit einem anderen Programm öffnen.

**Tipp:** Im Editor lässt sich die Ansicht mit `Strg + Mausrad` vergrößern und verkleinern.

## Projektinformationen

| Information | Angabe |
|---|---|
| Projekt | GuideOS Bildschirmfoto-Editor |
| Version | 3.2-0-combined |
| Programmiersprache | Python 3 |
| Oberfläche | GTK 4 / libadwaita |
| Grafikverarbeitung | Cairo / GdkPixbuf |
| Autor | evilware666 & Helga (KI Assistent) |
| Lizenz | GPL-3.0 |

## GuideOS

Der Bildschirmfoto-Editor ist ein Projekt aus dem GuideOS-Umfeld.

**GuideOS – von der Community für die Community.**
