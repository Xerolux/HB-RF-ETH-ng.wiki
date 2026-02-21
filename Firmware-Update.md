# Firmware-Update

Die HB-RF-ETH-ng Firmware kann auf zwei Wegen aktualisiert werden: per Datei-Upload oder per URL-Download. Beide Methoden sind über die Web-UI zugänglich.

## Aktuelle Version prüfen

Die aktuell installierte Version ist in der Web-UI unter **Dashboard** sichtbar. Gibt es eine neuere Version, erscheint ein Update-Banner mit direktem Link.

Alternativ per API:
```bash
curl http://192.168.1.100/sysinfo.json \
  -H "Authorization: Token YOUR_TOKEN" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('Aktuell:', d['sysInfo']['currentVersion'], '| Neueste:', d['sysInfo']['latestVersion'])"
```

## Methode 1: Datei-Upload

1. Aktuelle `firmware.bin` aus den [GitHub Releases](https://github.com/Xerolux/HB-RF-ETH-ng/releases) herunterladen
2. Web-UI öffnen → **Firmware Update**
3. Datei auswählen und hochladen
4. Fortschrittsanzeige (%) abwarten
5. Platine startet nach erfolgreichem Update automatisch neu

## Methode 2: URL-Download

1. Web-UI öffnen → **Firmware Update**
2. Direkte URL zur `.bin`-Datei eingeben (z.B. von GitHub Releases)
3. Oder: **Quick-Button „Neueste GitHub-Version"** verwenden – die URL wird automatisch eingetragen
4. Download und Installation abwarten
5. Platine startet automatisch neu

## Methode 3: curl (Kommandozeile)

```bash
# Token holen
TOKEN=$(curl -s -X POST http://192.168.1.100/login.json \
  -H "Content-Type: application/json" \
  -d '{"password":"DEIN_PASSWORT"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['token'])")

# Firmware hochladen
curl -X POST http://192.168.1.100/ota_update \
  -H "Authorization: Token $TOKEN" \
  -F "file=@firmware.bin"
```

## Automatische Update-Prüfung

Die Firmware prüft automatisch auf neue Versionen. Bei verfügbarem Update:
- **Banner** in der Web-UI erscheint
- **LED-Muster** „Update verfügbar" wird aktiviert (rote LED blinkt langsam, wenn konfiguriert)

## Sicherheitshinweise

- Firmware wird **vor der Installation validiert** – fehlerhafte Dateien werden abgelehnt
- Bei fehlgeschlagenem Update wird die OTA-Operation korrekt abgebrochen
- ESP32 kann bei Bedarf automatisch auf die vorherige Version zurückrollen
- Platine **nicht vom Strom trennen** während des Updates

## Manuelle Flash per Serial (Notfall)

Falls OTA nicht mehr funktioniert:

```bash
esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 921600 \
  write_flash 0x10000 firmware.bin
```

Weitere Details: [[Installation & Flash]]

## Werksreset nach Update

Falls nach einem Update Probleme auftreten → [[Werksreset]]
