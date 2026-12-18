# 8. Projekte und Vorplanung

[← Handbuch](README.md)

Mit einem Projekt planst du die Netzwerk-Belegung einer Produktion vorher – im Büro, im Hotel oder offline auf dem Handy. Vor Ort sucht CNI die Switche, du gibst jedem eine Rolle, und CNI spielt alles auf einmal auf.

Voraussetzung vor Ort: Jeder Switch hat seine Grundkonfiguration (Management-IP, SSH, SNMP – siehe [Switche vorbereiten](03-switches-vorbereiten.md)). Alles andere kommt aus dem Projekt.

## Bestehende Installation übernehmen (Ist-Zustand)

Kommst du in eine Installation, die schon läuft, musst du nichts nachbauen: CNI macht aus der laufenden Konfiguration der Switche ein Projekt.

- **Ganzes Netz:** **Projekt → Neu** → **Ist-Zustand übernehmen**. Jeder verbundene Switch wird zu einer Rolle – mit Modell, VLANs, Port-Belegung, Portnamen, Querier, IP-Adressen in den VLANs, geschützten Ports und Raum. Die VLANs aller Switche kommen ins Projekt.
- **Einzelne Switche in ein bestehendes Projekt:** bei den Switch-Rollen **+ Aus Switchen übernehmen**, Switche anhaken, **Übernehmen**. Eine Rolle mit gleichem Namen wird ersetzt (steht dabei). Fehlende VLANs kommen dazu, vorhandene bleiben, wie sie im Projekt heißen.
- **Eine Rolle neu einlesen:** unten in der Rolle Switch wählen → **Vom Switch übernehmen**.

![Rollen aus laufenden Switchen übernehmen](bilder/projekt-aus-switches.png)

Die Rollen heißen wie die Switche in CNI und sind ihnen damit **schon zugewiesen**. Am Switch ändert sich beim Übernehmen nichts. Danach zeigt **Projekt anwenden → Vorschau**, dass die Switche dem Projekt entsprechen – „Nichts anzuwenden“.

CNI sagt dir nach dem Übernehmen, wo das Anwenden trotzdem etwas ändern würde: Projekt-VLANs gelten für **alle** Switche. Heißt ein VLAN auf zwei Switchen unterschiedlich oder fehlt es auf einem, würde CNI es beim Anwenden umbenennen bzw. dort (ohne Ports) anlegen. Passt das nicht, das VLAN im Projekt umbenennen.

Ab da arbeitest du wie mit jedem Projekt: Ports in den Rollen ändern, anwenden, exportieren und beim nächsten Mal wiederverwenden.

## Ein Projekt planen

**Projekt** → **Neu** (optional mit Standard-VLANs sACN 10, Dante 20, Mgmt 99). Oben wählst du das Projekt; daneben **Import**, **Export** (als `.cni.json`-Datei), **Kopie**, **Löschen**.

