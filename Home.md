# HB-RF-ETH-ng Wiki

Willkommen im offiziellen Wiki der **HB-RF-ETH-ng** Firmware – der modernisierten ESP32-Firmware für die HB-RF-ETH Platine von Alexander Reinert, weiterentwickelt von [Xerolux](https://github.com/Xerolux).

## Was ist HB-RF-ETH-ng?

Die Firmware ermöglicht es, ein HomeMatic Funkmodul (**HM-MOD-RPI-PCB** oder **RPI-RF-MOD**) über das Netzwerk (Ethernet) an eine CCU-Instanz (debmatic, piVCCU3, OpenCCU) anzubinden – ohne direkte GPIO-Verbindung.

![Mobile Tour](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/docs/mobile_tour.gif)

## Schnellstart

| Schritt | Beschreibung |
|---------|-------------|
| 1 | Firmware herunterladen aus [Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) |
| 2 | Per Serial oder OTA flashen |
| 3 | Gerät per DHCP im Netzwerk finden (`http://hb-rf-eth-ng-XXXXXX.local`) |
| 4 | Mit Passwort `admin` anmelden und Passwort **sofort ändern** |
| 5 | CCU-IP in den Einstellungen eintragen |

## Wiki-Übersicht

### Einrichtung & Betrieb
- [[Installation & Flash]] – Firmware flashen (Erstinstallation und OTA)
- [[Konfiguration]] – Netzwerk, Zeitquellen, LEDs und mehr
- [[Firmware-Update]] – Updates einspielen
- [[Werksreset]] – Gerät auf Werkseinstellungen zurücksetzen

### Integrationen
- [[CCU-Anbindung]] – debmatic, piVCCU3, OpenCCU konfigurieren
- [[Home-Assistant]] – MQTT Auto-Discovery für Home Assistant
- [[Monitoring]] – SNMP, CheckMK und MQTT

### Referenz
- [[Web-UI]] – Übersicht der Web-Oberfläche
- [[REST-API]] – HTTP-API Dokumentation
- [[LED-Programme]] – LED-Muster und -Programme konfigurieren
- [[Zeitquellen]] – NTP, DCF77 und GPS
- [[GPIO-Pinout]] – Hardware-Referenz

### Hilfe
- [[Fehlerbehebung]] – Häufige Probleme und Lösungen
- [[FAQ]] – Häufig gestellte Fragen

## Hauptmerkmale

- **Stabiles UDP-Bridging** – Non-blocking Queue, intelligentes Keep-Alive, Race-Condition-freie Disconnect-Erkennung
- **IPv4 + IPv6** – vollständiger Dual-Stack-Support
- **Moderne Web-UI** – Vue.js 3, responsive, Dark/Light-Mode, 10 Sprachen
- **Home Assistant Integration** – MQTT Auto-Discovery, OTA-Updates aus HA heraus
- **Monitoring** – SNMP, CheckMK, MQTT
- **Zeitquellen** – NTP, DCF77, GPS, RTC (DS3231)
- **Sicherheit** – Rate Limiting, starke Passwortrichtlinien, Security Headers
- **OTA-Updates** – Datei-Upload oder direkter URL-Download

## Links

- [GitHub Repository](https://github.com/Xerolux/HB-RF-ETH-ng)
- [Releases / Downloads](https://github.com/Xerolux/HB-RF-ETH-ng/releases)
- [Issues / Bug Reports](https://github.com/Xerolux/HB-RF-ETH-ng/issues)
- [Originalprojekt von Alexander Reinert](https://github.com/alexreinert/HB-RF-ETH)

## Lizenz

Creative Commons Attribution-NonCommercial-ShareAlike 4.0
