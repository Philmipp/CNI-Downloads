# 8. Projekte und Vorplanung

[← Handbuch](README.md)

Mit einem Projekt planst du die Netzwerk-Belegung einer Produktion vorher – im Büro, im Hotel oder offline auf dem Handy. Vor Ort sucht CNI die Switches, du gibst jedem eine Rolle, und CNI spielt alles auf einmal auf.

Voraussetzung vor Ort: Jeder Switch hat seine Grundkonfiguration (Management-IP, SSH, SNMP – siehe [Switches vorbereiten](03-switches-vorbereiten.md)). Alles andere kommt aus dem Projekt.

## Bestehende Installation übernehmen (Ist-Zustand)

Kommst du in eine Installation, die schon läuft, musst du nichts nachbauen: CNI macht aus der laufenden Konfiguration der Switches ein Projekt.

- **Ganzes Netz:** **Projekt → Neu** → **Ist-Zustand übernehmen**. Jeder verbundene Switch wird zu einer Rolle – mit Modell, VLANs, Port-Belegung, Portnamen, Querier, IP-Adressen in den VLANs, geschützten Ports und Raum. Die VLANs aller Switches kommen ins Projekt.
- **Einzelne Switches in ein bestehendes Projekt:** bei den Switch-Rollen **+ Aus Switches übernehmen**, Switches anhaken, **Übernehmen**. Eine Rolle mit gleichem Namen wird ersetzt (steht dabei). Fehlende VLANs kommen dazu, vorhandene bleiben, wie sie im Projekt heißen.
- **Eine Rolle neu einlesen:** unten in der Rolle Switch wählen → **Vom Switch übernehmen**.

![Rollen aus laufenden Switches übernehmen](bilder/projekt-aus-switches.png)

Die Rollen heißen wie die Switches in CNI und sind ihnen damit **schon zugewiesen**. Am Switch ändert sich beim Übernehmen nichts. Danach zeigt **Projekt anwenden → Vorschau**, dass die Switches dem Projekt entsprechen – „Nichts anzuwenden“.

CNI sagt dir nach dem Übernehmen, wo das Anwenden trotzdem etwas ändern würde: Projekt-VLANs gelten für **alle** Switches. Heißt ein VLAN auf zwei Switches unterschiedlich oder fehlt es auf einem, würde CNI es beim Anwenden umbenennen bzw. dort (ohne Ports) anlegen. Passt das nicht, das VLAN im Projekt umbenennen.

Ab da arbeitest du wie mit jedem Projekt: Ports in den Rollen ändern, anwenden, exportieren und beim nächsten Mal wiederverwenden.

## Ein Projekt planen

**Projekt** → **Neu** (optional mit Standard-VLANs sACN 10, Dante 20, Mgmt 99). Oben wählst du das Projekt; daneben **Import**, **Export** (als `.cni.json`-Datei), **Kopie**, **Löschen**.

