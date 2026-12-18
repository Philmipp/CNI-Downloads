# 1. Überblick

[← Handbuch](README.md)

## Woher CNI kommt

CNI ist aus der Praxis entstanden. Ein Veranstaltungstechniker, der für Produktionen Licht-, Ton- und Netzwerksysteme aufbaut, wollte die Switche seines Netzwerkrings nicht mehr einzeln einstellen. Für jeden Job dieselben Netze – Dante, Lichtnetz, Video, Intercom … – auf gut einem Dutzend Switchen zu verteilen, Port für Port in der Weboberfläche oder auf der Konsole, kostet Zeit und geht leicht schief.

Die erste Idee war ein Raspberry Pi im Management-VLAN, der alle Switche gleichzeitig einstellt. Daraus ist Schritt für Schritt ein Werkzeug geworden, das die Switche auch überwacht, die Vorbereitung im Büro abnimmt und die Portbelegung zum Aufhängen druckt. Dazu kamen ein Windows-Programm und eine Android-App. Angefangen hat es mit Aruba 2530; weil inzwischen auch Switche anderer Hersteller dazugehören, heißt es bewusst neutral: **Central Network Interface**.

Programmiert wurde CNI mit Hilfe einer KI (Claude von Anthropic): Der Techniker beschreibt, was er bei der Arbeit braucht, und probiert es aus; die KI schreibt Programm, Tests und dieses Handbuch. Was davon schon im echten Einsatz lief und was nicht, steht unten unter [Stand](#stand-was-erprobt-ist).

## Wofür CNI gedacht ist

- **Für Netze von Produktionen und Veranstaltungen:** eine Handvoll bis ein paar Dutzend Switche, die für jeden Job anders eingestellt werden, mit getrennten Netzen (VLANs) für Ton, Licht, Video, Intercom und Büro.
- **Für Leute, die Veranstaltungstechnik machen** und das Netz mit aufbauen – nicht für Netzwerk-Administratoren. Deshalb einfache Worte, überall eine Vorschau und ein Schutz davor, sich selbst auszusperren.
- **Für den ganzen Ablauf eines Jobs:**
  1. **Vorher** im Büro oder am Handy planen: welche Netze, welcher Switch wohin, welches Gerät an welchen Port.
  2. **Beim Aufbau** die Switche suchen, zuweisen und alles auf einmal aufspielen; die Portbelegung ans Rack hängen.
  3. **Während der Show** sehen, ob alles läuft, und Fehler gemeldet bekommen.
  4. **Danach** die Switche wieder auf euren Standard zurücksetzen.

**Wofür nicht:**

- CNI ist kein Router, keine Firewall und kein WLAN-Controller. Es stellt Switche ein und schaut ihnen zu.
- Es ersetzt kein Netzwerk-Management für feste Firmen- oder Hausnetze.
- Es stellt an einem Switch nur ein, was in diesem Handbuch steht. Alles andere bleibt, wie es ist.
- Es gehört ins Show-Netz, nicht ins Internet: Die Oberfläche ist für Leute gedacht, die vor Ort im selben Netz sind.
- Es ist ein Werkzeug von Technikern für Techniker, kein Produkt mit Garantie oder Hotline.

## Was CNI kann

**Sehen, was im Netz los ist**

- **Überwachen:** Status, Laufzeit und Auslastung jedes Ports, Durchsatz-Verlauf, Fehlerzähler, Geschwindigkeit der Links (100M, 1G, 10G …).
- **Karte:** die Verbindungen zwischen den Switchen, von Port zu Port, mit Auslastung.
- **Finden:** welches Gerät an welchem Switch und Port steckt, in welchem VLAN, mit welcher IP und welchem Namen.
- **Melden:** Switch weg, Uplink getrennt, Port-Fehler, kein IGMP-Querier, doppelte IP-Adresse – oben in der Leiste, auf Wunsch als Push aufs Handy, im Windows-Programm auch als Windows-Benachrichtigung.
- **Switche melden selbst:** Schicken die Switche ihre Meldungen an CNI (Syslog), kommt „Link weg“ sofort an, und Loop, Lüfter, Netzteil und PoE-Fehler meldet CNI weiter ([Kapitel 10](10-dhcp-und-meldungen.md#switche-melden-selbst)).
- **Nur ansehen:** ein eigener Zugang für Kollegen, FOH oder einen Bildschirm – Übersicht, Karte, Fronten der Switche, PoE und Glasfaser, ohne etwas ändern zu können ([Kapitel 10](10-dhcp-und-meldungen.md#zugang-nur-zum-ansehen)).
- **Firmware-Übersicht:** welcher Switch welchen Stand hat und wer von den übrigen desselben Modells abweicht.
- **Show-Monitor:** alle Switche, Meldungen und Durchsatz im Vollbild – für einen Bildschirm an FOH während der Show.

**Switche einstellen**

- **VLANs und Ports:** VLANs anlegen, Ports untagged/tagged zuweisen, Portnamen, Ports an/aus – auf allen Switchen in einer Oberfläche, mit Vorschau der Befehle.
- **Multicast und Timing:** IGMP-Snooping und Querier (Aruba), PTP-Transparent-Clock (Netgear).
- **Switch-Funktionen (Aruba):** Loop-Schutz, Port-Spiegelung für Wireshark, EEE aus, Dante-QoS, DHCP-Snooping.
- **Ganzen Switch steuern:** Config sichern und ansehen, neu einlesen, neu starten.
- **Ports sperren:** einzelne Ports vor versehentlichen Änderungen schützen, am Switch und im Projekt.
- **Farben für Netze:** Jedes VLAN hat überall dieselbe Farbe – auf den Frontplatten, in Matrix, Clientliste, Karte, Planung und Portbelegung. Auf Wunsch eure eigenen ([Kapitel 8](08-projekte.md#farben-der-netze)).

**Planen und dokumentieren**

- **Vorplanen:** Projekt mit VLANs und Switch-Rollen im Büro oder offline auf dem Handy planen – auch, welches Gerät an welchen Port kommt –, vor Ort Switche zuweisen und alles auf einmal aufspielen.
- **Portbelegung ausdrucken:** aus dem Projekt ein PDF mit einem Blatt pro Switch – welcher Port in welchem Netz ist und was dort angeschlossen wird. Dazu eine Geräteliste von A bis Z: „Du hast das DM7? Dann an den Port, an dem DM7 steht.“ Zum Aufhängen am Rack ([Kapitel 8](08-projekte.md#portbelegung-als-pdf)).
- **Etiketten:** aus dem Projekt ein PDF für A4-Etikettenbogen oder eine Liste für den Etikettendrucker – Gerät, Switch, Port und Netz.

**Aufräumen und absichern**

- **Zurücksetzen:** Switche nach der Produktion auf eure Standard-Config bringen – IPs und Hostname bleiben erhalten.
- **Backups:** Vor jeder Änderung sichert CNI die laufende Config des Switches. Zwei Stände lassen sich vergleichen.
- **Rückgängig:** Ein Aufspielen zurücknehmen – CNI merkt sich den Stand davor und zeigt die Befehle zurück erst in der Vorschau ([Kapitel 6](06-vlans-und-ports.md#rückgängig)).
- **Stromausfall:** CNI schreibt seine Dateien so, dass ein gezogener Stecker am Pi sie nicht zerstört ([Kapitel 10](10-dhcp-und-meldungen.md#wenn-dem-pi-der-strom-wegbleibt)).
- **CNI sichern:** Projekte, Standard-Configs, Einstellungen und Switch-Liste in einer Datei – für den Ersatz-Pi (ohne Passwörter).
- **Spanning Tree, PoE, Glasfaser:** wer die Root Bridge ist und welche Ports blockieren, PoE-Budget und Verbrauch je Port (mit Neustart eines Ports), Sende- und Empfangspegel der SFP-Module mit Verlauf ([Kapitel 5](05-netz-und-clients.md#netz--spanning-tree-poe-glasfaser))
- **Aufnahme:** über Stunden oder Tage mitschreiben, welche Ports Link haben und wie voll sie sind – mit Zeitstrahl, Link-Abbrüchen und CSV für Excel
- **Raspberry Pi einstellen:** Adresse des Netzwerk-Ports, eigenes WLAN, zweites Netz über USB-Netzwerkadapter oder ein vorhandenes WLAN, Uhrzeit und Neustart in der Oberfläche statt auf der Kommandozeile ([Kapitel 10](10-dhcp-und-meldungen.md#einstellungen-des-raspberry-pi)).

## Wo CNI läuft

| | Wofür | Besonderheiten |
|---|---|---|
| **Raspberry Pi** | Dauerhaft im Rack / Netzwerkkoffer | Läuft rund um die Uhr, eigenes WLAN fürs Handy, kann DHCP-Server sein, Bedienung im Browser, in der App oder aus dem Windows-Programm |
| **Windows-Programm** | Am FOH- oder Netzwerk-Laptop | Eigenes Fenster, Updates mit einem Klick, Demo-Modus. Arbeitet selbst mit den Switchen – oder bedient einen Pi im Netz ([Kapitel 2](02-installation.md)) |
| **Android-App** | Fernbedienung, Offline-Planung, Push-Meldungen | CNI selbst läuft auf Pi oder Laptop; die App verbindet sich damit |

Alle drei haben dieselbe Oberfläche und dieselbe Versionsnummer.

## Welche Switche

CNI erkennt den Switch-Typ automatisch. Je nach Typ kann es unterschiedlich viel:

| Switch | Anzeigen | VLANs, Ports, Namen | Weiteres |
|---|---|---|---|
| **Aruba 2530** (8G, 24G, 48G …) | ja | ja, per SSH | Bündel (LAG), IGMP, IP/QoS/Jumbo pro VLAN, Switch-Funktionen, Standard-Config, Neustart |
| **Netgear M4250 / M4350** (GSM4212P, M4250-26G4XF-PoE+, M4350-24F4V …) | ja | ja, per SSH | Bündel (LAG), PTP (Transparent Clock), Neustart |
| **TP-Link TL-SX3206HPP** (JetStream/Omada) | ja | ja, per SSH | Bündel (LAG), Neustart |
| **HP 1810G-24 / 1810-8G** | ja | **Schrittliste** für die Weboberfläche | – (der 1810 hat keine Kommandozeile) |
| **Jeder andere Switch mit SNMP** (Gerätetyp „Universal“) | ja (Ports, Traffic, Fehler, Clients, VLANs, LLDP-Karte, Meldungen) | **per SNMP**, wenn der Schreibtest klappt – sonst Schrittliste | – (IGMP, QoS, PTP … sind nicht standardisiert) |

Andere Switche, die CNI per LLDP als Nachbarn findet, zeigt es als „Nachbar“ mit an (nur lesend).

## Wie CNI mit den Switchen spricht

- **SNMP (lesend):** Alle paar Sekunden Ports, VLANs, MAC-Tabellen, LLDP-Nachbarn; jede Sekunde die Bytezähler für die Auslastung.
- **SSH (schreibend):** Nur wenn du Änderungen anwendest oder einen Switch neu startest – plus alle zwei Minuten ein Blick in die laufende Config (IGMP, Switch-Funktionen, PTP).
- **TFTP:** Nur beim Zurücksetzen auf eine Standard-Config.

Der Rechner mit CNI muss die Switche also im Management-VLAN erreichen können (siehe [Switche vorbereiten](03-switches-vorbereiten.md)).

## Aufbau der Oberfläche

| Bereich | Unterseiten | Was du dort machst |
|---|---|---|
| **Netz** | Übersicht · Karte · Spanning Tree · PoE · Glasfaser · Aufnahme · **Monitor** | Status aller Switche als Frontplatten, Verbindungen, Auslastung, Geschwindigkeit, Netz je Port, Räume; Root Bridge und blockierte Ports, PoE-Budget und Verbrauch, Pegel der Glasfaser-Module; Show-Monitor im Vollbild |
| **Switche** | Ports · IGMP | Alles, was du an den laufenden Switchen einstellst: Port-/VLAN-Matrix, VLAN-Einstellungen, Switch-Funktionen, PTP, Multicast, Config sichern, Switch neu starten |
| **Clients** | – | Alle Geräte im Netz mit Switch, Port, VLAN, IP, Hersteller |
| **Projekt** | – | Vorplanung, Switche suchen und Rollen zuweisen, Portbelegung als PDF, Etiketten |
| **System** | Allgemein · Switche · DHCP · Standard · Backups · Pi | Darstellung, Updates, Meldungen · Zugangsdaten und Switch-Liste · DHCP-Server · Standard-Configs · Backups · Adresse, WLAN und Uhr des Raspberry Pi (nur dort) |

Dazu kommt die Seite **Änderungen**: Sobald etwas vorgemerkt ist, erscheint unten eine Leiste mit **Prüfen** – dort prüfst du die Befehle und wendest sie an. Einen Reiter hat sie nicht.

Am Handy sitzen diese Bereiche als Leiste mit Zeichen unten, am großen Bildschirm als Reiter oben (umstellbar unter **System → Allgemein → Navigation**).

Jeder Switch erscheint als dunkle **Frontplatte** mit seinem Namen auf einem Beschriftungsband – in der Übersicht, auf der Karte, über der VLAN-Matrix und im Projekt. Farbe bedeutet in CNI immer ein Netz oder einen Zustand.

Die **Lupe** oben rechts (oder die Taste **/**) sucht überall: Gerät, IP, MAC, Switch oder Portname eintippen – CNI springt zur Stelle (Gerät → Karte, der Port blinkt · Switch → seine Ports · Portname → das Fenster des Ports).

Oben rechts siehst du immer, wie viele Switche erreichbar sind, und eine Sprechblase mit der Zahl der offenen Meldungen (quittierte zählen nicht mit). Unten erscheint eine Leiste, sobald Änderungen vorgemerkt sind.

Hell/Dunkel stellst du unter **System → Allgemein → Anzeige** ein („System“ folgt Windows bzw. Android).

## Stand: was erprobt ist

CNI wird laufend weitergebaut. Jede Änderung läuft durch automatische Tests und durch die Demo mit acht simulierten Switchen. Das ersetzt aber nicht den Einsatz an echten Geräten, deshalb hier offen, was wo gelaufen ist:

| | Stand |
|---|---|
| **Aruba 2530:** anzeigen, VLANs und Ports umstellen, auf die Standard-Config zurücksetzen, neu starten, Identifizieren | an echten Switchen erprobt |
| **TP-Link:** anzeigen, VLANs und Ports umstellen | an echten Switchen erprobt |
| **HP 1810:** anzeigen und die Schrittliste für seine Weboberfläche | an echten Switchen erprobt |
| **Netgear M4250 und M4350, „Universal“ (Schreiben per SNMP)** | nach den Handbüchern der Hersteller gebaut, mit Tests und in der Demo geprüft – an echten Geräten dieser Typen noch nicht |
| **Bündel (LAG) anlegen, ändern, auflösen; Core-Rolle** | mit Tests und in der Demo geprüft, an echten Switchen noch nicht bestätigt |
| **Neu starten und Zurücksetzen bei anderen Herstellern als Aruba** | mit Tests geprüft, an echten Switchen noch nicht bestätigt |
| **Spanning Tree, PoE, Glasfaser** (anzeigen) und **PoE neu starten** | nach den Unterlagen der Hersteller gebaut, mit Tests und in der Demo geprüft – an echten Switchen noch nicht. Welche Werte ein Switch wirklich herausgibt, zeigt sich erst am Gerät. |
| **Einstellungen des Raspberry Pi** (Adresse, eigenes und fremdes WLAN, USB-Netzwerkadapter, „Auf Probe“, Herunterfahren) | am echten Pi erprobt |
| **Windows-Programm:** mit einem Pi verbinden, Freigabe im Netzwerk | erprobt |
| **Android-App:** Anmeldung mit Passwort; **Etiketten** auf dem echten Bogen | erprobt |
| **Neustart von CNI nach „Wiederherstellen“** (Windows und Pi) | mit Tests geprüft, im echten Einsatz noch nicht bestätigt |
| **Firmware-Übersicht, doppelte IP-Adressen, Backups vergleichen, Rückgängig, Zugang nur zum Ansehen** | mit Tests und in der Demo geprüft, im echten Einsatz noch nicht. Rückgängig schickt Befehle derselben Art wie jedes Aufspielen |
| **Switche melden selbst** (Syslog) | Empfang mit Tests geprüft. Woran CNI „Link weg“, Loop usw. erkennt, stammt aus den Handbüchern der Hersteller – an echten Switchen noch nicht |
| **Stromausfall-Schutz der Dateien** | mit Tests geprüft (beschädigte Dateien nachgestellt), kein Test mit wirklich gezogenem Stecker am Pi |
| **Windows:** zweite IP per Knopf, Windows-Benachrichtigung | die zweite IP läuft beim Bauen auf einem echten Windows durch (setzen und entfernen); auf einem Laptop mit der Rückfrage nach Admin-Rechten und die Benachrichtigung am Bildschirm noch nicht bestätigt |

Was das für dich heißt:

- Bei einem neuen Switch-Typ oder einer neuen Funktion erst klein anfangen: einen Portnamen ändern, dann ein VLAN an einem freien Port.
- Die Vorschau unter **Änderungen** lesen, bevor du anwendest. Dort stehen die genauen Befehle.
- Neues nicht zum ersten Mal während einer Show ausprobieren.
- Wenn etwas nicht stimmt: Meldung, Befehlsvorschau und Versionsnummer weitergeben (siehe [Fehlersuche](11-fehlersuche.md)).

## Lizenzen

CNI benutzt fremde Bausteine, die frei verwendet werden dürfen – zum Beispiel FastAPI und uvicorn für die Oberfläche, pysnmp und netmiko/paramiko für die Verbindung zu den Switchen, die Schriften DM Sans und DM Mono. Ihre Lizenzen und Lizenztexte stehen im Programm:

- **Windows und Raspberry Pi:** **System → Allgemein → Lizenzen**. Beim installierten Windows-Programm zusätzlich als `Lizenzen.txt` im Programmordner.
- **Android-App:** auf der Startseite ganz unten, **Lizenzen**.

Zwei Bausteine stehen unter der LGPL (paramiko und scp, für SSH). Sie stecken unverändert und als lesbarer Quelltext im Programm; wo es ihren Quelltext gibt, steht in der Lizenzliste. Die Herstellernamen zu MAC-Adressen kommen aus der öffentlichen Liste der IEEE.

Weiter: [2. Installation und Updates →](02-installation.md)
