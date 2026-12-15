# Zirkel und Lineal – Mathematik interaktiv

Löse klassische Konstruktionsrätsel wie Mittelsenkrechte, Winkelhalbierende, Lot, Sechseck und Quadrat mit möglichst wenigen Schritten – und erfahre, warum man 60° nicht dritteln kann.

*Compass and straightedge* – Solve classic construction puzzles such as perpendicular bisector, angle bisector, perpendicular, hexagon and square in as few steps as possible – and learn why 60° cannot be trisected.

Lernspiel der Abteilung **Reine Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#zirkel-lineal`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 9 Level plus Bonuslevel „60° dritteln?“
- Werkzeuge Gerade, Kreis, Punkt; Schnittpunkte automatisch
- Schrittzähler gegen unsere Lösung, Tipps, animierte Lösung, volle Tastaturbedienung
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Konstruierbare Zahlen (Körpergrad 2^k)
- Unmöglichkeit der Winkeldreiteilung (Wantzel), Würfelverdopplung, Quadratur des Kreises
- Gauß–Wantzel (17-Eck), Mohr–Mascheroni

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-zirkel-lineal`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/zirkel-lineal.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/zirkel-lineal und
  https://github.com/Huskynarr/zirkel-lineal

## Lizenz
MIT, siehe [LICENSE](LICENSE).
