# 5. Netz und Clients

[← Handbuch](README.md)

## Netz → Switche

Eine Karte pro Switch, nach Räumen gruppiert.

![Switch-Übersicht](bilder/netz-switche.png)

| Was du siehst | Bedeutung |
|---|---|
| Punkt vor dem Namen | grün = erreichbar, rot = nicht erreichbar |
| Kennzeichen neben der IP | Switch-Typ, wenn es kein Aruba ist (Netgear, TP-Link, „HP 1810 · nur Web“) |
| Ports 11/28 | 11 von 28 Ports haben Link |
| Clients | Geräte an den Ports (ohne Uplinks) |
| max. % | Auslastung des am stärksten belasteten Ports |
| „PTP an“ (Netgear) | Zustand der PTP-Transparent-Clock, siehe [Kapitel 7](07-igmp-ptp-funktionen.md#ptp-beim-netgear) |
| Kurve | Durchsatz des ganzen Switches, Eingang und Ausgang; oben rechts zwischen **Bit/s** und **Byte/s** umschalten |
| Kacheln | ein Feld pro Port |

**Port-Kacheln:**

- Dunkle Nummer = Link, helle Nummer = kein Link.
- Punkt unten rechts = Auslastung: grün unter 30 %, orange unter 70 %, rot ab 70 %.
- Rahmen = Uplink (Verbindung zu einem anderen Switch).
- Rot schraffiert = Port ist abgeschaltet.
- **Antippen** öffnet die Port-Details (siehe [VLANs und Ports](06-vlans-und-ports.md#port-details)).

Meldet ein Switch Probleme, steht das direkt in seiner Karte (z. B. „1 Port(s) mit Fehlern“, „SSH: …“).

## Netz → Karte

Alle Switches mit ihren Verbindungen, die CNI per LLDP erkennt.

![Karte mit Verbindungen](bilder/netz-karte.png)

- **Auslastung | Geschwindigkeit** (oben rechts): Die Ports zeigen entweder die Auslastung (Farbe) oder die ausgehandelte Geschwindigkeit (10M, 100M, 1G, 2,5G, 10G …). Praktisch, um Kabel zu finden, die nur mit 100 Mbit laufen.
- **Linien:** Stärke = Geschwindigkeit, Farbe = Auslastung, gestrichelt = getrennt, doppelt = Trunk (mehrere Kabel gebündelt). Die Zahlen an den Linien sind die Ports auf beiden Seiten, z. B. `25⇄9`.
- **Finden:** Gerät, IP, MAC, Switch oder Raum eintippen – CNI zeigt, an welchem Switch und Port es hängt.
- **Räume bearbeiten:** Räume anlegen (z. B. FOH-Platz, Bühne links) und Switches zuordnen. Die Räume gelten auch für die Übersicht.
- **Nachbar** (gestrichelter Rahmen): Switches, die CNI nicht verwaltet, aber per LLDP gefunden hat. CNI liest sie nur mit – so siehst du auch Geräte dahinter.

## Clients

Alle Geräte im Netz: CNI führt die MAC-Tabellen aller Switches zusammen.

![Clientliste](bilder/clients.png)

- **Suche:** Name, IP, MAC, Hersteller, Port oder Raum.
- **Nur direkt angeschlossene:** blendet Einträge auf Uplinks aus – so steht jedes Gerät nur einmal da, an seinem echten Port.
- **Sortieren** nach Port, IP, Name oder VLAN.
- Der **Hersteller** kommt aus der MAC-Adresse.

**Woher kommen die IP-Adressen?** Aus den ARP-Tabellen der Switches, aus dem DHCP-Server des Pi und aus dem Mithören von ARP am Port des CNI-Rechners. Damit IPs aus den Show-VLANs erscheinen, muss der Port zum CNI-Rechner in diesen VLANs **tagged** sein (eine eigene IP im VLAN braucht der Rechner nicht). Am Windows-Laptop klappt das nur, wenn der Laptop selbst in diesen VLANs hängt.

Hängt ein Gerät hinter einem Switch, den CNI nicht verwaltet, steht dort der Nachbar-Switch mit seinem Port bzw. „→ hinter …“.

Weiter: [6. VLANs und Ports →](06-vlans-und-ports.md)
