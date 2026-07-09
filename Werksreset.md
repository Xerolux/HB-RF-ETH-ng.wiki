# Werksreset

Ein Werksreset setzt alle Einstellungen auf die Standardwerte zurück. Alle gespeicherten Konfigurationen gehen dabei verloren.

## Wann ist ein Werksreset sinnvoll?

- Netzwerkeinstellungen verhindern den Zugriff
- Anhaltende Fehler oder Abstürze
- Vor einem Firmware-Downgrade
- NVS-Speicher ist voll

> 💡 **Nur das Passwort vergessen?** Dann ist **kein** Werksreset mehr nötig – der [„Passwort vergessen?"-Flow](Fehlerbehebung#wenn-das-passwort-vergessen-ist) setzt das Passwort ohne Datenverlust (Token + Board-Tasten-Bestätigung).

## Methode 1: Taster (Hardware)

1. **Platine vom Strom trennen**
2. **Taster drücken** und gedrückt halten
3. **Stromversorgung wiederherstellen**
4. Nach ca. **4 Sekunden**: rote Status-LED blinkt schnell, grüne Power-LED erlischt
5. **Taster kurz loslassen**, dann sofort wieder **drücken und halten**
6. Nach ca. **4 weiteren Sekunden**: beide LEDs leuchten kurz für 1 Sekunde auf
7. **Taster loslassen** – Werksreset abgeschlossen, normale Bootsequenz startet

## Methode 2: Web-UI

1. Web-UI öffnen und mit **Benutzername + Passwort** anmelden
2. Den **Werksreset**-Button betätigen (in den Einstellungen bzw. im Mobile-Menü)
3. Bestätigung im Dialog klicken
4. Platine startet neu

> Alternativ per API: `POST /api/factory-reset` (Auth erforderlich).

## Einstellungen nach dem Werksreset

| Einstellung | Standardwert |
|-------------|-------------|
| Hostname | `HB-RF-ETH-ng-XXXXxx` (XXXXXX = letzte 3 MAC-Bytes) |
| Netzwerk | DHCP aktiviert |
| Benutzername | `admin` |
| Passwort | `admin` (muss beim ersten Login geändert werden) |
| Zeitquelle | NTP (`pool.ntp.org`) |
| CCU-IP | leer |
| LED-Helligkeit | 100 % |
| Monitoring (SNMP/CheckMK/MQTT/Prometheus/Syslog) | deaktiviert |

Der Werksreset löscht beide NVS-Namespaces (`HB-RF-ETH` und `monitoring`).

## Nach dem Werksreset

1. Gerät per mDNS oder DHCP-Lease finden: `http://hb-rf-eth-ng-XXXXxx.local`
2. Anmelden mit **Benutzername `admin`** und **Passwort `admin`**
3. Beim ersten Login wird ein Passwortwechsel erzwungen
4. Netzwerkeinstellungen konfigurieren: [[Konfiguration]]
5. CCU-IP eintragen: [[CCU-Anbindung]]
