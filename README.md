# Badge Studio

Eine eigenständige Web-App, mit der man LED-Namensschilder mit 11×44 Pixeln gestaltet und per **Bluetooth** oder **USB** direkt aus dem Browser überträgt. Die App ist eine einzige HTML-Datei und braucht weder Installation noch Server oder App-Store.

Getestet wird mit dem Badge **DD4503-10** (Typ B1144, Chip WCH CH583). Gedacht ist die App für die ganze verbreitete „LSLED“-Familie, die auch mit der App *Badge Magic* funktioniert.

## Funktionen

- **8 Slots**, jeder mit eigenem Modus, Tempo (1–8), Blinken und Laufrahmen
- **9 Anzeigemodi:** Laufschrift links/rechts, hoch/runter, stehend, Animation, Schneeflocken, Bild (Vorhang), Laser
- **Text** in eingebauten Pixelschriften:
  - **Klassisch 5×7**: der bewährte Standard (mit Umlauten, ß, €)
  - **Hoch 5×9** und **Hoch schmal 4×9**: 9 Pixel hohe Versalien mit Klein- und Großbuchstaben und Unterlängen, aus der Entfernung am besten lesbar
  - **Hoch schlank 4×9 (serifenlos)**: wie Hoch schmal, aber ohne Serifen. I, l, i, 1, t, r usw. brauchen nur 1–3 Spalten, dadurch passt rund ein Fünftel mehr Text aufs Badge
  - **Kompakt 3×5**: Groß- und Kleinbuchstaben mit Unterlängen, passt viel Text auf 44 Spalten. Mit Enter **zweizeilig**. In der zweiten Zeile ist unten kein Platz mehr, dort fehlen die Unterlängen von g, j, p, q, y
  - **Schmal 3×7**: schmale Schrift mit Groß- und Kleinbuchstaben und zwei Zeilen Unterlänge
  - **Futuristisch 5×7**: kantige Techno-Optik mit doppelt starken Senkrechten
  - **Handy 5×7**: kräftige Schrift im Stil alter Nokia-Handys
  - **Oldschool 5×7**: klassische, dünne Bitmap-Schrift
  - Futuristisch, Handy und Oldschool stammen von domsson (CC0), die Umlaute sind ergänzt
  - **Micro 3×5**: streng 3 Pixel breit (auch M und W), Kleinbuchstaben ohne Unterlängen, deshalb sauber **zweizeilig** mit Enter. Von Ella Jameson (nimaid), CC0
  - Die Größenangaben bezeichnen jeweils Breite × Höhe der Großbuchstaben, ohne Abstand und Unterlänge.
  - jede Schrift wahlweise **fett** und proportional oder mit fester Breite. Hoch 5×9 fett verdoppelt auch die Querstriche und nutzt dafür alle 11 Zeilen
  - Symbole: ♥ ☺ ★ → ← ✓ ♪ ☀
- **Animationen**: Der Modus „Animation“ zeigt die Frames à 48 Spalten nacheinander, jeden so lange, wie es die Tempostufe vorgibt (am Badge bestätigt). Für einen Anfang gibt es die Vorlage „pulsierendes Herz“ (4 Frames).
- **Pixel-Editor** mit Stift, Radierer, Rückgängig, Verschieben, Spiegeln, Invertieren, frei wählbarer Breite, Bild-Import und **Animations-Frames** (48 px pro Frame)
- **Live-Vorschau** des Badges, wahlweise für den aktuellen Slot oder alle Slots
- Projekte als **JSON speichern und laden**, der aktuelle Stand bleibt außerdem automatisch im Browser erhalten
- Hex-Dump des Datenpakets zum Debuggen

## Benutzung

1. `index.html` in **Chrome** oder **Edge** öffnen. Safari und Firefox können weder Web Bluetooth noch WebHID, auf dem iPhone geht es deshalb nicht.
2. Inhalte gestalten.
3. Übertragen:
   - **Bluetooth:** **Zuerst das USB-Kabel abziehen.** Solange das Badge am USB hängt, bleibt es zwar sichtbar, nimmt aber keine Bluetooth-Verbindung an. Dann Badge einschalten, die obere Taste noch einmal kurz drücken, bis das Bluetooth-Symbol erscheint. Danach auf „Per Bluetooth senden“ klicken und „LSLED“ wählen.
   - **USB:** Badge per USB-C anstecken, auf „Per USB senden“ klicken und das Gerät („CH583“, Kennung 0416:5020) wählen.

Wird das Badge in der Auswahl nicht angezeigt, unter „Übertragung“ den Haken bei „Alle Geräte in der Auswahl zeigen“ setzen.

