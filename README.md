<p align="center"><img src="images/fork/logo.svg" alt="JK-BMS RS485 add-on" width="420"></p>

# JK-BMS RS485 Add-on für Home Assistant (Fork Xander2980)

Language / Sprache: [English](README.en.md) | [Deutsch](README.md)

[![Add-on-Repository hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FXander2980%2Fjkbms-rs485-addon)

[![Release](https://img.shields.io/github/v/release/Xander2980/jkbms-rs485-addon?logo=github)](https://github.com/Xander2980/jkbms-rs485-addon/releases)
![Home Assistant ≥ 2025.10.1](https://img.shields.io/badge/Home_Assistant_%E2%89%A5-2025.10.1-41BDF5?logo=homeassistant&logoColor=white)
[![License PolyForm NC](https://img.shields.io/badge/license-PolyForm_NC-blue)](LICENSE)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-1e90ff)](https://deepwiki.com/Xander2980/jkbms-rs485-addon)

Home-Assistant-Add-on, das **JK-BMS** Batteriemanagementsysteme (JK-PB, Protokoll „JK02_32S“) über **RS485**
(USB-Adapter oder RS485-auf-Ethernet/WLAN-Gateway) oder **CAN-Bus** ausliest und alle Werte per
**MQTT Discovery** an Home Assistant übergibt.

Dies ist ein Fork des [SmartPhoton JK-BMS Add-ons](https://github.com/jean-luc1203/jkbms-rs485-addon) von
Jean-Luc Martinelli. Er behält die bewährte Node-RED-Engine und ergänzt:

- **Decoder-Korrekturen**, Byte für Byte gegen [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms) geprüft
- **Mehr Werte**, die das BMS schon sendet, die aber nicht dekodiert wurden
- **Englischer Code** und Entitätsnamen auf **Deutsch, Englisch oder Französisch**
- Die **JK-BMS-Karte** für Home Assistant anstelle der Premium-Dashboards (siehe unten)
- Die Korrekturen aus Issue #166 sind eingebaut (sie fehlten im Original 4.1.14)

Keine Premium-Lizenz, kein Lizenzserver, keine Telemetrie nötig.

Inoffizielles Projekt, nicht von JK-BMS oder SmartPhoton.

<img width="96%" alt="Drei JK-BMS mit der JK-BMS-Karte" src="images/fork/card-dashboard.png" />

### 💚 Support mich: ein Kaffee für die Zellen ☕🔋

**Deine Zellen sind ausbalanciert, mein Kaffeestand noch nicht.** Wenn dir der Fork hilft, lade mich auf. 💚

[![Unterstütze mich auf Ko-fi](https://img.shields.io/badge/Ko--fi-Unterst%C3%BCtze_mich-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/xander29)

---

## Voraussetzungen

- Home Assistant ab 2025.10.1 mit Add-on-Unterstützung (aarch64 oder amd64)
- MQTT-Broker (z. B. das Mosquitto-Add-on)
- JK-BMS, angeschlossen über RS485, CAN oder ein TCP/IP-Gateway

## Installation

Direkt in Home Assistant öffnen:

[![Repository in Home Assistant hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FXander2980%2Fjkbms-rs485-addon)

Oder von Hand:

1. Home Assistant → **Einstellungen → Add-ons → Add-on-Store → ⋮ → Repositories**
2. `https://github.com/Xander2980/jkbms-rs485-addon` hinzufügen
3. **JK-BMS wired management (fork Xander2980)** installieren
4. Optionen ausfüllen (siehe unten) und das Add-on starten

> Umstieg vom Original-Add-on: Stoppe es vorher. Beide verwenden `/config/smartphoton_jkbms` und dieselben
> MQTT-Discovery-IDs, daher werden Entitäten, Verlauf und Dashboards unverändert übernommen.
> Vor dem Wechsel ein Backup anlegen.

Docker ohne Home Assistant OS: siehe [standalone/README.md](standalone/README.md).

## Optionen

| Option | Beschreibung | Beispiel |
|---|---|---|
| `jkbms_path` | Serieller USB-Port (Einstellungen → System → Hardware → Alle Hardware, `ttyUSB…`) | `/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0` |
| `jkbms_count` | Anzahl BMS (1–15) | `3` |
| `use_gateway` | RS485-TCP-Gateway statt USB verwenden | `true` |
| `gateway_ip_port` | Adresse und Port des Gateways | `192.168.1.100:5000` |
| `bms_broadcasting` | `true`: ein JK-BMS ist RS485-Master, das Add-on hört nur zu. `false`: das Add-on fragt jedes BMS ab (Einstellungen änderbar) | `true` |
| `non_broadcasting_data_interval_s` | Abfrageintervall ohne Broadcasting (1–30 s) | `3` |
| `CAN_bus_usage` | BMS über CAN-Bus lesen | `false` |
| `mqttadresse_port`, `mqttuser`, `mqttpass` | MQTT-Broker | `core-mosquitto:1883` |
| `dashboard_language` | Sprache der Entitätsnamen und des eingebauten Dashboards: `de`, `en`, `fr` | `de` |
| `create_dashboard` | Home-Assistant-Dashboard **JK-BMS** mit der JK-BMS-Karte anlegen | `false` |
| `communication_debug` | Ausführliche Kommunikations-Logs | `false` |
| `Send_bip` | Anonymer Nutzungs-Ping (nur Systemtyp) an den Server smartphoton.ch des Originals beim Start und täglich 15:00. Im Fork standardmäßig aus | `false` |

USB-Adapter: FTDI, CH340 und CP2102 funktionieren; Adapter, die als `ttyACM0` erscheinen, sind nicht zu empfehlen.
Getestete Gateways: [images/Modbus-Gateway](images/Modbus-Gateway).

### Betriebsarten

- **Broadcast** (`bms_broadcasting: true`): Ein JK-BMS ist RS485-Master (Adresse 0000) und fragt die anderen ab;
  das Add-on hört zu. Nur lesen, Einstellungen in der JK-App ändern.
- **Aktive Abfrage** (`bms_broadcasting: false`): Das Add-on ist RS485-Master und fragt jedes BMS ab.
  Einstellungen können aus Home Assistant geschrieben werden, soweit das BMS es unterstützt.
- **CAN-Bus** (`CAN_bus_usage: true`): zweite RJ45-Buchse kompatibler JK-BMS.

---

## JK-BMS-Karte

Die Dashboards kommen von der Lovelace-Karte
**[bms-battery-cells-card-jkbms](https://github.com/Xander2980/bms-battery-cells-card-jkbms)**
(Fork der BMS Battery Cells Card von jayjojayson). Eine Konfiguration je BMS:

```yaml
type: custom:bms-battery-cells-card-jkbms
jk_prefix: bms_master        # bms_master, bms_1, bms_2, ...
title: Master BMS
show_detailed_view: true
show_status: true
balance_led: true
```

Mit `jk_prefix` findet die Karte alle Zellen, Zellwiderstände und Sensoren des Add-ons selbst:
Spannung, Leistung mit Vorzeichen, Strom, SOC/SOH, Alarme, Ladephase, alle fünf Temperaturfühler,
Balancer-Status (Lade-/Entlade-Balancer), Balancer-Strom, Ladegerät angesteckt, Vorladung,
Heizung, Batterietyp und ein Banner, solange ein Freigabe-Timer einer Schutzabschaltung läuft.

**Karte installieren:**

[![Karte in HACS öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Xander2980&repository=bms-battery-cells-card-jkbms&category=plugin)

Oder von Hand: HACS → ⋮ → Benutzerdefinierte Repositories → `https://github.com/Xander2980/bms-battery-cells-card-jkbms`,
Typ *Dashboard* → installieren → Browser neu laden.

**Fertiges Dashboard:** Option `create_dashboard: true` setzen. Zwei Minuten nach dem Start legt das Add-on das
Dashboard **JK-BMS** in der Seitenleiste an, mit einer Karte je BMS am Bus. Das Add-on verwaltet dieses Dashboard
und überschreibt es bei jedem Start. Zum Bearbeiten ein eigenes Dashboard anlegen.

---

## Was das Add-on veröffentlicht

Je BMS (`BMS_master`, `BMS_1`, …) etwa 150 Entitäten, zum Beispiel:

- **Live:** Zellspannungen und -widerstände, Batteriespannung, Strom, Leistung (mit und ohne Vorzeichen), SOC, SOH,
  Rest-/Nennkapazität, Zyklen, MOSFET- und 5 Temperaturfühler, Balancing und Balancer-Status, Balancer-Strom,
  Lade-/Entlade-MOSFET, Vorladung, Heizung und Heizstrom, Ladegerät angesteckt, Ladephase (Bulk/Absorption/Float),
  Freigabe-Timer, Notfall- und Smart-Sleep-Countdown, PCL-Modul, Batterietyp, Anzahl Log-Einträge, potenzialfreie Kontakte
- **Einstellungen:** alle Schutzgrenzen und Verzögerungen, RCV/RFV, Balancing, Heizungs-Start-/Stopptemperatur,
  Vorladezeit, Smart Sleep, Display, Float-Modus und weitere Schalter aus Register 0x1114
- **Geräteinfo:** Modell, Firmware, Seriennummer, Laufzeit, Einschaltzähler
- **Alarme:** aktive Alarme je BMS und ein Gesamtalarm über alle BMS

Entitäts-IDs folgen dem Muster `sensor.bms_<id>_bms_<key>`, z. B. `sensor.bms_1_bms_cell_7_volt`.
Zeitdauern sind `duration`-Sensoren in Sekunden. Die Anzeigenamen richten sich nach `dashboard_language`.

Eingebautes Node-RED-Dashboard (Live, Geräteinfo, Einstellungen): `http://<home-assistant>:1891/dashboard`.
Anmeldung: Benutzer `pi`, Passwort aus der Option `editor_password`. Ist die Option leer, wird einmal je Installation
ein Passwort erzeugt und beim Start im Add-on-Log ausgegeben.

---

## Korrekturen gegenüber dem Original 4.1.14

| Problem | Auswirkung | Behoben |
|---|---|---|
| Balancer-Byte durch 100 geteilt | „Balancing“ wurde nie aktiv | ✅ plus Balancer-Statustext |
| Byte 200 hieß `Switch_Balance` | es ist das Vorlade-Flag | ✅ `Precharging`, alte Entität entfernt |
| Bits von Register 0x1114 um eins verschoben | Smart Sleep / PCL / zeitgesteuerte Datenspeicherung zeigten das falsche Bit | ✅ |
| Schreiben von Smart Sleep / PCL / Datenspeicherung | löschte alle anderen Schalter von 0x1114 (Heizung, Display, Float-Modus, RS485/CAN-Port) | ✅ Lesen-Ändern-Schreiben |
| Batterietyp aus falschem Byte gelesen | nie veröffentlicht | ✅ |
| Korrekturen aus Issue #166 fehlten | Phantom-BMS durch defekte Frames möglich | ✅ eingebaut |

Details: [CHANGELOG.md](CHANGELOG.md). Tests: `node --test tests/*.cjs` (CI: *Fork tests*).

---

## Fehlerhilfe

| Problem | Lösung |
|---|---|
| Keine Werte | `jkbms_path` bzw. `gateway_ip_port`, `jkbms_count` und die Betriebsart (`bms_broadcasting`) prüfen, dann `communication_debug` einschalten und das Log lesen |
| USB-Adapter erscheint als `ttyACM0` | Adapter mit FTDI, CH340 oder CP2102 verwenden |
| Konflikt mit dem Original-Add-on | Original stoppen, beide nutzen dieselben MQTT-IDs |
| Dashboard-Passwort unbekannt | Ist `editor_password` leer, steht das Passwort beim Start im Add-on-Log |
| Dashboard **JK-BMS** fehlt | `create_dashboard: true` setzen, Karte installieren und zwei Minuten warten |

## Sicherheit

Das Add-on dient zur Überwachung und Automatisierung. Es darf **nicht** die einzige Schutzebene einer
Batterieanlage sein: Ein Ausfall von Home Assistant, MQTT oder der RS485-Verbindung darf nie zu einem
unsicheren Zustand führen. Siehe [SAFETY.md](SAFETY.md).

## Dokumentation

- [DOCS.md](DOCS.md): Add-on-Dokumentation (Kabel, Alarme, MQTT)
- [Documentation/](Documentation): Notizen zu den RS485- und CAN-Protokollen, Diagnose-Dashboard, Kabelbau
- [FAQ.md](FAQ.md)

## Quellen und Lizenz

- Original-Add-on: **SmartPhoton JK-BMS** von Jean-Luc Martinelli (JLM), <https://github.com/jean-luc1203/jkbms-rs485-addon>
- Protokoll-Referenz: [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
- Karte: Fork von [jayjojayson/bms-battery-cells-card](https://github.com/jayjojayson/bms-battery-cells-card)

Das Community-Add-on steht unter der **PolyForm Noncommercial License 1.0.0** (siehe [LICENSE](LICENSE)):
frei für private, nicht-kommerzielle Nutzung. Dieser Fork enthält keine Premium-Komponenten.

## Unterstützen

[![Unterstütze mich auf Ko-fi](https://img.shields.io/badge/Ko--fi-Unterst%C3%BCtze_mich-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/xander29)

## Tests

    node --test tests/*.cjs
