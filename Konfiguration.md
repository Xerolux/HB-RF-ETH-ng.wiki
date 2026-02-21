# Konfiguration

Alle Einstellungen der HB-RF-ETH-ng Firmware werden über die Web-UI oder die [[REST-API]] vorgenommen und dauerhaft im NVS (Non-Volatile Storage) des ESP32 gespeichert.

## Zugang zur Web-UI

1. Browser öffnen: `http://hb-rf-eth-ng-XXXXXX.local` oder `http://<IP-Adresse>`
2. Mit Admin-Passwort anmelden (Standard: `admin`)
3. Passwort **sofort ändern** unter **Passwort ändern**

## Netzwerkeinstellungen

### IPv4

| Einstellung | Beschreibung | Standard |
|-------------|-------------|---------|
| Hostname | Gerätename im Netzwerk (max. 63 Zeichen) | `HB-RF-ETH-ng-XXXXXX` |
| DHCP | Automatische IP-Vergabe | aktiviert |
| IP-Adresse | Statische IPv4 (wenn DHCP deaktiviert) | – |
| Subnetzmaske | Netzmaske | – |
| Gateway | Standard-Gateway | – |
| DNS 1 / DNS 2 | DNS-Server | – |

### IPv6

IPv6 kann zusätzlich zu IPv4 aktiviert werden:

| Modus | Beschreibung |
|-------|-------------|
| `auto` | SLAAC (Stateless Address Autoconfiguration) |
| `static` | Manuelle Eingabe von Adresse, Präfixlänge, Gateway und DNS |

### CCU-IP

Die IP-Adresse der CCU (debmatic, piVCCU3 oder OpenCCU) – unterstützt IPv4 und IPv6.

> **Hinweis:** Nach dem Ändern der CCU-IP erscheint ein Bestätigungsdialog und die Platine startet neu.

## Zeitquellen

Mehr Details: [[Zeitquellen]]

| Quelle | Beschreibung |
|--------|-------------|
| NTP (Standard) | Zeitabgleich über das Internet |
| DCF77 | Funkuhr-Empfänger (optionales Hardware-Modul) |
| GPS | GPS-Empfänger (optionales Hardware-Modul) |

**NTP-Server:** Standard ist `pool.ntp.org`. Alternativen: `time.google.com`, `time.cloudflare.com`

## LED-Einstellungen

Mehr Details: [[LED-Programme]]

- **Helligkeit:** 0–100% (0% = LEDs vollständig aus)
- **LED-Programme:** Für jeden Systemzustand (Idle, CCU verbunden, Update verfügbar, Fehler, Booten) kann ein eigenes LED-Muster konfiguriert werden

## Sicherheit

### Passwort-Anforderungen

- Mindestens 8 Zeichen
- Mindestens ein Großbuchstabe
- Mindestens ein Kleinbuchstabe
- Mindestens eine Ziffer

### Session

- Automatischer Logout nach **10 Minuten** Inaktivität
- Sessions werden im `localStorage` des Browsers gespeichert (Tab-übergreifend synchronisiert)

## Monitoring-Einstellungen

Mehr Details: [[Monitoring]]

- **SNMP:** Community-String, Location, Contact, Port
- **CheckMK:** Port, erlaubte Hosts
- **MQTT:** Broker-Adresse, Port, Authentifizierung, Topic-Präfix, Home Assistant Discovery

## Einstellungen per REST-API

Einstellungen können auch programmatisch gesetzt werden:

```bash
# Einstellungen abrufen
curl http://192.168.1.100/settings.json \
  -H "Authorization: Token YOUR_TOKEN"

# Einstellungen aktualisieren
curl -X POST http://192.168.1.100/settings.json \
  -H "Authorization: Token YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hostname":"mein-hb-rf-eth","useDHCP":false,"localIP":"192.168.1.100","netmask":"255.255.255.0","gateway":"192.168.1.1","dns1":"8.8.8.8","ntpServer":"pool.ntp.org","ledBrightness":80}'
```

Vollständige API-Dokumentation: [[REST-API]]

## Backup & Restore

Die Einstellungen können über die Web-UI gesichert und wiederhergestellt werden:
1. Web-UI → **Einstellungen** → **Backup herunterladen**
2. Wiederherstellung: **Einstellungen** → **Backup hochladen**
