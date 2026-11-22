# Notfall-Recovery (USB-Flash)

Diese Seite beschreibt, wie die Firmware direkt per USB/Serial neu aufgespielt wird – zum Beispiel wenn OTA-Updates nicht mehr funktionieren, die Platine im Boot-Loop steckt oder die Web-UI nicht erreichbar ist.

## Wann ist eine Notfall-Recovery notwendig?

- Platine bootet nach fehlgeschlagenem Update nicht mehr
- Web-UI dauerhaft nicht erreichbar
- Boot-Loop (schnelles Blinken beider LEDs)
- Firmware komplett korrumpiert
- Erstmalige Inbetriebnahme ohne vorherige Firmware

---

## Benötigte Software: esptool.py

Das offizielle Flash-Tool von Espressif.

### Installation

**Python muss installiert sein** (Python 3.9 oder neuer empfohlen):
- [python.org/downloads](https://www.python.org/downloads/)
- Bei Installation „Add Python to PATH" aktivieren

```bash
pip install esptool

# Version prüfen
esptool.py version
```

**Windows-Hinweis:** Falls `esptool.py` nicht gefunden wird:
```cmd
python -m esptool version
```

---

## Schritt 1: Firmware herunterladen

Für eine vollständige Recovery benötigst du **vier Dateien** aus dem jeweiligen [GitHub Release](https://github.com/Xerolux/HB-RF-ETH-ng/releases):
- `bootloader.bin`
- `partitions.bin`
- `ota_data_initial.bin` (falls im Release enthalten, sonst weglassen)
- `firmware_*.bin`

---

## Schritt 2: COM-Port/Device ermitteln

### Windows

1. Gerätemanager öffnen (Win+X → Gerätemanager)
2. Platine per USB anschließen
3. Unter „Anschlüsse (COM & LPT)" den neuen Eintrag notieren
   - Beispiel: `Silicon Labs CP210x USB to UART Bridge (COM3)`
   - COM-Nummer merken (hier: `COM3`)

### Linux

```bash
ls /dev/ttyUSB* /dev/ttyACM*
dmesg | tail -20 | grep tty
```

### macOS

```bash
ls /dev/cu.usbserial* /dev/cu.SLAB*
```

---

## Schritt 3: Platine in Flash-Modus versetzen

Bei der HB-RF-ETH Platine ist meist kein manuelles Eingreifen nötig – esptool.py versetzt die Platine automatisch in den Flash-Modus.

**Falls automatisch nicht klappt (manuelle Methode):**
1. BOOT-Button auf der Platine gedrückt halten
2. USB-Kabel anstecken (oder RESET drücken)
3. BOOT-Button loslassen
4. Jetzt esptool ausführen

---

## Schritt 4: Firmware flashen

### Vollständiges Flash (empfohlen für Notfall-Recovery)

Verwende alle Dateien aus demselben Release. Ersetze `firmware.bin` in den Beispielen durch den tatsächlichen Dateinamen. Das stabile Release v2.4.1 enthält `ota_data_initial.bin`. Bei älteren Releases ohne diese Datei entfällt das Paar `0xd000 ota_data_initial.bin`. Die OTA-Datenpartition muss dann für den Start aus `ota_0` leer sein.

Wenn die Datei fehlt, kannst du auf einer bereits benutzten Platine bei bekannter HB-RF-ETH-ng-Partitionstabelle gezielt nur die OTA-Bootauswahl zurücksetzen. Führe dafür vor dem Schreiben `esptool.py --chip esp32 --port COM3 erase_region 0xd000 0x2000` aus und passe den Port an. Mit esptool v5 lautet das entsprechende Unterkommando `erase-region`. Bei einer fabrikneuen, leeren Platine entfällt dieser Schritt.

```bash
# Linux / macOS
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 \
  --before default_reset --after hard_reset \
  write_flash \
    0x1000 bootloader.bin \
    0x8000 partitions.bin \
    0xd000 ota_data_initial.bin \
    0x10000 firmware.bin
```

```cmd
:: Windows (CMD)
esptool.py --chip esp32 --port COM3 --baud 921600 ^
  --before default_reset --after hard_reset ^
  write_flash 0x1000 bootloader.bin 0x8000 partitions.bin 0xd000 ota_data_initial.bin 0x10000 firmware.bin
```

### Nur App-Partition aktualisieren (wenn Rest intakt)

```bash
esptool.py --chip esp32 --port COM3 --baud 921600 write_flash 0x10000 firmware.bin
```

### Mit python (falls esptool.py nicht im PATH)

```bash
python -m esptool --chip esp32 --port COM3 --baud 921600 write_flash 0x1000 bootloader.bin 0x8000 partitions.bin 0xd000 ota_data_initial.bin 0x10000 firmware.bin
```

### Erwartete Ausgabe

```
esptool.py v4.x
Serial port COM3
Connecting....
Chip is ESP32-D0WD-V3 (revision v3.1)
...
Compressed 1402816 bytes to 850000...
Writing at 0x00010000... (100 %)
Wrote 1402816 bytes
Hash of data verified.
Hard resetting via RTS pin...
```

---

## Schritt 5: Komplettes Löschen (optionaler Schritt)

Falls Probleme mit alten NVS-Einstellungen bestehen, kann der Flash komplett gelöscht werden:

```bash
esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash
# Danach Firmware neu flashen (Schritt 4)
```

> ⚠️ **Warnung:** Löscht alle Einstellungen, Passwörter und gespeicherten Konfigurationen!

---

## Schritt 6: Serielle Konsole (Diagnose)

Nach dem Flash kann der Boot-Vorgang über die serielle Konsole überwacht werden.

### Verbindungsparameter

| Parameter | Wert |
|-----------|------|
| Baudrate | **115200** |
| Datenbits | 8 |
| Parität | Keine |
| Stoppbits | 1 |
| Flusskontrolle | Keine |

### Windows: PuTTY

1. [PuTTY herunterladen](https://www.putty.org/)
2. Connection type: **Serial**
3. Serial line: `COM3` (deinen COM-Port eintragen)
4. Speed: `115200`
5. **Open** klicken
6. Platine neu starten oder RESET drücken

### Linux / macOS: picocom (empfohlen)

```bash
sudo apt install minicom   # oder: brew install picocom
picocom -b 115200 /dev/ttyUSB0
# Beenden: Strg+A, dann Strg+X
```

---

## Typische Boot-Ausgabe (erfolgreich)

```
I (0) boot: ESP-IDF v6.0.2
I (xxx) boot: Secure Boot disabled
I (xxx) boot: Flash Mode: QIO
I (xxx) boot: Compile time: ...
I (xxx) cpu_start: Starting scheduler on PRO CPU.
I (xxx) HB-RF-ETH: Version 2.2.4-Beta.1 starting
I (xxx) HB-RF-ETH: Ethernet init
I (xxx) HB-RF-ETH: HTTP server started
I (xxx) HB-RF-ETH: Radio module detected: HM-MOD-RPI-PCB
```

---

## Troubleshooting esptool

### „Failed to connect to ESP32"

1. Platine manuell in Flash-Modus versetzen (BOOT-Button, siehe oben)
2. Baudrate auf 460800 oder 115200 reduzieren
3. Anderes USB-Kabel testen (**Datenkabel**, kein reines Ladekabel)
4. Anderen USB-Port am PC testen
5. USB-Hub entfernen (direkte Verbindung)

### Kein COM-Port unter Windows

CP210x USB-UART-Treiber installieren:
[Silicon Labs CP210x Treiber](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

---

## Nach der Recovery

1. Platine per mDNS oder IP aufrufen
2. Mit **Benutzername `admin`** und **Passwort `admin`** anmelden
3. Beim ersten Login wird ein **Passwortwechsel erzwungen**
4. Einstellungen neu konfigurieren: [[Konfiguration]]

Weitere Hilfe: [[Fehlerbehebung]]
