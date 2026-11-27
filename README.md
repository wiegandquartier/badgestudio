# Badge Studio

Eine eigenständige Web-App, mit der man LED-Namensschilder mit 11×44 Pixeln gestaltet und per **Bluetooth** oder **USB** direkt aus dem Browser überträgt. Die App ist eine einzige HTML-Datei und braucht weder Installation noch Server oder App-Store.

Getestet wird mit dem Badge **DD4503-10** (Typ B1144, Chip WCH CH583). Gedacht ist die App für die ganze verbreitete „LSLED“-Familie, die auch mit der App *Badge Magic* funktioniert.

## Funktionen

- **8 Slots**, jeder mit eigenem Modus, Tempo (1–8), Blinken und Laufrahmen
- **9 Anzeigemodi:** Laufschrift links/rechts, hoch/runter, stehend, Animation, Schneeflocken, Bild (Vorhang), Laser
- **Text** in eingebauten Pixelschriften:
  - Klassisch 5×7 und 5×7 fett (mit Umlauten, ß, €)
  - Mini 3×5, damit passen **zwei Zeilen** aufs Badge
  - jede installierte Systemschrift oder eine **eigene Schriftdatei** (.ttf/.otf/.woff), auf 11 px Höhe umgerechnet
  - Symbole: ♥ ☺ ★ → ← ✓ ♪ ☀
- **Pixel-Editor** mit Stift, Radierer, Rückgängig, Verschieben, Spiegeln, Invertieren, frei wählbarer Breite, Bild-Import und **Animations-Frames** (48 px pro Frame)
- **Live-Vorschau** des Badges, wahlweise für den aktuellen Slot oder alle Slots
- Projekte als **JSON speichern und laden**, der aktuelle Stand bleibt außerdem automatisch im Browser erhalten
- Hex-Dump des Datenpakets zum Debuggen

## Benutzung

1. `index.html` in **Chrome** oder **Edge** öffnen. Safari und Firefox können weder Web Bluetooth noch WebHID, auf dem iPhone geht es deshalb nicht.
2. Inhalte gestalten.
3. Übertragen:
   - **Bluetooth:** Badge einschalten, dann die obere Taste noch einmal kurz drücken, bis das Bluetooth-Symbol erscheint. Danach auf „Per Bluetooth senden“ klicken und „LSLED“ wählen.
   - **USB:** Badge per USB-C anstecken, auf „Per USB senden“ klicken und das Gerät („CH583“, Kennung 0416:5020) wählen.

Wird das Badge in der Auswahl nicht angezeigt, unter „Übertragung“ den Haken bei „Alle Geräte in der Auswahl zeigen“ setzen.

Neue Slots starten im Modus **Stehend**.

### Linux (Chrome/Chromium)

**USB:** Chromium darf `/dev/hidraw*` standardmäßig nicht öffnen, die Verbindung schlägt dann nach der Auswahl fehl. Abhilfe ist eine udev-Regel:

```sh
echo 'KERNEL=="hidraw*", ATTRS{idVendor}=="0416", ATTRS{idProduct}=="5020", MODE="0660", TAG+="uaccess"' \
  | sudo tee /etc/udev/rules.d/99-led-badge.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Danach das Badge ab- und wieder anstecken.

**Bluetooth:** Web Bluetooth ist unter Linux hinter einem Flag versteckt. Unter `chrome://flags/#enable-experimental-web-platform-features` aktivieren und den Browser neu starten. BlueZ muss laufen (`systemctl status bluetooth`).

**Snap-Chromium** (z. B. Ubuntu) ist zusätzlich abgeschottet:

```sh
sudo snap connect chromium:raw-usb
sudo snap connect chromium:bluez
```

Klappt es trotzdem nicht, Google Chrome als .deb verwenden, das läuft ohne Snap-Abschottung.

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

- Die Frame-Breite im Animationsmodus (48 px) ist noch nicht am echten Badge bestätigt.
- Die Vorschau der Modi Schneeflocken, Bild und Laser ist nur angenähert.
- Die Helligkeits-Einstellung wirkt nicht bei jeder Firmware.

## Lizenz

[MIT](LICENSE) © 2026 Wiegand Quartier
