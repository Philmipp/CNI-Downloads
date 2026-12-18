# 6. VLANs und Ports

[← Handbuch](README.md)

Hier richtest du die laufenden Switche ein – in der Oberfläche ist das der Bereich **Switche**. Alles läuft in drei Schritten:

1. **Vormerken** – in der Matrix, in den VLAN-Einstellungen oder in den Port-Details.
2. **Prüfen** – unten in der Leiste auf **Prüfen** tippen: CNI zeigt pro Switch die genauen Befehle.
3. **Anwenden** – alle Switche gleichzeitig, mit Backup vorher.

## Die Matrix (Switche → Ports)

Oben den Switch wählen – oder unter **Netz → Übersicht** die Kopfzeile eines Switches antippen. Zeilen = VLANs, Spalten = Ports. Die Matrix liegt auf der Frontplatte des Switches; jede Zeile hat die Farbe ihres Netzes.

![Port-VLAN-Matrix](bilder/vlans-ports.png)

| Zelle | Bedeutung |
|---|---|
| volle Fläche **U** in der Farbe des Netzes | Port ist in diesem VLAN **untagged** (das Gerät am Port ist in diesem VLAN) |
| nur Rand **T** in der Farbe des Netzes | Port ist in diesem VLAN **tagged** (z. B. Uplink zum nächsten Switch) |
| leer | Port ist nicht in diesem VLAN |
| oranger Rahmen | vorgemerkte Änderung |
| Schloss unter der Portnummer | **gesperrter** Port – CNI ändert dort nichts (Zellen schraffiert) |
| Schild unter der Portnummer | geschützter Port (CNI-Rechner oder Uplink): das Management-VLAN bleibt dort immer |

**Bedienen:**

- **Antippen / Linksklick:** leer → U → T → leer.
- **Rechtsklick:** rückwärts (leer → T → U → leer).
- **Mehrere Zellen auf einmal (Maus):** auf der ersten Zelle gedrückt halten und über die anderen ziehen – alle bekommen denselben Wert.
- **Mehrere Zellen auf einmal (Handy):** erste Zelle lange drücken, dann weitere Zellen antippen; unten steht, welchen Wert sie bekommen. Mit **Fertig** beenden.
- Beim Überfahren mit der Maus zeigen gestrichelte Linien, zu welchem VLAN und Port die Zelle gehört.
- **Portnummer** antippen = Port-Details. **VLAN-Name** antippen = VLAN-Einstellungen.

Ein Port kann nur in **einem** VLAN untagged sein. Setzt du ihn in einem anderen VLAN auf U, nimmt CNI ihn aus dem alten automatisch heraus.

**Verwerfen** (rechts) löscht alle vorgemerkten Änderungen dieses Switches.

## Anschlüsse (Switche → Ports → Anschlüsse)

Über der Matrix schaltest du zwischen **Matrix** und **Anschlüsse** um. **Anschlüsse** zeigt die Frontplatte des gewählten Switches groß – wie in **Netz → Übersicht**, nur als Nahaufnahme: jeder Port mit Nummer und Portname, darunter Durchsatz, Ports und Clients. Rechts wählst du wie in der Übersicht, ob die Ports die Farbe ihres **Netzes** oder ihrer **Auslastung** zeigen. CNI merkt sich die Wahl.

![Frontplatte eines Switches](bilder/switch-frontplatte.png)

Port antippen öffnet die Port-Details. Zum Umstellen vieler Ports auf einmal zurück zur **Matrix**. Am Handy lässt sich die Frontplatte seitlich schieben.

## VLAN-Einstellungen

VLAN-Name in der Matrix antippen.

![VLAN-Einstellungen](bilder/vlan-einstellungen.png)

