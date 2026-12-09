# CNI – Handbuch

**CNI (Central Network Interface)** richtet die Netzwerk-Switches einer Produktion zentral ein und zeigt dir, was im Netz los ist: welche Ports belegt sind, wie stark sie ausgelastet sind, welches Gerät wo steckt und in welchem VLAN. Statt jeden Switch einzeln per Weboberfläche oder Konsole anzufassen, klickst du die VLANs für alle Switches in einer Oberfläche zusammen, siehst vorher die genauen Befehle und spielst alles auf einmal auf.

![Übersicht aller Switches](bilder/netz-switche.png)

## Schnellstart

1. **Installieren:** [CNI-Setup.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI-Setup.exe) herunterladen und ausführen → [Installation](02-installation.md)
2. **Ausprobieren ohne Switches:** Startmenü → **CNI Demo**. Acht simulierte Switches, du kannst nichts kaputt machen.
3. **Switches vorbereiten:** Management-IP, SSH und SNMP – einmal pro Gerät → [Switches vorbereiten](03-switches-vorbereiten.md)
4. **Verbinden:** CNI starten → **System → Switches** → Zugangsdaten eintragen, Switch per IP hinzufügen, **Verbindung testen** → [Erste Schritte](04-erste-schritte.md)
5. **Arbeiten:** **Switche → Ports** – Zellen in der Matrix antippen, unten auf **Prüfen**, Befehle ansehen, **Anwenden** → [VLANs und Ports](06-vlans-und-ports.md)

## Inhalt

| | Kapitel | Worum es geht |
|---|---|---|
| 1 | [Überblick](01-ueberblick.md) | Was CNI kann, welche Switches, wie die Oberfläche aufgebaut ist |
| 2 | [Installation und Updates](02-installation.md) | Windows, Android-App, Raspberry Pi, Updates |
| 3 | [Switches vorbereiten](03-switches-vorbereiten.md) | Grundkonfiguration für Aruba, Netgear, TP-Link, HP 1810 |
| 4 | [Erste Schritte](04-erste-schritte.md) | Demo, Zugangsdaten, Switches hinzufügen und entfernen (neuer Job), Verbindungstest |
| 5 | [Netz und Clients](05-netz-und-clients.md) | Switch-Übersicht, Show-Monitor im Vollbild, Karte, wo steckt welches Gerät |
| 6 | [VLANs und Ports](06-vlans-und-ports.md) | Matrix, VLAN-Einstellungen, Ports sperren, Änderungen prüfen und anwenden, Backups, CNI sichern und wiederherstellen |
| 7 | [IGMP, PTP und Switch-Funktionen](07-igmp-ptp-funktionen.md) | Multicast, PTP beim Netgear, Loop-Schutz, EEE, Dante-QoS … |
| 8 | [Projekte und Vorplanung](08-projekte.md) | Bestehende Installation übernehmen, im Büro planen (welches Gerät an welchen Port, Farben der Netze), vor Ort Switches zuweisen und aufspielen, Portbelegung als PDF zum Aufhängen, Etiketten |
| 9 | [Standard-Configs und Zurücksetzen](09-standard-configs.md) | Switches nach der Produktion wieder auf euren Standard bringen |
| 10 | [Raspberry Pi, DHCP und Meldungen](10-dhcp-und-meldungen.md) | Adresse, WLAN und Uhr des Pi einstellen, Passwort für die Oberfläche, DHCP-Server am Pi, Fehlermeldungen, Push aufs Handy |
| 11 | [Fehlersuche](11-fehlersuche.md) | Wenn etwas nicht geht – erst hier nachsehen |
| 12 | [Begriffe](12-begriffe.md) | untagged, tagged, PVID, Querier, Uplink … kurz erklärt |

## Die drei wichtigsten Regeln

- **Nichts passiert ohne „Anwenden“.** Alles, was du in CNI änderst, wird erst vorgemerkt. Unter **Änderungen** siehst du die exakten Befehle pro Switch, erst dann spielst du sie auf.
- **Vor jeder Änderung macht CNI ein Backup** der laufenden Config des Switches (System → Backups).
- **Den Port, über den CNI den Switch erreicht, schützt CNI selbst.** Änderungen, die dort das Management-VLAN entfernen würden, lehnt CNI ab – du sperrst dich also nicht aus Versehen aus.

## Wenn du nicht weiterkommst

Zuerst [Fehlersuche](11-fehlersuche.md). Wenn das nicht hilft: Screenshot und die Versionsnummer (System → Allgemein → Programm) an den schicken, der CNI bei euch betreut.
