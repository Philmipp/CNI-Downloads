# 7. IGMP, PTP und Switch-Funktionen

[← Handbuch](README.md)

## IGMP (Switche → IGMP)

sACN, Dante-Multicast und Video-Streams sind Multicast. Ohne **IGMP-Snooping** schickt ein Switch Multicast an alle Ports im VLAN – das kann langsame Geräte überlasten. Mit Snooping bekommt nur, wer sich angemeldet hat.

![IGMP-Übersicht](bilder/igmp.png)

Pro Switch und VLAN siehst du:

- **IGMP an/aus** – antippen schaltet um (wird vorgemerkt).
- **Querier an/aus** – ob dieser Switch in diesem VLAN der Querier sein soll.
- **Aktiver Querier** – welche IP gerade tatsächlich Querier ist.
- **Multicast-Gruppen** – wer welche Gruppe empfängt. Adressen `239.255.x.y` zeigt CNI als sACN-Universe an (Dante nutzt teils denselben Bereich).

Hat ein Switch viele Netze, stehen die ohne IGMP zusammengefasst in einer Zeile („28 Netze ohne IGMP“). Antippen klappt sie auf – dort schaltest du IGMP für ein weiteres Netz ein.

**Wichtig:**

- **Pro VLAN genau einen Querier** einplanen, meist den zentralen Switch (FOH). Ohne Querier laufen die Anmeldungen nach einigen Minuten aus und der Multicast bricht ab – CNI markiert das mit „kein Querier“ und meldet es oben.
- Je nach Firmware braucht der Querier eine **IP-Adresse in dem VLAN** (VLAN-Einstellungen → IP-Adresse).
- Die IGMP-Daten liest CNI per SSH, also nur alle zwei Minuten. **Jetzt neu einlesen** holt sie sofort.

IGMP stellt CNI bisher nur bei **Aruba**-Switchen ein. Bei Netgear, TP-Link und HP 1810 in der Weboberfläche des Switches.

## PTP beim Netgear

Der Netgear M4250 kann PTP als **End-to-End Transparent Clock** (PTPv2): Er rechnet die Zeit, die ein PTP-Paket im Switch verbringt, in das Paket ein. Ab Werk ist das an.

Beim M4350 nutzt CNI dieselben Befehle. Ob der M4350 sie genauso annimmt, ist an einem echten Gerät noch nicht geprüft.

**Anzeigen:** Auf der Switch-Karte unter **Netz** steht „PTP an“, „PTP an · n Ports aus“ oder „PTP aus“.

**Einstellen:** **Switche → Ports**, den Netgear wählen, Karte **PTP · Transparent Clock**:

![PTP-Karte beim Netgear](bilder/ptp.png)

- **Global an/aus** (oben rechts) gilt für den ganzen Switch.
- **Port antippen** schaltet PTP an diesem Port um.
- Farben: grün = an und in Betrieb, hellgrün = an, aber kein Link, schraffiert = aus.
- Wie immer erst vormerken, dann unter **Änderungen** prüfen und anwenden.

## Switch-Funktionen (Aruba)

**Switche → Ports**, Aruba-Switch wählen, Karte **Switch-Funktionen → Bearbeiten**. „unverändert“ lässt die Einstellung am Switch, wie sie ist.

| Funktion | Was sie macht | Wann sinnvoll |
|---|---|---|
| **Loop-Schutz** | Erkennt Schleifen auf Geräte-Ports; Port abschalten oder nur melden, optional nach X Sekunden wieder einschalten | Immer an Geräte-Ports, an denen jemand ein Kabel falsch stecken könnte |
| **Port-Spiegelung** | Kopiert den Verkehr eines oder mehrerer Ports auf einen Ziel-Port | Fehlersuche mit Wireshark. Der 2530 kann genau eine Spiegelung; mehr als 1 Gbit/s am Ziel geht verloren |
| **EEE aus** | Schaltet Energiesparen (Energy-Efficient Ethernet) an allen Kupfer-Ports ab | Für Dante empfohlen |
| **Dante-QoS** | Bevorzugt Dante-Clock und -Audio nach DSCP | Wenn Dante und anderer Verkehr im selben Netz laufen |
| **DHCP-Snooping** | Lässt DHCP-Antworten nur von vertrauenswürdigen Ports zu | Gegen fremde DHCP-Server (z. B. ein mitgebrachter Router). Vertrauenswürdig sind standardmäßig Uplinks und der CNI-Port |

Für alle Switche eines Projekts auf einmal: **Projekt → Funktionen (alle Switche)**.

Weiter: [8. Projekte und Vorplanung →](08-projekte.md)
