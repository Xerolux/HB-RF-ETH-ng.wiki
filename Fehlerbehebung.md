# Fehlerbehebung

Diese Seite hilft bei der Diagnose und Lösung häufiger Probleme mit der HB-RF-ETH-ng Firmware.

## Erste Schritte

1. **LED-Muster prüfen** → [[LED-Programme]]
2. **Platine per Ping erreichbar?** → `ping 192.168.x.x`
3. **Serielle Konsole** → USB anschließen, 115200 Baud (→ [[Notfall-Recovery]])
4. **Firmware-Version** → ggf. auf neueste Version aktualisieren

---

## Netzwerkprobleme

### Gerät nicht erreichbar

**Symptome:** Kein Ping, Web-UI nicht ladbar, mDNS nicht auflösbar

**Lösungen:**
1. Ethernet-Kabel prüfen und ggf. ersetzen
2. Switch-Port prüfen (anderen Port testen)
3. DHCP-Leases im Router prüfen → `HB-RF-ETH-ng-XXXXxx`
4. mDNS-Test: `http://hb-rf-eth-ng-XXXXxx.local`
5. Bei statischer IP: IP-Konflikt prüfen
6. Firewall temporär deaktivieren

**Diagnose:**
```bash
ping 192.168.1.100
arp -a | grep <MAC-Adresse>
```

### mDNS funktioniert nicht

**Lösungen:**
- **Windows:** Bonjour Print Services installieren
- **Linux:** `sudo apt install avahi-daemon`
- **macOS:** eingebaut, funktioniert normalerweise ohne Konfiguration
- mDNS funktioniert nur im gleichen Subnetz
- Einige Router blockieren Multicast-Traffic → direkte IP verwenden

---

## Funkmodul-Probleme

### Funkmodul wird nicht erkannt

**Symptome:** Web-UI zeigt Typ „-", Seriennummer „n/a"

**Lösungen:**
1. Platine vom Strom trennen
2. Funkmodul neu aufstecken (fester Kontakt prüfen)
3. Gebogene Pins prüfen
4. Vollständigen Neustart durchführen (10 Sekunden stromlos)
5. Serielle Konsole prüfen: `Radio module detected`-Meldung

### CCU kann keine Verbindung herstellen

**Symptome:** CCU meldet Verbindungsfehler, keine Verbindung auf Port 2001

**Lösungen:**
1. CCU-IP in HB-RF-ETH-ng Einstellungen prüfen
2. UDP-Port 2001 zwischen CCU und Platine nicht blockiert?
3. CCU und Platine im gleichen Netzwerk?
4. Sysinfo prüfen: `rawUartRemoteAddress` leer = keine aktive Verbindung
5. CCU-Software neu starten (erzwingt Reconnect)

Mehr zur CCU-Anbindung: [[CCU-Anbindung]]

---

## Web-UI Probleme

### Wenn das Passwort vergessen ist

> ✅ **Seit 2.2.3 ist kein Werksreset oder Reflash mehr nötig!**

Auf der Login-Seite auf **„Passwort vergessen?"** tippen und dem Token-Flow folgen:
1. Reset starten → ein Token und ein 90-Sekunden-Fenster werden ausgegeben
2. Den **Board-Taster (GPIO34)** innerhalb des Fensters drücken
3. Status abfragen → sobald `confirmed: true`, das neue Passwort setzen

Alternativ per API:
```bash
# 1. Fenster öffnen
curl -X POST http://192.168.1.100/api/password-reset/start
# → { "token":"...", "expiresIn":90, "button":"HM button (GPIO34)" }

# 2. Board-Taste drücken, dann Status prüfen
curl -X POST http://192.168.1.100/api/password-reset/status \
  -H "Content-Type: application/json" -d '{"token":"..."}'

# 3. Neues Passwort setzen (erfordert bestätigte Taste)
curl -X POST http://192.168.1.100/api/password-reset/complete \
  -H "Content-Type: application/json" \
  -d '{"token":"...","newPassword":"NeuesPasswort1"}'
```

### Anmeldung fehlgeschlagen

**Lösungen:**
1. Anmeldung benötigt **Benutzername + Passwort** (Standard-Benutzername `admin`, Standard-Passwort `admin`)
2. Browser-Cache leeren (Strg+Shift+Entf)
3. Browser-`sessionStorage` leeren: DevTools (F12) → Application → Session Storage → `hb-rf-eth-ng-pw` löschen
4. Anderen Browser testen (Chrome, Firefox, Edge)
5. Inkognito/Privatmodus testen
6. Login wiederholt falsch → Rate-Limit greift (HTTP 429 nach 5 Versuchen / 60 s) – kurz warten
7. Wenn alles nichts hilft: „Passwort vergessen?" (siehe oben) statt sofort Werksreset

### Web-UI lädt nicht / leere Seite

