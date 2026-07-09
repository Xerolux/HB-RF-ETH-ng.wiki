# CCU-Anbindung

Die HB-RF-ETH-ng Platine stellt das Funkmodul per **UDP Raw-UART** (Port 2001) im Netzwerk bereit. Die Anbindung erfolgt über das Paket `hb-rf-eth` in den jeweiligen CCU-Systemen.

## Kompatible Systeme

| System | Unterstützt ab Version |
|--------|----------------------|
| [debmatic](https://github.com/alexreinert/debmatic) | 3.51.6-46 |
| [piVCCU3](https://github.com/alexreinert/piVCCU) | 3.51.6-41 |
| [OpenCCU](https://openccu.de/) | alle aktuellen Versionen |

## Einrichtung

### 1. CCU-IP in HB-RF-ETH-ng eintragen

1. Web-UI öffnen: `http://hb-rf-eth-ng-XXXXxx.local`
2. Mit **Benutzername + Passwort** anmelden
3. **Einstellungen** → **CCU IP-Adresse** eintragen
4. Speichern und Neustart bestätigen

### 2. HB-RF-ETH-Paket auf der CCU installieren

#### debmatic / piVCCU3

```bash
apt-get install hb-rf-eth
```

Anschließend in der CCU-Konfiguration die IP-Adresse der HB-RF-ETH-ng Platine eintragen.

#### OpenCCU

OpenCCU erkennt kompatible Netzwerkmodule automatisch per mDNS. Alternativ kann die IP-Adresse manuell konfiguriert werden.

## Technische Details

### Raw-UART Protokoll

Die Platine horcht auf **UDP-Port 2001** und leitet alle UART-Frames des Funkmoduls transparent weiter.

| Parameter | Wert |
|-----------|------|
| Protokoll | UDP |
| Port | 2001 |
| Keep-Alive | 10 Sekunden |
| Queue | 64 Pakete (non-blocking) |

### Verbindungsstatus

Der aktuelle Verbindungsstatus wird in der Web-UI unter **Dashboard** angezeigt:
- `rawUartRemoteAddress`: IP:Port der verbundenen CCU
- Leer = keine aktive Verbindung

## Bekannte Einschränkungen

### Kein automatischer Reconnect nach Neustart

Nach einem Neustart der HB-RF-ETH-ng Platine (z.B. bei Stromausfall) stellt die CCU **nicht automatisch** eine neue Verbindung her.

**Workaround:**
- CCU-Software neu starten (debmatic-Service, piVCCU3, etc.)
- Oder: Watchdog-Script einrichten, das den CCU-Service bei Verbindungsverlust neustartet

**Empfehlung:** USV für Platine und CCU-System verwenden, um Stromausfälle zu vermeiden.

### Nur ein Funkmodul pro CCU

Es kann immer nur ein Funkmodul pro CCU-Instanz angebunden sein – unabhängig davon, ob die Verbindung per GPIO, USB (HB-RF-USB) oder Netzwerk (HB-RF-ETH) erfolgt.

### Stromversorgung RPI-RF-MOD

Die Stromversorgung über das RPI-RF-MOD darf nur erfolgen, wenn **keine** andere Stromversorgung (USB oder PoE) angeschlossen ist.

## Firewall-Hinweise

Folgende Ports müssen zwischen CCU und HB-RF-ETH-ng Platine erreichbar sein:

| Richtung | Port | Protokoll |
|----------|------|-----------|
| CCU → Platine | 2001 | UDP |
| Platine → CCU | ephemeral | UDP |
| Beide → 80 | 80 | TCP (Web-UI) |
| NTP (optional) | 123 | UDP |

## Diagnose

Status der Raw-UART-Verbindung per API prüfen:

```bash
curl http://192.168.1.100/sysinfo.json \
  -H "Authorization: Token YOUR_TOKEN" | python3 -m json.tool
```

Relevant: `rawUartRemoteAddress` – zeigt die IP:Port der aktuell verbundenen CCU.
