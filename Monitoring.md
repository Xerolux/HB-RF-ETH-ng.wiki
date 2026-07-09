# Monitoring

Die HB-RF-ETH-ng Firmware unterstützt **fünf Monitoring-Systeme** und ergänzende **Event-Benachrichtigungen**. Alle werden über **Web-UI → Monitoring** (oder die REST-API) konfiguriert. Im Monitoring-Hero zeigen fünf dynamische Status-Chips den Live-Zustand: MQTT, CheckMK, Prometheus, Syslog, Benachrichtigungen.

| System | Modell | Port (Default) |
|--------|--------|----------------|
| SNMP | Pull (Agent) | 161 |
| CheckMK | Pull (Agent) | 6556 |
| MQTT | Push (Client) | 1883 |
| **Prometheus** | Pull (Exporter) | **9100** |
| **Syslog** | Push (Forwarder) | **514** |

---

## SNMP

Das Simple Network Management Protocol (v1/v2) ermöglicht die standardisierte Überwachung im Netzwerk.

### Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | SNMP ein/aus | deaktiviert |
| Community | Community-String (max. 32 Zeichen) | `public` |
| Location | Standort des Geräts | leer |
| Contact | Kontaktinformation | leer |
| Port | SNMP-Port | 161 |

> ⚠️ **Sicherheit:** Den Standard-Community-String `public` unbedingt ändern!

### Verfügbare MIBs

- **MIB-2** (Standard): System, Interfaces, IP, TCP, UDP
- CPU-Auslastung, Speichernutzung, Temperatur, Spannung, Uptime

### Beispiel: SNMP-Abfrage

```bash
snmpget -v2c -c public 192.168.1.100 sysDescr.0
snmpget -v2c -c public 192.168.1.100 sysUpTime.0
```

---

## CheckMK

