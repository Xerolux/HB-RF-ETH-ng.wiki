# LED-Programme

Die HB-RF-ETH-ng Firmware bietet eine vollständig konfigurierbare LED-Steuerung mit verschiedenen Mustern für unterschiedliche Systemzustände.

## LED-Übersicht

| LED | GPIO | Beschreibung |
|-----|------|-------------|
| Power LED (Grün) | GPIO 16 | System-Betriebszustand |
| Status LED (Rot) | GPIO 4 | System-Statusanzeige |
| Radio Rot | GPIO 15 | Funkmodul (RPI-RF-MOD) |
| Radio Grün | GPIO 14 | Funkmodul (RPI-RF-MOD) |
| Radio Blau | GPIO 12 | Funkmodul (RPI-RF-MOD) |

## LED-Helligkeit

Die Helligkeit aller Status-LEDs kann in den Einstellungen von **0% bis 100%** eingestellt werden.

- **0%**: LEDs vollständig aus (für diskrete Installationen)
- **100%**: maximale Helligkeit (Standard)

## System-Zustände und Standard-Blinkmuster

### Standard-Blinkcodes (fest vorgegeben)

| Muster | Bedeutung |
|--------|-----------|
| Grüne LED blinkt abwechselnd mit roter LED | System bootet |
| Rote LED blinkt schnell, grüne LED aus | Werksreset-Modus (Taster gedrückt) |
| Rote LED blinkt schnell, grüne LED dauerhaft an | Firmware-Update wird eingespielt |
| Rote LED blinkt langsam, grüne LED dauerhaft an | Firmware-Update verfügbar |
| Grüne LED dauerhaft an | System läuft normal |

## Konfigurierbare LED-Programme

In der Web-UI können für verschiedene Betriebszustände eigene LED-Muster konfiguriert werden:

### Systemzustände

| Zustand | Beschreibung |
|---------|-------------|
| Idle | Normalbetrieb, keine CCU verbunden |
| CCU verbunden | Aktive Raw-UART-Verbindung zur CCU |
| Update verfügbar | Neue Firmware-Version verfügbar |
| Fehler | Systemfehler oder kritischer Zustand |
| Booten | Startvorgang |

### Verfügbare LED-Muster

| Muster | Beschreibung |
|--------|-------------|
| Aus | LED dauerhaft aus |
| An | LED dauerhaft an |
| Blinken | Regelmäßiges Ein-/Ausschalten |
| Langsames Blinken | Blinken mit niedrigerer Frequenz |
| Schnelles Blinken | Blinken mit höherer Frequenz |
| Breathing | Sanftes Ein- und Ausblenden (Atmungseffekt) |
| Herzschlag | Doppelblitz-Muster wie ein Herzschlag |
| Strobe | Schnelles Blitzen |
| SOS | Morse-Code SOS-Muster |
| Einmaliges Blinken | Kurzer Blitz in regelmäßigen Abständen |
| Zweifaches Blinken | Zwei kurze Blitze in regelmäßigen Abständen |

## Konfiguration per Web-UI

1. Web-UI öffnen → **Einstellungen**
2. Abschnitt **LED-Programme** aufrufen
3. Für jeden Systemzustand das gewünschte Muster auswählen
4. LED-Helligkeit einstellen
5. Speichern

## Alles ausschalten

Um alle LEDs vollständig zu deaktivieren:
- **Option 1:** LED-Helligkeit auf **0%** setzen
- **Option 2:** Alle LED-Programme auf Muster **„Aus"** setzen