Neue Slots starten im Modus **Stehend**.

**Position auf dem Badge:** Im Modus „Stehend“ verschiebt die Firmware eine Grafik nach rechts, wenn rechts leere Spalten sind, und zwar um so viele Spalten, wie rechts frei sind, höchstens 2. Füllt die Grafik alle 44 Spalten, bleibt sie, wo sie ist. Die App gleicht das beim Senden aus (Option „Versatz der Firmware ausgleichen“, standardmäßig an), damit das Badge zeigt, was die Vorschau zeigt. Nur wenn die Grafik links fast bis zum Rand reicht, kann 1 Spalte Abweichung bleiben.

**Testmuster:** Unter „Übertragung → Senden“ lassen sich statt der eigenen Slots zwei Testmuster schicken:
- *Position*: Rahmen über alle 44 Spalten, Block in den Spalten 0–9, Block in den Spalten 34–43 (Modus Stehend).
- *Animation*: 8 Frames à 48 Spalten mit den Ziffern 1–8. Durchgehende Linien in Spalte 0 und 47, halbe Linien in Spalte 2 (oben) und 45 (unten). So sieht man, welche Spalten eines Frames sichtbar sind und wie schnell das gewählte Tempo ist.

### Linux (Chrome/Chromium)

**USB:** Chromium darf `/dev/hidraw*` standardmäßig nicht öffnen. Abhilfe ist eine udev-Regel. Der Dateiname ist wichtig: Die Nummer muss **kleiner als 70** sein. Die Rechte für den angemeldeten Benutzer werden in `73-seat-late.rules` gesetzt, und `70-snap.chromium.rules` nimmt das Gerät beim Anstecken in die Freigabeliste eines laufenden Chromium-Snaps auf. Beides greift nur, wenn die Tags vorher gesetzt sind. Eine `99-…`-Regel kommt zu spät und bleibt wirkungslos.

```sh
sudo tee /etc/udev/rules.d/69-led-badge.rules <<'EOF'
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0416", ATTRS{idProduct}=="5020", \
  MODE="0660", GROUP="plugdev", TAG+="uaccess", \
  TAG+="snap_chromium_chromium", TAG+="snap_chromium_chromedriver"
EOF
sudo udevadm control --reload-rules
sudo udevadm trigger --action=add --subsystem-match=hidraw
```

Die `snap_chromium_*`-Tags nehmen das Badge in die Geräte-Freigabe (Device-Cgroup) des Chromium-Snaps auf. Ohne sie blockiert snapd den Zugriff, egal welche Rechte die Gerätedatei hat. Bei Google Chrome als .deb sind sie unnötig, schaden aber nicht.

Danach **Chromium vollständig beenden** und neu starten. Die Freigabeliste wird beim Programmstart aufgebaut, ein laufender Browser übernimmt die Änderung nicht. Fenster schließen reicht nicht, weil Hintergrundprozesse weiterlaufen:

```sh
pkill -f chromium && sleep 2 && chromium &
```

Kontrolle (das `+` steht für die gesetzte ACL):

```sh
ls -l /dev/hidraw*     # crw-rw----+ 1 root plugdev …
getfacl /dev/hidraw1   # user:<name>:rw-
udevadm info -q all -n /dev/hidraw1 | grep CURRENT_TAGS   # …:snap_chromium_chromium:…
```

Hinweise zur Fehlersuche:
- `snap connect chromium:raw-usb` hilft nicht: Die App nutzt WebHID (`/dev/hidraw*`), nicht WebUSB (`/dev/bus/usb`).
- `snap connect chromium:hidraw` geht auf einem normalen Desktop nicht, weil es keinen passenden Slot gibt.
- AppArmor ist nicht die Ursache: `/dev/hidraw*` ist über `u2f-devices` bereits erlaubt. Der Zugriff scheitert an der Device-Cgroup.

**Bluetooth:** Web Bluetooth ist unter Linux hinter einem Flag versteckt. Unter `chrome://flags/#enable-experimental-web-platform-features` aktivieren und den Browser neu starten. BlueZ muss laufen (`systemctl status bluetooth`).

**Für Bluetooth das USB-Kabel abziehen.** Mit Kabel wirbt das Badge ohne Namen und bricht Verbindungen mit `le-connection-abort-by-local` ab. Im Auswahldialog taucht es dann höchstens als namenloser Eintrag auf.

Prüfen, ob das Badge im Bluetooth-Modus ist und sendet:

```sh
bluetoothctl --timeout 15 scan le | grep -i lsled
```

Erscheint hier nichts, ist das Badge nicht im Bluetooth-Modus, und es hilft keine Browser-Einstellung. Taucht es nur als MAC-Adresse ohne Namen auf, hängt vermutlich noch das USB-Kabel dran.

