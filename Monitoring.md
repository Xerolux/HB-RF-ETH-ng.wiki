# Monitoring

Die HB-RF-ETH-ng Firmware unterstützt drei verschiedene Monitoring-Systeme: **SNMP**, **CheckMK** und **MQTT**. Alle werden über **Web-UI → Monitoring** konfiguriert.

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
# System-Info abfragen
snmpget -v2c -c public 192.168.1.100 sysDescr.0

# Uptime abfragen
snmpget -v2c -c public 192.168.1.100 sysUpTime.0
```

### Konfiguration per API

```bash
curl -X POST http://192.168.1.100/api/monitoring \
  -H "Authorization: Token YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "snmp": {
      "enabled": true,
      "community": "mein-secret",
      "location": "Serverraum",
      "contact": "admin@example.com",
      "port": 161
    }
  }'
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

- CPU-Auslastung
- Speichernutzung
- Temperatur
- Versorgungsspannung
- Uptime
- Netzwerkstatus

### Zugriffskontrolle

Im Feld „Erlaubte Hosts" können IP-Adressen oder CIDR-Ranges eingetragen werden:
```
192.168.1.10,192.168.1.0/24,10.0.0.5
```

Leer = alle Hosts haben Zugriff.

---

## MQTT

MQTT ermöglicht die Integration in Home Assistant und andere Smart-Home-Systeme.

Vollständige Dokumentation: [[Home-Assistant]]

### Konfiguration

| Parameter | Beschreibung | Standard |
|-----------|-------------|---------|
| Aktiviert | MQTT ein/aus | deaktiviert |
| Broker | MQTT-Broker Adresse | – |
| Port | Broker-Port | 1883 |
| Benutzername | Optional | leer |
| Passwort | Optional | leer |
| Topic-Präfix | Basis-Topic | `hb-rf-eth` |
| HA Discovery | Home Assistant Auto-Discovery | deaktiviert |

### Publizierte Metriken

- CPU-Auslastung (`status/cpu_usage`)
- Speichernutzung (`status/memory_usage`)
- Temperatur (`status/temperature`)
- Spannung (`status/supply_voltage`)
- Uptime (`status/uptime`, `status/uptime_text`)
- Firmware-Versionen (`status/version`, `status/latest_version`)
- Update verfügbar (`status/update_available`)
- Hardware-Revision (`status/board_revision`)

---

## Überblick: Monitoring-Optionen

| Feature | SNMP | CheckMK | MQTT |
|---------|------|---------|------|
| Standardprotokoll | ✅ | ✅ | ✅ |
| HA-Integration | ❌ | ❌ | ✅ |
| Push-Mechanismus | ❌ | ❌ | ✅ |
| Pull-Mechanismus | ✅ | ✅ | ❌ |
| OTA per Monitoring | ❌ | ❌ | ✅ |
| Buttons/Actions | ❌ | ❌ | ✅ |
