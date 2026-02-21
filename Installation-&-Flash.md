# Installation & Flash

Diese Seite beschreibt, wie du die HB-RF-ETH-ng Firmware erstmalig auf die Platine aufspielst.

## Voraussetzungen

- HB-RF-ETH Platine (ESP32-basiert)
- USB-Kabel (Micro-USB oder USB-C, je nach Platinen-Revision)
- Funkmodul: **HM-MOD-RPI-PCB** oder **RPI-RF-MOD**
- Firmware `.bin` Datei aus den [Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases)

## Erstinstallation per USB/Serial

### 1. Firmware herunterladen

Lade die aktuelle `firmware.bin` aus den [GitHub Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) herunter.

### 2. esptool.py verwenden

```bash
pip install esptool

esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 \
  write_flash 0x10000 firmware.bin
```

**Windows (Beispiel):**
```cmd
esptool.py --chip esp32 --port COM3 --baud 921600 write_flash 0x10000 firmware.bin
```

> **Tipp:** Den richtigen COM-Port findest du im Gerätemanager unter „Anschlüsse (COM & LPT)".

### 3. Platine in Flash-Modus versetzen

Bei manchen Platinen-Revisionen muss der BOOT-Button gedrückt gehalten werden, während die Stromversorgung angeschlossen wird. Anschließend kann der Button losgelassen werden.

## OTA-Update (Over-the-Air)

Wenn bereits eine Firmware läuft, kann die Aktualisierung bequem über die Web-UI erfolgen:

1. Im Browser `http://hb-rf-eth-ng-XXXXXX.local` öffnen (oder IP-Adresse)
2. Anmelden und zu **Firmware Update** navigieren
3. `.bin` Datei hochladen **oder** direkte URL eingeben
4. Quick-Button „Neueste Version von GitHub" nutzen
5. Die Platine startet nach dem Update automatisch neu

Mehr dazu: [[Firmware-Update]]

## Erster Start

Nach dem Flashen:

1. **Ethernet-Kabel** anschließen
2. **DHCP** ist standardmäßig aktiv – die Platine bekommt automatisch eine IP
3. Gerät im Netzwerk finden:
   - mDNS: `http://hb-rf-eth-ng-XXXXXX.local` (XXXXXX = letzte 3 Bytes der MAC-Adresse)
   - Alternativ: DHCP-Leases im Router prüfen
4. Web-UI aufrufen und mit Passwort **`admin`** anmelden
5. ⚠️ **Passwort sofort ändern!**

## Werkseinstellungen nach Erstinstallation

| Einstellung | Standardwert |
|-------------|-------------|
| Hostname | `HB-RF-ETH-ng-XXXXXX` |
| Netzwerk | DHCP aktiviert |
| Admin-Passwort | `admin` |
| Zeitquelle | NTP (`pool.ntp.org`) |
| LED-Helligkeit | 100% |
| SNMP / MQTT | deaktiviert |

## Serielle Konsole

Für Debugging kann die serielle Konsole verwendet werden:

```bash
# Linux/macOS
screen /dev/ttyUSB0 115200

# Windows: PuTTY mit COM-Port und 115200 Baud
```

Baudrate: **115200**