1. **Grunddaten:** Projektname, Management-VLAN, Räume (z. B. FOH-Platz, Bühne, Video-Regie). Das Häkchen „VLANs, die nicht im Projekt sind, am Switch löschen“ räumt fremde VLANs ab – nur setzen, wenn du das wirklich willst.
2. **VLANs:** ID, Name, IGMP an/aus. Über ⚙ QoS-Priorität und Jumbo-Frames (gilt für alle Switche). **Standard-VLANs ergänzen** holt die Netze aus eurer Standard-Config dazu. Das **Farbfeld** vor jedem Netz ist seine Farbe in der Planung und auf der Portbelegung – antippen, um eine eigene zu wählen (siehe [Farben der Netze](#farben-der-netze)). Bei mehr als acht Netzen ist die Liste eingeklappt; ein Tipp auf „VLANs (32)“ öffnet sie.
3. **Switch-Rollen:** eine Rolle pro Switch-Position, z. B. FOH, Bühne-L, Video. Die Rollen stehen nach Räumen gruppiert und darin alphabetisch, Rollen ohne Raum zuletzt.

![Switch-Rollen im Projekt](bilder/projekt-rollen.png)

Pro Rolle:

- **Name** – wird auf Wunsch als Hostname auf den Switch geschrieben.
- **Modell** – bestimmt die Portanzahl (Aruba 2530, Netgear M4250 (GSM4212P, M4250-26G4XF-PoE+), Netgear M4350-24F4V, TP-Link TL-SX3206HPP, HP 1810 …).
- **Raum** – der Switch landet beim Zuweisen in diesem Raum.
- **Geschützte Ports** – z. B. Uplinks und der Port zum CNI-Rechner; dort bleibt das Management-VLAN immer.
- **Core-Switch** – Haken setzen für den zentralen Switch, an dem alle anderen hängen: Jeder Port führt dann alle Netze des Projekts, das Management-VLAN untagged, alle anderen tagged. CNI hält das selbst aktuell, auch für Netze, die du später anlegst. Portnamen trägst du weiter ein; gesperrte Ports bleiben, wie sie sind. In der Rollenliste steht „Core“ dahinter.

Über den Einstellungen der Rolle steht sie als **Frontplatte**: jeder Port in der Farbe seines geplanten Netzes (weiß = mehrere Netze, leer = nicht verwaltet). Port antippen öffnet seine Einstellungen. Hat schon ein Switch diese Rolle, steht rechts in der Kopfzeile **zum Switch ›** – antippen öffnet diesen Switch unter **Switche → Ports**.

Die Ports der Rolle gibt es in zwei Ansichten – der Umschalter steht darüber:

**Anschlüsse** – eine Zeile pro Port: was dort angeschlossen wird und in welchem Netz der Port ist. Hier planst du, welches Gerät wohin kommt (Bild oben).

- **Gerät** – der Name steht später als Portname am Switch und auf der Portbelegung (PDF). Enter springt zum nächsten Port.
- **Netz am Port** – das Netz, in dem der Port untagged ist. „– kein Netz –“ nimmt es weg; „nicht im Projekt“ heißt: CNI lässt den Port am Switch, wie er ist.
- **weitere Netze** – was zusätzlich tagged anliegt, z. B. „+ alle 31 anderen“ bei einem Uplink. Das stellst du in der VLAN-Matrix ein.
- Der Farbpunkt vor dem Netz ist dessen Farbe auf der Portbelegung.

So reicht später ein Satz an die Kollegen: „Schau auf die Liste – du hast das DM7, also an den Port, an dem DM7 steht.“

**VLAN-Matrix** – alle Netze und Ports in einer Tabelle. Die brauchst du für mehrere Netze auf einem Port (Uplinks):

![VLAN-Matrix einer Rolle](bilder/projekt-matrix.png)

- Steckt ein Port am Switch in einem Bündel (Trk1 …), gilt seine Einstellung dem ganzen Bündel – maßgeblich ist der erste Port des Bündels.
- **Matrix** – wie unter [VLANs und Ports](06-vlans-und-ports.md): antippen, Rechtsklick, ziehen, lange drücken. Schraffierte Ports sind **nicht verwaltet** und bleiben am Switch, wie sie sind.
- **Schnelleingabe** – z. B. Ports `1-8` → „untagged in“ → `10 sACN` → **Setzen**.
- **Q an/aus** unter dem VLAN-Namen – diese Rolle ist in dem VLAN der IGMP-Querier.
- **VLAN-Name** antippen – IP-Adresse des Switches in diesem VLAN (nicht verwalten / keine / DHCP / statisch).

In beiden Ansichten:

- **Portnummer** antippen – Portname, an/aus, geschützt und **sperren**: Ein in der Rolle gesperrter Port (Schloss) lässt sich in der Liste, in der Matrix, per Schnelleingabe, „Standard-Belegung laden“ oder „Vom Switch übernehmen“ nicht mehr versehentlich ändern; seine geplante Belegung wird beim Anwenden trotzdem aufgespielt. Soll CNI einen Port am echten Switch gar nicht anfassen, sperrst du ihn dort (siehe [Ports sperren](06-vlans-und-ports.md#ports-sperren)).
- **Vom Switch übernehmen** – liest einen laufenden Switch in diese Rolle ein (siehe oben).
- **Standard-Belegung laden** – übernimmt die Belegung aus einer eurer Standard-Configs.
- **Rolle kopieren** – praktisch für gleiche Bühnen-Switche.

4. **Funktionen (alle Switche):** Loop-Schutz, EEE, Dante-QoS, DHCP-Snooping für alle Aruba-Switche im Projekt. „nicht verwalten“ lässt die Einstellung an den Switchen in Ruhe.

Oben zeigt CNI, ob das Projekt stimmig ist (z. B. fehlendes Management-VLAN, doppelte Rollennamen, Port gibt es beim Modell nicht).

### Farben der Netze

Jedes Netz hat eine Farbe – und überall dieselbe: in der VLAN-Matrix, der Clientliste, bei IGMP, auf der Karte (Ansicht „Netz“), in der Planung und auf der Portbelegung (PDF). CNI vergibt sie von selbst – bei vielen Netzen zusätzlich mit einem Muster (gestreift, hohl, halb), damit sich alle unterscheiden. Du kannst jedem Netz aber eine eigene Farbe und ein eigenes Muster geben, zum Beispiel passend zu euren Kabelfarben.

![Farbe eines Netzes wählen](bilder/projekt-farben.png)

**Farbe wählen** – an zwei Stellen, mit demselben Ergebnis:

- im Projekt unter **VLANs**: das **Farbfeld** vor dem Netz antippen,
- oder unter **Switche → Ports**: den Namen des Netzes antippen, dann **Farbe**.

**+** mischt eine beliebige eigene Farbe, **automatisch** gibt die Wahl wieder an CNI zurück. Darunter wählst du das **Muster**: voll, gestreift, hohl oder halb – dieselben Muster, die CNI bei den automatischen Farben benutzt. So kannst du zum Beispiel Primary und Secondary dieselbe Farbe geben, einmal voll und einmal gestreift. Tippst du bei einer automatischen Farbe ein Muster an, hält CNI diese Farbe mit dem Muster fest. Das Muster siehst du überall dort, wo auch die automatischen Muster zu sehen sind: am Farbpunkt, auf den Frontplatten, auf der Karte und auf der Portbelegung (dort trägt es auch im Schwarz-Weiß-Druck).

Am Switch ändern Farbe und Muster nichts; sie werden auch nicht vorgemerkt.

**So bleiben Projekt und Switche gleich:**

- Läuft das Projekt auf den Switchen (eine Rolle ist zugewiesen), gilt jede Farbe sofort an beiden Stellen – egal, wo du sie wählst.
- Planst du ein Projekt vorab (im Büro oder offline in der App), stehen die Farben erst nur im Projekt. Sobald du eine Rolle **zuweist** oder das Projekt **anwendest**, bringt es seine Farben mit. Für Netze, denen das Projekt keine Farbe gibt, übernimmt es die Farbe, die in CNI schon eingestellt ist.
- Ein Projekt aus den laufenden Switchen (**Ist-Zustand übernehmen**) hat die Farben gleich dabei. Beim Export reisen sie mit der Datei.

**Automatische Farben:**

- Die Netze, die an den meisten Switchen an einem Port anliegen, bekommen die acht kräftigen Farben. Weitere Netze bekommen dieselben Farben gestreift, hohl oder halb gefüllt. So lassen sich auch dreißig Netze unterscheiden – sogar schwarz-weiß gedruckt. Das Management-VLAN ist dunkelgrau, VLAN 1 hellgrau.
- Wählst du für ein Netz selbst eine Farbe, behalten die anderen ihre. Nur ein Netz, das dann fast genauso aussähe, weicht aus.
- Automatische Farben können sich ändern, wenn Ports anders belegt werden oder Netze dazukommen – und im Projekt anders ausfallen als an den Switchen, solange Plan und Wirklichkeit verschieden sind. Soll eine Farbe sicher bleiben: selbst wählen.

## Vor Ort: Switche zuweisen

1. CNI-Rechner ins Management-VLAN (siehe [Kapitel 3](03-switches-vorbereiten.md#cni-rechner-ins-management-vlan)), Projekt wählen.
2. Prüfen, ob der **Suchbereich** passt (Zeile über „Switche suchen“, siehe unten).
3. **Switche suchen** – zeigt alle Switche mit SNMP im Suchbereich: IP, Name, Typ, Modell, Seriennummer, MAC.
4. Bei jeder IP die passende **Rolle** wählen → **Zuweisen**. Die Zuordnung bleibt gespeichert.
5. **Projekt anwenden → Vorschau**: Unter **Änderungen** stehen pro Switch die genauen Befehle. Stimmt ein Switch schon, steht dort „entspricht bereits dem Projekt“. Prüfen, anwenden, fertig.

![Switche suchen und Rollen zuweisen](bilder/projekt-zuweisen.png)

„neu“ heißt: Der Switch ist noch keiner Rolle zugewiesen.

### Aktive Rolle live anpassen

Hat ein Switch eine Rolle bekommen, ist die Rolle „aktiv“: Bei den Switch-Rollen steht ein grüner Punkt davor, und über der Rolle steht klein **Aktiv auf …** mit Modell und IP des Switches (sein Name ist ja der der Rolle). Ab dann gilt:

- **Was du an der Rolle änderst, wird für den Switch vorgemerkt – genau wie eine Änderung unter Switche.** Zelle umschalten, mit der Maus ziehen, Schnelleingabe, Portname, Port an/aus, Querier, IP: Alles landet unter **Änderungen** (Zähler oben, Knopf „n Änderungen prüfen“ in der grünen Leiste). Dort prüfen und anwenden.
- Vorgemerkt wird nur, **was du gerade geändert hast**. Weicht der Switch sonst vom Projekt ab, bleibt das unberührt – dafür gibt es weiter „Projekt anwenden“.
- Stellst du eine Zelle zurück auf den Stand des Switches, verschwindet die Vormerkung wieder.
- **VLAN-Einstellungen des Projekts** (Name, IGMP, QoS, Jumbo) gelten für alle Rollen – eine Änderung dort wird für **alle** zugewiesenen Switche vorgemerkt, die das VLAN haben.
- Am Switch **gesperrte Ports** werden nicht angefasst; CNI sagt Bescheid.
- Soll eine Änderung erst einmal nur im Projekt stehen: Haken **live vormerken** in der grünen Leiste herausnehmen.

So bleiben Projekt und Switch beieinander: Du arbeitest während der Produktion einfach im Projekt weiter, und das Projekt stimmt am Ende für den nächsten Aufbau.

### Suchbereich: Switche in anderen IP-Netzen

Ab Werk sucht CNI in den eigenen Netzen des Rechners (z. B. `10.10.1.0/24`). Haben Switche andere Adressen – etwa Mietgeräte mit `10.10.2.x` oder `192.168.1.x` –, trägst du ihre Netze dazu ein: **Suchbereich → Ändern**.

![Suchbereich einstellen](bilder/projekt-suchbereich.png)

- **Eigene Netze durchsuchen** – an lassen, wenn die eigenen Switche im selben Netz wie CNI liegen.
- **Weitere Netze oder Bereiche** – pro Zeile ein Netz (`10.10.2.0/24`), ein Bereich von–bis (`10.10.2.10-60`) oder eine einzelne IP. Zusammen höchstens 4096 Adressen.
- **Eigene IP** (nur Raspberry Pi) – CNI erreicht Switche in einem anderen IP-Netz nur mit einer eigenen Adresse in diesem Netz, außer ein Router verbindet die Netze. Trag eine **freie** Adresse mit Netzmaske ein, z. B. `10.10.2.250/24`. CNI prüft, ob sie frei ist, setzt sie selbst an der Netzwerkschnittstelle (dort, wo es die Switche erreicht) und behält sie, solange der Bereich eingetragen ist – auch nach einem Neustart. Löschst du den Bereich, nimmt CNI die Adresse wieder weg.
- Unter jeder Zeile steht, wie CNI das Netz erreicht: „erreichbar über eth0“ passt; bei „kein eigenes Netz“ fehlt die eigene IP.
- **Windows:** Im Fenster des Programms steht im Suchbereich die Karte **Eigene IP an diesem Rechner**. Freie Adresse mit Netzmaske eintragen (z. B. `10.10.2.250/24`), den Netzwerkadapter wählen, **Setzen**. Windows fragt einmal nach Admin-Rechten. CNI prüft vorher, ob unter der Adresse schon jemand antwortet. Die Adresse bleibt auch nach einem Neustart, bis du sie dort mit **Entfernen** wieder wegnimmst. Das geht auch, wenn der Adapter seine erste Adresse per DHCP bekommt.

  ![Eigene IP unter Windows](bilder/windows-eigene-ip.png)

  Im Browser oder in der App (über die Freigabe im Netzwerk) gibt es die Karte nicht – dort bleibt der Weg von Hand: Systemsteuerung → Netzwerk- und Freigabecenter → Adaptereinstellungen ändern → LAN-Adapter → Eigenschaften → Internetprotokoll, Version 4 → Eigenschaften → **Erweitert** → IP-Adressen → **Hinzufügen**.
- Die Suche fragt mit der **Standard-Community**. Haben die fremden Switche eine andere, die Standard-Community vorübergehend umstellen oder die Switche danach per IP mit eigenen Zugangsdaten hinzufügen.

Nach **Speichern und suchen** stehen die gefundenen Switche in der Liste und lassen sich wie gewohnt einer Rolle zuweisen.

**Schutz:** CNI erkennt selbst, über welchen Port jeder Switch den CNI-Rechner sieht, und lehnt Änderungen ab, die dort das Management-VLAN entfernen würden – zusätzlich zu den geschützten Ports der Rolle.

**Neuer Job:** Erst unter **System → Switche → Alle entfernen** die Switche der alten Produktion aus CNI nehmen, dann wie oben suchen und zuweisen (siehe [Erste Schritte](04-erste-schritte.md#switche-entfernen-und-neuer-job)).

## Portbelegung als PDF

**Projekt → Portbelegung (PDF)** macht aus dem Projekt Blätter zum Aufhängen am Rack oder Case: ein Blatt pro Switch, damit vor Ort jeder sieht, was an welchen Port gehört.

![Blatt eines Switches](bilder/portbelegung.png)

Im Fenster wählst du den Umfang:

- **Ganzes Projekt** – alle Switche, vorneweg eine Übersicht.
- **Ein Raum** – nur die Switche dieses Raums.
- **Ein Switch** – ein einzelnes Blatt.

Und mit drei Häkchen, was darauf steht (CNI merkt sich die Wahl):

- **Freie Ports ohne Namen zusammenfassen** – „9–22 frei“ in einer Zeile statt vierzehn.
- **Liste der Netze auf jedem Blatt** – ohne Haken stehen alle Netze einmal auf einer eigenen Seite, und auf den Blättern bleibt mehr Platz für die Ports.
- **Geräteliste von A bis Z vorneweg** – jedes Gerät mit Switch, Port und Netz (ab zwei Switchen).

**So ist ein Blatt aufgebaut:**

- **Kopf:** Raum, Name des Switches, Modell und – wenn bekannt – seine IP-Adresse.
- **Ports als Kästchen,** angeordnet wie am Gerät (bei zwei Reihen: ungerade oben, gerade unten). Die Farbe zeigt das Netz. Ein weißes Kästchen mit dickem Rand führt mehrere Netze (Uplink), schraffiert heißt abgeschaltet.
- **Tabelle:** Port, **Anschluss** (das Gerät aus dem Projekt), Netz am Port, weitere Netze (tagged) und Hinweise wie „geschützt“ oder „abgeschaltet“.
- **Legende** mit den Netzen, die an den Ports dieses Switches anliegen. Was nur über die Uplinks mitläuft, steht in der Übersicht.

Gut zu wissen:

- **Jedes Netz hat auf allen Blättern dieselbe Farbe** – die selbst gewählte oder die automatische (siehe [Farben der Netze](#farben-der-netze)). Name oder Nummer stehen immer dabei; die Blätter funktionieren also auch schwarz-weiß gedruckt.
- **Geräte so benennen, wie es auf dem Blatt stehen soll** („Pult FOH“, „DM7 Monitor“). Was dort steht, kommt direkt aus der Liste **Anschlüsse** der Rolle.
- **Uplinks mit vielen Netzen** bleiben lesbar: Statt dreißig Nummern steht dort „alle 31 anderen“, „alle außer 101, 111“ oder Bereiche wie „11–17, 21–27“.
- **Ist CNI gerade mit den Switchen verbunden,** stehen in der Übersicht zusätzlich die **Verbindungen** zwischen den Switchen – so, wie die Switche sie selbst melden – und bei jedem Uplink-Port, wohin er führt („zu Buehne-L, Port 9“).
- Hat ein Switch sehr viele benannte Ports, bekommt er ein zweites Blatt, statt dass die Schrift winzig wird.
- Geht auch **offline in der Android-App** – das PDF entsteht auf dem Gerät selbst.

![Übersicht mit Switchen, Netzen und Verbindungen](bilder/portbelegung-uebersicht.png)

Die **Geräteliste** ist für alle, die nur wissen wollen, wohin ihr Gerät gehört – alphabetisch, mit Switch, Port und Netz:

![Geräteliste von A bis Z](bilder/portbelegung-geraete.png)

Gespeichert wird wie beim Export: im Windows-Programm über „Speichern unter“, in der App über den Android-Dialog, im Browser als Download.

## Etiketten für Kabel und Ports

**Projekt → Etiketten** macht aus den Geräten, die du unter „Anschlüsse“ eingetragen hast, Etiketten: eines je Port mit Gerät – mit Gerätename, Switch und Port und dem Netz in seiner Farbe.

![Etiketten auf einem A4-Bogen](bilder/etiketten.png)

- **Umfang:** ganzes Projekt, ein Raum oder ein Switch.
- **Jedes Etikett zweimal** – für beide Enden des Kabels.
- **PDF speichern** – für A4-Etikettenbogen. Zur Wahl stehen 70 × 37 mm (24 je Blatt), 70 × 25,4 mm (33) und 52,5 × 29,7 mm (40). Bei einem angebrochenen Bogen trägst du ein, bei welchem Etikett es losgehen soll.
- **Liste (CSV) speichern** – Gerät, Switch, Port, Netz, VLAN, Raum. Die liest das Programm eines Etikettendruckers mit Band ein, ebenso Excel.
- Beim Drucken **„Tatsächliche Größe“ bzw. 100 %** wählen, nicht „an Seite anpassen“ – sonst verrutschen die Etiketten. Am besten erst ein Blatt Papier drucken und gegen den Bogen halten.
- Abgeschaltete Ports und Ports ohne Namen bekommen kein Etikett.
- Geht auch offline in der Android-App.

## Offline planen mit der Android-App

Die App kann Projekte **ohne Verbindung** anlegen – mit VLANs, Rollen und Räumen.

- Als Vorlage dienen eure Standard-Configs: Sie kommen automatisch aufs Handy, sobald die App einmal mit CNI verbunden war (nur VLANs und Portbelegung, keine Passwörter). Oder du lädst eine Config-Datei direkt in der App („Vorlagen auf dem Handy“).
- Vor Ort: mit CNI verbinden, im Reiter **Projekt** bei „Projekte auf diesem Handy“ auf **Hierher übertragen** tippen, dann wie oben suchen, zuweisen und aufspielen.

## Projekte zwischen Rechnern austauschen

**Export** speichert das Projekt als Datei (im Windows-Programm über „Speichern unter“, in der App über den Android-Dialog, im Browser als Download), **Import** lädt es auf einem anderen Rechner oder Pi. So könnt ihr ein Projekt im Büro am Laptop planen und vor Ort auf dem Pi verwenden.

Weiter: [9. Standard-Configs und Zurücksetzen →](09-standard-configs.md)
