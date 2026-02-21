# Werksreset

Ein Werksreset setzt alle Einstellungen auf die Standardwerte zurück. Alle gespeicherten Konfigurationen gehen dabei verloren.

## Wann ist ein Werksreset sinnvoll?

- Passwort vergessen
- Netzwerkeinstellungen verhindern den Zugriff
- Anhaltende Fehler oder Abstürze
- Vor einer Firmware-Downgrade
- NVS-Speicher ist voll

## Methode 1: Taster (Hardware)

1. **Platine vom Strom trennen**
2. **Taster drücken** und gedrückt halten
3. **Stromversorgung wiederherstellen**
4. Nach ca. **4 Sekunden**: rote Status-LED blinkt schnell, grüne Power-LED erlischt
5. **Taster kurz loslassen**, dann sofort wieder **drücken und halten**
6. Nach ca. **4 weiteren Sekunden**: beide LEDs leuchten kurz für 1 Sekunde auf
7. **Taster loslassen** – Werksreset abgeschlossen, normale Bootsequenz startet

## Methode 2: Web-UI

1. Web-UI öffnen und anmelden
2. **Firmware Update** Seite aufrufen
3. Button **„Factory Reset"** klicken
4. Bestätigung im Dialog klicken
5. Platine startet neu

## Einstellungen nach dem Werksreset

| Einstellung | Standardwert |
|-------------|-------------|
| Hostname | `HB-RF-ETH-ng-XXXXXX` (XXXXXX = letzte 3 MAC-Bytes) |
| Netzwerk | DHCP aktiviert |
| Admin-Passwort | `admin` |
| Zeitquelle | NTP (`pool.ntp.org`) |
| CCU-IP | leer |
| LED-Helligkeit | 100% |
| SNMP | deaktiviert |
| CheckMK | deaktiviert |
| MQTT | deaktiviert |

> ⚠️ **Wichtig:** Das Passwort `admin` **sofort nach dem Reset ändern!**

## Nach dem Werksreset

1. Gerät per mDNS oder DHCP-Lease finden: `http://hb-rf-eth-ng-XXXXXX.local`
2. Anmelden mit `admin`
3. Passwort ändern
4. Netzwerkeinstellungen konfigurieren: [[Konfiguration]]
5. CCU-IP eintragen: [[CCU-Anbindung]]
