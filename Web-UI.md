# Web-UI

Die HB-RF-ETH-ng Firmware bietet eine moderne, vollständig responsive Web-Oberfläche, die auf Vue.js 3 basiert.

## Zugang

| Zugangsweg | URL |
|-----------|-----|
| mDNS | `http://hb-rf-eth-ng-XXXXXX.local` |
| IP-Adresse | `http://192.168.x.x` |
| Standard-Passwort | `admin` (sofort ändern!) |

## Sprachen

Die Web-UI ist in 10 Sprachen verfügbar:
🇩🇪 Deutsch · 🇬🇧 Englisch · 🇪🇸 Spanisch · 🇫🇷 Französisch · 🇮🇹 Italienisch · 🇳🇱 Niederländisch · 🇳🇴 Norwegisch · 🇵🇱 Polnisch · 🇨🇿 Tschechisch · 🇸🇪 Schwedisch

## Design-Features

- **Responsive Design** – optimiert für Desktop, Tablet und Smartphone
- **Dark/Light-Mode** – umschaltbar über Toggle in der Navigation
- **Glassmorphic Design** – modernes, transparentes UI mit Gradient-Elementen
- **Dashboard** – 3-Spalten-Grid auf Desktop, kompakte Ansicht auf Mobile

## Seiten-Übersicht

### Dashboard (Startseite)
- Systeminformationen: Firmware-Version, Hardware-Revision
- Netzwerkstatus: Ethernet-Verbindung, Geschwindigkeit, Duplex-Modus
- Funkmodul: Typ, Seriennummer, Firmware-Version, BidCos/HmIP MAC, SGTIN
- Performance: CPU-Auslastung, Speichernutzung (mit Farbindikator)
- Hardware: Temperatur, Versorgungsspannung (mit Farbindikator)
- Verbundene CCU: IP:Port der aktuellen Raw-UART-Verbindung
- Update-Banner bei verfügbarer neuer Version

### Einstellungen
- Netzwerk (IPv4 + IPv6)
- CCU-IP-Adresse
- Zeitquelle (NTP, DCF77, GPS)
- LED-Helligkeit und LED-Programme

### Monitoring
- SNMP-Konfiguration
- CheckMK-Konfiguration
- MQTT-Konfiguration mit Home Assistant Discovery

### Firmware Update
- Datei-Upload (`.bin`)
- URL-Download mit Quick-Button für neueste Version
- Factory Reset

### Systemlog
- Live-Ansicht der Systemlogs
- 3-Sekunden-Polling (automatische Aktualisierung)
- Manuelle Aktualisierung
- Download des kompletten Logs
- Ein/Aus-Schalter für Polling

### Passwort ändern
- Altes Passwort bestätigen
- Neues Passwort mit Stärke-Anzeige

### Über
- Versionsinformationen
- Vollständiger Changelog (Markdown-gerendert, in Modal)
- Links zu GitHub, Sponsor-Optionen (PayPal, Buy Me a Coffee)

## Farbindikatoren

### Versorgungsspannung
| Bereich | Farbe | Bedeutung |
|---------|-------|-----------|
| 4.75V – 5.25V | Grün | Normal |
| 4.5V – 4.75V oder 5.25V – 5.5V | Gelb | Warnung |
| < 4.5V oder > 5.75V | Rot | Kritisch |

### Temperatur
| Bereich | Farbe | Bedeutung |
|---------|-------|-----------|
| < 65°C | Grün | Normal |
| 65°C – 75°C | Gelb | Warnung |
| > 75°C | Rot | Kritisch – Kühlung verbessern |

### CPU / RAM
| Bereich | Farbe |
|---------|-------|
| < 50% | Grün |
| 50% – 80% | Gelb |
| > 80% | Rot |

## Session-Management

- **Auto-Logout** nach 10 Minuten Inaktivität
- Session-Token im `localStorage` gespeichert (Tab-übergreifend synchronisiert)
- Neustart-Bestätigungsdialoge bei kritischen Aktionen

## Technologie-Stack

| Komponente | Version |
|-----------|---------|
| Vue.js | 3.5.x |
| Vue Router | 5 |
| Pinia | 3 |
| Bootstrap Vue Next | 0.43.x |
| Vue i18n | 11 |
| Vite | 6.x |
| Axios | – |
