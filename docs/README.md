# CNI – Handbuch

**CNI (Central Network Interface)** richtet die Netzwerk-Switche einer Produktion zentral ein und zeigt dir, was im Netz los ist: welche Ports belegt sind, wie stark sie ausgelastet sind, welches Gerät wo steckt und in welchem VLAN. Statt jeden Switch einzeln per Weboberfläche oder Konsole anzufassen, klickst du die VLANs für alle Switche in einer Oberfläche zusammen, siehst vorher die genauen Befehle und spielst alles auf einmal auf.

![Übersicht aller Switche](bilder/netz-switche.png)

## Woher CNI kommt und wofür es da ist

CNI kommt aus der Veranstaltungstechnik. Ein Techniker, der für Produktionen Licht-, Ton- und Netzwerksysteme aufbaut, wollte die Switche seines Netzwerkrings nicht mehr für jeden Job einzeln einstellen. Aus einem Raspberry Pi, der alle Switche auf einmal einstellt, ist ein Werkzeug für den ganzen Ablauf geworden:

1. **Vorher planen** – im Büro oder am Handy: Netze, Switche, welches Gerät an welchen Port.
2. **Beim Aufbau aufspielen** – Switche suchen, zuweisen, alles auf einmal einstellen, Portbelegung ans Rack hängen.
3. **Während der Show zuschauen** – Auslastung, Verbindungen, Meldungen.
4. **Danach zurücksetzen** – die Switche wieder auf euren Standard bringen.

Gedacht ist es für Leute, die Veranstaltungstechnik machen, nicht für Netzwerk-Administratoren. Programmiert wurde es mit Hilfe einer KI. Mehr dazu, wofür CNI nicht gedacht ist und was davon schon im echten Einsatz lief, steht im [Überblick](01-ueberblick.md).

## Schnellstart

1. **Installieren:** unter Windows [CNI-Setup.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI-Setup.exe) herunterladen und ausführen – oder CNI auf einen Raspberry Pi setzen → [Installation](02-installation.md)
2. **Ausprobieren ohne Switche:** Startmenü → **CNI Demo**. Acht simulierte Switche, du kannst nichts kaputt machen.
3. **Switche vorbereiten:** Management-IP, SSH und SNMP – einmal pro Gerät → [Switche vorbereiten](03-switches-vorbereiten.md)
4. **Verbinden:** CNI starten → **System → Switche** → Zugangsdaten eintragen, Switch per IP hinzufügen, **Verbindung testen** → [Erste Schritte](04-erste-schritte.md)
5. **Arbeiten:** **Switche → Ports** – Zellen in der Matrix antippen, unten auf **Prüfen**, Befehle ansehen, **Anwenden** → [VLANs und Ports](06-vlans-und-ports.md)

## Inhalt

| | Kapitel | Worum es geht |
|---|---|---|
| 1 | [Überblick](01-ueberblick.md) | Woher CNI kommt, wofür es gedacht ist, was es kann, welche Switche, Aufbau der Oberfläche, was schon erprobt ist, Lizenzen |
| 2 | [Installation und Updates](02-installation.md) | Windows, Android-App, Raspberry Pi, mit dem Windows-Programm einen Pi bedienen, Updates |
| 3 | [Switche vorbereiten](03-switches-vorbereiten.md) | Grundkonfiguration für Aruba, Netgear, TP-Link, HP 1810 |
| 4 | [Erste Schritte](04-erste-schritte.md) | Demo, Zugangsdaten, Switche hinzufügen und entfernen (neuer Job), Verbindungstest, Firmware-Übersicht, Anzeige einstellen |
| 5 | [Netz und Clients](05-netz-und-clients.md) | Übersicht mit den Frontplatten der Switche, Show-Monitor im Vollbild, Karte, Spanning Tree, PoE, Glasfaser, wo steckt welches Gerät |
| 6 | [VLANs und Ports](06-vlans-und-ports.md) | Der Bereich „Switche“: Matrix, VLAN-Einstellungen, Änderungen prüfen und anwenden, Backups vergleichen, Rückgängig, Switch neu starten, Ports sperren, CNI sichern und wiederherstellen |
| 7 | [IGMP, PTP und Switch-Funktionen](07-igmp-ptp-funktionen.md) | Multicast, PTP beim Netgear, Loop-Schutz, EEE, Dante-QoS … |
| 8 | [Projekte und Vorplanung](08-projekte.md) | Bestehende Installation übernehmen, im Büro planen (welches Gerät an welchen Port, Farben der Netze), vor Ort Switche zuweisen und aufspielen, Portbelegung als PDF zum Aufhängen, Etiketten |
| 9 | [Standard-Configs und Zurücksetzen](09-standard-configs.md) | Switche nach der Produktion wieder auf euren Standard bringen |
| 10 | [Raspberry Pi, DHCP und Meldungen](10-dhcp-und-meldungen.md) | Adresse, WLAN und Uhr des Pi einstellen, Passwort für die Oberfläche, Zugang nur zum Ansehen, DHCP-Server am Pi, Fehlermeldungen, Switche melden selbst, Stromausfall, Push aufs Handy |
| 11 | [Fehlersuche](11-fehlersuche.md) | Wenn etwas nicht geht – erst hier nachsehen |
| 12 | [Begriffe](12-begriffe.md) | untagged, tagged, PVID, Querier, Uplink … kurz erklärt |

## Die drei wichtigsten Regeln

- **Nichts passiert ohne „Anwenden“.** Alles, was du in CNI änderst, wird erst vorgemerkt. Unter **Änderungen** siehst du die exakten Befehle pro Switch, erst dann spielst du sie auf. (Einen Switch neu starten oder zurücksetzen geht nur nach einer eigenen Rückfrage.)
- **Vor jeder Änderung macht CNI ein Backup** der laufenden Config des Switches (System → Backups).
- **Den Port, über den CNI den Switch erreicht, schützt CNI selbst.** Änderungen, die dort das Management-VLAN entfernen würden, lehnt CNI ab – du sperrst dich also nicht aus Versehen aus.

## Wenn du nicht weiterkommst

Zuerst [Fehlersuche](11-fehlersuche.md). Wenn das nicht hilft: Screenshot und die Versionsnummer (System → Allgemein → Programm) an den schicken, der CNI bei euch betreut.
