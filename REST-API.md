# REST API

Die HB-RF-ETH-ng Firmware stellt eine vollständige RESTful HTTP-API bereit.

**Base URL:** `http://<device-ip>/`
**Authentifizierung:** Token-basiert (`Authorization: Token <token>`)
**Content-Type:** `application/json`

---

## Authentifizierung

### POST /login.json

Token abrufen.

**Request:**
```json
{ "password": "dein-passwort" }
```

**Response (200):**
```json
{ "isAuthenticated": true, "token": "abc123..." }
```

**Beispiel:**
```bash
TOKEN=$(curl -s -X POST http://192.168.1.100/login.json \
  -H "Content-Type: application/json" \
  -d '{"password":"dein-passwort"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
```

---

## Systeminformationen

### GET /sysinfo.json

Systemstatus abrufen.

**Auth:** erforderlich

**Response:**
```json
{
  "sysInfo": {
    "serial": "A1B2C3D4E5F6",
    "currentVersion": "2.1.7",
    "latestVersion": "2.1.7",
    "boardRevision": "REV 1.10 (PUB)",
    "uptimeSeconds": 345678,
    "resetReason": "Power-On Reset",
    "rawUartRemoteAddress": "192.168.1.50:2001",
    "memoryUsage": 45.32,
    "cpuUsage": 12.56,
    "supplyVoltage": 5.02,
    "temperature": 52.3,
    "ethernetConnected": true,
    "ethernetSpeed": 100,
    "ethernetDuplex": "Full",
    "radioModuleType": "HM-MOD-RPI-PCB",
    "radioModuleSerial": "KEQ0123456",
    "radioModuleFirmwareVersion": "2.8.6",
    "radioModuleBidCosRadioMAC": "1A2B3C4D",
    "radioModuleHmIPRadioMAC": "ABCDEF01",
    "radioModuleSGTIN": "3014F711A0123456789ABC"
  }
}
```

---

## Einstellungen

### GET /settings.json

Aktuelle Einstellungen abrufen.

**Auth:** erforderlich

### POST /settings.json

Einstellungen aktualisieren.

**Auth:** erforderlich

**Request (Beispiel):**
```json
{
  "hostname": "HB-RF-ETH-001",
  "useDHCP": false,
  "localIP": "192.168.1.100",
  "netmask": "255.255.255.0",
  "gateway": "192.168.1.1",
  "dns1": "8.8.8.8",
  "dns2": "8.8.4.4",
  "ccuIP": "192.168.1.50",
  "enableIPv6": false,
  "timesource": 0,
  "ntpServer": "pool.ntp.org",
  "ledBrightness": 80
}
```

**Validierungsregeln:**
- `hostname`: max. 63 Zeichen, alphanumerisch + Bindestriche
- `localIP`, `netmask`, `gateway`, `dns1`, `dns2`: gültige IPv4
- `ccuIP`: gültige IPv4 oder IPv6
- `ledBrightness`: 0–100
- `timesource`: 0 (NTP), 1 (DCF77), 2 (GPS)
- `dcfOffset`: -60000 bis 60000 µs
- `gpsBaudrate`: 4800, 9600, 19200, 38400, 57600 oder 115200

---

## Monitoring

### GET /api/monitoring

Monitoring-Konfiguration abrufen.

### POST /api/monitoring

Monitoring-Konfiguration aktualisieren.

**Request:**
```json
{
  "snmp": {
    "enabled": true,
    "community": "private",
    "location": "Serverraum",
    "contact": "admin@example.com",
    "port": 161
  },
  "checkmk": {
    "enabled": true,
    "port": 6556,
    "allowedHosts": "192.168.1.0/24"
  }
}
```

---

## Firmware-Update

### POST /ota_update

Firmware-Datei hochladen.

**Auth:** erforderlich
**Content-Type:** `multipart/form-data`
**Field:** `file` (`.bin`-Datei)

```bash
curl -X POST http://192.168.1.100/ota_update \
  -H "Authorization: Token $TOKEN" \
  -F "file=@firmware.bin"
```

---

## Systemsteuerung

### POST /api/restart

Gerät neu starten.

```bash
curl -X POST http://192.168.1.100/api/restart \
  -H "Authorization: Token $TOKEN"
```

---

## Fehlerresponses

| HTTP Code | Bedeutung |
|-----------|-----------|
| 401 | Nicht authentifiziert |
| 400 | Ungültige Anfrage / Validierungsfehler |
| 500 | Interner Serverfehler |

---

## Vollständiges Workflow-Beispiel

```bash
# 1. Token holen
TOKEN=$(curl -s -X POST http://192.168.1.100/login.json \
  -H "Content-Type: application/json" \
  -d '{"password":"dein-passwort"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

# 2. Systeminfo
curl http://192.168.1.100/sysinfo.json -H "Authorization: Token $TOKEN" | python3 -m json.tool

# 3. Einstellungen
curl http://192.168.1.100/settings.json -H "Authorization: Token $TOKEN" | python3 -m json.tool

# 4. Hostname setzen
curl -X POST http://192.168.1.100/settings.json \
  -H "Authorization: Token $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hostname":"mein-hb-rf-eth","useDHCP":true,"timesource":0,"ntpServer":"pool.ntp.org","ledBrightness":80}'
```

Vollständige OpenAPI-Spezifikation: [openapi.yaml](https://github.com/Xerolux/HB-RF-ETH-ng/blob/main/docs/openapi.yaml)
