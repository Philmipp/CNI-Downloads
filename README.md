# CNI – Downloads

Hier liegen nur die fertigen Programme von **CNI – Central Network Interface**. Sie werden bei jeder Änderung automatisch neu gebaut.

| | Datei |
|---|---|
| **Windows (empfohlen)** – Installer mit Startmenü, Desktop-Symbol und automatischen Updates | [CNI-Setup.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI-Setup.exe) |
| Windows ohne Installation (z. B. vom USB-Stick) | [CNI.exe](https://github.com/Philmipp/CNI-Downloads/releases/download/windows/CNI.exe) |
| Android-App | [CNI.apk](https://github.com/Philmipp/CNI-Downloads/releases/download/android/CNI.apk) |
| Raspberry Pi – Paket; der Pi aktualisiert sich damit selbst (System → Allgemein → Programm) | [cni-pi.tar.gz](https://github.com/Philmipp/CNI-Downloads/releases/download/pi/cni-pi.tar.gz) |

Windows: Der Installer braucht keine Admin-Rechte. Meldet Windows SmartScreen „Unbekannter Herausgeber“, auf **Weitere Informationen → Trotzdem ausführen** klicken.

Android: Einmalig „Installation aus unbekannten Quellen“ erlauben. Neue Versionen einfach drüber installieren – die App meldet sich, wenn es eine gibt.

Raspberry Pi (Erstinstallation ohne Git): `curl -fLO https://github.com/Philmipp/CNI-Downloads/releases/download/pi/cni-pi.tar.gz && tar xzf cni-pi.tar.gz && sudo bash cni-pi/install.sh`