**„Connection attempt failed“ ohne USB-Kabel:**
- Steht im Auswahldialog nur ein *unbenanntes* Gerät, ist das oft gar nicht das Badge. Der Dienst `0xFEE0` ist für Huami registriert, also können auch Mi-Band- oder Amazfit-Uhren in der Nähe auftauchen. Mit `bluetoothctl --timeout 15 scan le` nachsehen, welche MAC-Adresse „LSLED“ heißt, und genau diese wählen.
- Veraltete Einträge aus früheren Versuchen (z. B. mit angestecktem Kabel) löschen: `bluetoothctl remove <MAC>`, danach `sudo systemctl restart bluetooth`.
- Gegenprobe außerhalb des Browsers: `bluetoothctl connect <MAC>`. Schlägt das auch fehl, liegt es nicht an Chromium.
- Das Badge bleibt nur eine Weile im Bluetooth-Modus. Taste kurz vor dem Senden drücken.
- Die App versucht die Verbindung bis zu viermal. BlueZ scheitert oft beim ersten Anlauf.

Das Snap-Interface `bluez` ist auf Ubuntu bereits automatisch verbunden. `snap connect chromium:bluez` ist normalerweise nicht nötig, prüfen lässt es sich mit `snap connections chromium`.

Unter Ubuntu ist `chromium-browser` nur noch ein Übergangspaket für den Snap. Brave ist dort ebenfalls ein Snap und hat dieselben Einschränkungen. Klappt es trotzdem nicht, Google Chrome als .deb verwenden.

Web Bluetooth und WebHID brauchen einen *sicheren Kontext*. Eine lokal geöffnete Datei (`file://`) zählt dazu, `http://localhost` ebenfalls, eine Seite über HTTPS (z. B. GitHub Pages) auch.

## Protokoll

| | Bluetooth LE | USB |
|---|---|---|
| Kennung | Name `LSLED`, Service `0xFEE0`, Characteristic `0xFEE1` | HID, VID `0x0416`, PID `0x5020` |
| Paketgröße | 16 Bytes | 64-Byte-Reports |

Aufbau eines Datenpakets:

| Offset | Länge | Inhalt |
|---|---|---|
| `0x00` | 6 | `"wang"` + `0x00` + Helligkeit |
| `0x06` | 1 | Blinken: ein Bit pro Slot (Bit 0 = Slot 1) |
| `0x07` | 1 | Laufrahmen: ein Bit pro Slot |
| `0x08` | 8 | pro Slot: oberes Nibble = Tempo (0–7), unteres = Modus (0–8) |
| `0x10` | 16 | pro Slot: Länge in 8-px-Blöcken (uint16, Big Endian) |
| `0x26` | 6 | Zeitstempel (Jahr & 0xFF, Monat, Tag, Std, Min, Sek) |
| `0x40` | … | Bitmaps: je 8×11-Block 11 Bytes, eine Zeile pro Byte, MSB = linkes Pixel |

Quellen: [fossasia/badgemagic-firmware](https://github.com/fossasia/badgemagic-firmware) und [jnweiger/led-name-badge-ls32](https://github.com/jnweiger/led-name-badge-ls32).

## Offene Punkte

- Die Vorschau der Modi Schneeflocken, Bild und Laser ist nur angenähert.
- Die Helligkeits-Einstellung wirkt nicht bei jeder Firmware.
- Die Positionierung bei Schneeflocken, Bild und Laser ist noch nicht vermessen. Der Ausgleich gilt nur für „Stehend“.

## Lizenz

[MIT](LICENSE) © 2026 Wiegand Quartier

Die Schriften Hoch 5×9, Hoch schmal 4×9, Hoch schlank 4×9, Kompakt und Schmal sind eigene Entwürfe für dieses Projekt. „Futuristisch 5×7“, „Handy 5×7“ und „Oldschool 5×7“ stammen aus den ASCII-Bitmap-Fonts [„futuristic“](https://opengameart.org/content/ascii-bitmap-font-futuristic), [„cellphone“](https://opengameart.org/node/25335) und [„oldschool“](https://opengameart.org/content/ascii-bitmap-font-oldschool) von domsson (CC0), die Umlaute sind für dieses Projekt ergänzt. „Micro 3×5“ ist aus der TTF [„3x5 Microfont Mono“](https://nimaid.itch.io/microfont) von Ella Jameson (nimaid, CC0) gerastert. Die 5×7-Grundschrift folgt dem klassischen glcdfont, der u. a. in Adafruit GFX (BSD-Lizenz) verbreitet ist.
