# REST API

Die HB-RF-ETH-ng Firmware stellt eine vollständige RESTful HTTP-API bereit. Alle Endpoints (außer Login, Sysinfo und Password-Reset) erfordern Authentifizierung.

**Base URL:** `http://<device-ip>/`
**Authentifizierung:** Token-basiert (`Authorization: Token <token>`)
**Content-Type:** `application/json` (außer Firmware-Upload: Raw-Binary)

---

## Authentifizierung

### POST /login.json

Login mit **Benutzername + Passwort**. Gibt bei Erfolg einen Token zurück, der für alle weiteren Requests im `Authorization`-Header mitgeführt wird.

**Request:**
```json
{ "username": "admin", "password": "dein-passwort" }
```

**Response (200):**
```json
{ "isAuthenticated": true, "token": "abc123...", "passwordChanged": false }
```

> `passwordChanged` ist `false`, solange das Standardpasswort nicht geändert wurde – die WebUI erzwingt dann einen Passwortwechsel.

**Rate Limiting:** Max. 5 fehlgeschlagene Versuche pro IP und 60 Sekunden. Danach antwortet der Server mit **429 Too Many Requests**. Die konfigurierte CCU-IP ist von diesem Limit ausgenommen.

**Beispiel:**
```bash
TOKEN=$(curl -s -X POST http://192.168.1.100/login.json \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"dein-passwort"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")
```

### POST /api/change-password

Passwort ändern (erfordert aktuelles Passwort). Generiert danach einen neuen Token.

**Auth:** erforderlich
**Request:**
```json
{ "currentPassword": "altes-passwort", "newPassword": "NeuesPasswort1" }
```

### Passwort zurücksetzen („Passwort vergessen?")

Wenn das Passwort verloren ging, kann es **ohne Reflash oder Werksreset** über einen Token-Flow zurückgesetzt werden, der eine physische Tasten-Bestätigung an der Platine erfordert (Board-Button GPIO34).

| Endpoint | Auth | Zweck |
|----------|------|-------|
| `POST /api/password-reset/start` | keine | Reset-Fenster (90 s) öffnen, Token erhalten |
| `POST /api/password-reset/status` | Token im Body | Status abfragen (`active`, `confirmed`, `expiresIn`) |
| `POST /api/password-reset/complete` | Token im Body | Neues Passwort setzen (erfordert Tasten-Bestätigung) |

---

## Systeminformationen

### GET /sysinfo.json

Systemstatus abrufen. Enthält keine Secrets.

**Auth:** nicht erforderlich

**Response (Auszug):**
```json
{
  "sysInfo": {
    "serial": "A1B2C3D4E5F6",
    "currentVersion": "2.2.4-Beta.1",
    "latestVersion": "2.2.4-Beta.1",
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
    "supporter": {
      "active": true,
      "valid": true,
      "expired": false,
      "revoked": false,
      "expiresAt": "2026-12-31"
    }
  }
}
```

---

## Einstellungen

### GET /settings.json

Aktuelle Einstellungen abrufen. (Das Passwort wird nie exportiert.)

**Auth:** nicht erforderlich (nur Lesezugriff)

### POST /settings.json

Einstellungen aktualisieren.

**Auth:** erforderlich

**Request (Beispiel, Auszug):**
```json
{
  "hostname": "HB-RF-ETH-001",
  "useDHCP": false,
  "localIP": "192.168.1.100",
  "netmask": "255.255.255.0",
  "gateway": "192.168.1.1",
  "dns1": "8.8.8.8",
  "ccuIP": "192.168.1.50",
  "enableIPv6": false,
  "timesource": 0,
  "ntpServer": "pool.ntp.org",
  "ledBrightness": 80,
  "betaChannel": false,
  "supporterKey": "XXXX-XXXX-XXXX-XXXX"
}
```

