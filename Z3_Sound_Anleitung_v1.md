# Zuse Z3: Eigene Klänge einbinden

Ja, die Dateinamen sind fest vorgegeben. Die Simulation sucht beim Laden der Seite nach genau sechs Dateien. Jede Datei, die fehlt, ersetzt sie durch den im Browser erzeugten Klang. Sie können also auch nur einzelne Klänge austauschen.

## Ordner und Dateinamen

Legen Sie einen Ordner `sounds` direkt neben die HTML-Datei:

```
Z3/
├── Z3_Simulation_v1.html
└── sounds/
    ├── takt.mp3
    ├── relais.mp3
    ├── schritt.mp3
    ├── leser.mp3
    ├── taste.mp3
    └── motor.mp3
```

Erlaubt sind die Endungen `.mp3`, `.wav` und `.ogg`. Liegen mehrere Formate vor, gewinnt `.mp3` vor `.wav` vor `.ogg`. Schreiben Sie Namen und Endung klein. Windows unterscheidet Groß- und Kleinschreibung zwar nicht, andere Systeme schon.

| Datei | Wann sie erklingt | Empfohlene Länge |
|---|---|---|
| `takt` | bei jedem Takt der Maschine (5,33-mal pro Sekunde) | unter 150 ms |
| `relais` | 2 bis 6 Mal pro Takt, leicht zeitversetzt | 10 bis 50 ms |
| `schritt` | Schrittschaltwerk bei Multiplikation, Division, Wurzel | unter 200 ms |
| `leser` | bei jeder neuen Lochstreifenzeile | unter 200 ms |
| `taste` | bei jedem Tastendruck am Pult | unter 150 ms |
| `motor` | Dauerton, solange „Netz EIN“ ist, läuft in Schleife | 2 bis 10 s |

## Hinweise zu den Aufnahmen

Der Klang muss sofort beginnen, ohne Stille am Anfang. Sonst hinkt der Ton dem Lampenbild hinterher. Kurze Klänge sollten auch kurz ausklingen, denn beim Relais überlagern sich sonst Dutzende Kopien zu einem Rauschen. Die Simulation spielt jeden Klang mit leicht wechselnder Tonhöhe (±5 %) und Lautstärke ab, damit sich Wiederholungen nicht maschinell anhören. Eine einzige gute Aufnahme pro Klang reicht deshalb.

Die Motoraufnahme wird endlos wiederholt. Schneiden Sie sie so, dass Ende und Anfang ohne Knacken ineinander übergehen.

Gleichen Sie die Lautstärke der sechs Dateien vorher grob an, etwa auf −3 dB Spitzenpegel. Die Gesamtlautstärke stellen Sie später in den Einstellungen ein.

## Einbinden und prüfen

1. Dateien in den Ordner `sounds` legen.
2. Die Seite neu laden. Die Dateien werden nur beim Laden gesucht.
3. Einstellungen mit Strg + Umschalt + E öffnen. Unter „Klangquelle“ steht für jede Datei, ob die Aufnahme gefunden wurde („Aufnahme takt.mp3“) oder der erzeugte Klang einspringt („fehlt, erzeugt“).
4. „Netz EIN“ klicken und ein Programm starten. Ohne diesen Klick gibt der Browser keinen Ton frei.

Die Klangquelle hat drei Stufen:

- **automatisch:** Aufnahme, wenn vorhanden, sonst erzeugter Klang. Das ist die Vorgabe.
- **nur Aufnahmen:** Fehlende Klänge bleiben stumm.
- **nur erzeugt:** Die Aufnahmen werden ignoriert.

In der Entwicklerkonsole des Browsers (F12) erscheint für jede fehlende Datei eine Meldung „ERR_FILE_NOT_FOUND“. Das ist normal und hat keine Auswirkung.

## Lizenzen

Am einfachsten sind Aufnahmen unter CC0, denn sie brauchen keine Namensnennung. Für Aufnahmen unter CC BY notieren Sie Urheber und Quelle. Die Namensnennung bauen wir dann in die Hilfe „So geht’s“ ein.
