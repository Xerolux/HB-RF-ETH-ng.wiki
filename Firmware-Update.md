# Firmware-Update

Die HB-RF-ETH-ng Firmware kann auf mehreren Wegen aktualisiert werden. Alle Methoden sind über die Web-UI (**Firmware**-Seite) oder die REST-API zugänglich.

## Aktuelle Version prüfen

Die aktuell installierte Version steht auf dem **Dashboard**. Gibt es eine neuere Version, erscheint ein Update-Banner mit direktem Link sowie ein Mini-Punkt an der Navigation.

Alternativ per API:
```bash
curl http://192.168.1.100/sysinfo.json -H "Authorization: Token $TOKEN" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('Aktuell:', d['sysInfo']['currentVersion'], '| Neueste:', d['sysInfo']['latestVersion'])"
```

## Methode 1: Datei-Upload

1. Aktuelle `firmware_*.bin` aus den [GitHub Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) herunterladen
2. Web-UI öffnen → **Firmware**
3. Datei auswählen und hochladen (**Raw-Binary**, kein ZIP/Archiv)
4. Fortschrittsanzeige abwarten
5. Platine startet nach erfolgreichem Update automatisch neu (mit Countdown-Overlay)

## Methode 2: URL-Download

1. Web-UI öffnen → **Firmware**
2. Direkte URL zur `.bin`-Datei eingeben (z. B. von GitHub Releases)
3. Download und Installation abwarten – der Live-Fortschritt wird angezeigt
4. Platine startet automatisch neu

> Der Download toleriert GitHub-302-Redirects und hat einen internen 3-fach-Retry bei transientem Heap-OOM (typisch für den WROOM-32 ohne PSRAM).

## Methode 3: Online Release-Archiv

Die **Release-Liste wird aus dem Flash serviert** (`/api/firmware_archive`, eingebettete `archive.json`) – sofort und offline-fähig, GitHub ist nur noch Fallback.

1. Web-UI öffnen → **Firmware**
2. Archiv durchsuchen, gewünschte Version auswählen
3. direkter Download + Installation

### Stable- und Beta-Kanal

Unter *Einstellungen* lässt sich der **Beta-Kanal** aktivieren, um Vorab-Releases (z. B. `2.2.4-Beta.1`) zu sehen und zu installieren. Geräte, die den Beta-Kanal abonniert haben, bekommen Beta-Releases als „neueste Version" angeboten. Im Stable-Modus (Default) werden nur stabile Releases angezeigt.

## Methode 4: curl (Kommandozeile)

```bash
# Token holen (Benutzername + Passwort)
TOKEN=$(curl -s -X POST http://192.168.1.100/login.json \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"DEIN_PASSWORT"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

# Firmware als Raw-Binary hochladen (KEIN multipart/form-data!)
curl -X POST http://192.168.1.100/ota_update \
  -H "Authorization: Token $TOKEN" \
  --data-binary @firmware_2.2.4-Beta.1.bin

# Alternativ: Online-OTA per URL
curl -X POST http://192.168.1.100/api/ota_url \
  -H "Authorization: Token $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://github.com/Xerolux/HB-RF-ETH-ng/releases/download/v2.2.4-Beta.1/firmware_2.2.4-Beta.1.bin"}'
```

> ⚠️ Der Upload-Endpoint erwartet den **Roh-Binary-Inhalt** im Body – nicht `multipart/form-data` mit einem `file`-Feld.

## OTA-Status-Maschine

Während eines Updates veröffentlicht die Firmware einen Live-Status:

| Zustand | Bedeutung |
|---------|-----------|
| `idle` | kein OTA aktiv |
| `checking` | Update-Prüfung läuft |
| `starting` | OTA wird vorbereitet |
| `downloading` | Download läuft (mit Fortschritt 0–100 %) |
| `flashing` | Firmware wird geschrieben |
| `success` | erfolgreich abgeschlossen |
| `failed` | fehlgeschlagen (vorherige Partition bleibt aktiv) |

Abfragen per API: `GET /api/ota_status`. Per MQTT zusätzlich auf den Topics `status/ota_state` und `status/ota_progress`.

## Supporter-Key

Unter *Einstellungen > Allgemein* lässt sich ein **Supporter-Key** (`XXXX-XXXX-XXXX-XXXX`) eintragen. Er ist **rein kosmetisch** – kein Feature wird dadurch gesperrt oder freigeschaltet. Er zeigt ein aktives Badge im Dashboard und erlaubt das On-Demand-Abrufen der Release-Notes. Der Key wird offline validiert (intentional schwache Prüfung gegen Tippfehler). Über eine Sperrliste (CRL, SHA-256-Fingerabdrücke via PSA Crypto) können widerrufene Keys erkannt werden.

## Automatische Update-Prüfung

Die Firmware prüft automatisch (alle 24 h) gegen das Manifest, ob eine neue Version verfügbar ist. Bei verfügbarem Update:
- **Banner** in der Web-UI erscheint
- **LED-Programm** „Update verfügbar" wird aktiviert (sofern konfiguriert – siehe [[LED-Programme]])

## Heap-Management während OTA

Auf dem WROOM-32 (kein PSRAM) ist der Heap knapp. Vor einem OTA-Download werden daher heap-intensive Subsysteme pausiert (MQTT, CheckMK, Prometheus, Syslog, Benachrichtigungen, CRL-Refresh, Update-Check) und bei Fehlschlag wieder gestartet – so wird ein Retry nicht durch den zusätzlich freigewordenen Heap bevorteilt.

## Sicherheitshinweise

- Firmware wird **vor der Installation validiert** – fehlerhafte Dateien werden abgelehnt
- Online-Downloads erfolgen mit CA-Bundle-Verifikation
- Bei fehlgeschlagenem Update wird die OTA-Operation korrekt abgebrochen
- ESP32 kann bei Bedarf automatisch auf die vorherige Version zurückrollen
- **Platine nicht vom Strom trennen** während des Updates

## Manuelles Flash per Serial (Notfall)

Falls OTA nicht mehr funktioniert, siehe [[Notfall-Recovery]] und [[Installation & Flash]].