Native Unterstützung für [CheckMK](https://checkmk.com/) / Check_MK Monitoring-Systeme.

### Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | CheckMK-Agent ein/aus | deaktiviert |
| Port | Agent-Port | 6556 |
| Erlaubte Hosts | Komma-getrennte Liste von IP-Adressen/Ranges | leer = alle |

### Verfügbare Metriken

CPU-Auslastung, Speichernutzung, Temperatur, Versorgungsspannung, Uptime, Netzwerkstatus.

### Zugriffskontrolle

Im Feld „Erlaubte Hosts" können IP-Adressen oder CIDR-Ranges eingetragen werden:
```
192.168.1.10,192.168.1.0/24,10.0.0.5
```
Leer = alle Hosts haben Zugriff.

---

## MQTT

MQTT ermöglicht die Integration in Home Assistant und andere Smart-Home-Systeme. Die Firmware veröffentlicht umfangreiche Status-Topics und unterstützt Kommando-Topics sowie OTA über MQTT.

Vollständige Dokumentation (inkl. Auto-Discovery): [[Home-Assistant]]

### Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | MQTT ein/aus | deaktiviert |
| Broker | MQTT-Broker Adresse | – |
| Port | Broker-Port | 1883 |
| Benutzername / Passwort | Optional | leer |
| Topic-Präfix | Basis-Topic | `hb_rf_eth_ng` |
| HA Discovery | Home Assistant Auto-Discovery | deaktiviert |
| Discovery-Präfix | HA-Präfix | `homeassistant` |
| TLS | Verschlüsselung (mit/ohne Verify, mTLS) | aus |
| Kommando-Topic | Befehle empfangen (Restart/OTA/Factory-Reset) | an |
| Kommando-Token | Shared Secret zum Schutz des Kommando-Topics | leer |

### Publizierte Topics (Auswahl)

**Status:**
- `status/cpu_usage`, `status/memory_usage`, `status/temperature`, `status/supply_voltage`
- `status/uptime`, `status/uptime_text`
- `status/version`, `status/latest_version`, `status/update_available`, `status/board_revision`
- `status/reset_reason`
- Ethernet: `status/eth_link`, `status/eth_speed`, `status/eth_duplex`, `status/eth_ip`, `status/eth_gateway`
- Funkmodul: `status/radio_type`, `status/radio_serial`, `status/radio_firmware`
- Heap: `status/heap_free`, `status/heap_largest_block`
- NTP: `status/ntp_synced`

**OTA-Status-Maschine** (mit Live-Fortschritt):
- `status/ota_state` – `idle` / `checking` / `starting` / `downloading` / `flashing` / `success` / `failed`
- `status/ota_progress` – 0–100 %

**Events** (transient):
- `event/update_started`, `event/update_downloading`, `event/update_finished`, `event/command_rejected`

---

## Prometheus

Ein nativer Prometheus-Exporter exponiert Metriken im Textformat. Er läuft auf einem separaten TCP-Listener (Pull-Modell), nicht auf dem HTTP-Server der WebUI.

### Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | Exporter ein/aus | deaktiviert |
| Port | Exporter-Port | 9100 |
| Erlaubte Hosts | Komma-getrennte IP-Liste, `*` = alle | `*` |

### Endpoint & Format

- URL: `http://<device-ip>:9100/metrics`
- Content-Type: `text/plain; version=0.0.4`
- Zugriffskontrolle ausschließlich über Quell-IP-Allowlist (Pull-Modell hat keinen Token).

### Metriken (Auswahl)

**Statisch:**
- `hbrfeth_info{version,project}` – Build-ID
- `hbrfeth_uptime_seconds` – Uptime
- `hbrfeth_heap_free_bytes{type}` – freier Heap (`internal` / `default`)
- `hbrfeth_heap_largest_free_block` – größter freier Block
- `hbrfeth_cpu_usage_percent`, `hbrfeth_memory_usage_percent`
- `hbrfeth_eth_link_up` – Ethernet-Link (1/0)
- `hbrfeth_mqtt_connected` – MQTT verbunden (1/0)
- `hbrfeth_rf_module{type}` – Funkmodul-Typ

**Dynamisch (lock-free Zähler):**
- `hbrfeth_notify_sent_total`, `hbrfeth_notify_failed_total`, `hbrfeth_notify_suppressed_total`
- `hbrfeth_udp_rx_frames_total`, `hbrfeth_udp_tx_frames_total`, `hbrfeth_udp_keepalive_total`, `hbrfeth_udp_drop_total`

### prometheus.yml Beispiel

```yaml
scrape_configs:
  - job_name: 'hb-rf-eth'
    static_configs:
      - targets: ['192.168.1.100:9100']
```

---

## Syslog

Forwarding von Firmware-Logs an einen externen Syslog-Server im RFC-5424-Format.

### Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | Syslog ein/aus | deaktiviert |
| Server | Syslog-Server (Hostname/IP) | – |
| Port | Server-Port | 514 |
| Transport | `0` = UDP, `1` = TCP, `2` = TLS | 0 (UDP) |
| Min. Severity | 0 (EMERG) … 7 (DEBUG) | 6 (INFO) |
| Hostname | Absender-Hostname | Geräte-Hostname |

> **TLS-Transport:** Pro Nachricht erfolgt ein frischer mbedTLS-Handshake unter dem globalen Netz-Fetch-Mutex. Während einer OTA-Firmware-Download werden TLS-Syslog-Sendungen übersprungen (Heap-Schutz).

### Severity-Mapping

ESP-IDF-Log-Level → Syslog-Severity: `E`→3 (ERROR), `W`→4 (WARNING), `I`→5 (NOTICE), `D`/`V`→7 (DEBUG).

### Format

```
<PRI>1 TIMESTAMP HOST fw TAG - - MESSAGE
```
 Facility = 1 (user-level), PRI = 8 + Severity.

---

## Event-Benachrichtigungen

Neben den Pull/Push-Metriken kann die Firmware **aktive Benachrichtigungen** bei System-Events an drei Kanäle senden:

| Kanal | Bitmask-Wert | Beschreibung |
|-------|--------------|--------------|
| Webhook | 1 | `POST` an eine URL (JSON-Body, optional `X-HB-RF-ETH-Secret`-Header) |
| Telegram | 2 | Nachricht über Telegram-Bot-API |
| E-Mail (SMTP) | 4 | Mail über SMTP (Plaintext / STARTTLS / implizites TLS) |

Die Kanäle sind kombinierbar (Bitmaske, z. B. `3` = Webhook + Telegram).

### Events

- `eth_link_up` / `eth_link_down`
- `rf_module_detected` / `rf_module_lost`
- `ota_started` / `ota_succeeded` / `ota_failed`
- `mqtt_reconnected` / `mqtt_disconnected`
- `factory_reset` / `restart`

### Konfiguration (Auswahl)

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | Benachrichtigungen ein/aus | deaktiviert |
| Kanäle | Bitmaske (1/2/4) | 0 |
| Webhook URL / Secret | Für Webhook-Kanal | leer |
| Telegram Token / Chat-ID | Für Telegram-Kanal | leer |
| SMTP Server/Port/TLS | Für E-Mail-Kanal | – / 587 / STARTTLS |
| Cooldown | Mindestabstand pro Event-Typ | 300 s |

---

## Verbindungstest

Pro Monitoring-Ziel steht in der WebUI ein Verbindungstest zur Verfügung (Endpoint `GET /api/monitoring/test?target=checkmk|mqtt|notify`). Die Tests laufen asynchron und serialisiert; läuft bereits einer, antwortet der Server mit 503.

---

## Überblick: Monitoring-Optionen

| Feature | SNMP | CheckMK | MQTT | Prometheus | Syslog |
|---------|:----:|:-------:|:----:|:----------:|:------:|
| Standardprotokoll | ✅ | ✅ | ✅ | ✅ | ✅ |
| HA-Integration | ❌ | ❌ | ✅ | ✅ (Sensor) | ❌ |
| Push (Gerät → Server) | ❌ | ❌ | ✅ | ❌ | ✅ |
| Pull (Server → Gerät) | ✅ | ✅ | ❌ | ✅ | ❌ |
| OTA per Monitoring | ❌ | ❌ | ✅ | ❌ | ❌ |
| Buttons/Actions | ❌ | ❌ | ✅ | ❌ | ❌ |
| Log-Forwarding | ❌ | ❌ | ❌ | ❌ | ✅ |

Ergänzt werden alle Systeme durch die **Event-Benachrichtigungen** (Webhook/Telegram/E-Mail), die unabhängig vom gewählten Monitoring-System aktivierbar sind.