**Validierungsregeln (Auswahl):**
- `hostname`: max. 63 Zeichen, alphanumerisch + Bindestriche
- `localIP`, `netmask`, `gateway`, `dns1`, `dns2`: gültige IPv4
- `ccuIP`: gültige IPv4 oder IPv6 (kein Port)
- `ledBrightness`: 0–100
- `timesource`: 0 (NTP), 1 (DCF77), 2 (GPS)
- `dcfOffset`: -60000 bis 60000 µs
- `gpsBaudrate`: 4800, 9600, 19200, 38400, 57600 oder 115200
- `supporterKey`: Format `XXXX-XXXX-XXXX-XXXX`

### Backup & Restore

| Endpoint | Auth | Zweck |
|----------|------|-------|
| `GET /api/backup` | erforderlich | Einstellungen als JSON herunterladen (Passwort ausgenommen, Benutzername enthalten) |
| `POST /api/restore` | erforderlich | Einstellungen aus Backup wiederherstellen |

---

## Monitoring

### GET /api/monitoring

Vollständige Monitoring-Konfiguration abrufen (Secrets werden nur als `*Set`-Booleans echoiert).

### POST /api/monitoring

Monitoring-Konfiguration aktualisieren. Umfasst alle fünf Systeme plus Event-Benachrichtigungen.

**Request (Struktur):**
```json
{
  "snmp": { "enabled": false, "community": "private", "location": "...", "contact": "...", "port": 161 },
  "checkmk": { "enabled": false, "port": 6556, "allowedHosts": "192.168.1.0/24" },
  "mqtt": {
    "enabled": true, "server": "192.168.1.10", "port": 1883,
    "user": "...", "password": "...", "topicPrefix": "hb_rf_eth_ng",
    "haDiscoveryEnabled": true, "haDiscoveryPrefix": "homeassistant",
    "commandEnabled": true, "commandToken": "...",
    "tlsEnable": false, "tlsSkipVerify": false
  },
  "prometheus": { "enabled": false, "port": 9100, "allowedHosts": "*" },
  "syslog": { "enabled": false, "server": "...", "port": 514, "transport": 0, "minSeverity": 6, "hostname": "..." },
  "notify": {
    "enabled": false, "channels": 0,
    "webhookUrl": "...", "webhookSecret": "...",
    "telegramToken": "...", "telegramChatId": "...",
    "smtpServer": "...", "smtpPort": 587, "smtpTls": 1,
    "smtpUser": "...", "smtpPassword": "...", "smtpFrom": "...", "smtpTo": "...",
    "cooldownSeconds": 300
  }
}
```

- `syslog.transport`: 0 = UDP, 1 = TCP, 2 = TLS
- `syslog.minSeverity`: 0 (EMERG) … 7 (DEBUG), Default 6 (INFO)
- `notify.channels`: Bitmaske – 1 = Webhook, 2 = Telegram, 4 = E-Mail (kombinierbar, z. B. 3 = Webhook+Telegram)
- `smtpTls`: 0 = Plaintext, 1 = STARTTLS, 2 = implizites TLS

### GET /api/monitoring/test?target=checkmk|mqtt|notify

Verbindungstest für ein Monitoring-Ziel (asynchron, serialisiert). Liefert 503, wenn bereits ein Test läuft.

---

## Firmware-Update

| Endpoint | Auth | Zweck |
|----------|------|-------|
| `POST /ota_update` | erforderlich | Firmware als **Raw-Binary** hochladen (kein Multipart!) |
| `POST /api/ota_url` | erforderlich | Online-OTA von einer URL laden |
| `GET /api/ota_status` | erforderlich | OTA-Status abfragen (`idle` / `downloading` / `success` / `failed`) |
| `GET /api/check_update` | erforderlich | Online gegen das Manifest prüfen (asynchroner Proxy) |
| `POST /api/check_update` | erforderlich | Update-Prüfung anstoßen |
| `GET /api/changelog` | erforderlich | Release-Notes abrufen (asynchroner Proxy) |
| `GET /api/firmware_archive` | erforderlich | Eingebettetes Release-Archiv aus dem Flash (offline-fähig) |

