# Notfall-Recovery (USB-Flash)

Diese Seite beschreibt, wie die Firmware direkt per USB/Serial neu aufgespielt werden kann – zum Beispiel wenn OTA-Updates nicht mehr funktionieren, die Platine im Boot-Loop steckt oder die Web-UI nicht erreichbar ist.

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

**Python muss installiert sein** (Python 3.7 oder neuer):
- [python.org/downloads](https://www.python.org/downloads/)
- Bei Installation „Add Python to PATH" aktivieren

```bash
# esptool installieren
pip install esptool

# Oder mit pip3
pip3 install esptool

# Version prüfen
esptool.py version
```

**Windows-Hinweis:** Falls `esptool.py` nicht gefunden wird:
```cmd
python -m esptool version
```

---

## Schritt 1: Firmware herunterladen

Aktuelle `firmware.bin` aus den [GitHub Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) herunterladen.

---

## Schritt 2: COM-Port/Device ermitteln

### Windows

1. Gerätemanager öffnen (Win+X → Gerätemanager)
2. Platine per USB anschließen
3. Unter „Anschlüsse (COM & LPT)" den neuen Eintrag notieren
   - Beispiel: `Silicon Labs CP210x USB to UART Bridge (COM3)`
   - COM-Nummer merken (hier: `COM3`)

**Per PowerShell:**
```powershell
Get-WMIObject Win32_SerialPort | Select-Object Name, DeviceID
```

### Linux

```bash
ls /dev/ttyUSB* /dev/ttyACM*
# Oder nach Anschluss:
dmesg | tail -20 | grep tty
```

Typischerweise: `/dev/ttyUSB0`

### macOS

```bash
ls /dev/cu.usbserial* /dev/cu.SLAB*
```

---

## Schritt 3: Platine in Flash-Modus versetzen

Bei der HB-RF-ETH Platine ist kein manuelles Eingreifen nötig – esptool.py versetzt die Platine automatisch in den Flash-Modus.

**Falls automatisch nicht klappt (manuelle Methode):**
1. BOOT-Button auf der Platine gedrückt halten
2. USB-Kabel anstecken (oder RESET drücken)
3. BOOT-Button loslassen
4. Jetzt esptool ausführen

---

## Schritt 4: Firmware flashen

### Vollständiges Flash (empfohlen für Notfall-Recovery)

```bash
# Linux / macOS
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 \
  --before default_reset --after hard_reset \
  write_flash 0x10000 firmware.bin

# Windows (CMD / PowerShell)
esptool.py --chip esp32 --port COM3 --baud 921600 ^
  --before default_reset --after hard_reset ^
  write_flash 0x10000 firmware.bin
```

### Mit python (falls esptool.py nicht im PATH)

```bash
python -m esptool --chip esp32 --port COM3 --baud 921600 write_flash 0x10000 firmware.bin
```

### Erwartete Ausgabe

```
esptool.py v4.x
Serial port COM3
Connecting....
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
...
Compressed 906256 bytes to 530123...
Writing at 0x00010000... (100 %)
Wrote 906256 bytes
Hash of data verified.
Hard resetting via RTS pin...
```

---

## Schritt 5: Komplettes Löschen (optionaler Schritt)

Falls Probleme mit alten NVS-Einstellungen bestehen, kann der Flash komplett gelöscht werden:

```bash
# Flash komplett löschen (alle Einstellungen gehen verloren!)
esptool.py --chip esp32 --port /dev/ttyUSB0 erase_flash

# Danach Firmware neu flashen (Schritt 4)
```

> ⚠️ **Warnung:** Löscht alle Einstellungen, Passwörter und gespeicherte Konfigurationen!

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

### Windows: Arduino IDE Serial Monitor

1. Arduino IDE öffnen
2. Tools → Port → COM3 auswählen
3. Tools → Serial Monitor öffnen
4. Baudrate auf **115200** stellen

### Linux / macOS: minicom

```bash
# minicom installieren
sudo apt install minicom    # Debian/Ubuntu
brew install minicom        # macOS

# Verbinden
minicom -b 115200 -D /dev/ttyUSB0
```

### Linux / macOS: screen

```bash
screen /dev/ttyUSB0 115200
# Beenden: Strg+A, dann K
```

### Linux / macOS: picocom (empfohlen)

```bash
# picocom installieren
sudo apt install picocom    # Debian/Ubuntu
brew install picocom        # macOS

# Verbinden
picocom -b 115200 /dev/ttyUSB0
# Beenden: Strg+A, dann Strg+X
```

---

## Typische Boot-Ausgabe (erfolgreich)

```
I (0) boot: ESP-IDF v5.1.x
I (xxx) boot: Secure Boot disabled
I (xxx) boot: Flash Mode: QIO
I (xxx) boot: Compile time: ...
I (xxx) boot: ELF file SHA256: ...
I (xxx) cpu_start: Starting scheduler on PRO CPU.
I (xxx) HB-RF-ETH: Version 2.1.7 starting
I (xxx) HB-RF-ETH: Ethernet init
I (xxx) HB-RF-ETH: HTTP server started
I (xxx) HB-RF-ETH: Radio module detected: HM-MOD-RPI-PCB
```

---

## Troubleshooting esptool

### „Failed to connect to ESP32"

1. Platine manuell in Flash-Modus versetzen (BOOT-Button, siehe oben)
2. Baudrate auf 460800 oder 115200 reduzieren:
   ```bash
   esptool.py --port COM3 --baud 115200 write_flash 0x10000 firmware.bin
   ```
3. Anderes USB-Kabel testen (Datenkabel, kein Ladekabel)
4. Anderen USB-Port am PC testen
5. USB-Hub entfernen (direkte Verbindung)

### „Wrong boot mode detected" / „Chip not supported"

- Platine manuell in Flash-Modus versetzen
- `--before default_reset` weglassen und BOOT-Button manuell drücken

### Kein COM-Port unter Windows

- CP210x USB-UART-Treiber installieren:
  [Silicon Labs CP210x Treiber](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

---

## Nach der Recovery

1. Platine per mDNS oder IP aufrufen
2. Mit Passwort `admin` anmelden
3. **Passwort sofort ändern!**
4. Einstellungen neu konfigurieren: [[Konfiguration]]

Weitere Hilfe: [[Fehlerbehebung]]
