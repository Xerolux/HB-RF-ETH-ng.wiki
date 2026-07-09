# Web-UI

Die Web-UI ist die zentrale Bedienoberfläche der HB-RF-ETH-ng Firmware. Sie läuft direkt auf dem ESP32 und ist über `http://hb-rf-eth-ng-XXXXxx.local` (bzw. die IP-Adresse) im Browser erreichbar.

## Zugriff

1. Gerät per Ethernet mit dem Netzwerk verbinden
2. Im Browser `http://hb-rf-eth-ng-XXXXxx.local` öffnen (mDNS) – alternativ die IP aus dem DHCP-Lease
3. Login mit **Benutzername** (Standard `admin`) und **Passwort** (Standard `admin`)
4. Beim ersten Start wird ein Passwortwechsel erzwungen

> 🔐 Der Token wird in der `sessionStorage` des Browsers gespeichert (nicht im dauerhaften `localStorage`). Nach 5 Minuten Inaktivität erfolgt ein automatischer Logout.

## Design

Die Web-UI bietet **zwei vollständig unabhängige Designs**, die geräteweit umgeschaltet werden können.

### Glass-UI (Standard)
- Oranger Akzent (`#f26a3d`) im HB-RF-ETH-Markenfarbton
- Glassmorphe Karten mit weichen Radien, modernes Dashboard-Feeling
- Runde Navigations-Pill oben

### NewDesign (experimentell)
- Smaragdgrüne Industrie-Palette (`#2F8B57`), token-basiert
- Flache 4-px-Kartenradien, aktive Navigationspunkte als grüne Balken
- Fixe 360-px-Seitenleiste (Desktop) + Top-Bar; kollabiert auf Mobile zu einem Slide-Over-Panel
- Korrekter Dark-Mode mit gedämpften Anthrazit-Tönen (Sidebar `#24272B`, Header `#25282C`)

**Umschaltung:** *Einstellungen > Experimental > Neues Design (experimentell)*. Die Wahl wird geräteweit in NVS gespeichert und gilt browserübergreifend – auch nach Reboots.

### Light/Dark-Theme
Manuelle Umschaltung über das Sonne/Mond-Icon in der Top-Bar. Persistent gespeichert, token-basiert (dieselben Regeln funktionieren in beiden Themes).

### Marken-Logo
Ein dreiblättriges Symbol mit festem Gradient (`#D96A5A → #EAA08E`) als Inline-SVG. Es ist in Sidebar, Top-Bar, Mobile-Panel und auf der Login-Seite zu sehen und in beiden Designs identisch.

## PWA (Progressive Web App)

Die Web-UI ist als PWA installierbar:
- **Android (Chrome/Edge/Brave):** „App installieren"
- **iOS Safari:** „Zum Home-Bildschirm"
- Öffnet in einem eigenständigen Fenster ohne Browser-Chrome, mit der Markenfarbe als Status-Leiste

> Hinweis: Die PWA ermöglicht Installation und Standalone-Anzeige, aber **keine** Offline-Nutzung – es gibt keinen Service-Worker / keinen Offline-Cache. Asset-Referenzen werden nach Firmware-Updates per Cache-Busting automatisch aktualisiert.

## Mehrsprachigkeit

10 Sprachen werden unterstützt, automatisch anhand der Browser-Sprache erkannt:

| Code | Sprache | Code | Sprache |
|------|---------|------|---------|
| de | Deutsch | es | Español |
| en | English | pl | Polski |
| fr | Français | cs | Čeština |
| nl | Nederlands | no | Norsk |
| it | Italiano | sv | Svenska |

Die Wahl wird in `localStorage` gespeichert und kann jederzeit über den Sprachwähler in der Top-Bar geändert werden.

## Seiten-Übersicht

> Alle folgenden Screenshots zeigen das experimentelle **NewDesign** (Smaragdgrüne Industrie-Palette).

### Login (`/login`)
Vollbild-Seite ohne Shell – Anmeldung mit **Benutzername + Passwort**, Link „Passwort vergessen?" für den Token-Reset-Flow. Dreiblättriges Marken-Logo mit festem Warm-Gradient.

![Login](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/12_Login.png)

### Dashboard (`/`)
Startseite mit Systemübersicht: Status-Chips (Ethernet online/offline, LAN), Stats-Grid mit Metrik-Karten (Uptime, CPU, Speicher, Spannung, Temperatur), Funkmodul-Infos (Typ, Seriennummer, Firmware, MACs, SGTIN), Supporter-Badge und Reset-Reason.

![Dashboard](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/01_Dashboard.png)

### Monitoring (`/monitoring`)
Konfiguration der fünf Monitoring-Systeme (SNMP, CheckMK, MQTT, **Prometheus**, **Syslog**) und der Event-Benachrichtigungen (Webhook/Telegram/E-Mail). Fünf dynamische Status-Chips im Hero zeigen den Live-Zustand. Pro-Ziel-Verbindungstests verfügbar.

![Monitoring](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/02_Monitoring.png)

### Einstellungen (`/settings`)
Sechs Tabs:
- **Allgemein** – Hostname, Sicherheit (Benutzername, Supporter-Key), LED-Programme
- **Netzwerk** – IPv4/IPv6, DHCP/statisch, CCU-IP, DNS
- **Zeit** – Zeitquelle (NTP/DCF77/GPS), NTP-Server, DCF-Offset, GPS-Baudrate
- **Backup** – Konfiguration exportieren/importieren
- **Lizenz** – Lizenz- und Urheberrechtshinweise (siehe unten)
- **Experimental** – experimentelle Funktionen (siehe unten)

![Einstellungen – Allgemein](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/03_Settings_Allgemein.png)