**Firmware-Upload (Raw-Binary):**
```bash
curl -X POST http://192.168.1.100/ota_update \
  -H "Authorization: Token $TOKEN" \
  --data-binary @firmware_2.2.4-Beta.1.bin
```

> ⚠️ Der Upload erwartet den **Roh-Binary-Inhalt** im Request-Body, **kein** `multipart/form-data`.

**Online-OTA von URL:**
```bash
curl -X POST http://192.168.1.100/api/ota_url \
  -H "Authorization: Token $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://github.com/Xerolux/HB-RF-ETH-ng/releases/download/v2.2.4-Beta.1/firmware_2.2.4-Beta.1.bin"}'
```

---

## System-Log

| Endpoint | Auth | Zweck |
|----------|------|-------|
| `GET /api/log` | erforderlich | Persistierten Ring-Buffer lesen |
| `GET /api/log/status` | erforderlich | Capture-Status + Anzahl aktiver Live-Stream-Abonnenten |
| `POST /api/log/enable` | erforderlich | System-Log-Capture (Ring-Buffer) aktivieren |
| `POST /api/log/disable` | erforderlich | System-Log-Capture deaktivieren |
| `GET /api/log/download` | erforderlich | Log-Datei herunterladen |
| `POST /api/log/share` | erforderlich | Log (redigiert) zu einem Paste-Service hochladen |
| `GET /api/log/stream` | erforderlich (Token) | **WebSocket** Live-Log-Stream (bis zu 4 parallele Tabs) |

WebSocket-Auth: Token als `?token=`-Query-Parameter oder im `Sec-WebSocket-Protocol`-Header.

---

## Systemsteuerung

| Endpoint | Auth | Zweck |
|----------|------|-------|
| `POST /api/restart` | erforderlich | Gerät neu starten (mit Reset-Reason `user_restart`) |
| `POST /api/factory-reset` | erforderlich | Werkseinstellungen + Neustart (löscht beide NVS-Namespaces) |

```bash
curl -X POST http://192.168.1.100/api/restart -H "Authorization: Token $TOKEN"
```

---

## Fehlerresponses

| HTTP Code | Bedeutung |
|-----------|-----------|
| 401 | Nicht authentifiziert / Token ungültig |
| 403 | Verboten (z. B. Password-Reset ohne Tasten-Bestätigung) |
| 400 | Ungültige Anfrage / Validierungsfehler |
| 429 | Zu viele Anfragen (Rate Limit, z. B. nach 5 fehlgeschlagenen Logins) |
| 500 | Interner Serverfehler |

---

## Vollständiges Workflow-Beispiel

```bash
# 1. Token holen (Benutzername + Passwort)
TOKEN=$(curl -s -X POST http://192.168.1.100/login.json \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"dein-passwort"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

# 2. Systeminfo
curl http://192.168.1.100/sysinfo.json -H "Authorization: Token $TOKEN" | python3 -m json.tool

# 3. Einstellungen lesen
curl http://192.168.1.100/settings.json -H "Authorization: Token $TOKEN" | python3 -m json.tool

# 4. Hostname setzen
curl -X POST http://192.168.1.100/settings.json \
  -H "Authorization: Token $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hostname":"mein-hb-rf-eth","useDHCP":true,"timesource":0,"ntpServer":"pool.ntp.org","ledBrightness":80}'

# 5. Update-Status abfragen
curl http://192.168.1.100/api/ota_status -H "Authorization: Token $TOKEN"
```

Vollständige OpenAPI-Spezifikation: [openapi.yaml](https://github.com/Xerolux/HB-RF-ETH-ng/blob/main/docs/openapi.yaml) · ergänzende Doku: [API.md](https://github.com/Xerolux/HB-RF-ETH-ng/blob/main/docs/API.md)
