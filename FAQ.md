# FAQ – Häufig gestellte Fragen

## Allgemein

**Welche Funkmodule werden unterstützt?**
HM-MOD-RPI-PCB und RPI-RF-MOD. Das Modul wird automatisch erkannt.

**Welche CCU-Systeme sind kompatibel?**
debmatic (ab v3.51.6-46), piVCCU3 (ab v3.51.6-41) und OpenCCU. Weitere Infos: [[CCU-Anbindung]]

**Kann ich mehrere HB-RF-ETH-ng Platinen in einem Netzwerk betreiben?**
Ja, aber jede CCU-Instanz kann nur mit einer Platine verbunden sein. Mehrere Platinen für verschiedene CCUs sind möglich.

**Wird WLAN unterstützt?**
Nein. WLAN ist in der Firmware bewusst deaktiviert (~30 KB RAM gewonnen), da das Gerät über Ethernet (LAN8720A) läuft.

---

## Netzwerk & Verbindung

**Wie finde ich die IP-Adresse meiner Platine?**
- mDNS: `http://hb-rf-eth-ng-XXXXxx.local` (XXXXXX = letzte 3 Bytes der MAC-Adresse)
- DHCP-Leases im Router prüfen (Hostname `HB-RF-ETH-ng-XXXXxx`)
- Nach Werksreset ist immer DHCP aktiv

