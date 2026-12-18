# 5. Netz und Clients

[← Handbuch](README.md)

## Netz → Übersicht

Jeder Switch ist eine dunkle Frontplatte mit seinem Namen auf einem Beschriftungsband, nach Räumen gruppiert. Die Frontplatten sehen in heller und dunkler Darstellung gleich aus – so haben die Farben der Netze überall denselben Ton.

![Switch-Übersicht](bilder/netz-switche.png)

| Was du siehst | Bedeutung |
|---|---|
| Kopfzeile (Name, IP, Pfeil) | **antippen** öffnet die VLANs und Ports dieses Switches |
| Punkt neben der IP | grün = erreichbar, rot = nicht erreichbar |
| Kennzeichen neben der IP | Switch-Typ, wenn es kein Aruba ist (Netgear, TP-Link, „HP 1810 · nur Web“) |
| Ports 11/28 | 11 von 28 Ports haben Link |
| Clients | Geräte an den Ports (ohne Uplinks) |
| max. % | Auslastung des am stärksten belasteten Ports |
| „PTP an“ (Netgear) | Zustand der PTP-Transparent-Clock, siehe [Kapitel 7](07-igmp-ptp-funktionen.md#ptp-beim-netgear) |
| Kurve | Durchsatz des ganzen Switches, Eingang und Ausgang. Ob CNI in **bit/s** oder **Byte/s** anzeigt, stellst du einmal unter **System → Allgemein → Anzeige** ein – das gilt für alle Kurven und Zahlen |
| Ports | ein Feld pro Port, angeordnet wie am Gerät: zwei Reihen, ungerade oben, gerade unten; SFP-Schächte rund und etwas abgesetzt, Trunks dahinter. Switche mit mehr als 30 Ports umbrechen stattdessen. |

**Ports:**

- **Netz | Auslastung** (oben rechts) stellt um, was die Farbe der Ports bedeutet. CNI merkt sich die Wahl.
- **Netz:** Jeder Port hat die Farbe seines Netzes, wie auf der Karte und in der VLAN-Matrix. Weiß = mehrere Netze auf dem Port (Uplink), blass = kein Link. Unter den Switchen steht, welche Farbe welches Netz ist.
- **Auslastung:** grün unter 30 %, orange unter 70 %, rot ab 70 %. Nur ein Rand ohne Fläche = kein Link.
- Heller Rahmen um den Port = Uplink (Verbindung zu einem anderen Switch).
- **Roter Rahmen** = auf dem Port steigen die Fehler (Kabel, Stecker oder Gegenstelle prüfen) – in der Übersicht, auf der Karte und im Monitor.
- Kleines Schloss = Port ist gesperrt (siehe [Ports sperren](06-vlans-und-ports.md#ports-sperren)).
- Rot schraffiert = Port ist abgeschaltet.
- **Antippen** öffnet die Port-Details (siehe [VLANs und Ports](06-vlans-und-ports.md#port-details)).

Meldet ein Switch Probleme, steht das direkt auf seiner Frontplatte (z. B. „1 Port(s) mit Fehlern“, „SSH: …“).

**Kompakt** (oben rechts) zeigt nur die Frontplatten – ohne Kurven und Zahlen. So passen viele Switche auf einen Bildschirm; was nicht stimmt (nicht erreichbar, Fehler), steht trotzdem da. CNI merkt sich die Wahl.

### Systemcheck vor der Show

**Systemcheck** (oben rechts) liest alle Switche einmal frisch und geht durch, was vor der Show stimmen muss:

![Systemcheck](bilder/systemcheck.png)

| Prüfung | Was CNI ansieht |
|---|---|
| Switche erreichbar | Antworten alle? Klappt die Anmeldung per SSH? |
| Verbindungen zwischen den Switchen | Stehen alle? Läuft eine langsamer als 1 Gbit/s? |
| Gleiche Netze an beiden Enden | Fehlt auf einer Verbindung ein Netz, das der Switch dahinter benutzt? Liegt das Management-VLAN überall an? Führt nur eine Seite zusätzliche Netze, ist das ein Hinweis, kein Fehler – bei kleinen Switchen am Rand ist das üblich |
| IGMP | In jedem Netz mit IGMP ein Querier? Überall gleich eingestellt? |
| Fehler auf Ports | Steigen irgendwo die Fehlerzähler? |
| Geschwindigkeit der Ports | Ports mit nur 10 Mbit/s (meist ein defektes Kabel); Ports mit 100 Mbit/s als Hinweis |
| Doppelte IP-Adressen | Benutzen zwei Geräte dieselbe Adresse? |
| Firmware | Haben gleiche Switche denselben Stand? Abweichungen sind ein Hinweis, kein Fehler |
| Meldungen | offene und quittierte |
| Vorgemerkte Änderungen | noch nicht angewendet? |

Grüner Haken = in Ordnung, **i** = Hinweis, **!** = ansehen, **✕** = Fehler. Jede genannte Stelle kannst du antippen – CNI springt zum Switch bzw. Port. Der Check liest nur; am Netz ändert er nichts. Was er nicht weiß: ob die Netze so gewollt sind – das weiß nur dein Projekt.

## Show-Monitor (Vollbild)

Für die Show: **Netz → Übersicht → Monitor** (oben rechts). Alles auf einen Blick, groß und dunkel, ohne Menüs – zum Beispiel auf einem zweiten Bildschirm an FOH.

![Show-Monitor](bilder/monitor.png)

- **Oben:** Gesamtzustand in einem Wort („Alles in Ordnung“, „1 Hinweis“, „2 Störungen“), erreichbare Switche, Clients, Gesamtdurchsatz und die Uhrzeit. Der farbige Rand links wird gelb bzw. rot, wenn etwas ist.
- **Darunter:** alle offenen Meldungen mit Text und seit wann. Quittierte Meldungen stehen hier nicht mehr (siehe [Meldungen](10-dhcp-und-meldungen.md#meldungen)).
- **Eine Kachel pro Switch**, nach Raum und Name sortiert (farbiger Rand = Raum): Durchsatz, höchste Auslastung, Verlauf, Ports als Kästchen (Farbe = Auslastung, Rahmen = Uplink, rot umrandet = Fehler, dunkel = kein Link), PTP beim Netgear. Hat ein Switch ein Problem, ist seine Kachel gelb bzw. rot umrandet und nennt es.
- **Kachel antippen** springt zu Ports & VLANs dieses Switches.
- **Vollbild** an/aus mit dem Knopf oder der Taste **F**, **Esc** beendet erst das Vollbild, dann den Monitor. **Hell** schaltet für Tageslicht um.
- Direkt aufrufen: `http://<CNI>:8080/#monitor` – praktisch für einen eigenen Bildschirm oder Browser, der nur den Monitor zeigt.
- Der Bildschirm bleibt an, solange der Monitor läuft (Android-App und Browser, die das unterstützen).

## Netz → Karte

Alle Switche mit ihren Verbindungen, die CNI per LLDP erkennt.

![Karte mit Verbindungen](bilder/netz-karte.png)

- **Auslastung | Geschwindigkeit | Netz** (oben rechts): Die Ports zeigen die Auslastung (Farbe), die ausgehandelte Geschwindigkeit (10M, 100M, 1G, 2,5G, 10G …) oder ihr Netz. „Geschwindigkeit“ ist praktisch, um Kabel zu finden, die nur mit 100 Mbit laufen: Jede Stufe hat ihre Farbe – rot 10M, bernstein 100M, grün 1G, türkis 2,5–5G, violett ab 10G – und die Zahl steht im Port.
- **Netz:** Jeder Port hat die Farbe seines Netzes – dieselbe wie in der VLAN-Matrix, der Clientliste und auf der Portbelegung (siehe [Farben der Netze](08-projekte.md#farben-der-netze)). Weiß mit dunklem Rand heißt: mehrere Netze auf dem Port (Uplink). Blasse Ports sind gerade getrennt. Darüber steht, welche Farbe welches Netz ist.

![Karte in der Ansicht „Netz“](bilder/netz-karte-netze.png)

- **Linien:** Stärke = Geschwindigkeit, Farbe = Auslastung, gestrichelt = getrennt, doppelt = Trunk (mehrere Kabel gebündelt).
- **Wo steckt das Kabel?** Jede Linie beginnt direkt unter (oder über) dem Port, an dem das Kabel steckt. Das kleine Kästchen am Linienende nennt den Port, z. B. `25` oder `Trk1`. Die Beschriftung in der Mitte zeigt beide Ports und den Wert, z. B. `25⇄9 0.3 %` – wird es eng, steht dort nur der Wert.
- **Linien führen um die Switche herum,** nie durch sie hindurch, und jede bekommt nach Möglichkeit ihre eigene Spur. Kreuzen sich zwei Linien, laufen sie möglichst gerade durch – Knicke an Kreuzungen vermeidet CNI, damit nichts wie eine Abzweigung aussieht.
- **Hervorheben:** Mit der Maus auf eine Linie, ihre Beschriftung oder einen verbundenen Port zeigen – dann treten diese Linie und die beiden Ports hervor, alles andere wird blass. Antippen bzw. Klicken zeigt Ports, Geschwindigkeit und Datenrate als Meldung.
- **Ports:** Mit der Maus auf einen Port zeigen – CNI zeigt Geschwindigkeit, Auslastung, Portname und **was dranhängt**: das angeschlossene Gerät mit IP und VLAN bzw. bei Uplinks den Switch und Port gegenüber. **Klick auf den Port** öffnet die Port-Einstellungen wie in der Switch-Übersicht (Name, VLANs, an/aus, sperren, Live-Traffic). Klick daneben auf die Kachel zeigt wie bisher die Übersicht des Switches.
- **Switch antippen** öffnet ein Fenster mit Raum, Verbindungen und angeschlossenen Geräten. Der **Stift ✎** neben dem Namen [benennt den Switch um](06-vlans-und-ports.md#einen-switch-benennen).
- **Kompakt | Frontplatten** (neben dem Suchfeld, am Handy darunter): Am Handy ist **Kompakt** voreingestellt, am PC die großen Frontplatten. CNI merkt sich deine Wahl. In den Frontplatten am Handy stehen die Switche untereinander, die Linien laufen in einer Gasse am rechten Rand.

### Kompakt-Ansicht

![Karte kompakt am Handy](bilder/karte-kompakt.png)

- **Eine Zeile je Switch:** Name, IP und Modell, die Zahl der Geräte und die höchste Auslastung. Die **Mini-Frontplatte** zeigt alle Ports als kleine Kästchen ohne Nummern, wie am Gerät angeordnet (ungerade oben) – in der Farbe, die oben gewählt ist (Auslastung, Geschwindigkeit oder Netz). Uplinks haben einen hellen Rand, Ports mit steigenden Fehlern einen roten.
- **Verbindungen** stehen als Chips in der Zeile, z. B. `25 ⇄ Buehne-R 26 · 9,6 %`: eigener Port, Switch und Port gegenüber, Auslastung (bzw. Geschwindigkeit).
- **Linien** laufen in einer Gasse links: von einem Chip zum passenden Chip im anderen Switch. Kurze Verbindungen liegen innen, lange außen. Farbe, Stärke, gestrichelt und doppelt bedeuten dasselbe wie in der großen Karte.
- **Chip antippen** springt zum Switch am anderen Ende; die Linie dazu wird kurz hervorgehoben. **Zeile antippen** öffnet den Switch.
- Die lange Liste aller Verbindungen steht zugeklappt unter **Alle Verbindungen als Liste**.
- **Finden:** Gerät, IP, MAC, Switch oder Raum eintippen – CNI zeigt, an welchem Switch und Port es hängt.
- **Räume:** Jeder Raum ist ein farbiges Band über seine Switche, mit dem Namen am Anfang. Die Switche aller Räume stehen dicht nebeneinander; passt ein Raum nicht mehr in die Zeile, geht sein Band in der nächsten weiter (dort steht „↳ Raumname“). So entstehen keine leeren Flächen, wenn ein Raum viele Switche hat und andere nur einen.
- **Räume bearbeiten:** Räume anlegen (z. B. FOH-Platz, Bühne links) und Switche zuordnen – siehe unten. Die Räume gelten auch für die Übersicht.
- **Nachbar** (gestrichelter Rahmen): Switche, die CNI nicht verwaltet, aber per LLDP gefunden hat. CNI liest sie nur mit – so siehst du auch Geräte dahinter.

### Räume bearbeiten und Switche sortieren

**Räume bearbeiten** (neben dem Suchfeld, am Handy darunter) schaltet die Karte zum Einrichten um. **Fertig** beendet es.

![Räume bearbeiten: zwei Switche ausgewählt](bilder/karte-raeume.png)

- **Raum anlegen:** Name tippen, **Enter** – das Feld bleibt aktiv, du kannst gleich den nächsten tippen. Farbe, Name und Reihenfolge der Räume änderst du in derselben Karte.
- **Switch ziehen** (mit der Maus): innerhalb eines Raums = **sortieren**, in einen anderen Raum = **zuordnen**. Ein oranger Strich zeigt, wo er landet. Auf **+ Neuer Raum** gezogen, fragt CNI nach dem Namen und legt den Raum an.
- **Mehrere auf einmal:** mit **Umschalt (Shift)** oder Strg anklicken – oder mit der Maus auf freier Fläche einen **Rahmen aufziehen**. Zieht man einen der ausgewählten, kommen alle mit. Oder in der Leiste über der Karte einen Raum wählen bzw. **+ Neuer Raum**. **Esc** oder ein Klick ins Leere hebt die Auswahl auf.
- **Am Handy** wird nicht gezogen: Switche antippen (mehrere nacheinander), dann in der Leiste den Raum wählen oder einen neuen anlegen.
- Die Reihenfolge, die du ziehst, merkt sich CNI – auf der Karte und in der Übersicht. Was du nie gezogen hast, steht wie bisher nach der Verkabelung.
- Am Switch ändert das alles nichts; es ordnet nur die Anzeige.

## Netz → Spanning Tree, PoE, Glasfaser

Drei Ansichten für die Fehlersuche. CNI liest die Werte alle 30 Sekunden von den Switchen; **Neu einlesen** im Reiter Switche liest sofort. Dieselben Werte stehen für jeden einzelnen Switch auch unter **Switche → Ports** in der Karte **Diagnose**.

Welche Werte ein Switch herausgibt, hängt vom Hersteller ab. Fehlt etwas, steht dort „keine Daten“ oder „nennt der Switch nicht“ – CNI erfindet nichts dazu.

### Spanning Tree

![Spanning Tree](bilder/spanning-tree.png)

Spanning Tree sorgt dafür, dass ein Ring keine Schleife wird: Eine Strecke bleibt als Reserve geschlossen und öffnet erst, wenn eine andere ausfällt.

- **Oben** steht, wer die **Root Bridge** ist (der Switch, nach dem sich alle Wege richten), welche Ports gerade **blockiert** sind und wie oft sich die Wege in der letzten Stunde geändert haben.
- **Wege zur Root Bridge:** Jeder Switch steht unter dem, über den er die Root Bridge erreicht – mit Port und Pfadkosten. Blockierte Strecken stehen als **Reserve-Weg** dabei.
- **Frontplatten:** jeder Port in der Farbe seiner Rolle – weiß der Root-Port, grün weiter zum nächsten Switch, grau ein Endgerät, gelb gestreift blockiert. Port antippen zeigt Rolle, Pfadkosten und ob er als Edge-Port arbeitet.

Worauf CNI hinweist:

- **Viele Topologie-Änderungen** (ab 5 in einer Stunde): Irgendwo fällt ein Link immer wieder ab oder es wird umgesteckt. Bei jeder Änderung leeren alle Switche kurz ihre Adresstabellen – das kann Ton und Licht stören.
- **Endgerät ohne Edge-Port** (oranger Rahmen): Ein- und Ausstecken dort löst jedes Mal eine Topologie-Änderung im ganzen Netz aus.
- **Fremde Root Bridge:** Die Root Bridge ist ein Switch, den CNI nicht verwaltet – dann bestimmt ein fremder Switch die Wege.
- **Verschiedene Root Bridges:** Das Netz ist geteilt oder Spanning Tree läuft nicht überall.

CNI zeigt Spanning Tree nur an. Priorität und Edge-Ports stellst du am Switch ein.

### PoE

![PoE](bilder/poe.png)

Für jeden Switch mit PoE: wie viel Strom gezogen wird, wie groß das Budget ist und was an jedem Port hängt.

- **Balken:** grün ist, was gerade gezogen wird. Gestreift ist, was der Switch zusätzlich **reserviert** hat – manche Switche halten für jedes Gerät die volle Leistung seiner Klasse frei („nach Klasse verteilt“). Dann kann das Budget fast voll sein, obwohl wenig gezogen wird, und ein weiteres Gerät bekommt keinen Strom.
- **Zeilen:** je PoE-Port das Gerät, seine Klasse und die Leistung jetzt. Antippen zeigt Spannung, Strom und Vorrang.

**PoE neu starten:** Im Fenster eines Ports schaltet **PoE neu starten …** den Strom an diesem einen Port für etwa 5 Sekunden aus und wieder ein – das Gerät dort startet neu, ohne dass jemand zum Stecker laufen muss. CNI fragt vorher nach und speichert am Switch nichts.

- An **gesperrten** Ports und an **Uplinks** bzw. dem Port zum CNI-Rechner macht CNI das nicht: Hängt dort ein Switch oder CNI selbst dran, käme CNI nach dem Ausschalten womöglich nicht mehr an den Switch.
- Geht bei Aruba, Netgear und TP-Link über die Kommandozeile, beim Universal-Treiber per SNMP (wenn der Schreibtest geklappt hat). Beim HP 1810 nur in dessen Weboberfläche.

### Glasfaser

![Glasfaser](bilder/glasfaser.png)

SFP-Module messen selbst, wie viel Licht sie senden und empfangen (DDM bzw. DOM). CNI zeigt je Strecke beide Enden – die Gegenseite findet es über LLDP.

- **Skala:** Der Strich ist der Empfangspegel jetzt, in dBm. Grün ist in Ordnung, gelb der Warnbereich, rot der Alarmbereich – die Grenzen meldet jedes Modul selbst.
- **Pegel gefallen:** CNI merkt sich den Empfangspegel bis zu zwölf Stunden (solange es läuft). Liegt er 3 dB oder mehr unter dem besten Wert, meldet CNI das – auch wenn die Warngrenze des Moduls noch nicht erreicht ist. Ist nur eine Richtung betroffen, liegt es an dieser einen Faser oder ihrem Stecker: verschmutzt, geknickt oder getreten.
- **Verlauf und Module:** Kurve des Empfangspegels, Typ und Sendepegel der Module, Temperatur und die **Dämpfung** der Strecke (Sendepegel der einen Seite minus Empfangspegel der anderen).
- **Reserve-Weg, blockiert:** Die Strecke ist optisch in Ordnung, Spanning Tree hält sie nur gerade geschlossen.
- **Keine Messwerte:** Nicht jedes Modul kann DDM, vor allem billige Fremdmodule. CNI sieht die Strecke dann nur vom anderen Ende.

## Netz → Aufnahme

Die Aufnahme schreibt über Stunden oder Tage mit, **welche Ports Link haben** und **wie viel über sie läuft** – zum Beispiel über eine Probe oder eine ganze Show. Danach siehst du, wo ein Link weg war und wie voll die Leitungen wurden.

**Starten:** **Netz → Aufnahme**, auf Wunsch einen Namen eintragen, **Aufnahme starten**. Solange sie läuft, zeigt ein roter Punkt oben im Kopf das auf jeder Seite; antippen führt zur Aufnahme. **Aufnahme beenden** hört auf – die Aufnahme bleibt unter **Frühere Aufnahmen**.

- Die Aufnahme läuft auf dem Gerät, auf dem CNI läuft (Pi oder PC) – auch wenn kein Browser offen ist – und geht nach einem Neustart weiter. Die Zeit dazwischen fehlt dann und steht als „keine Daten“ in der Auswertung.
- Sie liest nur und ändert nichts an den Switchen.
- Jeder Link-Wechsel wird sofort festgehalten, der Durchsatz je Port alle 30 Sekunden als Mittel und Spitze.
- Eine vergessene Aufnahme endet von selbst nach 14 Tagen oder 200 MB. Ein Tag mit rund 90 aktiven Ports braucht etwa 10 MB.

**Ansehen** (auch während sie läuft):

![Auswertung einer Aufnahme](bilder/aufnahme.png)

- **Kennzahlen:** Dauer, Ports mit Link, Link-Abbrüche, die höchste Auslastung und die Datenmenge, die Geräte ins Netz geschickt haben.
- **Gesamtdurchsatz:** eine Zeile für das ganze **Netzwerk** und eine je **Switch** – mit Datenmenge, Mittel und Spitze; Zeile antippen zeigt den Verlauf als Diagramm. **↓** ist, was an den Ports ankommt, **↑**, was sie abgeben.
  - *Netzwerk* zählt nur Ports, an denen Geräte hängen. Verbindungen zwischen Switchen zählen nicht mit, sonst wäre alles doppelt. Gibt das Netz mehr ab, als ankommt, ist das Verkehr an viele zugleich (Multicast, Broadcast).
  - *Switch* zählt alle seine Ports – also auch, was er nur weiterreicht. Gebündelte Ports (Trk1) zählen dabei nicht zusätzlich zu ihren einzelnen Ports.
  - Welche Ports zu anderen Switchen führen, erkennt CNI wie auf der Karte (über LLDP und viele Geräte dahinter). Wird ein Uplink nicht erkannt, zählt er fürs Netzwerk fälschlich mit.
- **Zeitstrahl:** jede Zeile ein Port, von links (Anfang) nach rechts (Ende). Je dunkler das Blau, desto höher die Auslastung (im dunklen Design: je heller). Ein **roter Strich** heißt kein Link, **Punkte** heißen keine Daten (Switch nicht erreichbar oder CNI lief nicht). Mit der Maus zeigen oder antippen nennt Zeit und Wert. Hinter dem Portnamen steht, wie oft der Link weg war.
- **Port-Verlauf:** Zeile, Ereignis oder Tabellenzeile antippen zeigt den Durchsatz dieses Ports über die ganze Aufnahme – mit Link-Zeit, Abbrüchen, Datenmenge, Mittel und Spitze.
- **Ereignisse:** jeder Link-Wechsel mit Uhrzeit, und wie lange der Link weg war. Auch: Switch nicht erreichbar / wieder da.
- **Ports:** Tabelle aller Ports mit Datenmenge, Mittel und Spitze, Auffälliges zuerst.
- **PDF-Bericht** speichert die Auswertung als PDF zum Ablegen oder Weitergeben: Kennzahlen, Gesamtdurchsatz mit dem Verlauf des Netzes, Zeitstrahl aller Ports, Ereignisse und die Ports-Tabelle. Den Bericht gibt es auch von einer Aufnahme, die noch läuft – er zeigt dann den Stand bis jetzt.
- **CSV Summen** (je Port, Switch und Netzwerk), **CSV Verlauf** und **CSV Ereignisse** laden die Aufnahme als Tabelle für Excel herunter. Der **Stift ✎** benennt sie um, **Löschen** entfernt sie.

Gut zu wissen: War ein Switch nicht erreichbar, zählt das nicht als Link-Abbruch seiner Ports – für diese Zeit gibt es einfach keine Daten. Bei sehr langen Aufnahmen dauert das Auswerten auf dem Pi einige Sekunden.

## Clients

Alle Geräte im Netz: CNI führt die MAC-Tabellen aller Switche zusammen.

![Clientliste](bilder/clients.png)

- **Suche:** Name, IP, MAC, Hersteller, Port oder Raum.
- **Namen vergeben:** den **Stift** hinter dem Namen antippen (am Rechner erscheint er, wenn die Maus auf der Zeile steht) und einen Namen eintippen. Er gilt sofort überall – Clientliste, Karte, Port-Details, Suche – und für alle, die dieses CNI benutzen. So bekommen auch Geräte mit fester IP einen Namen, die sich nie selbst vorstellen. **Eigenen Namen entfernen** nimmt ihn wieder weg.
- Der **Farbpunkt** vor dem VLAN ist die Farbe des Netzes – so siehst du auf einen Blick, wer im selben Netz hängt.
- **Nur direkt angeschlossene:** blendet Einträge auf Uplinks aus – so steht jedes Gerät nur einmal da, an seinem echten Port.
- **Sortieren** nach Port, IP, Name oder VLAN.
- **Doppelte IP-Adressen:** Haben zwei Geräte dieselbe Adresse, steht oben ein Hinweis und hinter der Adresse **doppelt**. Die Adresse im Hinweis antippen zeigt nur die betroffenen Geräte. CNI meldet es auch (siehe [Meldungen](10-dhcp-und-meldungen.md#meldungen)) – erst, wenn es bei zwei Prüfungen hintereinander so ist, denn beim Tauschen eines Geräts steht die alte MAC-Adresse noch kurz in den Tabellen der Switche. Erkennen kann CNI das nur bei Geräten, deren IP es kennt (siehe unten).
- Der **Hersteller** kommt aus der MAC-Adresse.
- **Gerät antippen:** Die Karte öffnet sich und zeigt, wo es steckt – sein Switch ist hervorgehoben, der Port blinkt orange, oben steht Gerät, Switch, Port und Raum (mit Knopf zu den Port-Details). Nach 5 Sekunden blendet die Markierung in einer Sekunde weich aus – die Karte bleibt dabei an derselben Stelle. ✕ nimmt sie sofort weg.

![Gerät auf der Karte](bilder/client-auf-karte.png)

**Woher kommen die IP-Adressen?** Aus den ARP-Tabellen der Switche, aus dem DHCP-Server des Pi und aus dem Mithören am Port des CNI-Rechners. Damit IPs aus den Show-VLANs erscheinen, muss der Port zum CNI-Rechner in diesen VLANs **tagged** sein (eine eigene IP im VLAN braucht der Rechner nicht). Am Windows-Laptop klappt das nur, wenn der Laptop selbst in diesen VLANs hängt.

Ein Switch kennt nur IPs aus VLANs, in denen er selbst eine Adresse hat – meist nur das Management-VLAN. Eine „ARP-Liste aller VLANs“ gibt es auf einem Switch wie dem Aruba 2530 deshalb nicht; alle VLANs sieht nur ein Rechner, der sie tagged bekommt (der Pi am Trunk).

**Woher kommen die Namen?** In dieser Reihenfolge:

1. Namen, die du in der Clientliste vergeben hast (Stift), dann die Geräteliste in der `config.yaml` (`known_devices`) und der DHCP-Server des Pi,
2. LLDP (Geräte, die sich dem Switch vorstellen),
3. **mitgehört am Pi:** Viele Geräte nennen ihren Namen von selbst im Netz. Der Pi liest das in allen VLANs mit, die sein Port tagged führt – er sendet dabei nichts. Hinter dem Namen steht klein, woher er stammt:
   - **Art-Net** – Kurzname eines Art-Net-Geräts (aus seiner Antwort auf die Suche eines Pults, sofern sie als Broadcast kommt),
   - **mDNS** – „Name.local“: Dante-Geräte, Apple, Drucker, viele Pulte,
   - **DHCP** – der Rechnername aus der DHCP-Anfrage, auch wenn ein anderer DHCP-Server antwortet.

Ein Gerät erscheint so erst mit Namen, wenn es sich das nächste Mal meldet – nach dem Start von CNI kann das ein paar Minuten dauern. Geräte mit fester IP, die sich nie vorstellen, bleiben ohne Namen: Die trägst du in die eigene Liste ein. Am Windows-Laptop gibt es das Mithören nicht.

Hängt ein Gerät hinter einem Switch, den CNI nicht verwaltet, steht dort der Nachbar-Switch mit seinem Port bzw. „→ hinter …“.

Weiter: [6. VLANs und Ports →](06-vlans-und-ports.md)
