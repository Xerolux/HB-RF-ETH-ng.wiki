# Home Assistant Integration

Die HB-RF-ETH-ng Firmware unterstützt eine vollständige Integration in Home Assistant via **MQTT Auto-Discovery**. Nach der Einrichtung werden alle Entitäten automatisch erkannt – keine manuelle Konfiguration erforderlich.

## Voraussetzungen

- MQTT-Broker läuft in Home Assistant (z.B. [Mosquitto Broker Add-on](https://github.com/home-assistant/addons/tree/master/mosquitto))
- MQTT-Integration ist in Home Assistant aktiviert

## Einrichtung

### Schritt 1: MQTT in der Web-UI konfigurieren

1. Web-UI öffnen → **Monitoring** → **MQTT**
2. MQTT aktivieren
3. Broker-Adresse und Port eintragen (Standard: Port 1883)
4. Optional: Benutzername und Passwort
5. **„Home Assistant Discovery" aktivieren** (Standard: deaktiviert!)
6. Topic-Präfix nach Bedarf anpassen (Standard: `hb-rf-eth`)
7. Speichern

### Schritt 2: In Home Assistant prüfen

Nach dem Speichern verbindet sich die Firmware mit dem MQTT-Broker. Die Entitäten erscheinen automatisch in Home Assistant unter:

**Einstellungen → Geräte & Dienste → MQTT → Geräte**

## Verfügbare Entitäten

### Sensoren (Diagnostik)

| Entität | Beschreibung | Einheit |
|---------|-------------|---------|
| `sensor.hb_rf_eth_ng_cpu_usage` | CPU-Auslastung | % |
| `sensor.hb_rf_eth_ng_memory_usage` | Speicherauslastung | % |
| `sensor.hb_rf_eth_ng_temperature` | ESP32-Temperatur | °C |
| `sensor.hb_rf_eth_ng_supply_voltage` | Versorgungsspannung | V |
| `sensor.hb_rf_eth_ng_uptime` | Laufzeit | Sekunden |
| `sensor.hb_rf_eth_ng_uptime_text` | Laufzeit (lesbar) | z.B. „2 d, 3 h, 15 m" |
| `sensor.hb_rf_eth_ng_current_version` | Aktuelle Firmware-Version | – |
| `sensor.hb_rf_eth_ng_latest_version` | Neueste verfügbare Version | – |
| `sensor.hb_rf_eth_ng_board_revision` | Hardware-Revision | – |

### Binäre Sensoren

| Entität | Beschreibung |
|---------|-------------|
| `binary_sensor.hb_rf_eth_ng_update_available` | Firmware-Update verfügbar |

### Buttons

| Entität | Aktion |
|---------|--------|
| `button.hb_rf_eth_ng_restart` | Gerät neu starten |
| `button.hb_rf_eth_ng_factory_reset` | Werksreset durchführen |

### Update-Entität

| Entität | Beschreibung |
|---------|-------------|
| `update.hb_rf_eth_ng_firmware_update` | OTA-Update direkt aus Home Assistant |

## MQTT-Topic-Struktur

```
hb-rf-eth/                      ← Topic-Präfix (konfigurierbar)
├── status/
│   ├── cpu_usage
│   ├── memory_usage
│   ├── temperature
│   ├── supply_voltage
│   ├── uptime
│   ├── uptime_text
│   ├── version
│   ├── latest_version
│   ├── update_available
│   └── board_revision
└── command/
    ├── restart
    ├── factory_reset
    └── update

homeassistant/                  ← HA Discovery-Prefix
├── sensor/
├── binary_sensor/
├── button/
└── update/
```

## Beispiel-Dashboard (YAML)

```yaml
type: vertical-stack
cards:
  - type: entities
    title: HB-RF-ETH-ng Status
    entities:
      - entity: sensor.hb_rf_eth_ng_cpu_usage
        name: CPU
      - entity: sensor.hb_rf_eth_ng_memory_usage
        name: RAM
      - entity: sensor.hb_rf_eth_ng_temperature
        name: Temperatur
      - entity: sensor.hb_rf_eth_ng_supply_voltage
        name: Spannung
      - entity: sensor.hb_rf_eth_ng_uptime_text
        name: Laufzeit

  - type: horizontal-stack
    cards:
      - type: button
        entity: button.hb_rf_eth_ng_restart
        name: Neustart
      - type: button
        entity: button.hb_rf_eth_ng_factory_reset
        name: Factory Reset

  - type: entities
    title: Firmware
    entities:
      - entity: sensor.hb_rf_eth_ng_current_version
        name: Installiert
      - entity: sensor.hb_rf_eth_ng_latest_version
        name: Verfügbar
      - entity: update.hb_rf_eth_ng_firmware_update
        name: Update
```

## Sicherheitshinweise

- HA-Integration ist standardmäßig **deaktiviert** und muss explizit aktiviert werden
- Alle Commands (Restart, Factory Reset, Update) werden im Systemlog protokolliert
- Die Web-UI-Authentifizierung bleibt unabhängig davon aktiv

## Fehlerbehebung

**Entitäten erscheinen nicht in HA:**

1. MQTT-Verbindung in der Web-UI prüfen (Verbindungsstatus)
2. MQTT-Logs in Home Assistant prüfen
3. Sicherstellen, dass „Home Assistant Discovery" aktiviert ist
4. Prüfen, ob der Discovery-Topic (`homeassistant/`) vom Broker erreicht wird:

```bash
mosquitto_sub -h <broker-ip> -t "homeassistant/#" -v
```

Weitere Hilfe: [[Fehlerbehebung]]