**Ist IPv6 unterstützt?**
Ja, vollständiger Dual-Stack (IPv4 + IPv6). IPv6 kann im Auto-Modus (SLAAC) oder mit statischen Adressen konfiguriert werden. → [[Konfiguration#ipv6]]

---

## Sicherheit & Login

**Wie melde ich mich an?**
Mit **Benutzername + Passwort**. Standard-Benutzername `admin`, Standard-Passwort `admin`. Beim ersten Login wird ein Passwortwechsel erzwungen. Der Benutzername ist unter *Einstellungen > Allgemein > Sicherheit* frei wählbar.

**Was sind die Passwort-Anforderungen?**
8–32 Zeichen, mindestens ein Großbuchstabe, ein Kleinbuchstabe und eine Ziffer.

**Gibt es HTTPS-Unterstützung?**
Nein, die Web-UI verwendet HTTP. Für produktive Umgebungen wird ein Reverse-Proxy mit SSL/TLS empfohlen oder die Nutzung nur im lokalen Netzwerk. (Syslog und Online-OTA nutzen hingegen TLS.)

**Ich habe mein Passwort vergessen – was tun?**
**Kein Werksreset nötig!** Auf der Login-Seite **„Passwort vergessen?"** antippen und dem Token-Flow folgen (Board-Taste innerhalb von 90 s bestätigen, neues Passwort setzen). → [[Fehlerbehebung#wenn-das-passwort-vergessen-ist]]

**Was schützt vor Brute-Force-Logins?**
Rate Limiting: max. 5 Versuche pro IP und 60 Sekunden (danach HTTP 429). Die konfigurierte CCU-IP ist davon ausgenommen.

---

## Updates

**Wie prüfe ich auf neue Firmware-Versionen?**
Die Firmware prüft automatisch (alle 24 h) auf Updates. Bei verfügbarer neuer Version erscheint ein Banner im Dashboard und ein Mini-Punkt an der Navigation.

**Kann ich Firmware direkt von GitHub installieren?**
Ja – über den **Release-Archiv-Browser** (aus dem Flash, offline-fähig), per direkter URL oder Datei-Upload. → [[Firmware-Update]]

**Was ist der Beta-Kanal?**
Unter *Einstellungen* lässt sich der Beta-Kanal aktivieren, um Vorab-Releases (z. B. `2.2.4-Beta.1`) zu sehen und zu installieren.

**Was passiert, wenn ein Update fehlschlägt?**
Der ESP32 kann automatisch auf die vorherige Version zurückrollen. Der Live-Status ist über `/api/ota_status` bzw. MQTT (`status/ota_state`, `status/ota_progress`) abrufbar. Wenn die Platine gar nicht mehr bootet: [[Notfall-Recovery]]

---

## Monitoring & Integration

**Welche Monitoring-Systeme werden unterstützt?**
Fünf: **SNMP**, **CheckMK**, **MQTT** (mit Home-Assistant-Auto-Discovery), **Prometheus** (`/metrics` auf Port 9100) und **Syslog** (RFC 5424 via UDP/TCP/TLS). Zusätzlich **Event-Benachrichtigungen** (Webhook/Telegram/E-Mail). → [[Monitoring]]

**Wie richte ich Home Assistant ein?**
MQTT aktivieren, Broker-Daten eintragen und „Home Assistant Discovery" aktivieren. → [[Home-Assistant]]

**Welche SNMP-Version wird unterstützt?**
SNMP v1 und v2c mit MIB-2 Unterstützung.

**Kann ich OTA-Updates aus Home Assistant heraus starten?**
Ja, über die `update.hb_rf_eth_ng_firmware_update`-Entität (erfordert MQTT mit HA Discovery).

**Gibt es einen Live-Log-Stream?**
Ja, die WebUI streamt Logs über WebSocket (`/api/log/stream`, bis zu 4 parallele Tabs). Das ersetzt das frühere Polling. → [[Web-UI]]

---

## Web-UI & Design

**Was ist der Unterschied zwischen Glass-UI und NewDesign?**
Das **Glass-UI** (Standard) nutzt einen Orangen Akzent und glassmorphe Karten. Das experimentelle **NewDesign** ist eine smaragdgrüne Industrie-Palette mit flachen Karten und einer fixen Seitenleiste. Umschaltung unter *Einstellungen > Experimental*. → [[Web-UI]]

**Kann ich die WebUI als App installieren?**
Ja, die WebUI ist eine **PWA** („App installieren" auf Android / „Zum Home-Bildschirm" auf iOS). Hinweis: ohne Offline-Cache – sie benötigt weiterhin Netzwerk zum Gerät.

**Gibt es einen Dark-Mode?**
Ja, manuelle Umschaltung über das Sonne/Mond-Icon in der Top-Bar, persistent gespeichert.

**Welche Sprachen werden unterstützt?**
10 Sprachen: Deutsch, English, Français, Nederlands, Italiano, Español, Polski, Čeština, Norsk, Svenska.

---

## Hardware

**Kann ich die LEDs komplett ausschalten?**
Ja, LED-Helligkeit auf 0 % setzen oder alle LED-Programme auf „Aus" stellen. → [[LED-Programme]]

**Welche Zeitquellen werden unterstützt?**
NTP (Standard, Client + Server), DCF77, GPS und RTC DS3231 (optional, auto-erkannt). → [[Zeitquellen]]

**Was ist die empfohlene Stromversorgung?**
5 V/1 A Netzteil via USB oder PoE (802.3af). Spannungsüberwachung in der Web-UI beachten.

**Welche Board-Revision habe ich?**
Die Revision wird automatisch erkannt und im Dashboard angezeigt (z. B. `REV 1.10 (PUB)`).

---

## Entwicklung

**Wie kann ich selbst kompilieren?**
Das Projekt nutzt **ESP-IDF 6.0.x** mit nativer `idf.py`-Toolchain (nicht mehr PlatformIO). Zuerst die WebUI bauen (`npm ci && npm run build && python rename_webui_files.py`), dann `idf.py build`. Mehr Infos im [README](https://github.com/Xerolux/HB-RF-ETH-ng#readme).

**Wo melde ich Bugs?**
[GitHub Issues](https://github.com/Xerolux/HB-RF-ETH-ng/issues) – bitte Diagnosedaten beilegen (in der WebUI gibt es einen **Teilen**-Button im Systemlog, der einen redigierten Report hochlädt). → [[Fehlerbehebung]]

**Ist die Firmware Open Source?**
Die Firmware steht unter der Creative Commons Attribution-NonCommercial-ShareAlike 4.0 Lizenz.
