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
| Mit anderem CNI verbinden … | Das Fenster zeigt ein anderes CNI, z. B. den Raspberry Pi (siehe unten) |
| Zurück zum CNI auf diesem Rechner | wieder das eigene CNI zeigen |
| Demo-Modus starten | Demo in eigenem Fenster |
| Nach Updates suchen | siehe unten |

**Freigabe im Netzwerk (Handy-App, Browser, Kollegen):** Das Windows-Programm hat denselben Webserver wie der Pi – ab Werk ist er aber nur auf dem Laptop selbst erreichbar. Einschalten unter **System → Allgemein → Freigabe im Netzwerk → An**:

- CNI zeigt die Adressen, unter denen es erreichbar ist (z. B. `http://192.168.1.23:8080/`). Im Browser öffnen oder in der Android-App **Server suchen**.
- **Passwort** für andere Geräte vergeben (Benutzer `admin`) – sonst kann jeder im selben Netz Switche umstellen. Das Fenster am Laptop selbst braucht nie ein Passwort.
- Beim ersten Einschalten fragt Windows nach der Firewall: **Zugriff zulassen**. Show-Netze ohne Internet stuft Windows oft als „Öffentliches Netzwerk“ ein – dann auch dort den Haken setzen.
- Beim Umschalten startet CNI seinen Server kurz neu (ein paar Sekunden, die Verlaufskurven beginnen neu). Die Einstellung bleibt gespeichert.
- CNI muss am Laptop laufen, solange andere zugreifen. Fürs Dauerlaufen ist der Raspberry Pi die bessere Wahl.

**Mit dem Windows-Programm einen Raspberry Pi bedienen:** Das Fenster kann statt des CNI auf dem Laptop ein anderes zeigen – zum Beispiel den Pi im Netz. Dann spricht der Pi mit den Switchen, und der Laptop muss nur den Pi erreichen (etwa über dessen WLAN). So arbeitest du in der Vorbereitung und vor Ort im selben Programm.

- **System → Allgemein → Anderes CNI bedienen** (oder Menü **CNI → Mit anderem CNI verbinden …**): Adresse eintippen, z. B. `10.99.0.2`, oder **Im Netz suchen** – das findet CNI im Netz des Laptops auf Port 8080. **Verbinden**.
- Der Fenstertitel zeigt, womit du verbunden bist. Hat das andere CNI ein Passwort, fragt das Fenster danach.
- **Zurück:** Menü **CNI → Zurück zum CNI auf diesem Rechner**, oder dort unter **System → Allgemein**.
- Beim nächsten Start verbindet sich das Programm wieder mit dem zuletzt gewählten CNI. Antwortet es nicht, zeigt das Fenster das CNI auf dem Laptop und sagt das.
- Solange du verbunden bist, gelten Updates, Freigabe und Einstellungen des anderen CNI. Das Windows-Programm selbst aktualisierst du, wenn du zurück bist.
- Projekte liegen jeweils dort, wo du sie angelegt hast: auf dem Laptop oder auf dem Pi. Mit **Export** und **Import** im Reiter Projekt bringst du sie hinüber.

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
- Adresse, WLAN, ein zweites Netz und die Uhrzeit des Pi: in CNI unter **System → Pi** (siehe [Einstellungen des Raspberry Pi](10-dhcp-und-meldungen.md#einstellungen-des-raspberry-pi))

**Passwort für die Oberfläche setzen** (empfohlen, sobald der Pi in einem Show-VLAN oder über sein eigenes WLAN erreichbar ist): in CNI unter **System → Allgemein → Zugang zur Oberfläche** (siehe [Passwort für die Oberfläche](10-dhcp-und-meldungen.md#passwort-für-die-oberfläche)). Benutzername ist `admin`.

Wie der Pi ins Management-VLAN kommt, steht in [Switche vorbereiten](03-switches-vorbereiten.md#cni-rechner-ins-management-vlan).

## Updates

Alle Plattformen haben dieselbe Versionsnummer, z. B. **1.43**. Deine aktuelle Version steht unter **System → Allgemein → Programm**.

| | So geht's |
|---|---|
| **Windows** | CNI schaut beim Start nach (ohne Internet passiert nichts). Gibt es eine neue Version: Hinweis oben, dann **System → Allgemein → Programm → Jetzt aktualisieren**. CNI lädt den Installer, prüft ihn, schließt sich, aktualisiert und startet neu. Von Hand: Menü **CNI → Nach Updates suchen**. |
| **Raspberry Pi** | Schaut beim Start und alle 6 Stunden nach. **System → Allgemein → Programm → Jetzt aktualisieren** – dauert etwa eine Minute, die Oberfläche lädt sich danach selbst neu. Die Switche laufen dabei ungestört weiter. Ohne Internet am Einsatzort: Pi kurz ins Internet bringen, aktualisieren, zurück. |
| **Android** | Die App schaut beim Start nach und lädt eine neue Version gleich im Hintergrund (auch im Show-WLAN ohne Internet, solange mobile Daten an sind). Auf der Startseite steht dann „Neue App-Version … ist bereit → **Installieren**“. Beim ersten Mal fragt Android einmalig, ob CNI Apps installieren darf (**Apps aus dieser Quelle zulassen**, danach zurück und nochmal tippen), und lässt das Update bestätigen. Ab Android 12 laufen weitere Updates danach ohne Nachfrage: Die App schließt sich kurz und ist danach aktualisiert. |

Einstellungen, Projekte, Backups und vorgemerkte Änderungen bleiben bei jedem Update erhalten.

Weiter: [3. Switche vorbereiten →](03-switches-vorbereiten.md)
