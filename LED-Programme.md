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

Die Helligkeit aller Status-LEDs kann in den Einstellungen von **0 % bis 100 %** eingestellt werden. Die Änderung wird sofort live angewendet (ohne Neustart).

- **0 %**: LEDs vollständig aus (für diskrete Installationen)
- **100 %**: maximale Helligkeit (Standard)

## System-Zustände (konfigurierbar)

Für jeden der folgenden Systemzustände kann in der Web-UI ein eigenes LED-Muster gewählt werden:

| Zustand | Beschreibung | Standard-Muster |
|---------|-------------|-----------------|
| Idle (Normalbetrieb) | System läuft, keine besondere Aktivität | An (dauerhaft) |
| CCU getrennt | keine Raw-UART-Verbindung zur CCU | Langsames Blinken |
| CCU verbunden | aktive Raw-UART-Verbindung zur CCU | Zweifaches Blinken |
| Update verfügbar | neue Firmware-Version verfügbar | Schnelles Blinken |
| Fehler | Systemfehler oder kritischer Zustand | Strobe |
| Booten | Startvorgang | Schnelles Blinken |
| Update läuft | OTA-Update wird eingespielt | Langsames Blinken |

> Der früher feste „Update verfügbar"-Blinker ist seit der 2.2.x-Serie **vollständig konfigurierbar** und in die Programmtabelle integriert (ersetzt den alten `updateLedBlink`-Schalter).

## Verfügbare LED-Muster (11 Effekte)

| Muster | Beschreibung |
|--------|-------------|
| Aus | LED dauerhaft aus |
| An | LED dauerhaft an |
| Blinken | regelmäßiges Ein-/Ausschalten |
| Invertiertes Blinken | umgekehrte Phase zum Blinken |
| Schnelles Blinken | Blinken mit höherer Frequenz |
| Langsames Blinken | Blinken mit niedrigerer Frequenz |
| Zweifaches Blinken | zwei kurze Blitze in regelmäßigen Abständen |
| Dreifaches Blinken | drei kurze Blitze in regelmäßigen Abständen |
| Breathing | sanftes Ein- und Ausblenden (Atmungseffekt) |
| Herzschlag | Doppelblitz-Muster wie ein Herzschlag |
| Strobe | schnelles Blitzen |

## Konfiguration per Web-UI

1. Web-UI öffnen → **Einstellungen**
2. Abschnitt **LED-Programme** aufrufen
3. Für jeden Systemzustand das gewünschte Muster auswählen
4. LED-Helligkeit einstellen (live-Vorschau)
5. Speichern

## Alles ausschalten

Um alle LEDs vollständig zu deaktivieren:
- **Option 1:** LED-Helligkeit auf **0 %** setzen (einfachster Weg)
- **Option 2:** Alle LED-Programme auf Muster **„Aus"** setzen
