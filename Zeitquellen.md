# Zeitquellen

Die HB-RF-ETH-ng Firmware kann die Systemzeit aus verschiedenen Quellen beziehen. Die aktive Zeitquelle wird in den Einstellungen konfiguriert. Zusätzlich fungiert die Platine selbst als NTP-Server im lokalen Netzwerk.

## Übersicht

| Quelle | Beschreibung | Hardware erforderlich |
|--------|-------------|----------------------|
| NTP | Zeitabgleich über Internet | Nein (Standard) |
| DCF77 | Deutsches Funksignal (Langwelle) | Ja (optionales Modul) |
| GPS | GPS-Empfänger | Ja (optionales Modul) |
| RTC | Echtzeituhr (DS3231) | Ja (optionales Modul) |

## NTP (Standard)

NTP ist die Standardzeitquelle und benötigt keine zusätzliche Hardware.

**Konfiguration:**
- NTP-Server: `pool.ntp.org` (Standard)
- Alternativen: `time.google.com`, `time.cloudflare.com`, `de.pool.ntp.org`

**Voraussetzungen:**
- Internetverbindung
- UDP-Port 123 ausgehend erlaubt

## DCF77 (Funkuhr)

Das DCF77-Signal wird vom Zeitzeichensender in Mainflingen (Deutschland) auf 77,5 kHz ausgestrahlt. Empfang ist in Mitteleuropa möglich.

**Hardware:**
- Empfehlung: [ELV DCF-ET1](https://de.elv.com/elv-gehaeuse-fuer-externe-dcf-antenne-dcf-et1-komplettbausatz-ohne-dcf-modul-142883) oder ähnliches Modul

**Anschluss (Konnektor J5):**

| Pin | Funktion |
|-----|---------|
| 1 | VCC (3.3V) |
| 2 | DCF77 Signal |
| 3 | GND |

**Konfiguration:**
- DCF-Offset: Standardwert 40000 µs (40 ms), Bereich: -60000 bis +60000 µs

**Hinweise:**
- DCF77 funktioniert nur in Mitteleuropa (Reichweite ca. 1500 km)
- Antennenplatzierung weit entfernt von elektronischen Störquellen
- Initialer Empfang kann einige Minuten dauern

## GPS

Ein GPS-Empfänger liefert hochgenaue Zeitinformationen unabhängig von der Internetverbindung.

**Hardware:**
- Empfehlung: [u-blox NEO-6M Modul](https://www.amazon.de/AZDelivery-NEO-6M-GPS-baugleich-u-blox/dp/B01N38EMBF) oder ähnliches NMEA-kompatibles Modul

**Anschluss (Konnektor J5):**

| Pin | Funktion |
|-----|---------|
| 1 | VCC (3.3V) |
| 2 | GPS TX → ESP32 RX |
| 3 | GND |

**Konfiguration:**
- Baudrate: 9600 (Standard), verfügbar: 4800, 9600, 19200, 38400, 57600, 115200

**Hinweise:**
- GPS benötigt freie Sicht zum Himmel (innen oft kein Empfang)
- Erster Fix kann 1–2 Minuten dauern (Cold Start länger)

## RTC (DS3231)

Ein RTC-Modul (Real-Time Clock) speichert die Uhrzeit auch bei Stromunterbrechungen. Es wird als Puffer für andere Zeitquellen verwendet.

**Hardware:**
- DS3231 Aufsteckmodul

**Anschluss (I2C):**

| Signal | GPIO |
|--------|------|
| SDA | GPIO 18 |
| SCL | GPIO 5 |

Das RPI-RF-MOD Funkmodul enthält ebenfalls eine eingebaute RTC, die automatisch genutzt wird.

## NTP-Server-Funktion

Die HB-RF-ETH-ng Platine kann selbst als **NTP-Server** im lokalen Netzwerk fungieren und die genaue Zeit an andere Geräte verteilen.

Lokale Geräte können als NTP-Server die IP-Adresse der Platine verwenden:
```
http://192.168.1.100  →  NTP-Server: 192.168.1.100
```

## Zeitquellen-Auswahl

Empfehlung je nach Einsatzszenario:

| Szenario | Empfohlene Zeitquelle |
|----------|-----------------------|
| Normalbetrieb mit Internet | NTP |
| Ohne Internetverbindung, Mitteleuropa | DCF77 |
| Höchste Genauigkeit, überall | GPS |
| Überbrückung bei Stromausfall | RTC (DS3231) als Ergänzung |
