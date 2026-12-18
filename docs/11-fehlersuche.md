# 11. Fehlersuche

[← Handbuch](README.md)

Erst hier nachsehen. Wenn nichts davon hilft: Screenshot, Versionsnummer (System → Allgemein → Programm) und bei Windows die Datei `%APPDATA%\CNI\cni.log` an den schicken, der CNI bei euch betreut. Beim Pi liefert `journalctl -u cni -n 200` das Protokoll.

## Switch wird nicht gefunden oder ist rot

| Meldung / Symptom | Ursache | Lösung |
|---|---|---|
| Verbindungstest: SNMP „keine Antwort – Community oder IP prüfen“ | IP falsch, Switch nicht im Management-VLAN, SNMP aus oder andere Community | Switch vom CNI-Rechner aus anpingen. Am Switch SNMP und Community prüfen, in CNI dieselbe Community eintragen (System → Switche) |
| Punkt rot, „nicht erreichbar“ | Switch aus, Kabel/Uplink weg oder Management-VLAN fehlt auf dem Weg | Uplinks prüfen: Ist das Management-VLAN auf allen Uplinks bis zum CNI-Rechner tagged? |
| Mal grün, mal rot; „keine Interface-Daten“ oder „No SNMP response“, obwohl der Verbindungstest SNMP grün zeigt | Die Verbindung wackelt: Einzelne kurze Anfragen kommen durch, größere Abfragen nicht | Kabel und Stecker auf dem Weg zum CNI-Rechner prüfen – vor allem den Port, an dem der Rechner bzw. der Uplink steckt (Wackelkontakt) |
| Am Pi mehrere Switche rot mit „keine Interface-Daten“, der Verbindungstest zeigt SNMP und SSH grün; am Laptop im selben Netz ist alles grün | Bis Version 1.86 fragte CNI alle Switche und alle Tabellen auf einmal ab. Der Pi kam mit dem Auswerten nicht nach und hielt Antworten für ausgeblieben | CNI auf dem Pi aktualisieren (**System → Allgemein → Programm**). Ab 1.87 laufen die Abfragen geordnet nacheinander und brauchen deutlich weniger Rechenzeit; ab 1.93 liest CNI im laufenden Takt nur noch Zustand und Zähler der Ports und alles andere (Namen, VLANs, MAC-Tabelle) alle 30 Sekunden – und sofort, wenn ein Port den Link bekommt oder verliert. Etwas direkt am Switch Geändertes erscheint deshalb nach spätestens 30 Sekunden; **Neu einlesen** holt es sofort. Bei sehr vielen Switchen aktualisiert der Pi dann etwas langsamer, meldet aber keine falschen Ausfälle |
| **Switche suchen** findet nichts | Rechner nicht im Management-VLAN oder Community passt nicht | Feste IP im Management-Netz am Laptop/Pi prüfen; Standard-Community unter System → Switche |
| Switche mit anderen Adressen (z. B. `10.10.2.x`) werden nicht gefunden | Ihr Netz ist nicht im Suchbereich, oder CNI hat dort keine eigene Adresse | **Projekt → Suchbereich → Ändern**: Netz eintragen, auf dem Pi eine freie eigene IP dazu (siehe [Projekte](08-projekte.md#suchbereich-switche-in-anderen-ip-netzen)) |
| Suchbereich: „Die Adresse benutzt schon ein anderes Gerät“ | Die eingetragene eigene IP ist belegt | Eine andere freie Adresse im selben Netz wählen |
| Windows: Laptop hat IP, findet aber nichts | Windows-Firewall oder falsche Netzwerkkarte | CNI in der Firewall erlauben; die richtige Netzwerkkarte (LAN statt WLAN) mit IP im Management-Netz |

## Passwort der Oberfläche vergessen

Am Raspberry Pi die Datei `/opt/cni/data/web_auth.json` löschen und CNI neu starten (`sudo systemctl restart cni`). Danach ist CNI ohne Passwort offen und du setzt unter **System → Allgemein → Zugang zur Oberfläche** ein neues. Steht ein Passwort in der `config.yaml`, gilt dann wieder das.

## SSH klappt nicht

Auf der Switch-Karte steht dann „SSH: …“ und der Verbindungstest zeigt SSH rot. CNI kann den Switch dann **anzeigen**, aber nichts **ändern**.

| Meldung | Lösung |
|---|---|
| „Benutzer oder Passwort falsch“ | Benutzer/Passwort unter System → Switche prüfen; Mietgeräte mit anderen Daten: beim Switch **Bearbeiten** → eigene Zugangsdaten |
| „keine Verbindung auf Port 22“ | SSH am Switch einschalten (Aruba: `ip ssh`), Port prüfen |
| „kein SSH-Passwort hinterlegt“ | Passwort bei den Zugangsdaten (Standard oder beim Switch) eintragen |
| „Switch antwortet auf Port 22, aber nicht per SSH“ | SSH am Switch aus, alle SSH-Sitzungen belegt oder ein anderer Dienst auf dem Port – kurz warten, sonst am Switch prüfen |
| „Switch hat die Anmeldung abgebrochen“ | Aruba trennt bei falschem Passwort oft einfach die Verbindung. Zugangsdaten prüfen (fremde Switche: beim Switch **Bearbeiten** → eigene Zugangsdaten). Sonst: alle SSH-Sitzungen belegt (PuTTY, andere Programme) oder Zugang nur für bestimmte Rechner erlaubt (`ip authorized-managers`) |
| „SSH-Verfahren passen nicht zusammen“, Fehler mit „kex“, „key“ oder „algorithm“ | Ältere Firmware (z. B. manche 2530) kennt nur alte Verfahren. CNI kann sie – erst einmal CNI aktualisieren. Kommt die Meldung danach noch: in der `config.yaml` bei `defaults:` `ssh_legacy_rsa: true` setzen, CNI neu starten |
| TP-Link: Anmeldung geht, aber Befehle schlagen fehl | Switch wird von einem Omada-Controller verwaltet – auf Standalone umstellen |

## Falscher Switch-Typ

Steht auf der Karte das falsche Kennzeichen (z. B. „Universal · SNMP“ bei einem Netgear): **System → Switche → Bearbeiten → Gerätetyp** von Hand wählen.

## Änderungen lassen sich nicht anwenden

| Meldung unter „Änderungen“ | Bedeutung |
|---|---|
| „Port … führt zum CNI: Management-VLAN … muss dort bleiben“ | Du würdest dich aussperren. Gewollt – CNI lässt das nicht zu. |
| „Port … ist geschützt: Management-VLAN … muss dort bleiben“ | Uplink oder eingetragener geschützter Port. Wenn wirklich nötig: Schutz in der Projekt-Rolle bzw. `config.yaml` entfernen. |
| „Port … soll in VLAN … und … untagged sein – nur eins geht“ | Ein Port kann nur ein untagged-VLAN haben. Eins der beiden zurücknehmen. |
| „Noch keine Daten vom Switch (SNMP)“ | CNI hat den Switch noch nicht gelesen – kurz warten oder Erreichbarkeit prüfen. |
| „Kein geprüfter SNMP-Schreibzugang …“ | Gerätetyp „Universal“: Schreib-Community oder SNMPv3-Benutzer eintragen und **Schreibtest** drücken – oder die Schritte in der Weboberfläche machen. |
| „… abgelehnt: notWritable / noAccess“ | Der Switch lässt das per SNMP nicht zu (Rechte oder Funktion fehlt). Ab da in der Weboberfläche weitermachen; was schon gesetzt ist, steht im Ergebnis. |
| Fehler nach dem Anwenden (rot im Ergebnis) | Der Switch hat einen Befehl abgelehnt. Die Antwort des Switches steht im Ergebnis; das Backup von vorher liegt unter System → Backups. |

HP 1810: „bitte in der Weboberfläche umsetzen“ ist kein Fehler – der 1810 hat keine Kommandozeile. Die Schritte stehen unter Änderungen.

## Clients ohne IP-Adresse

- Der Port zum CNI-Rechner (Pi) muss in den Show-VLANs **tagged** sein, damit CNI dort mithören kann – IPs und Namen (siehe [Clients](05-netz-und-clients.md#clients)).
- Am Windows-Laptop sieht CNI IPs nur in VLANs, in denen der Laptop selbst hängt.
- Geräte, die nichts senden, tauchen erst auf, wenn sie sich melden.

## IGMP: „kein Querier“

In dem VLAN ist kein Switch als Querier eingestellt (oder er hat keine IP im VLAN). Einen zentralen Switch als Querier setzen: Switche → IGMP → „Querier“ antippen, ggf. VLAN-Einstellungen → IP-Adresse. Pro VLAN nur **einen** Querier.

## Oberfläche und Programm

| Problem | Lösung |
|---|---|
| Windows: SmartScreen blockiert | **Weitere Informationen → Trotzdem ausführen** |
| Windows: „CNI konnte nicht starten“ oder „CNI läuft schon“, aber kein Fenster zu sehen | Es läuft noch ein CNI im Hintergrund. Im **Task-Manager** (Strg+Umschalt+Esc) alle **CNI** beenden und CNI einmal neu starten. Ab dieser Version öffnet ein zweiter Start das laufende CNI im Browser |
| Ein Switch steht doppelt da, einmal mit einer Adresse auf **.255** | Der Switch hat auf die Broadcast-Adresse geantwortet. Den Eintrag mit .255 unter System → Switche **entfernen** (die Suche zeigt so etwas nicht mehr an) |
| Windows: sieht nach dem Update alt aus oder Knöpfe reagieren nicht | Menü **CNI → Neu laden**; hilft das nicht, CNI schließen und neu starten |
| Android-App findet CNI nicht | Handy im selben Netz? Pi: Port 8080. Windows: ab Werk nur lokal erreichbar – **System → Freigabe im Netzwerk** einschalten und die Firewall-Frage von Windows zulassen, siehe [Installation](02-installation.md#windows). Hat das WLAN **kein Internet** (Show-Netz, WLAN des Pi), schickt Android den Verkehr sonst über die mobilen Daten: App aktualisieren (ab 1.87 nimmt sie in so einem Netz von selbst das WLAN) oder zum Testen die mobilen Daten ausschalten |
| Handy-Browser (Chrome) zeigt `ERR_LOCAL_NETWORK_PERMISSION_MISSING` | Ab Android 17 braucht der Browser eine Erlaubnis für Geräte im eigenen Netz. Einstellungen → Apps → Chrome → Berechtigungen → **Geräte in der Nähe** erlauben, Seite neu laden |
| Pi: Update findet nichts | Der Pi braucht dafür kurz Internet |
| Meldung „Beschädigte Datei – letzter guter Stand genommen“ | Dem Pi (oder Rechner) ist beim Schreiben der Strom weggeblieben. CNI arbeitet mit dem Stand von davor – prüfen, ob die letzte Änderung (Switch hinzugefügt, Einstellung, Projekt) noch da ist, und sie sonst wiederholen. Siehe [Wenn dem Pi der Strom wegbleibt](10-dhcp-und-meldungen.md#wenn-dem-pi-der-strom-wegbleibt) |
| „Switche melden selbst“: Empfang läuft nicht | Port 514 ist belegt (läuft ein anderes Syslog-Programm?) oder darf nicht geöffnet werden. Auf dem Pi einmal `sudo bash install.sh` bzw. das Update laufen lassen; sonst `syslog_port` in der `config.yaml` ändern |
| „Switche melden selbst“: eingerichtet, aber es kommt nichts an | Schickt der Switch an die richtige Adresse (die in der Karte steht)? Unter Windows: Firewall lässt CNI zu? Liegt ein Router dazwischen, muss er UDP 514 durchlassen |
| Windows: „Eigene IP“ – nach der Frage von Windows passiert nichts | Ist der Adapter verbunden (Kabel steckt)? Ohne Verbindung merkt sich Windows die Adresse, zeigt sie aber nicht. Wurde die Frage nach den Admin-Rechten abgelehnt, sagt CNI „Abgebrochen“ |
| Mit dem Benutzer „ansicht“ fehlen Reiter und Knöpfe | Gewollt: Das ist der [Zugang nur zum Ansehen](10-dhcp-und-meldungen.md#zugang-nur-zum-ansehen) |
| Windows: **Export** tut nichts | Bis Version 1.46 ließ das Fenster keine Downloads zu. Ab 1.47 öffnet sich „Speichern unter“ – aktualisieren |
| Zelle lässt sich nicht umschalten, Meldung „gesperrt“ | Der Port ist gesperrt – Portnummer antippen → **Entsperren** |
| Unter Änderungen: „Port … ist gesperrt und bleibt, wie er ist“ | Gewollt: An gesperrten Ports ändert CNI nichts, auch nicht per Projekt |
| Werte bei IGMP sind alt | IGMP liest CNI per SSH nur alle zwei Minuten – **Jetzt neu einlesen** |
| Switch aus alter Produktion taucht noch auf | System → Switche → **Entfernen** bzw. **Alle entfernen** |
| Entfernter Switch steht als „Nachbar“ da | Er hängt noch im Netz und CNI sieht ihn per LLDP. Verschwindet, wenn er abgesteckt ist. |

## Vor dem ersten echten Einsatz

Neue Switch-Typen und große Änderungen erst an einem Switch ausprobieren:

1. Eine harmlose Änderung (Portname) anwenden.
2. Ein VLAN an einem freien Port.
3. Die Befehlsvorschau unter **Änderungen** lesen, bevor du anwendest.

An echten Switchen erprobt ist CNI am Aruba 2530 (anzeigen, VLANs und Ports umstellen, zurücksetzen, neu starten), am TP-Link (anzeigen, VLANs und Ports umstellen) und am HP 1810 (anzeigen, Schrittliste). Die Unterstützung für Netgear folgt den Handbüchern des Herstellers; an echten Geräten ist sie noch nicht erprobt. Die ganze Liste steht im [Überblick](01-ueberblick.md#stand-was-erprobt-ist). Wenn etwas nicht klappt: Meldung und Befehlsvorschau weitergeben.

Weiter: [12. Begriffe →](12-begriffe.md)