<details>
<summary>Weitere Settings-Tabs (Netzwerk, Zeit, Backup, Lizenz, Experimental)</summary>

![Einstellungen – Netzwerk](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/04_Settings_Netzwerk.png)

![Einstellungen – Zeit](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/05_Settings_Zeit.png)

![Einstellungen – Backup](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/06_Settings_Backup.png)

![Einstellungen – Lizenz](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/07_Settings_Lizenz.png)

![Einstellungen – Experimental](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/08_Settings_Experimental.png)

</details>

#### Lizenz-Tab

Zeigt die rechtlichen Informationen zur Firmware:
- **Firmware-Lizenz:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) – sowohl für die Firmware als auch die Hardware
- **Modernisierte Fork** von Xerolux (2025), basierend auf der originalen HB-RF-ETH Firmware von Alexander Reinert (2022), aktualisiert auf ESP-IDF 6.0 und moderne WebUI-Technologien (Vue 3, Vite, Pinia)
- **Copyright-Hinweise:** `Copyright (c) 2025, Xerolux` (Fork) und `Copyright (c) 2022, Alexander Reinert` (Original)
- **Software Dritter:** Die Firmware enthält freie Software Dritter (ESP-IDF, mbedTLS, cJSON, Bootstrap, Vue etc.), die unter verschiedenen Lizenzbedingungen weitergegeben wird – „wie es ist", ohne Garantie
- Links zum Original-Autor, GitHub-Repository und Dokumentation

> ⚠️ **Wichtig zur Lizenz:** CC BY-NC-SA 4.0 erlaubt keine **kommerzielle** Nutzung. Bei Weitergabe müssen Urheber genannt (BY), keine kommerziellen Nutzungen zugelassen (NC) und dieselbe Lizenz verwendet werden (SA).

#### Experimental-Tab

Hier befinden sich Funktionen, die noch getestet werden. Eine Warnung weist darauf hin: *„Diese Funktionen sind zum Testen gedacht. Es gibt keine Garantie auf Funktion oder Darstellung."*

| Funktion | Beschreibung |
|----------|--------------|
| **Testdesign (NewDesign)** | Aktiviert das experimentelle smaragdgrüne Industrie-Layout. Die Auswahl wird geräteweit in NVS gespeichert und bleibt nach einem Neustart sowie browserübergreifend erhalten. Siehe [Design](#design). |
| **Neustart-Sync (Flash-Pause)** | Nach einem Neustart (durch Firmware-Update oder Einstellungsänderung) wird die Ethernet-Verbindung für ca. **35 Sekunden** getrennt, bevor das Gerät neu startet. So erkennt der CCU-Watchdog (30 s Timeout) den Verbindungsabbruch und startet die CCU sauber neu – dadurch werden veraltete Verbindungen vermieden. |

> Beim Neustart-Sync zeigt das Countdown-Overlay zwei Phasen an (Sync-Phase + Restart-Phase). Ohne Neustart-Sync läuft nur eine einzige 30-s-Restart-Phase. Die Einstellung ist nur relevant, wenn die CCU nach einem Platinen-Neustart hängen bleibt.

### Firmware (`/firmware`)
Update-Verwaltung: Datei-Upload, Online-URL, **Release-Archiv-Browser** (aus dem Flash, offline-fähig), Beta-Kanal-Umschaltung, Supporter-Key. Zeigt OTA-Status-Maschine mit Live-Fortschritt. Update-Banner oben + Mini-Punkt in der Navigation bei verfügbarer neuer Version.

![Firmware](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/09_Firmware.png)

### Systemlog (`/systemlog`)
**Live-Log über WebSocket** (`/api/log/stream`, bis zu 4 parallele Tabs) – ersetzt das frühere Polling. Persistierter Ring-Buffer aktivierbar/deaktivierbar, Log-Download, und ein **Teilen**-Button (lädt einen redigierten Diagnose-Report zu einem Paste-Service hoch).

![Systemlog](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/10_Systemlog.png)

### Passwort ändern (`/change-password`)
Passwortwechsel mit Bestätigung des aktuellen Passworts. Wird beim ersten Login erzwungen.

### Über (`/about`)
Projekt- und Fork-Informationen, Versionsnummer (live aus `/sysinfo.json`).

![Über](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/11_Ueber.png)

![Über](https://raw.githubusercontent.com/Xerolux/HB-RF-ETH-ng/main/screenshots/newdesign/11_Ueber.png)

## Interaktive Elemente

- **Status-Chips/Pills** – online/offline, LAN, Supporter-Status, Ethernet-Speed
- **Countdown-Overlay** – beim Neustart: Vollbild-Countdown, optional Flash-Pause-Sync (2 Phasen) und automatischer Reload
- **Toast-Benachrichtigungen** – Erfolg/Warnung/Fehler mit Auto-Ausblenden
- **Update-Banner** – dismissible, sobald eine neue Version verfügbar ist
- **Hero-Bereiche** – jede Seite hat einen Hero mit Status-Chips

## Technologie-Stack

| Komponente | Version |
|------------|---------|
| Vue.js | 3.5 |
| Vue Router | 5 |
| Pinia | 3 |
| Vue I18n | 11 |
| Bootstrap | 5.3 |
| Bootstrap Vue Next | 0.45 |
| Axios | 1.x |
| Vuelidate | 2 |
| Vite (Build) | 8 |

Die UI wird als **Single-Bundle** gebaut (kein Code-Splitting), da das ESP32-HTTP-Backend nur eine feste Menge an Asset-Dateien ausliefert. Asset-Namen erhalten einen Cache-Busting-Query-Parameter, damit nach Firmware-Updates immer die aktuellen Dateien geladen werden.
