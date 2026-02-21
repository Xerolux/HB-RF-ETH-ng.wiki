# GPIO-Pinout & Hardware-Referenz

## ESP32-Pinbelegung

| Funktion | GPIO | Richtung | Beschreibung |
|----------|------|----------|-------------|
| HM_RX | GPIO 35 | Eingang | UART RX vom Funkmodul |
| HM_TX | GPIO 2 | Ausgang | UART TX zum Funkmodul |
| HM_SDA | GPIO 18 | I/O | I2C Daten (RTC DS3231) |
| HM_SCL | GPIO 5 | Ausgang | I2C Takt (RTC DS3231) |
| HM_RST | GPIO 23 | Ausgang | Reset des Funkmoduls |
| HM_BTN | GPIO 34 | Eingang | Taster (Werksreset) |
| HM_RED | GPIO 15 | Ausgang | Rote LED des Funkmoduls (RPI-RF-MOD) |
| HM_GREEN | GPIO 14 | Ausgang | Grüne LED des Funkmoduls (RPI-RF-MOD) |
| HM_BLUE | GPIO 12 | Ausgang | Blaue LED des Funkmoduls (RPI-RF-MOD) |
| LED_STATUS | GPIO 4 | Ausgang | Rote System-Status-LED |
| LED_PWR | GPIO 16 | Ausgang | Grüne Power-LED |
| DCF_PIN | GPIO 39 | Eingang | DCF77 Signal-Eingang |
| ETH_POWER | GPIO 13 | Ausgang | Ethernet PHY Stromversorgung |
| ETH_MDC | GPIO 32 | Ausgang | Ethernet MDC (Management Data Clock) |
| ETH_MDIO | GPIO 33 | I/O | Ethernet MDIO (Management Data I/O) |

## Konnektor J5 (Zeitquellen)

Der Konnektor J5 ermöglicht den Anschluss optionaler Zeitquellen-Module (DCF77 oder GPS). **Nur eine Zeitquelle gleichzeitig anschließen.**

| Pin | Signal | Spannung |
|-----|--------|---------|
| 1 | VCC | 3.3V |
| 2 | Signal (DCF77) oder TX (GPS) | 3.3V |
| 3 | GND | – |

## Hardware-Spezifikationen

| Parameter | Wert |
|-----------|------|
| Mikrocontroller | ESP32-WROOM-32 |
| CPU-Takt | 240 MHz |
| Flash | 4 MB (QIO, 40 MHz) |
| RAM | max. 327,7 KB |
| Ethernet PHY | Adresse 0x00 |
| Serielle Konsole | 115200 Baud (UART0) |
| USB-Flash-Speed | 921600 Baud |

## Stromversorgung

Die Platine kann auf zwei Arten mit Strom versorgt werden:

| Methode | Beschreibung |
|---------|-------------|
| USB | Micro-USB, 5V / min. 1A empfohlen |
| PoE | Power over Ethernet (802.3af) |

> ⚠️ **Wichtig:** Die Stromversorgung über das RPI-RF-MOD-Funkmodul darf **nur dann** verwendet werden, wenn **keine** andere Stromversorgung (USB oder PoE) angeschlossen ist.

## Spannungsüberwachung

Die Versorgungsspannung wird über GPIO 37 per ADC mit einem 2:1-Spannungsteiler gemessen.

| Bereich | Status |
|---------|--------|
| 4.75V – 5.25V | Normal (Grün) |
| 4.5V – 4.75V oder 5.25V – 5.5V | Warnung (Gelb) |
| < 4.5V oder > 5.75V | Kritisch (Rot) |

**Bei Unterspannung:** Netzteil prüfen, bei PoE Kabelqualität und -länge prüfen.
**Bei Überspannung:** PoE-Injector/Switch-Ausgangsspannung prüfen.

## Board-Revisionen

Die Hardware-Revision wird automatisch erkannt und in der Web-UI angezeigt (z.B. `REV 1.10 (PUB)`). Die Revision beeinflusst die ADC-Kalibrierung für die Spannungsmessung.

## Unterstützte Funkmodule

| Modul | LEDs | Beschreibung |
|-------|------|-------------|
| RPI-RF-MOD | Rot, Grün, Blau | Neueres Modul mit RGB-LED-Steuerung |
| HM-MOD-RPI-PCB | Grün | Älteres Modul, nur grüne LED |

Die Platine erkennt den Modultyp automatisch beim Start.