1. **Grunddaten:** Projektname, Management-VLAN, Räume (z. B. FOH-Platz, Bühne, Video-Regie). Das Häkchen „VLANs, die nicht im Projekt sind, am Switch löschen“ räumt fremde VLANs ab – nur setzen, wenn du das wirklich willst.
2. **VLANs:** ID, Name, IGMP an/aus. Über ⚙ QoS-Priorität und Jumbo-Frames (gilt für alle Switches). **Standard-VLANs ergänzen** fügt sACN, Dante und Mgmt hinzu.
3. **Switch-Rollen:** eine Rolle pro Switch-Position, z. B. FOH, Bühne-L, Video. Die Rollen stehen nach Räumen gruppiert und darin alphabetisch, Rollen ohne Raum zuletzt.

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
- **Portnummer** antippen – Portname, an/aus, geschützt und **sperren**: Ein in der Rolle gesperrter Port (Schloss) lässt sich in der Matrix, per Schnelleingabe, „Standard-Belegung laden“ oder „Vom Switch übernehmen“ nicht mehr versehentlich ändern; seine geplante Belegung wird beim Anwenden trotzdem aufgespielt. Soll CNI einen Port am echten Switch gar nicht anfassen, sperrst du ihn dort (siehe [Ports sperren](06-vlans-und-ports.md#ports-sperren)).
- **Vom Switch übernehmen** – liest einen laufenden Switch in diese Rolle ein (siehe oben).
- **Standard-Belegung laden** – übernimmt die Belegung aus einer eurer Standard-Configs.
- **Rolle kopieren** – praktisch für gleiche Bühnen-Switches.

4. **Funktionen (alle Switches):** Loop-Schutz, EEE, Dante-QoS, DHCP-Snooping für alle Aruba-Switches im Projekt. „nicht verwalten“ lässt die Einstellung an den Switches in Ruhe.

Oben zeigt CNI, ob das Projekt stimmig ist (z. B. fehlendes Management-VLAN, doppelte Rollennamen, Port gibt es beim Modell nicht).

## Vor Ort: Switches zuweisen

1. CNI-Rechner ins Management-VLAN (siehe [Kapitel 3](03-switches-vorbereiten.md#cni-rechner-ins-management-vlan)), Projekt wählen.
2. Prüfen, ob der **Suchbereich** passt (Zeile über „Switches suchen“, siehe unten).
3. **Switches suchen** – zeigt alle Switches mit SNMP im Suchbereich: IP, Name, Typ, Modell, Seriennummer, MAC.
4. Bei jeder IP die passende **Rolle** wählen → **Zuweisen**. Die Zuordnung bleibt gespeichert.
5. **Projekt anwenden → Vorschau**: Unter **Änderungen** stehen pro Switch die genauen Befehle. Stimmt ein Switch schon, steht dort „entspricht bereits dem Projekt“. Prüfen, anwenden, fertig.

![Switches suchen und Rollen zuweisen](bilder/projekt-zuweisen.png)

„neu“ heißt: Der Switch ist noch keiner Rolle zugewiesen.

### Aktive Rolle live anpassen

Hat ein Switch eine Rolle bekommen, ist die Rolle „aktiv“: Bei den Switch-Rollen steht ein grüner Punkt davor, und über der Rollen-Tabelle steht **Aktiv auf Switch „…“**. Ab dann gilt:

- **Was du an der Rolle änderst, wird für den Switch vorgemerkt – genau wie eine Änderung im Reiter VLANs.** Zelle umschalten, mit der Maus ziehen, Schnelleingabe, Portname, Port an/aus, Querier, IP: Alles landet unter **Änderungen** (Zähler oben, Knopf „n Änderungen prüfen“ in der grünen Leiste). Dort prüfen und anwenden.
- Vorgemerkt wird nur, **was du gerade geändert hast**. Weicht der Switch sonst vom Projekt ab, bleibt das unberührt – dafür gibt es weiter „Projekt anwenden“.
- Stellst du eine Zelle zurück auf den Stand des Switches, verschwindet die Vormerkung wieder.
- **VLAN-Einstellungen des Projekts** (Name, IGMP, QoS, Jumbo) gelten für alle Rollen – eine Änderung dort wird für **alle** zugewiesenen Switches vorgemerkt, die das VLAN haben.
- Am Switch **gesperrte Ports** werden nicht angefasst; CNI sagt Bescheid.
- Soll eine Änderung erst einmal nur im Projekt stehen: Haken **live vormerken** in der grünen Leiste herausnehmen.

So bleiben Projekt und Switch beieinander: Du arbeitest während der Produktion einfach im Projekt weiter, und das Projekt stimmt am Ende für den nächsten Aufbau.

### Suchbereich: Switches in anderen IP-Netzen

Ab Werk sucht CNI in den eigenen Netzen des Rechners (z. B. `10.10.1.0/24`). Haben Switches andere Adressen – etwa Mietgeräte mit `10.10.2.x` oder `192.168.1.x` –, trägst du ihre Netze dazu ein: **Suchbereich → Ändern**.

![Suchbereich einstellen](bilder/projekt-suchbereich.png)

- **Eigene Netze durchsuchen** – an lassen, wenn die eigenen Switches im selben Netz wie CNI liegen.
- **Weitere Netze oder Bereiche** – pro Zeile ein Netz (`10.10.2.0/24`), ein Bereich von–bis (`10.10.2.10-60`) oder eine einzelne IP. Zusammen höchstens 4096 Adressen.
- **Eigene IP** (nur Raspberry Pi) – CNI erreicht Switches in einem anderen IP-Netz nur mit einer eigenen Adresse in diesem Netz, außer ein Router verbindet die Netze. Trag eine **freie** Adresse mit Netzmaske ein, z. B. `10.10.2.250/24`. CNI prüft, ob sie frei ist, setzt sie selbst an der Netzwerkschnittstelle (dort, wo es die Switches erreicht) und behält sie, solange der Bereich eingetragen ist – auch nach einem Neustart. Löschst du den Bereich, nimmt CNI die Adresse wieder weg.
- Unter jeder Zeile steht, wie CNI das Netz erreicht: „erreichbar über eth0“ passt; bei „kein eigenes Netz“ fehlt die eigene IP.
- **Windows:** Die eigene IP trägst du selbst ein (braucht Admin-Rechte): Systemsteuerung → Netzwerk- und Freigabecenter → Adaptereinstellungen ändern → LAN-Adapter → Eigenschaften → Internetprotokoll, Version 4 → Eigenschaften → **Erweitert** → IP-Adressen → **Hinzufügen**. Das geht nur, wenn die erste Adresse fest eingestellt ist (nicht per DHCP).
- Die Suche fragt mit der **Standard-Community**. Haben die fremden Switches eine andere, die Standard-Community vorübergehend umstellen oder die Switches danach per IP mit eigenen Zugangsdaten hinzufügen.

Nach **Speichern und suchen** stehen die gefundenen Switches in der Liste und lassen sich wie gewohnt einer Rolle zuweisen.

**Schutz:** CNI erkennt selbst, über welchen Port jeder Switch den CNI-Rechner sieht, und lehnt Änderungen ab, die dort das Management-VLAN entfernen würden – zusätzlich zu den geschützten Ports der Rolle.

**Neuer Job:** Erst unter **System → Switches → Alle entfernen** die Switches der alten Produktion aus CNI nehmen, dann wie oben suchen und zuweisen (siehe [Erste Schritte](04-erste-schritte.md#switches-entfernen-und-neuer-job)).

## Portbelegung als PDF

**Projekt → Portbelegung (PDF)** macht aus dem Projekt Blätter zum Aufhängen am Rack oder Case: ein Blatt pro Switch, damit vor Ort jeder sieht, was an welchen Port gehört.

![Blatt eines Switches](bilder/portbelegung.png)

Im Fenster wählst du den Umfang:

- **Ganzes Projekt** – alle Switches, vorneweg eine Übersicht.
- **Ein Raum** – nur die Switches dieses Raums.
- **Ein Switch** – ein einzelnes Blatt.

**So ist ein Blatt aufgebaut:**

- **Kopf:** Raum, Name des Switches, Modell und – wenn bekannt – seine IP-Adresse.
- **Ports als Kästchen,** angeordnet wie am Gerät (bei zwei Reihen: ungerade oben, gerade unten). Die Farbe zeigt das Netz. Ein weißes Kästchen mit dickem Rand führt mehrere Netze (Uplink), schraffiert heißt abgeschaltet.
- **Tabelle:** Port, **Anschluss** (der Portname aus dem Projekt), Netz am Port, weitere Netze (tagged) und Hinweise wie „geschützt“ oder „abgeschaltet“. Freie Ports ohne Namen stehen zusammengefasst in einer Zeile, z. B. „9–22 frei“ – das Häkchen im Fenster schaltet das ab.
- **Legende** mit den Netzen dieses Switches.

Gut zu wissen:

- **Die Farbe hängt an der VLAN-Nummer:** VLAN 10 ist auf jedem Blatt und in jedem Projekt blau, 20 orange, 30 türkis … Das Management-VLAN ist dunkelgrau, VLAN 1 hellgrau. Name oder Nummer stehen immer dabei – die Blätter funktionieren also auch schwarz-weiß gedruckt.
- **Portnamen so vergeben, wie es auf dem Blatt stehen soll** („Pult FOH“, „Uplink Bühne links“). Was dort steht, kommt direkt aus dem Projekt.
- **Ist CNI gerade mit den Switches verbunden,** stehen in der Übersicht zusätzlich die **Verbindungen** zwischen den Switches – so, wie die Switches sie selbst melden – und bei jedem Uplink-Port, wohin er führt („zu Buehne-L, Port 9“).
- Hat ein Switch sehr viele benannte Ports, bekommt er ein zweites Blatt, statt dass die Schrift winzig wird.
- Geht auch **offline in der Android-App** – das PDF entsteht auf dem Gerät selbst.

![Übersicht mit Switches, Netzen und Verbindungen](bilder/portbelegung-uebersicht.png)

Gespeichert wird wie beim Export: im Windows-Programm über „Speichern unter“, in der App über den Android-Dialog, im Browser als Download.

## Offline planen mit der Android-App

Die App kann Projekte **ohne Verbindung** anlegen – mit VLANs, Rollen und Räumen.

- Als Vorlage dienen eure Standard-Configs: Sie kommen automatisch aufs Handy, sobald die App einmal mit CNI verbunden war (nur VLANs und Portbelegung, keine Passwörter). Oder du lädst eine Config-Datei direkt in der App („Vorlagen auf dem Handy“).
- Vor Ort: mit CNI verbinden, im Reiter **Projekt** bei „Projekte auf diesem Handy“ auf **Hierher übertragen** tippen, dann wie oben suchen, zuweisen und aufspielen.

## Projekte zwischen Rechnern austauschen

**Export** speichert das Projekt als Datei (im Windows-Programm über „Speichern unter“, in der App über den Android-Dialog, im Browser als Download), **Import** lädt es auf einem anderen Rechner oder Pi. So könnt ihr ein Projekt im Büro am Laptop planen und vor Ort auf dem Pi verwenden.

Weiter: [9. Standard-Configs und Zurücksetzen →](09-standard-configs.md)
