# 12. Begriffe

[← Handbuch](README.md)

| Begriff | Kurz erklärt |
|---|---|
| **VLAN** | Ein virtuelles Netz auf denselben Kabeln und Switchen. Geräte in verschiedenen VLANs sehen sich nicht, z. B. sACN (10), Dante (20), Management (99). |
| **untagged (U)** | Der Port gehört „normal“ zu diesem VLAN. Das Gerät daran merkt nichts vom VLAN. Pro Port genau ein untagged-VLAN. |
| **tagged (T)** | Der Port transportiert dieses VLAN mit Kennzeichnung. Für Verbindungen zwischen Switchen (Uplinks) oder zu Geräten, die mehrere VLANs verstehen (z. B. der Pi). |
| **PVID** | Das VLAN, in das ein Switch ungekennzeichnete Pakete an einem Port steckt – normalerweise das untagged-VLAN. Beim Aruba automatisch, beim HP 1810 einzeln einzustellen. |
| **Management-VLAN** | Das VLAN, über das CNI die Switche erreicht. Darf auf dem Weg zum CNI-Rechner nie fehlen. |
| **Uplink** | Verbindung zu einem anderen Switch. CNI erkennt Uplinks über LLDP, Trunks oder viele MAC-Adressen an einem Port. In der Übersicht mit Rahmen. |
| **Trunk / Bündel / LAG** | Mehrere Kabel zwischen zwei Switchen, gebündelt zu einer Verbindung (beim Aruba „Trk1“, bei Netgear „lag 1“). Auf der Karte als Doppellinie. Einrichten: Kapitel 6, „Bündel (LAG)“. |
| **Gesperrter Port** | Port, an dem CNI gar nichts ändert – weder von Hand noch per Projekt. In der Rolle gesperrt: die geplante Belegung ist vor versehentlichem Ändern geschützt. |
| **Geschützter Port** | Port, auf dem CNI das Management-VLAN nicht entfernen und den Port nicht abschalten lässt – der Port zum CNI-Rechner und eingetragene Uplinks. |
| **LLDP** | Switche und Geräte sagen ihren Nachbarn, wer sie sind. Daraus baut CNI die Karte. |
| **SNMP / Community** | Protokoll, über das CNI die Switche liest. Die Community ist eine Art Lese-Passwort (oft „public“). |
| **SSH** | Verschlüsselte Kommandozeile, über die CNI die Switche einrichtet. |
| **running-config** | Die laufende Konfiguration eines Switches. **startup-config** ist die gespeicherte, die nach einem Neustart gilt – deshalb „Dauerhaft speichern (write memory)“. |
| **Multicast** | Ein Sender, viele Empfänger (sACN, Dante-Multicast, Video). |
| **IGMP-Snooping** | Der Switch merkt sich, wer welchen Multicast empfangen will, und schickt ihn nur dorthin. |
| **IGMP-Querier** | Fragt regelmäßig nach, wer noch Multicast empfangen will. Pro VLAN genau einer, sonst laufen die Anmeldungen aus. |
| **sACN-Universe** | Lichtsignal-Universe als Multicast; die Adresse 239.255.x.y entspricht Universe x·256+y. |
| **PTP** | Precision Time Protocol – Taktsynchronisation für Audio und Video (AES67, ST 2110, Dante). |
| **Transparent Clock** | Ein Switch, der die Laufzeit von PTP-Paketen durch sich selbst einrechnet (Netgear M4250, Kapitel 7). |
| **EEE** | Energy-Efficient Ethernet – Energiesparen auf Kupferports. Kann bei Dante Probleme machen, deshalb dort aus. |
| **QoS / DSCP** | Bevorzugung bestimmter Pakete (z. B. Dante-Clock) gegenüber anderem Verkehr. |
| **DHCP-Snooping** | Der Switch lässt DHCP-Antworten nur von erlaubten Ports zu – schützt vor fremden DHCP-Servern. |
| **Loop-Schutz** | Erkennt, wenn ein Kabel eine Schleife baut, und schaltet den Port ab bzw. meldet es. |
| **Rolle** | Im Projekt: eine geplante Switch-Position (FOH, Bühne-L …) mit ihrer Port-Belegung. Vor Ort bekommt jeder echte Switch eine Rolle. |
| **Standard-Config** | Eure Lager-Konfiguration eines Switches, auf die CNI nach der Produktion zurücksetzen kann. |
| **Nachbar** | Ein Switch, den CNI nicht verwaltet, aber per LLDP sieht und nur lesend anzeigt. |

[← Handbuch](README.md)
