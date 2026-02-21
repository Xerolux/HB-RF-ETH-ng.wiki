# FAQ – Häufig gestellte Fragen

## Allgemein

**Welche Funkmodule werden unterstützt?**
HM-MOD-RPI-PCB und RPI-RF-MOD. Das Modul wird automatisch erkannt.

**Welche CCU-Systeme sind kompatibel?**
debmatic (ab v3.51.6-46), piVCCU3 (ab v3.51.6-41) und OpenCCU. Weitere Infos: [[CCU-Anbindung]]

**Kann ich mehrere HB-RF-ETH-ng Platinen in einem Netzwerk betreiben?**
Ja, aber jede CCU-Instanz kann nur mit einer Platine verbunden sein. Mehrere Platinen für verschiedene CCUs sind möglich.

**Wird WLAN unterstützt?**
Der ESP32 hat WLAN integriert, aber die Firmware ist für Ethernet ausgelegt. WLAN wird nicht aktiv unterstützt.

---

## Netzwerk & Verbindung

**Wie finde ich die IP-Adresse meiner Platine?**
- mDNS: `http://hb-rf-eth-ng-XXXXXX.local` (XXXXXX = letzte 3 Bytes der MAC-Adresse)
- DHCP-Leases im Router prüfen (Hostname `HB-RF-ETH-ng-XXXXXX`)
- Nach Werksreset ist immer DHCP aktiv

**Warum verbindet sich die CCU nach einem Neustart nicht automatisch?**
Das ist eine bekannte Einschränkung des UDP Raw-UART Protokolls. Lösung: CCU-Software neu starten oder USV verwenden. → [[CCU-Anbindung#bekannte-einschränkungen]]

**Ist IPv6 unterstützt?**
Ja, vollständiger Dual-Stack (IPv4 + IPv6). IPv6 kann im Auto-Modus (SLAAC) oder mit statischen Adressen konfiguriert werden. → [[Konfiguration#ipv6]]

---

## Sicherheit

**Wie lautet das Standard-Passwort?**
`admin` – **bitte sofort nach dem ersten Login ändern!**

**Was sind die Passwort-Anforderungen?**
Mindestens 8 Zeichen, ein Großbuchstabe, ein Kleinbuchstabe, eine Ziffer.

**Gibt es HTTPS-Unterstützung?**
Nein, die Firmware verwendet HTTP. Für produktive Umgebungen wird empfohlen, einen Reverse-Proxy mit SSL/TLS davor zu schalten oder die Web-UI nur im lokalen Netzwerk zu nutzen.

**Ich habe mein Passwort vergessen – was tun?**
Werksreset durchführen: [[Werksreset]]

---

## Updates

**Wie prüfe ich auf neue Firmware-Versionen?**
Die Web-UI prüft automatisch auf Updates. Bei verfügbarer neuer Version erscheint ein Banner im Dashboard.

**Kann ich Firmware direkt von GitHub installieren?**
Ja! Im Bereich „Firmware Update" gibt es einen Quick-Button, der die neueste GitHub-Release-URL automatisch einträgt. → [[Firmware-Update]]

**Was passiert wenn ein Update fehlschlägt?**
Der ESP32 kann automatisch auf die vorherige Version zurückrollen. Wenn die Platine gar nicht mehr bootet: [[Notfall-Recovery]]

---

## Monitoring & Integration

**Wie richte ich Home Assistant ein?**
MQTT aktivieren, Broker-Daten eintragen und „Home Assistant Discovery" aktivieren. → [[Home-Assistant]]

**Welche SNMP-Version wird unterstützt?**
SNMP v1 und v2c mit MIB-2 Unterstützung. → [[Monitoring]]

**Kann ich OTA-Updates aus Home Assistant heraus starten?**
Ja, über die `update.hb_rf_eth_ng_firmware_update` Entität (erfordert MQTT mit HA Discovery). → [[Home-Assistant]]

---

## Hardware

**Kann ich die LEDs komplett ausschalten?**
Ja, LED-Helligkeit auf 0% setzen oder alle LED-Programme auf „Aus" stellen. → [[LED-Programme]]

**Welche Zeitquellen werden unterstützt?**
NTP (Standard), DCF77 (optionales Modul), GPS (optionales Modul), RTC DS3231 (optionales Modul). → [[Zeitquellen]]

**Was ist die empfohlene Stromversorgung?**
5V/1A Netzteil via USB oder PoE (802.3af). Spannungsüberwachung in der Web-UI beachten.

**Welche Board-Revision habe ich?**
Die Revision wird automatisch erkannt und in der Web-UI unter **Dashboard** angezeigt (z.B. `REV 1.10 (PUB)`).

---

## Entwicklung

**Wie kann ich selbst kompilieren?**
PlatformIO mit ESP-IDF 5.x. Mehr Infos im [Repository](https://github.com/Xerolux/HB-RF-ETH-ng).

**Wo melde ich Bugs?**
[GitHub Issues](https://github.com/Xerolux/HB-RF-ETH-ng/issues) – bitte Diagnosedaten beilegen (→ [[Fehlerbehebung]])

**Ist die Firmware Open Source?**
Die Firmware steht unter der Creative Commons Attribution-NonCommercial-ShareAlike 4.0 Lizenz.
