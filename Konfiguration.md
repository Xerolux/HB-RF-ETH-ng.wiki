# Konfiguration

Alle Einstellungen der HB-RF-ETH-ng Firmware werden über die Web-UI oder die [[REST-API]] vorgenommen und dauerhaft im NVS (Non-Volatile Storage) des ESP32 gespeichert.

## Zugang zur Web-UI

1. Browser öffnen: `http://hb-rf-eth-ng-XXXXxx.local` oder `http://<IP-Adresse>`
2. Mit **Benutzername** (Standard `admin`) und **Passwort** (Standard `admin`) anmelden
3. Beim ersten Login wird ein **Passwortwechsel erzwungen**

> 🔐 Der Benutzername ist unter *Einstellungen > Allgemein > Sicherheit* frei wählbar (z. B. für Passwortmanager oder Mehrgeräte-Setups).

## Netzwerkeinstellungen

### IPv4

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Hostname | Gerätename im Netzwerk (max. 63 Zeichen) | `HB-RF-ETH-ng-XXXXxx` |
| DHCP | Automatische IP-Vergabe | aktiviert |
| IP-Adresse | Statische IPv4 (wenn DHCP deaktiviert) | – |
| Subnetzmaske | Netzmaske | – |
| Gateway | Standard-Gateway | – |
| DNS 1 / DNS 2 | DNS-Server | – |

### IPv6

IPv6 kann zusätzlich zu IPv4 aktiviert werden:

| Modus | Beschreibung |
|-------|-------------|
| `auto` | SLAAC (Stateless Address Autoconfiguration) |
| `static` | Manuelle Eingabe von Adresse, Präfixlänge (Default 64), Gateway und DNS |

### CCU-IP

Die IP-Adresse der CCU (debmatic, piVCCU3 oder OpenCCU) – unterstützt IPv4 und IPv6 (kein Port).

> **Hinweis:** Nach dem Ändern der CCU-IP erscheint ein Bestätigungsdialog und die Platine startet neu.

> WLAN ist bewusst deaktiviert (~30 KB RAM gewonnen) – das Gerät läuft ausschließlich über Ethernet (LAN8720A). mDNS wird unterstützt.

## Zeitquellen

Mehr Details: [[Zeitquellen]]

| Quelle | Beschreibung | Standard |
|--------|-------------|---------|
| NTP | Zeitabgleich über das Internet (Client + Server-Rolle) | `pool.ntp.org` |
| DCF77 | Funkuhr-Empfänger (optionales Hardware-Modul), Offset -60000…60000 µs | – |
| GPS | GPS-Empfänger (UART), Baudrate 4800…115200 | – |
| RTC DS3231 | Optionale Hardware-Uhr, wird beim Boot auto-erkannt | – |

Zeitzone ist fest auf **UTC0** eingestellt.

## LED-Einstellungen

Mehr Details: [[LED-Programme]]

- **Helligkeit:** 0–100 % (Live-Änderung ohne Neustart; 0 % = LEDs vollständig aus)
- **LED-Programme:** Für jeden Systemzustand (Idle, CCU getrennt/verbunden, Update verfügbar, Fehler, Booten, Update läuft) kann ein eigenes Muster konfiguriert werden (11 Effekte zur Auswahl)

## Sicherheit

### Login & Passwort

- Anmeldung mit **Benutzername + Passwort** (timing-sicherer Vergleich)
- Passwort-Anforderungen: 8–32 Zeichen, mind. ein Großbuchstabe, ein Kleinbuchstabe und eine Ziffer
- Passwort unter *Einstellungen > Allgemein > Sicherheit* oder *Passwort ändern* änderbar (erfordert das aktuelle Passwort)

### Passwort vergessen?

Ein vergessenes Passwort kann **ohne Werksreset oder Reflash** über den „Passwort vergessen?"-Flow zurückgesetzt werden: Token generieren → Board-Taste innerhalb von 90 s bestätigen → neues Passwort setzen. Siehe [[Fehlerbehebung]].

### Rate Limiting & Sessions

