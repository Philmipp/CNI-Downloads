# 1. Überblick

[← Handbuch](README.md)

## Was CNI kann

- **Überwachen:** Status, Uptime und Auslastung jedes Ports, Durchsatz-Verlauf, Fehlerzähler, Verbindungen zwischen den Switches (Karte), Geschwindigkeit der Links (100M, 1G, 10G …).
- **Finden:** Welches Gerät steckt an welchem Switch und Port, in welchem VLAN, mit welcher IP und welchem Namen.
- **Einrichten:** VLANs anlegen, Ports untagged/tagged zuweisen, Portnamen, Ports an/aus – auf allen Switches in einer Oberfläche, mit Befehlsvorschau.
- **Multicast und Timing:** IGMP-Snooping und Querier (Aruba), PTP-Transparent-Clock (Netgear).
- **Switch-Funktionen (Aruba):** Loop-Schutz, Port-Spiegelung für Wireshark, EEE aus, Dante-QoS, DHCP-Snooping.
- **Vorplanen:** Projekt mit VLANs und Switch-Rollen im Büro oder offline auf dem Handy planen – auch, welches Gerät an welchen Port kommt –, vor Ort Switches zuweisen und alles auf einmal aufspielen.
- **Portbelegung ausdrucken:** aus dem Projekt ein PDF mit einem Blatt pro Switch – welcher Port in welchem Netz ist und was dort angeschlossen wird. Dazu eine Geräteliste von A bis Z: „Du hast das DM7? Dann an den Port, an dem DM7 steht.“ Zum Aufhängen am Rack ([Kapitel 8](08-projekte.md#portbelegung-als-pdf)).
- **Zurücksetzen:** Switches nach der Produktion auf eure Standard-Config bringen – IPs und Hostname bleiben erhalten.
- **Melden:** Switch weg, Uplink getrennt, Port-Fehler, kein IGMP-Querier – oben in der Leiste und auf Wunsch als Push aufs Handy.
- **Show-Monitor:** alle Switches, Meldungen und Durchsatz auf einen Blick im Vollbild – für einen Bildschirm an FOH während der Show.
- **Ports sperren:** einzelne Ports vor versehentlichen Änderungen schützen, am Switch und im Projekt.
- **Farben für Netze:** Jedes VLAN hat überall dieselbe Farbe – in Matrix, Clientliste, Karte, Planung und Portbelegung. Auf Wunsch eure eigenen ([Kapitel 8](08-projekte.md#farben-der-netze)).
- **Etiketten:** aus dem Projekt ein PDF für A4-Etikettenbogen oder eine Liste für den Etikettendrucker – Gerät, Switch, Port und Netz.
- **CNI sichern:** Projekte, Standard-Configs, Einstellungen und Switch-Liste in einer Datei – für den Ersatz-Pi (ohne Passwörter).
- **Raspberry Pi einstellen:** Adresse des Netzwerk-Ports, eigenes WLAN, Uhrzeit und Neustart in der Oberfläche statt auf der Kommandozeile ([Kapitel 10](10-dhcp-und-meldungen.md#einstellungen-des-raspberry-pi)).

## Wo CNI läuft

| | Wofür | Besonderheiten |
|---|---|---|
| **Windows-Programm** | Am FOH- oder Netzwerk-Laptop | Eigenes Fenster, Updates mit einem Klick, Demo-Modus |
| **Raspberry Pi** | Dauerhaft im Rack / Netzwerkkoffer | Läuft rund um die Uhr, eigenes WLAN fürs Handy, kann DHCP-Server sein, Bedienung im Browser |
| **Android-App** | Fernbedienung, Offline-Planung, Push-Meldungen | CNI selbst läuft auf Pi oder Laptop; die App verbindet sich damit |

Alle drei haben dieselbe Oberfläche und dieselbe Versionsnummer.

## Welche Switches

CNI erkennt den Switch-Typ automatisch. Je nach Typ kann es unterschiedlich viel:

| Switch | Anzeigen | VLANs, Ports, Namen | Weiteres |
|---|---|---|---|
| **Aruba 2530** (8G, 24G, 48G …) | ja | ja, per SSH | IGMP, IP/QoS/Jumbo pro VLAN, Switch-Funktionen, Standard-Config |
| **Netgear AV-Line M4250** (GSM4212P …) | ja | ja, per SSH | PTP (Transparent Clock) |
| **TP-Link TL-SX3206HPP** (JetStream/Omada) | ja | ja, per SSH | – |
| **HP 1810G-24 / 1810-8G** | ja | **Schrittliste** für die Weboberfläche | – (der 1810 hat keine Kommandozeile) |
| **Jeder andere Switch mit SNMP** (Gerätetyp „Universal“) | ja (Ports, Traffic, Fehler, Clients, VLANs, LLDP-Karte, Meldungen) | **per SNMP**, wenn der Schreibtest klappt – sonst Schrittliste | – (IGMP, QoS, PTP … sind nicht standardisiert) |

Andere Switches, die CNI per LLDP als Nachbarn findet, zeigt es als „Nachbar“ mit an (nur lesend).

## Wie CNI mit den Switches spricht

- **SNMP (lesend):** Alle paar Sekunden Ports, VLANs, MAC-Tabellen, LLDP-Nachbarn; jede Sekunde die Bytezähler für die Auslastung.
- **SSH (schreibend):** Nur wenn du Änderungen anwendest – plus alle zwei Minuten ein Blick in die laufende Config (IGMP, Switch-Funktionen, PTP).
- **TFTP:** Nur beim Zurücksetzen auf eine Standard-Config.

Der Rechner mit CNI muss die Switches also im Management-VLAN erreichen können (siehe [Switches vorbereiten](03-switches-vorbereiten.md)).

## Aufbau der Oberfläche

| Reiter | Unterseiten | Was du dort machst |
|---|---|---|
| **Netz** | Übersicht · Karte · **Monitor** | Status aller Switches, Verbindungen, Auslastung, Geschwindigkeit, Netz je Port, Räume; Show-Monitor im Vollbild |
| **Switche** | Ports · IGMP | Alles, was du an den laufenden Switches einstellst: Port-/VLAN-Matrix, VLAN-Einstellungen, Switch-Funktionen, PTP, Multicast, Config sichern, Switch neu starten |
| **Clients** | – | Alle Geräte im Netz mit Switch, Port, VLAN, IP, Hersteller |
| **Projekt** | – | Vorplanung, Switches suchen und Rollen zuweisen, Portbelegung als PDF, Etiketten |
| **Änderungen** | – | Erscheint, sobald etwas vorgemerkt ist: Befehle prüfen und anwenden |
| **System** | Allgemein · Switches · DHCP · Standard · Backups · Pi | Darstellung, Updates, Meldungen · Zugangsdaten und Switch-Liste · DHCP-Server · Standard-Configs · Backups · Adresse, WLAN und Uhr des Raspberry Pi (nur dort) |

Am Handy sitzen diese Bereiche als Leiste mit Zeichen unten, am großen Bildschirm als Reiter oben (umstellbar unter **System → Allgemein → Navigation**).

Oben rechts siehst du immer, wie viele Switches erreichbar sind, und eine Sprechblase mit der Zahl der aktiven Meldungen. Unten erscheint eine Leiste, sobald Änderungen vorgemerkt sind.

Hell/Dunkel stellst du unter **System → Allgemein → Anzeige** ein („System“ folgt Windows bzw. Android).

Weiter: [2. Installation und Updates →](02-installation.md)
