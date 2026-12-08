# 2. Installation und Updates

[← Handbuch](README.md)

Alle Downloads liegen auf der [Startseite dieses Repositorys](../README.md). Sie werden bei jeder Änderung automatisch neu gebaut.

## Windows

1. [CNI-Setup.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI-Setup.exe) herunterladen und ausführen.
2. Meldet Windows SmartScreen „Der Computer wurde durch Windows geschützt“ bzw. „Unbekannter Herausgeber“: **Weitere Informationen → Trotzdem ausführen**. Das Programm ist nicht signiert, daher die Warnung.
3. Der Installer braucht **keine Admin-Rechte**. Er legt CNI im Startmenü an (dazu **CNI Demo**) und auf Wunsch ein Symbol auf dem Desktop.
4. Beim ersten Start fragt die **Windows-Firewall** einmal nach – **zulassen**. Sonst klappt das Zurücksetzen auf Standard-Configs (TFTP) nicht.

Deinstallieren: Windows-Einstellungen → Apps → CNI.

**Ohne Installation** (z. B. vom USB-Stick): [CNI.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI.exe) direkt starten.

**Wo liegen die Daten?** Unter `%APPDATA%\CNI`: `config.yaml` (Einstellungen), `data\` (Projekte, Backups, Standard-Configs) und `cni.log` (Protokoll). Über das Menü **CNI** im Programmfenster kommst du direkt hin:

| Menü CNI | |
|---|---|
| Einstellungen öffnen (config.yaml) | Konfigurationsdatei im Editor |
| Datenordner öffnen | Projekte, Backups, Standard-Configs |
| Im Browser öffnen | Dieselbe Oberfläche im Browser |
| Neu laden | Oberfläche neu laden |
| Demo-Modus starten | Demo in eigenem Fenster |
| Nach Updates suchen | siehe unten |

**Vom Handy auf den Laptop zugreifen:** Ab Werk ist CNI unter Windows nur auf dem Laptop selbst erreichbar. Soll die Android-App sich mit dem Laptop verbinden, in der `config.yaml` unter `web:` die Zeile `host: 127.0.0.1` in `host: 0.0.0.0` ändern, ein Passwort setzen (`password: …`) und CNI neu starten.

Unterschiede zum Pi: kein DHCP-Server, und IP-Adressen von Geräten in den Show-VLANs sieht CNI nur, wenn der Laptop selbst in diesen VLANs hängt.

## Android-App

1. [CNI.apk](https://github.com/Philmipp/CNI-Downloads/releases/download/android/CNI.apk) auf dem Handy öffnen.
2. Einmalig **Installation aus unbekannten Quellen** erlauben (Android fragt von selbst).
3. In der App **Im Netz suchen** – findet CNI im selben Netz (z. B. im WLAN des Pi). Alternativ die Adresse eintippen, z. B. `http://10.99.0.2:8080`. Gefundene Adressen merkt sich die App.

Die App ist eine Fernbedienung: CNI selbst läuft auf dem Pi oder dem Laptop. Ohne Verbindung kannst du in der App trotzdem **Projekte planen** (siehe [Projekte](08-projekte.md)).

## Raspberry Pi

Empfohlen: Raspberry Pi OS Lite (64-bit), aktuell. Für die Erstinstallation braucht der Pi Internet.

```bash
curl -fLO https://github.com/Philmipp/CNI-Downloads/releases/download/pi/cni-pi.tar.gz
tar xzf cni-pi.tar.gz
sudo bash cni-pi/install.sh
```

Danach:

- Oberfläche im Browser: `http://<IP-des-Pi>:8080`
- Einstellungen: `/opt/cni/config.yaml` – nach Änderungen `sudo systemctl restart cni`
- Protokoll ansehen: `journalctl -u cni -f`
- Daten (Projekte, Backups, Standard-Configs): `/opt/cni/data/`

**Web-Passwort setzen** (empfohlen, sobald der Pi in einem Show-VLAN erreichbar ist): in `/opt/cni/config.yaml` unter `web:` bei `password:` eintragen, CNI neu starten. Benutzername ist `admin`.

Wie der Pi ins Management-VLAN kommt, steht in [Switches vorbereiten](03-switches-vorbereiten.md#cni-rechner-ins-management-vlan).

## Updates

Alle Plattformen haben dieselbe Versionsnummer, z. B. **1.43**. Deine aktuelle Version steht unter **System → Allgemein → Programm**.

| | So geht's |
|---|---|
| **Windows** | CNI schaut beim Start nach (ohne Internet passiert nichts). Gibt es eine neue Version: Hinweis oben, dann **System → Allgemein → Programm → Jetzt aktualisieren**. CNI lädt den Installer, prüft ihn, schließt sich, aktualisiert und startet neu. Von Hand: Menü **CNI → Nach Updates suchen**. |
| **Raspberry Pi** | Schaut beim Start und alle 6 Stunden nach. **System → Allgemein → Programm → Jetzt aktualisieren** – dauert etwa eine Minute, die Oberfläche lädt sich danach selbst neu. Die Switches laufen dabei ungestört weiter. Ohne Internet am Einsatzort: Pi kurz ins Internet bringen, aktualisieren, zurück. |
| **Android** | Die Startseite der App zeigt „Neue App-Version verfügbar → Herunterladen“. Einfach drüber installieren. |

Einstellungen, Projekte, Backups und vorgemerkte Änderungen bleiben bei jedem Update erhalten.

Weiter: [3. Switches vorbereiten →](03-switches-vorbereiten.md)
