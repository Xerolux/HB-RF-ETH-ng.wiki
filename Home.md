# HB-RF-ETH-ng Wiki

Willkommen im offiziellen Wiki der **HB-RF-ETH-ng** Firmware – der modernisierten ESP32-Firmware für die HB-RF-ETH Platine von Alexander Reinert, weiterentwickelt von [Xerolux](https://github.com/Xerolux).

> **Aktuelle Version:** 2.2.4-Beta.1 · **ESP-IDF:** 6.0.2 · [Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases)

## Was ist HB-RF-ETH-ng?

Die Firmware ermöglicht es, ein HomeMatic Funkmodul (**HM-MOD-RPI-PCB** oder **RPI-RF-MOD**) über das Netzwerk (Ethernet) an eine CCU-Instanz (debmatic, piVCCU3, OpenCCU) anzubinden – ohne direkte GPIO-Verbindung.

![Dashboard (NewDesign)](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/01_Dashboard.png)

> Das Dashboard im experimentellen **NewDesign** (Smaragdgrüne Industrie-Palette). Mehr Screenshots auf der [[Web-UI]]-Seite.

## Schnellstart

| Schritt | Beschreibung |
|---------|-------------|
| 1 | Firmware herunterladen aus [Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) |
| 2 | Per Serial oder OTA flashen – siehe [[Installation & Flash]] |
| 3 | Gerät per DHCP im Netzwerk finden (`http://hb-rf-eth-ng-XXXXxx.local`) |
| 4 | Mit **Benutzername `admin`** und **Passwort `admin`** anmelden und Passwort **sofort ändern** |
| 5 | CCU-IP in den Einstellungen eintragen – siehe [[Konfiguration]] |

> 🔐 Seit Version 2.2.3 besteht die Anmeldung aus **Benutzername + Passwort** (zuvor nur Passwort). Der Benutzername ist frei wählbar (z. B. für Passwortmanager). Bei vergessenenem Passwort hilft der [„Passwort vergessen?"-Flow](Fehlerbehebung#wenn-das-passwort-vergessen-ist) – ein Werksreset oder Reflash ist nicht mehr nötig.

## Wiki-Übersicht

### Einrichtung & Betrieb
- [[Installation & Flash]] – Firmware flashen (Erstinstallation und OTA)
- [[Konfiguration]] – Netzwerk, Zeitquellen, LEDs, Sicherheit und mehr
- [[Firmware-Update]] – Updates einspielen (Datei, URL, Archiv-Browser, Beta-Kanal)
- [[Werksreset]] – Gerät auf Werkseinstellungen zurücksetzen

### Integrationen
- [[CCU-Anbindung]] – debmatic, piVCCU3, OpenCCU konfigurieren
- [[Home-Assistant]] – MQTT Auto-Discovery für Home Assistant
- [[Monitoring]] – SNMP, CheckMK, MQTT, **Prometheus, Syslog** und Event-Benachrichtigungen

### Referenz
- [[Web-UI]] – Übersicht der Web-Oberfläche (inkl. NewDesign, PWA, Dark/Light)
- [[REST-API]] – HTTP-API Dokumentation
- [[LED-Programme]] – LED-Muster und -Programme konfigurieren
- [[Zeitquellen]] – NTP, DCF77, GPS, RTC
- [[GPIO-Pinout]] – Hardware-Referenz

### Hilfe
- [[Fehlerbehebung]] – Häufige Probleme und Lösungen
- [[Notfall-Recovery]] – Firmware bei korruptem Flash wiederherstellen
- [[FAQ]] – Häufig gestellte Fragen

## Hauptmerkmale

### Funk & Netzwerk
- **Stabiles UDP-Bridging** – Non-blocking Queue, intelligentes Keep-Alive, Race-Condition-freie Disconnect-Erkennung (Raw-UART-Protokoll auf Port 2001)
- **IPv4 + IPv6** – vollständiger Dual-Stack-Support, Ethernet-only (WLAN bewusst deaktiviert, ~30 KB RAM gewonnen)
- **mDNS** – Gerät ist als `hb-rf-eth-ng-XXXXxx.local` erreichbar

### Web-UI
- **Zwei Designs** – klassisches **Glass-UI** (Orange-Akzent) und experimentelles **NewDesign** (Industrie-Palette in Smaragdgrün, flache Karten, token-basiert), geräteweit umschaltbar
- **Dark/Light-Theme** – manuelle Umschaltung (Sonne/Mond), persistent gespeichert
- **PWA** – als Progressive Web App installierbar („App installieren" / „Zum Home-Bildschirm")
- **Responsive & mehrsprachig** – 10 Sprachen (DE, EN, FR, NL, IT, ES, PL, CS, NO, SV), optimiert für Desktop und Mobile
- **Neustart mit Countdown-Overlay** – Vollbild-Countdown mit optionalem Flash-Pause-Sync und automatischem Reload

### Monitoring & Benachrichtigungen
- **5 Monitoring-Systeme** – SNMP, CheckMK, MQTT (mit Home-Assistant-Auto-Discovery), **Prometheus** (`/metrics` auf Port 9100) und **Syslog** (RFC 5424 via UDP/TCP/TLS)
- **Event-Benachrichtigungen** – Webhook, Telegram-Bot und E-Mail (SMTP) für Ethernet-Link, Funkmodul, OTA- und MQTT-Events, mit pro-Event-Cooldown
- **WebSocket Live-Log** – Echtzeit-Log-Stream über `/api/log/stream` (bis zu 4 parallele Tabs), ersetzt das alte Polling
- **5 dynamische Status-Chips** im Monitoring-Hero (MQTT, CheckMK, Prometheus, Syslog, Benachrichtigungen)

### Firmware & Updates
- **Online Firmware-Archiv** – Release-Liste wird aus dem Flash serviert (`/api/firmware_archive`, offline-fähig), GitHub nur noch Fallback
- **Stable- & Beta-Kanal** – vorab-Auswahl in den Einstellungen
- **OTA-Status-Maschine** – Live-Fortschritt (`idle → checking → downloading → flashing → success/failed`, 0–100 %)
- **Update-Check** – automatische Prüfung alle 24 h gegen das Manifest

### Sicherheit
- **Login mit Benutzername + Passwort** – timing-sicherer Vergleich (`secure_strcmp`)
- **Passwort-Zurücksetzen ohne Reflash** – Token-Flow mit physischer Tasten-Bestätigung an der Platine
- **Rate Limiting** – 5 Versuche / 60 s pro IP, CCU-IP gewhitelistet (HTTP 429 bei Brute-Force)
- **Security Headers** – CSP, X-Frame-Options, nosniff, XSS-Protection, Referrer-Policy
- **Starke Passwortrichtlinien** – 8–32 Zeichen, Groß-/Kleinbuchstaben und Ziffern
- **Supporter-Key mit Sperrsystem (CRL)** – rein kosmetisches Badge, SHA-256-Fingerabdruck-Sperrliste über PSA Crypto, offline-validiert

### Zeitquellen
- **NTP** (Client + Server), **DCF77**, **GPS** (UART) und **RTC DS3231** (optional, auto-erkannt)

## Links

- [GitHub Repository](https://github.com/Xerolux/HB-RF-ETH-ng)
- [Releases / Downloads](https://github.com/Xerolux/HB-RF-ETH-ng/releases)
- [Issues / Bug Reports](https://github.com/Xerolux/HB-RF-ETH-ng/issues)
- [Originalprojekt von Alexander Reinert](https://github.com/alexreinert/HB-RF-ETH)

## Lizenz

Creative Commons Attribution-NonCommercial-ShareAlike 4.0
