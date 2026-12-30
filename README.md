<div align="center">

# IDM Heatpump Client

**Was macht deine iDM-Wärmepumpe gerade?**

Live-Werte lesen, Heizzyklen vergleichen und Störungen eingrenzen. Direkt am Rechner über das lokale Netzwerk.

[![Stable release](https://img.shields.io/github/v/release/Xerolux/idm-heatpump-client?label=Stable&color=168578)](https://github.com/Xerolux/idm-heatpump-client/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xerolux/idm-heatpump-client/total?color=168578)](https://github.com/Xerolux/idm-heatpump-client/releases)
[![Wiki](https://img.shields.io/badge/Wiki-DE%20%2F%20EN-286790)](https://github.com/Xerolux/idm-heatpump-client/wiki)

[**Download**](https://xerolux.github.io/idm-heatpump-client/#downloads) · [Handbuch](docs/USER-GUIDE.md) · [Wiki](https://github.com/Xerolux/idm-heatpump-client/wiki) · [Fehler melden](https://github.com/Xerolux/idm-heatpump-client/issues/new) · [English](#english)

![Dashboard im Simulator mit Temperaturen, Leistung und Hydraulikschema](docs/dashboard-demo.png)

*Die Abbildung zeigt simulierte Messwerte.*

</div>

## Neu in 0.6.0

Warum kühlt ein Heizkreis gerade nicht, obwohl „Manuell kühlen“ gewählt ist? Die Übersicht zeigt für jeden verfügbaren Heizkreis das gewählte Programm neben dem tatsächlichen Betrieb und den Vorlauftemperaturen.

Mit der optionalen Web-PIN liefert Navigator 2.0 weitere Sollwerte, Quellen- und Solartemperaturen sowie Pumpenausgänge. Der Client wertet Smart Grid und EVU-Sperre getrennt aus und blendet den COP im Stillstand aus. [Details und Einrichtung](docs/USER-GUIDE.md#was-ist-neu-in-060)

## In drei Schritten zum ersten Messwert

1. **Installieren.** Wähle auf der [Downloadseite](https://xerolux.github.io/idm-heatpump-client/#downloads) das Windows-Setup (x64) oder unter Linux das AppImage bzw. DEB (x64).
2. **Ausprobieren.** Öffne im Verbindungsmanager **Demo (Simulator) → Verbinden**. Dafür brauchst du keine Wärmepumpe.
3. **Eigene Anlage verbinden.** Aktiviere Modbus TCP am Navigator. Lege ein Profil mit der lokalen IP-Adresse an. Port **502** und Slave-ID **1** sind die Vorgaben. Für die Messwerte brauchst du weder Home Assistant noch ein iDM-Cloud-Konto.

> [!NOTE]
> Die bisherigen macOS-Pakete bis einschließlich 0.5.1-rc.1 wurden wegen fehlender Apple-Signierung und Notarisierung zurückgezogen. [Status der Mac-Version](https://github.com/Xerolux/idm-heatpump-client/issues/1)

## Was du mit dem Client prüfen kannst

| Frage | Ansicht |
| --- | --- |
| Wann läuft der Verdichter? | Im **Dashboard** siehst du Betriebszustand, Temperaturen, Leistung und COP neben dem Hydraulikschema. |
| Wie verändert sich der Vorlauf beim Warmwasserladen? | Lege in **Diagramme** mehrere Messreihen über denselben Zeitraum und vergleiche einzelne Zeitpunkte. |
| Was steckt hinter einer Störung? | Suche den **Störcode** und prüfe die zugehörigen Messwerte im **Registerbrowser**. |
| Was ist vor dem Verbindungsaufbau passiert? | Die **Historie** liest gespeicherte Diagramme und Statistiken am Navigator 10. Die **SD-Karte** liefert detailliertere Rohdaten für die Offline-Analyse. |

Der Umfang hängt von Regler und Anlage ab. Der Client unterstützt Navigator 2.0, Pro und 10. Bei Navigator 10 liest die Historie die vom Regler verdichteten Daten über die lokale Webschnittstelle. Die separate SD-Auswertung liest die Tagesdateien im Format `.mal`. Beide Zugriffe sind schreibgeschützt.

<details>
<summary><strong>Verbindungsmanager und Lizenzstufen</strong></summary>

![Verbindungsmanager mit Beispielprofilen](docs/connection-manager.png)

**Free** enthält die Live-Übersicht für eine Anlage und eine einmalige Diagramm-Demo. **Standard** ergänzt Diagramme und CSV-Export, **Pro** PDF und Druck ohne Wasserzeichen. **Ultra** ermöglicht zusätzliche Anlagenprofile. Der Client verbindet sich jeweils mit der ausgewählten Anlage. [Mehr zur Freischaltung](docs/USER-GUIDE.md#demo-starten)

</details>

## Hilfe und Feedback

Bei einem [Fehlerbericht](https://github.com/Xerolux/idm-heatpump-client/issues/new) helfen Client-Version, Betriebssystem, Navigator-Modell, Regler-Firmware und die Schritte zum Nachstellen. Bitte schwärze PINs, Seriennummern, Adressen und Zugangsdaten in Screenshots und Protokollen.

Dieses Repository enthält die Downloads, die Dokumentation und den signierten Update-Feed. [Änderungen je Version](https://github.com/Xerolux/idm-heatpump-client/releases) · [Home-Assistant-Integration](https://github.com/Xerolux/idm-heatpump-hass) · [Python-API](https://github.com/Xerolux/idm-heatpump-api)

## English

**Monitor your iDM Navigator heat pump from a Windows or Linux desktop.** [Download the client](https://xerolux.github.io/idm-heatpump-client/en/#downloads) and select **Demo (Simulator)** to explore it without hardware. For live readings, enable Modbus TCP on the controller and create a profile with its local IP address. The defaults are port **502** and unit ID **1**.

Version 0.6.0 adds heating circuit programs and actual operating states, optional Navigator 2.0 web readings, independent utility lock status and improved power meter selection. [Setup and details](docs/USER-GUIDE.md#what-changed-in-060)

Compare compressor cycles and temperatures, look up fault codes and inspect register values. Navigator 10 also supports read-only controller history and offline SD card analysis. Available readings depend on the controller and system. See the [English guide](docs/USER-GUIDE.md#english) for licensing, exports, backups and updates.

Earlier macOS packages through 0.5.1-rc.1 have been withdrawn pending Apple signing and notarization. [Track macOS availability](https://github.com/Xerolux/idm-heatpump-client/issues/1).

---

**Deine Wärmepumpe läuft mit Strom, ich mit Kaffee.** Wenn dir der Client hilft, freue ich mich über einen [Stern auf GitHub](https://github.com/Xerolux/idm-heatpump-client/stargazers) oder einen [Kaffee](https://github.com/sponsors/Xerolux).

Independent community project by [Xerolux](https://github.com/Xerolux). No affiliation with iDM Energiesysteme GmbH. All trademarks belong to their respective owners.
