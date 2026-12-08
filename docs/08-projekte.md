# 8. Projekte und Vorplanung

[← Handbuch](README.md)

Mit einem Projekt planst du die Netzwerk-Belegung einer Produktion vorher – im Büro, im Hotel oder offline auf dem Handy. Vor Ort sucht CNI die Switches, du gibst jedem eine Rolle, und CNI spielt alles auf einmal auf.

Voraussetzung vor Ort: Jeder Switch hat seine Grundkonfiguration (Management-IP, SSH, SNMP – siehe [Switches vorbereiten](03-switches-vorbereiten.md)). Alles andere kommt aus dem Projekt.

## Ein Projekt planen

**Projekt** → **Neu** (optional mit Standard-VLANs sACN 10, Dante 20, Mgmt 99). Oben wählst du das Projekt; daneben **Import**, **Export** (als `.cni.json`-Datei), **Kopie**, **Löschen**.

1. **Grunddaten:** Projektname, Management-VLAN, Räume (z. B. FOH-Platz, Bühne, Video-Regie). Das Häkchen „VLANs, die nicht im Projekt sind, am Switch löschen“ räumt fremde VLANs ab – nur setzen, wenn du das wirklich willst.
2. **VLANs:** ID, Name, IGMP an/aus. Über ⚙ QoS-Priorität und Jumbo-Frames (gilt für alle Switches). **Standard-VLANs ergänzen** fügt sACN, Dante und Mgmt hinzu.
3. **Switch-Rollen:** eine Rolle pro Switch-Position, z. B. FOH, Bühne-L, Video.

![Switch-Rollen im Projekt](bilder/projekt-rollen.png)

Pro Rolle:

- **Name** – wird auf Wunsch als Hostname auf den Switch geschrieben.
- **Modell** – bestimmt die Portanzahl (Aruba 2530, Netgear AV-Line M4250 GSM4212P, TP-Link TL-SX3206HPP, HP 1810 …).
- **Raum** – der Switch landet beim Zuweisen in diesem Raum.
- **Geschützte Ports** – z. B. Uplinks und der Port zum CNI-Rechner; dort bleibt das Management-VLAN immer.
- **Matrix** – wie unter [VLANs und Ports](06-vlans-und-ports.md): antippen, Rechtsklick, ziehen, lange drücken. Schraffierte Ports sind **nicht verwaltet** und bleiben am Switch, wie sie sind.
- **Schnelleingabe** – z. B. Ports `1-8` → „untagged in“ → `10 sACN` → **Setzen**.
- **Q an/aus** unter dem VLAN-Namen – diese Rolle ist in dem VLAN der IGMP-Querier.
- **VLAN-Name** antippen – IP-Adresse des Switches in diesem VLAN (nicht verwalten / keine / DHCP / statisch).
- **Portnummer** antippen – Portname, an/aus, geschützt.
- **Vom Switch übernehmen** – liest einen laufenden Switch als Vorlage ein.
- **Standard-Belegung laden** – übernimmt die Belegung aus einer eurer Standard-Configs.
- **Rolle kopieren** – praktisch für gleiche Bühnen-Switches.

4. **Funktionen (alle Switches):** Loop-Schutz, EEE, Dante-QoS, DHCP-Snooping für alle Aruba-Switches im Projekt. „nicht verwalten“ lässt die Einstellung an den Switches in Ruhe.

Oben zeigt CNI, ob das Projekt stimmig ist (z. B. fehlendes Management-VLAN, doppelte Rollennamen, Port gibt es beim Modell nicht).

## Vor Ort: Switches zuweisen

1. CNI-Rechner ins Management-VLAN (siehe [Kapitel 3](03-switches-vorbereiten.md#cni-rechner-ins-management-vlan)), Projekt wählen.
2. **Switches suchen** – zeigt alle Switches mit SNMP im Netz: IP, Name, Typ, Modell, Seriennummer, MAC.
3. Bei jeder IP die passende **Rolle** wählen → **Zuweisen**. Die Zuordnung bleibt gespeichert.
4. **Projekt anwenden → Vorschau**: Unter **Änderungen** stehen pro Switch die genauen Befehle. Stimmt ein Switch schon, steht dort „entspricht bereits dem Projekt“. Prüfen, anwenden, fertig.

![Switches suchen und Rollen zuweisen](bilder/projekt-zuweisen.png)

„neu“ heißt: Der Switch ist noch keiner Rolle zugewiesen.

**Schutz:** CNI erkennt selbst, über welchen Port jeder Switch den CNI-Rechner sieht, und lehnt Änderungen ab, die dort das Management-VLAN entfernen würden – zusätzlich zu den geschützten Ports der Rolle.

**Neuer Job:** Erst unter **System → Allgemein → Switches → Alle entfernen** die Switches der alten Produktion aus CNI nehmen, dann wie oben suchen und zuweisen (siehe [Erste Schritte](04-erste-schritte.md#switches-entfernen-und-neuer-job)).

## Offline planen mit der Android-App

Die App kann Projekte **ohne Verbindung** anlegen – mit VLANs, Rollen und Räumen.

- Als Vorlage dienen eure Standard-Configs: Sie kommen automatisch aufs Handy, sobald die App einmal mit CNI verbunden war (nur VLANs und Portbelegung, keine Passwörter). Oder du lädst eine Config-Datei direkt in der App („Vorlagen auf dem Handy“).
- Vor Ort: mit CNI verbinden, im Reiter **Projekt** bei „Projekte auf diesem Handy“ auf **Hierher übertragen** tippen, dann wie oben suchen, zuweisen und aufspielen.

## Projekte zwischen Rechnern austauschen

**Export** speichert das Projekt als Datei, **Import** lädt es auf einem anderen Rechner oder Pi. So könnt ihr ein Projekt im Büro am Laptop planen und vor Ort auf dem Pi verwenden.

Weiter: [9. Standard-Configs und Zurücksetzen →](09-standard-configs.md)
