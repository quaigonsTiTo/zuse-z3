# Zuse Z3: Aufbau und Betreuung

## Dateien

Kopieren Sie `Z3_Simulation_v2.html` in einen Ordner auf dem Laptop, zum Beispiel `C:\Z3`. Eigene Klänge kommen in den Unterordner `sounds` (siehe `Z3_Sound_Anleitung_v1.md`). Ein Internetzugang ist nicht nötig.

## Start als Exponat

Im Kioskmodus läuft der Browser ohne Adressleiste im Vollbild, und Esc beendet das Vollbild nicht. Legen Sie dafür eine Verknüpfung mit diesem Ziel an:

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --kiosk "file:///C:/Z3/Z3_Simulation_v2.html"
```

Mit Microsoft Edge:

```
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --kiosk "file:///C:/Z3/Z3_Simulation_v2.html" --edge-kiosk-type=fullscreen
```

Schließen Sie vorher alle anderen Fenster des Browsers, sonst öffnet er die Seite unter Umständen im laufenden Fenster. Beenden lässt sich der Kioskmodus mit Alt + F4.

Nach dem Start klicken Sie einmal auf „Netz EIN“. Erst dieser Klick gibt den Ton frei, denn der Browser verlangt dafür eine Benutzeraktion. Danach bleibt die Maschine eingeschaltet. Nach 90 Sekunden ohne Eingabe startet der Vorführmodus.

Schalten Sie Bildschirmschoner, Ruhezustand und automatisches Abdunkeln des Laptops ab. Die Seite versucht das Abschalten des Bildschirms zwar selbst zu verhindern, ob der Browser das bei einer lokalen Datei zulässt, ist aber nicht sicher. Am besten steht die Laptop-Tastatur außer Reichweite oder ist abgedeckt.

## Tastenkürzel für die Betreuung

| Kürzel | Wirkung |
|---|---|
| Strg + Umschalt + E | Einstellungen öffnen oder schließen |
| Strg + Umschalt + R | Grundzustand: Kreisfläche geladen, alle Eingaben gelöscht, Netz bleibt EIN |
| Strg + Umschalt + D | Vorführmodus sofort starten oder beenden |
| Strg + Umschalt + K | Laptop-Tastatur für Besucher ein- oder ausschalten |
| Esc | Dialog oder Durchlauf schließen (außerhalb des Kioskmodus verlässt Esc auch das Vollbild) |

Strg + Alt scheidet als Kombination aus, weil es auf deutschen Tastaturen AltGr entspricht.

## Einstellungen

In den Einstellungen (Strg + Umschalt + E) legen Sie fest:

- Tempo beim Start: Original 5,33 Hz, Regler (1 bis 25 Hz) oder Turbo
- Ton gesamt an oder aus, Lautstärke der Maschine, Lautstärke des Motors (0 schaltet das Hintergrundbrummen ab)
- nach wie vielen Sekunden ohne Eingabe der Vorführmodus startet (15 bis 600, Vorgabe 90)
- Klangquelle: automatisch, nur Aufnahmen oder nur erzeugt, mit Anzeige, welche Dateien gefunden wurden
- Lampentest vor jeder Vorführung
- Laptop-Tastatur für Besucher (Vorgabe: aus)

Die Einstellungen speichert der Browser auf dem Laptop. Sie gelten also auch nach einem Neustart.

## Selbsttest

Die Schaltfläche „Selbsttest“ in den Einstellungen prüft die Rechenwerte der Z3 Bit für Bit gegen die Testfälle aus dem Technischen Konzept. Alternativ hängen Sie `#test` an die Adresse an. Alle 17 Fälle müssen „OK“ zeigen.