- Max. 5 Login-Versuche pro IP und 60 s (danach HTTP 429); die CCU-IP ist ausgenommen
- Automatischer Logout nach **5 Minuten** Inaktivität
- Token in der `sessionStorage` des Browsers (nicht im dauerhaften `localStorage`)
- Security Headers: CSP, X-Frame-Options, nosniff, XSS-Protection, Referrer-Policy

### Supporter-Key

Optionaler Key `XXXX-XXXX-XXXX-XXXX` unter *Einstellungen > Allgemein* – rein kosmetisch (Badge + On-Demand-Release-Notes), kein Feature-Lock. Siehe [[Firmware-Update#supporter-key]].

## Monitoring-Einstellungen

Mehr Details: [[Monitoring]]

- **SNMP:** Community-String, Location, Contact, Port
- **CheckMK:** Port, erlaubte Hosts
- **MQTT:** Broker, Port, Auth, Topic-Präfix, Home-Assistant-Discovery, TLS, Kommando-Topic
- **Prometheus:** Port (9100), erlaubte Hosts (Exporter auf `/metrics`)
- **Syslog:** Server, Port, Transport (UDP/TCP/TLS), Severity-Filter
- **Event-Benachrichtigungen:** Webhook / Telegram / E-Mail (SMTP), pro-Event-Cooldown

## Update-Einstellungen

- **Beta-Kanal:** Vorab-Releases anzeigen/installieren
- **Neustart-Sync (Flash-Pause):** Nach einem Neustart wird die Ethernet-Verbindung für ca. 35 s getrennt, damit der CCU-Watchdog (30 s Timeout) zuschlägt und die CCU sauber neu startet. Nur relevant, wenn die CCU nach einem Platinen-Neustart hängen bleibt.

## Experimental-Funktionen

Unter *Einstellungen > Experimental* befinden sich Testfunktionen ohne Funktionsgarantie:

- **Testdesign (NewDesign):** aktiviert das experimentelle smaragdgrüne Industrie-Layout (token-basiert, flache Karten, fixe Seitenleiste). Die Wahl wird geräteweit in NVS gespeichert und gilt browserübergreifend – auch nach Reboots. Siehe [[Web-UI#design]].
- **Neustart-Sync (Flash-Pause):** siehe Update-Einstellungen oben. Beim Neustart zeigt das Countdown-Overlay dann zwei Phasen (Sync + Restart).

## Lizenz

Die Firmware (und die Hardware) stehen unter **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**:

- **BY** (Nennung): Urheber muss bei Weitergabe genannt werden (Xerolux / Alexander Reinert)
- **NC** (nicht kommerziell): keine kommerzielle Nutzung erlaubt
- **SA** (Weitergabe unter gleichen Bedingungen): abgeleitete Werke müssen dieselbe Lizenz tragen

Der vollständige Lizenztext steht unter [creativecommons.org/licenses/by-nc-sa/4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Die genauen Copyright-Hinweise und Drittlizenzen sind in der WebUI unter *Einstellungen > Lizenz* einsehbar.

## Einstellungen per REST-API

Einstellungen können auch programmatisch gesetzt werden:

```bash
# Einstellungen abrufen
curl http://192.168.1.100/settings.json -H "Authorization: Token $TOKEN"

# Einstellungen aktualisieren
curl -X POST http://192.168.1.100/settings.json \
  -H "Authorization: Token $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hostname":"mein-hb-rf-eth","useDHCP":false,"localIP":"192.168.1.100","netmask":"255.255.255.0","gateway":"192.168.1.1","dns1":"8.8.8.8","ntpServer":"pool.ntp.org","ledBrightness":80}'
```

Vollständige API-Dokumentation: [[REST-API]]

## Backup & Restore

Die Einstellungen können über die Web-UI gesichert und wiederhergestellt werden:
1. Web-UI → **Einstellungen → Backup** → **Backup herunterladen**
2. Wiederherstellung: **Einstellungen → Backup** → **Backup hochladen**

> Das Backup **enthält den Benutzernamen**, aber **nicht das Passwort** (bewusst ausgenommen). Beim Restore auf einem anderen Gerät muss also das Passwort neu gesetzt werden.
