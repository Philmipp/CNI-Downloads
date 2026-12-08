# CNI – Downloads

**CNI – Central Network Interface** richtet die Netzwerk-Switches einer Produktion zentral ein und zeigt, was im Netz los ist: Ports, Auslastung, VLANs, welches Gerät wo steckt. Unterstützt werden Aruba 2530, Netgear AV-Line M4250, TP-Link TL-SX3206HPP und HP 1810 – und jeder andere Switch mit SNMP zum Überwachen und für VLANs und Ports.

## 📖 [Handbuch – hier anfangen](docs/README.md)

Installation, Switches vorbereiten, Bedienung, Projekte, Fehlersuche – mit Bildern.

## Downloads

Hier liegen nur die fertigen Programme. Sie werden bei jeder Änderung automatisch neu gebaut.

| | Datei |
|---|---|
| **Windows (empfohlen)** – Installer mit Startmenü, Desktop-Symbol und automatischen Updates | [CNI-Setup.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI-Setup.exe) |
| Windows ohne Installation (z. B. vom USB-Stick) | [CNI.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI.exe) |
| Android-App | [CNI.apk](https://github.com/Philmipp/CNI-Downloads/releases/download/android/CNI.apk) |
| Raspberry Pi – Paket; der Pi aktualisiert sich damit selbst (System → Allgemein → Programm) | [cni-pi.tar.gz](https://github.com/Philmipp/CNI-Downloads/releases/download/pi/cni-pi.tar.gz) |

**Windows:** Der Installer braucht keine Admin-Rechte. Meldet Windows SmartScreen „Unbekannter Herausgeber“, auf **Weitere Informationen → Trotzdem ausführen** klicken. Zum Ausprobieren ohne Switches: Startmenü → **CNI Demo**.

**Android:** Einmalig „Installation aus unbekannten Quellen“ erlauben. Neue Versionen einfach drüber installieren – die App meldet sich, wenn es eine gibt.

**Raspberry Pi** (Erstinstallation):

```bash
curl -fLO https://github.com/Philmipp/CNI-Downloads/releases/download/pi/cni-pi.tar.gz
tar xzf cni-pi.tar.gz && sudo bash cni-pi/install.sh
```

Mehr dazu im [Handbuch, Kapitel Installation](docs/02-installation.md).