**Lösungen:**
1. `http://<IP>/` direkt aufrufen (nicht HTTPS – die WebUI ist HTTP-only)
2. Browser-Cache leeren
3. Browser-Konsole auf Fehler prüfen (F12 → Console)
4. Platine neu starten
5. Firmware erneut flashen → [[Notfall-Recovery]]

### Einstellungen werden nicht gespeichert

**Lösungen:**
1. Browser-Konsole (F12) auf Validierungsfehler prüfen
2. Eingaben auf Gültigkeit prüfen (IP-Format, Längen, Baudrate)
3. Sitzung abgelaufen → neu anmelden
4. NVS-Speicher voll → Werksreset durchführen

---

## Firmware-Update Probleme

### Upload schlägt fehl

**Lösungen:**
1. `.bin`-Datei ist korrekt (nicht ZIP o. ä.)?
2. Der Upload-Endpoint erwartet **Raw-Binary** (nicht `multipart/form-data`):
   ```bash
   curl -X POST http://192.168.1.100/ota_update \
     -H "Authorization: Token $TOKEN" \
     --data-binary @firmware.bin
   ```
3. Alternativ Online-URL (`POST /api/ota_url`) verwenden
4. Bei anhaltendem Fehler: Serielle Flash-Methode → [[Notfall-Recovery]]

### Platine bootet nicht nach Update

**Lösungen:**
1. 5 Minuten warten – ESP32 kann automatisch auf die Vorversion zurückrollen
2. OTA-Status abfragen: `GET /api/ota_status`
3. Serielle Konsole anschließen und Boot-Fehler prüfen
4. Manuelle Neuinstallation: [[Notfall-Recovery]]

---

## Zeitprobleme

### NTP synchronisiert nicht

1. NTP-Server erreichbar? (DNS + UDP-Port 123 outbound)
2. Alternativen: `time.google.com`, `time.cloudflare.com`
3. Internetverbindung der Platine prüfen
4. Status prüfen: `/sysinfo.json` → `ntpSynced` bzw. MQTT `status/ntp_synced`

### DCF77 kein Empfang

1. Modul korrekt an J5 angeschlossen (Pin 1=VCC, Pin 2=Signal, Pin 3=GND)?
2. Antenne weit weg von Störquellen (Schaltnetzteile)
3. DCF77 funktioniert nur in Mitteleuropa
4. DCF-Offset anpassen (Bereich: -60000 bis +60000 µs)

---

## Performance-Probleme

### Hohe CPU-Auslastung (> 50 %)

1. Hohes Funkmodul-Aufkommen → CCU auf übermäßiges Polling prüfen
2. SNMP deaktivieren, wenn nicht benötigt
3. **System-Log-Capture** aktiv? – bis 2.2.3 konnte aktiver Log-Capture (Ring-Buffer) bei chattigen Subsystemen ~50 % CPU verursachen (doppelte Formatierung jeder Log-Zeile). **Ab 2.2.4-Beta.1 behoben.** Bei älteren Versionen hilft ein Update.
4. Auf neueste Firmware aktualisieren

### Hohe Speicherauslastung (> 50 %)

1. Platine neu starten (Speicherfragmentierung)
2. Auf neueste Firmware aktualisieren
3. Issue auf GitHub melden, wenn das Problem anhält

---

## Bekannte Fehlermeldungen

| Fehlermeldung | Bedeutung | Lösung |
|---------------|-----------|--------|
| `NVS: No free pages` | NVS-Speicher voll | Werksreset |
| `Radio module not detected` | Verbindungsproblem | Modul neu aufstecken |
| `ETH_START_BIT not found` | Ethernet PHY-Problem | Hardware prüfen |
| `OTA: Firmware too large` | OTA-Partition voll | Firmware-Größe prüfen |
| `Brownout Reset` | Unterspannung | Netzteil prüfen |
| `Watchdog` Reset | Software-Hänger | Auf neueste Firmware aktualisieren |
| `Panic` Reset | Kritischer Softwarefehler | Issue auf GitHub melden |
| HTTP 429 | Login-Rate-Limit | Kurz warten (5 Versuche / 60 s) |

---

## Diagnosedaten sammeln

Für Bug-Reports folgende Infos beilegen:

```bash
# Systeminfo
curl http://192.168.1.100/sysinfo.json -H "Authorization: Token $TOKEN" | python3 -m json.tool

# Einstellungen
curl http://192.168.1.100/settings.json -H "Authorization: Token $TOKEN" | python3 -m json.tool
```

Plus:
- **Systemlog** – in der WebUI gibt es einen **Teilen**-Button, der einen redigierten Diagnose-Report automatisch zu einem Paste-Service hochlädt (einfachster Weg)
- Serielle Konsole: kompletter Boot-Log
- Browser-Konsole: Screenshots der Fehlermeldungen (F12)
- Firmware-Version

## Hilfe erhalten

- [GitHub Issues](https://github.com/Xerolux/HB-RF-ETH-ng/issues) – Bugs melden
- [HomeMatic Forum](https://homematic-forum.de) – Community-Hilfe
- [[FAQ]] – Häufige Fragen