- **Name** des VLANs.
- **Farbe** des Netzes: eine der festen Farben, **+** für eine eigene oder **automatisch**; darunter das **Muster** (voll, gestreift, hohl, halb). Sie gilt sofort und in allen Ansichten (Matrix, Clients, IGMP, Karte, Projekt, Portbelegung) und für alle Switche – am Switch selbst ändert sie nichts (siehe [Farben der Netze](08-projekte.md#farben-der-netze)).
- **Ports per Eingabe setzen:** untagged, tagged oder entfernen, mit Bereichen wie `1-8,12`. Schneller als die Matrix bei vielen Ports.
- **Auf allen Uplinks taggen:** legt das VLAN auf alle erkannten Uplinks.
- **IGMP-Snooping** und **IGMP-Querier** (siehe [Kapitel 7](07-igmp-ptp-funktionen.md)).
- **IP-Adresse des Switches in diesem VLAN:** keine / statisch / per DHCP. Nötig z. B. für den Querier. Die Management-IP lässt sich hier nicht ändern.
- **QoS-Priorität** (0–7) und **Jumbo-Frames** für das ganze VLAN.
- **VLAN löschen** (nicht bei VLAN 1 und dem Management-VLAN).

IGMP, IP, QoS und Jumbo gehen nur bei Aruba-Switchen. Bei den anderen steht dort ein Hinweis.

## Neues VLAN auf mehreren Switchen

**+ VLAN** (oben rechts): VLAN-ID und Name eingeben, Switche auswählen, optional **Auf allen Uplinks taggen** und **IGMP-Snooping einschalten**. Die Ports weist du danach in der Matrix zu.

## Port-Details

Portnummer antippen (in der Matrix, unter **Anschlüsse** oder in der Übersicht).

![Port-Details](bilder/port-details.png)

- Link-Status und Geschwindigkeit, Durchsatz live, Multicast/Broadcast, Fehlerzähler, PVID.
- **Angeschlossen:** welches Gerät am Port steckt – Name, IP, MAC und VLAN, wie unter **Clients**. Den Namen kennt CNI aus seinem DHCP, per LLDP oder aus den bekannten Geräten; sonst steht der Hersteller da. An Uplinks steht stattdessen der Nachbar-Switch (LLDP).
- **LLDP:** welcher Switch bzw. welches Gerät am anderen Ende hängt.
- **MAC-Adressen** am Port.
- Ändern: **Portname**, **Untagged VLAN**, **Tagged VLANs**, **Port eingeschaltet**.

## Änderungen prüfen und anwenden

Sobald etwas vorgemerkt ist, erscheint unten die Leiste „… Switche mit offenen Änderungen“. **Prüfen** öffnet die Seite **Änderungen**. Einen eigenen Reiter hat sie nicht – die Leiste ist auf jeder Seite da, solange etwas offen ist. **Zurück** bringt dich wieder dorthin, wo du warst.

![Änderungen mit Befehlsvorschau](bilder/aenderungen.png)

- Pro Switch: was sich ändert (in Worten) und unter **CLI-Befehle** die exakten Befehle, die CNI schickt.
- **Gelbe Hinweise** (Warnungen) halten dich nicht auf, z. B. „VLAN-Name gekürzt“ oder „Port ist danach in keinem VLAN mehr“.
- **Rote Fehler** blockieren das Anwenden, z. B. wenn du dem Port zum CNI-Rechner das Management-VLAN wegnehmen würdest.
- **Dauerhaft speichern (write memory):** normalerweise an lassen – sonst ist die Änderung nach einem Neustart des Switches weg.
- **Auf N Switch(es) anwenden** → Sicherheitsabfrage → **Jetzt anwenden**. CNI sichert vorher die laufende Config jedes Switches, schickt die Befehle an alle gleichzeitig und liest sie danach neu ein.

Während VLAN-Änderungen kann der Verkehr auf den betroffenen Ports kurz unterbrochen sein – also nicht mitten in der Show.

**Verwerfen** pro Switch oder **Alles verwerfen** löscht Vorgemerktes, ohne etwas am Switch zu ändern. Vorgemerktes bleibt übrigens erhalten, wenn du CNI schließt.

## HP 1810: Schrittliste statt Befehle

Der HP 1810 hat keine Kommandozeile. Unter **Änderungen** steht für ihn deshalb eine nummerierte Schrittliste mit dem Menüpfad in seiner Weboberfläche, dazu ein Knopf **Weboberfläche öffnen**.

Die Reihenfolge ist Absicht: erst die neuen Mitgliedschaften (U/T), dann die PVID, dann das Entfernen aus dem alten VLAN. Sobald du es am Switch gemacht hast, sieht CNI die Änderung per SNMP und hakt sie selbst ab.

## Geschützte Ports

CNI erkennt selbst, über welchen Port jeder Switch den CNI-Rechner sieht, und schützt ihn. Zusätzlich kannst du Ports als geschützt eintragen (in der Projekt-Rolle oder in der `config.yaml` als `protect_ports`), z. B. Uplinks. Auf geschützten Ports

- lässt CNI das Management-VLAN nie entfernen,
- lässt CNI den Port nicht abschalten.

## Den ganzen Switch steuern

Unter der Matrix bzw. unter **Anschlüsse** (**Switche → Ports**, ganz unten) steht die Karte **Switch …** mit dem, was den ganzen Switch betrifft:

| Knopf | Was passiert |
|---|---|
| **Neu einlesen** | CNI liest Ports, VLANs und Einstellungen sofort neu vom Switch. |
| **Config sichern** | Legt die laufende Config als Backup ab (zu finden unter **System → Backups**). |
| **Config ansehen** | Zeigt die laufende Config, wie CNI sie zuletzt gelesen hat. |
| **Identifizieren** | Die Locator-LED vorn am Switch blinkt 5 Minuten – so findest du ihn im Rack. **Blinkt – aus** schaltet sie vorher ab. Ändert keine Einstellung. Nur Aruba; dort blinkt die eine Locator-LED, nicht alle Port-LEDs. |
| **Umbenennen** | Gibt dem Switch in CNI einen anderen Namen – siehe [Einen Switch benennen](#einen-switch-benennen). |
| **Weboberfläche** | Öffnet die eigene Weboberfläche des Switches. |
| **Diagnose** (Karte darüber) | Spanning Tree, PoE und Glasfaser-Module dieses Switches: Root-Port und blockierte Ports, PoE-Budget und Leistung je Port (mit **PoE neu starten**), Empfangspegel der SFP-Module. **Alle Switche** führt zur Ansicht aller Switche unter Netz ([Kapitel 5](05-netz-und-clients.md#netz--spanning-tree-poe-glasfaser)). |
| **Neu starten** | Startet den Switch neu – erst nach einer Rückfrage. Alles, was an ihm hängt, ist ein bis zwei Minuten getrennt; auch Switche, die nur über ihn erreichbar sind. |

- **Neu starten** und die Config gibt es bei Aruba, Netgear M4250 und TP-Link. HP 1810 und Switche mit dem Universal-Treiber startest du in ihrer Weboberfläche neu.
- Fragt der Switch beim Neustart, ob er die laufende Einstellung vorher speichern soll, antwortet CNI mit Ja. CNI speichert nach jedem Anwenden ohnehin.
- Der Neustart steht danach im Verlauf unter **System → Backups**.
- Auf die Standard-Config zurücksetzen: siehe [Standard-Configs](09-standard-configs.md).

## Bündel (LAG): mehrere Kabel als eine Verbindung

Mit einem **Bündel** laufen zwei oder mehr Kabel zwischen zwei Switchen als eine Verbindung: Die Bandbreite addiert sich, und fällt ein Kabel aus, läuft alles über die anderen weiter. Beim Aruba heißt das „Trunk“ (Trk1 …), bei Netgear und TP-Link „LAG“ bzw. „Port-Channel“.

![Neues Bündel](bilder/buendel.png)

Unter **Switche → Ports** (Ansicht Matrix) steht die Karte **Bündel (LAG)**:

1. **Neues Bündel** tippen (oder bei einem vorhandenen **Ändern**).
2. 2 bis 8 Ports antippen. Ports, die schon in einem anderen Bündel stecken oder gesperrt sind, sind ausgegraut.
3. **Modus** wählen: **LACP** (beide Switche handeln das Bündel aus – nimm das, wenn die Gegenseite es kann) oder **statisch**.
4. **Vormerken**, dann wie immer unter **Änderungen** prüfen und anwenden.

Gut zu wissen:

- **Das andere Ende muss genauso gebündelt sein**, mit demselben Modus. Bis beide Seiten eingerichtet sind, nur **ein** Kabel stecken – sonst entsteht eine Schleife.
- Ein neues Bündel bekommt die **Netze des ersten Ports**. Danach stellst du die Netze in der Matrix am Bündel ein (Spalte Trk1 …), nicht mehr an den einzelnen Ports.
- **Auflösen:** Beim Aruba bekommen die Ports die Netze des Bündels. Bei Netgear und TP-Link haben sie wieder ihre Einstellungen von vor dem Bündel – danach in der Matrix prüfen.
- Über den Port, an dem CNI selbst hängt, richtet CNI kein Bündel ein – die Verbindung würde mittendrin abreißen.
- HP 1810: CNI zeigt die Schritte für die Weboberfläche. Universal-Treiber: Bündel bitte in der Weboberfläche des Switches.

## Einen Switch benennen

Gefundene Switche heißen in CNI erst einmal so, wie sie sich selbst melden – oft alle gleich nach dem Modell – oder nach ihrer IP. Einen eigenen Namen (z. B. `FOH`, `Buehne-links`) vergibst du direkt, ohne Projekt:

- in **Switche → Ports**: der **Stift ✎** neben dem Namen oder unten **Umbenennen**,
- auf der **Karte**: Switch antippen, im Fenster der **Stift ✎** neben dem Namen.

![Einen Switch benennen](bilder/switch-benennen.png)

- **Der Name gilt sofort in CNI** – in allen Ansichten und für alle, die dieses CNI benutzen. Am Switch ändert sich dadurch nichts. Raum, gesperrte Ports, Zugangsdaten, Backups, offene Meldungen und vorgemerkte Änderungen bleiben beim Switch.
- **Auch am Switch selbst als Hostname eintragen** (Häkchen, vorgewählt): Der Hostname wird nur **vorgemerkt**. Er steht unten in der Leiste bei den Änderungen und kommt wie alles erst nach der Vorschau auf den Switch. Ohne Häkchen heißt der Switch nur in CNI so.
- Für den Hostnamen am besten ohne Umlaute und Leerzeichen – das nimmt nicht jeder Switch. Höchstens 32 Zeichen; zwei Switche können nicht gleich heißen.
- Arbeitest du mit einem [Projekt](08-projekte.md), kommt der Name von der Rolle. Benenne dann die Rolle im Projekt um – sonst gilt sie dort als nicht zugewiesen.
- Während gerade Änderungen übertragen werden, geht Umbenennen nicht.

## Einen neuen Switch einrichten wie einen vorhandenen

Ein neuer Switch ohne VLANs hängt am Netz und soll so werden wie einer, den es schon gibt: unter **Switche → Ports** den neuen Switch wählen, unten **Einrichten wie …**, die Vorlage aussuchen, **Vorschau**.

- **Übernommen wird:** alle Netze der Vorlage (Name, IGMP, QoS) und je Port, welches Netz untagged und welche tagged anliegen. Auf Wunsch auch die Portnamen.
- **Bleibt, wie es ist:** Adresse und Name des neuen Switches, Trunks, und ob ein Port an- oder ausgeschaltet ist. Der neue Switch wird in keinem Netz IGMP-Querier – sonst gäbe es zwei.
- **Uplinks des neuen Switches** (erkannt, als geschützt eingetragen oder der Weg zu CNI) behalten ihr untagged-Netz und bekommen alle Netze tagged dazu. So kommt jedes Netz bei ihm an, und er bleibt erreichbar.
- Hat die Vorlage mehr oder weniger Ports, sagt CNI, welche entfallen bzw. unverändert bleiben.

Geändert wird dabei noch nichts: Die Änderung ist nur vorgemerkt, und du siehst unter **Änderungen** die genauen Befehle. Lies dort vor dem Anwenden nach, dass der Port zum übrigen Netz sein Management-Netz behält – vor allem, wenn CNI keinen Uplink erkannt hat (dann steht dort eine Warnung).

## Ports sperren

Damit an wichtigen Ports nichts aus Versehen passiert – Pult, Stagebox, Uplink zur Fremdfirma: Portnummer antippen → **Sperren**.

![Port sperren](bilder/port-gesperrt.png)

An einem gesperrten Port ändert CNI **nichts mehr**:

- Die Zellen in der Matrix sind schraffiert und lassen sich nicht umschalten; auch Ziehen, Mehrfachauswahl, Port-Bereiche in den VLAN-Einstellungen und „Auf allen Uplinks taggen“ lassen ihn aus.
- Portname und an/aus sind in den Port-Details gesperrt.
- Auch beim **Anwenden eines Projekts** bleibt er, wie er ist – unter „Änderungen“ steht dann „Port … ist gesperrt und bleibt, wie er ist“.
- Ein VLAN, in dem ein gesperrter Port Mitglied ist, lässt sich nicht löschen.

![Gesperrter Port in der Matrix](bilder/matrix-gesperrt.png)

**Entsperren** geht genauso über die Portnummer. Die Sperre ist eine Einstellung von CNI, am Switch selbst ändert sich dadurch nichts. Sie hängt an der IP des Switches und wird aufgehoben, wenn du den Switch aus CNI entfernst.

Nicht verwechseln mit **geschützten** Ports (Schild): Dort bleibt nur das Management-VLAN erhalten, alles andere lässt sich ändern.

## Backups und Verlauf

**System → Backups**, Switch wählen:

![Backups und Verlauf](bilder/backups-verlauf.png)

- **Backup jetzt** – sichert die laufende Config sofort.
- **running-config anzeigen** – die aktuelle Config des Switches.
- **Vergleichen …** – legt zwei Stände nebeneinander (siehe unten).
- **Gespeicherte Backups** – automatisch vor jeder Änderung und von Hand, mit Datum und Anlass; antippen zeigt den Inhalt.
- **Verlauf** – was CNI wann auf welche Switche gespielt hat und ob es geklappt hat. Zeile aufklappen zeigt die Befehle. Der Verlauf bleibt auch nach einem Neustart von CNI (die letzten 50 Einträge).

Ein Backup zurückspielen (Aruba): die Backup-Datei unter **System → Standard** als Vorlage hochladen und den Switch darauf zurücksetzen (siehe [Kapitel 9](09-standard-configs.md)).

### Zwei Stände vergleichen

**Vergleichen …** zeigt, was sich an der Config eines Switches geändert hat: ein Backup gegen die aktuelle Config, gegen ein anderes Backup oder – beim Aruba – gegen die Standard-Config.

![Config vergleichen](bilder/backups-vergleich.png)

- Rot mit **−**: steht nur im älteren Stand. Grün mit **+**: steht nur im neueren.
- Zeilen, die sich bei jedem Auslesen ändern (der Kopf mit Datum), lässt CNI weg.
- Der Vergleich liest nur. Die „aktuelle Config“ ist die, die CNI zuletzt per SSH gelesen hat (alle zwei Minuten; **Neu einlesen** beim Switch holt sie sofort).

### Rückgängig

Hast du etwas aufgespielt, das du so nicht wolltest: Im **Verlauf** steht am Eintrag rechts **Rückgängig …** – und direkt nach dem Anwenden unter dem Ergebnis „Rückgängig machen …“.

![Rückgängig](bilder/rueckgaengig.png)

- CNI merkt sich vor jedem Aufspielen, wie der Switch eingerichtet war. **Rückgängig** richtet ihn wieder so ein.
- **Auch das wird nur vorgemerkt:** Du landest bei **Änderungen**, siehst die Befehle und wendest sie an – oder verwirfst sie.
- **Zurückgenommen wird:** Netze (angelegt, gelöscht, Name, IGMP), welches Netz an welchem Port liegt, Portnamen, Ports an/aus und der Hostname.
- **Nicht dabei:** Switch-Funktionen (Loop-Schutz, Spiegelung …), Bündel und PTP. Dafür liegt die Config von davor bei den Backups.
- Nimmst du einen älteren Eintrag zurück, geht auch alles zurück, was seither an diesen Ports geändert wurde – die Vorschau zeigt es.
- Einträge ohne Befehle an den Switch (Identifizieren, Neustart, Schritte in der Weboberfläche beim HP 1810) lassen sich nicht zurücknehmen.

## CNI sichern und wiederherstellen

Oben unter **System → Backups** sicherst du nicht einen Switch, sondern **CNI selbst** – alles in einer Datei. Damit läuft ein Ersatz-Pi in zwei Minuten, oder du ziehst vom Laptop auf den Pi um.

![CNI sichern](bilder/system-sichern.png)

- **Sicherung speichern** – eine Datei mit Projekten, Standard-Configs, Einstellungen (Meldungen, Suchbereich, Farben der Netze), der Switch-Liste, Räumen, gesperrten Ports und DHCP-Bereichen. Mit Haken auch die gesicherten Configs der Switche.
- **Wiederherstellen …** – Datei wählen. CNI zeigt, von wann und von welchem Gerät sie ist und was drinsteckt, und fragt nach. Danach startet CNI neu; die Seite lädt sich von selbst.

Gut zu wissen:

- **Passwörter sind nicht in der Datei** – weder die der Switche noch das der Oberfläche, auch nicht der SSH-Schlüssel von CNI. Am neuen Gerät trägst du das Switch-Passwort einmal unter **System → Switche** ein. Passwörter, die dort schon stehen, bleiben beim Wiederherstellen erhalten.
- Standard-Configs und Switch-Configs stehen so in der Datei, wie sie sind. Behandle sie deshalb wie eine Switch-Config und gib sie nicht weiter.
- Wiederherstellen **ersetzt** Projekte, Standard-Configs, Einstellungen, Räume und Switch-Liste – es mischt nicht. Den Stand davor legt CNI im Datenordner ab (`vor-wiederherstellung.cnibackup.json`); falls es die falsche Datei war, stellst du den wieder her.
- An den Switchen ändert sich nichts.
- Nehmen eure Switche nur einen bestimmten SSH-Schlüssel an, muss der am neuen Gerät wieder hinterlegt werden (siehe [Kapitel 9](09-standard-configs.md)).

Weiter: [7. IGMP, PTP und Switch-Funktionen →](07-igmp-ptp-funktionen.md)
