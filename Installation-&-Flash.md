# Installation & Flash

Diese Seite beschreibt, wie du die HB-RF-ETH-ng Firmware erstmalig auf die Platine aufspielst.

## Voraussetzungen

- HB-RF-ETH Platine (ESP32-basiert)
- USB-Kabel (Micro-USB oder USB-C, je nach Platinen-Revision)
- Funkmodul: **HM-MOD-RPI-PCB** oder **RPI-RF-MOD**
- Firmware `.bin` Datei aus den [Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases)

## Erstinstallation per USB/Serial

### 1. Firmware herunterladen

Lade die aktuelle `firmware_*.bin` aus den [GitHub Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) herunter. Für eine komplette Neuinstallation benötigst du zusätzlich `bootloader.bin` und `partitions.bin` aus dem jeweiligen Release.

### 2. esptool.py verwenden

Verwende alle Dateien aus demselben Release. Ersetze `firmware.bin` in den Beispielen durch den tatsächlichen Dateinamen. Das stabile Release v2.4.1 enthält `ota_data_initial.bin`. Bei älteren Releases ohne diese Datei entfällt das Paar `0xd000 ota_data_initial.bin`. Die OTA-Datenpartition muss dann für den Start aus `ota_0` leer sein.

Wenn die Datei fehlt, kannst du auf einer bereits benutzten Platine bei bekannter HB-RF-ETH-ng-Partitionstabelle gezielt nur die OTA-Bootauswahl zurücksetzen. Führe dafür vor dem Schreiben `esptool.py --chip esp32 --port COM3 erase_region 0xd000 0x2000` aus und passe den Port an. Mit esptool v5 lautet das entsprechende Unterkommando `erase-region`. Bei einer fabrikneuen, leeren Platine entfällt dieser Schritt.

```bash
pip install esptool

# Komplettes Flashen (Empfohlen für Erstinstallation):
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 \
  write_flash 0x1000 bootloader.bin \
  0x8000 partitions.bin \
  0xd000 ota_data_initial.bin \
  0x10000 firmware.bin
```

**Windows (Beispiel):**
```cmd
esptool.py --chip esp32 --port COM3 --baud 921600 write_flash 0x1000 bootloader.bin 0x8000 partitions.bin 0xd000 ota_data_initial.bin 0x10000 firmware.bin
```

> **Hinweis:** Wenn bereits eine lauffähige Firmware installiert ist und nur ein Update gemacht wird, genügt das Flashen der App-Partition:
> ```bash
> esptool.py --chip esp32 --port COM3 --baud 921600 write_flash 0x10000 firmware.bin
> ```

> **Tipp:** Den richtigen COM-Port findest du im Gerätemanager unter „Anschlüsse (COM & LPT)".

### 3. Platine in Flash-Modus versetzen

Bei manchen Platinen-Revisionen muss der BOOT-Button gedrückt gehalten werden, während die Stromversorgung angeschlossen wird. Anschließend kann der Button losgelassen werden.

## OTA-Update (Over-the-Air)

Wenn bereits eine Firmware läuft, kann die Aktualisierung bequem über die Web-UI erfolgen:

1. Im Browser `http://hb-rf-eth-ng-XXXXxx.local` öffnen (oder IP-Adresse)
2. Mit **Benutzername `admin`** und **Passwort** anmelden
3. Zu **Firmware** navigieren
4. `.bin` Datei hochladen **oder** direkte URL eingeben **oder** das Online-Archiv durchsuchen
5. Die Platine startet nach dem Update automatisch neu (mit Countdown-Overlay)

Mehr dazu: [[Firmware-Update]]

## Erster Start

Nach dem Flashen:

1. **Ethernet-Kabel** anschließen
2. **DHCP** ist standardmäßig aktiv – die Platine bekommt automatisch eine IP
3. Gerät im Netzwerk finden:
   - mDNS: `http://hb-rf-eth-ng-XXXXxx.local` (XXXXXX = letzte 3 Bytes der MAC-Adresse)
   - Alternativ: DHCP-Leases im Router prüfen
4. Web-UI aufrufen und mit **Benutzername `admin`** und **Passwort `admin`** anmelden
5. ⚠️ **Passwort sofort ändern!** (Du wirst beim ersten Login dazu aufgefordert)

> 🔐 Seit Version 2.2.3 besteht die Anmeldung aus **Benutzername + Passwort**. Der Benutzername ist unter *Einstellungen > Allgemein > Sicherheit* frei wählbar.

## Werkseinstellungen nach Erstinstallation

| Einstellung | Standardwert |
|-------------|-------------|
| Hostname | `HB-RF-ETH-ng-XXXXxx` |
| Netzwerk | DHCP aktiviert |
| Benutzername | `admin` |
| Passwort | `admin` (muss beim ersten Login geändert werden) |
| Zeitquelle | NTP (`pool.ntp.org`) |
| LED-Helligkeit | 100 % |
| Monitoring (SNMP/CheckMK/MQTT/Prometheus/Syslog) | deaktiviert |

## Serielle Konsole

Für Debugging kann die serielle Konsole verwendet werden:

```bash
# Linux/macOS
screen /dev/ttyUSB0 115200

# Windows: PuTTY mit COM-Port und 115200 Baud
```

Baudrate: **115200**

> Wer die Firmware selbst kompilieren möchte: Das Projekt nutzt **ESP-IDF 6.0.x** mit nativer `idf.py`-Toolchain (nicht mehr PlatformIO). Details im [README](https://github.com/Xerolux/HB-RF-ETH-ng#readme).
