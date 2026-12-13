# 3. Switche vorbereiten

[← Handbuch](README.md)

Damit CNI einen Switch sehen und einrichten kann, braucht der Switch **einmal** eine Grundkonfiguration: eine IP-Adresse im Management-VLAN, SSH zum Einrichten und SNMP zum Lesen. Alles Weitere (VLANs, Ports, Namen) macht danach CNI.

## Die Grundidee

- Alle Switche haben eine IP in **einem gemeinsamen Management-VLAN** (in den Beispielen VLAN 99, Netz `10.99.0.0/24`).
- Der Rechner mit CNI (Laptop oder Pi) hängt ebenfalls in diesem VLAN.
- Zwischen den Switchen ist das Management-VLAN auf den Uplinks **tagged**.
- Der Port, an dem der CNI-Rechner hängt, und die Uplinks sind **geschützte Ports**: Dort lässt CNI das Management-VLAN nie entfernen.

## Aruba 2530

Per Konsole oder SSH, Beispiel: Management-VLAN 99, Switch-IP 10.99.0.11, CNI-Rechner an Port 24, Uplinks 25–26.

```
configure
hostname "FOH"
vlan 99 name "Mgmt"
vlan 99 ip address 10.99.0.11 255.255.255.0
vlan 99 untagged 24
vlan 99 tagged 25-26
password manager user-name manager plaintext "GEHEIM"
ip ssh
snmp-server community "public" operator
lldp run
write memory
```

- `snmp-server community … operator` heißt: nur lesen. Die Community muss in CNI genauso heißen.
- LLDP ist meist schon an; CNI braucht es für die Karte und die Uplink-Erkennung.
- Optional, wenn alles läuft: `management-vlan 99` erlaubt den Zugriff auf den Switch nur noch aus VLAN 99. **Erst setzen, wenn CNI den Switch sicher über VLAN 99 erreicht.**
- Habt ihr schon eine Standard-Config mit Management-IP, SSH und SNMP, reicht die natürlich.

## Netgear M4250 und M4350 (z. B. GSM4212P, M4250-26G4XF-PoE+, M4350-24F4V)

In der Weboberfläche des Switches:

- Management-IP im Management-VLAN setzen.
- **SSH** einschalten.
- **SNMP v1/v2c** mit einer Community mit Lesezugriff anlegen (gleicher Name wie in CNI).
- Benutzer ist meist `admin`.

CNI richtet die Ports im „General“-Modus ein und speichert mit `write memory`. Die Ports heißen beim M4250 `0/1`, `0/2` …, beim M4350 (stapelbar) `1/0/1`, `1/0/2` …; in CNI siehst du einfach 1, 2 ….

## TP-Link TL-SX3206HPP

In der Weboberfläche des Switches:

- Management-IP setzen, **SSH** und **SNMP** (Community mit Lesezugriff) einschalten.
- Der Switch muss **eigenständig** laufen (Standalone). Solange ihn ein Omada-Controller verwaltet, ist die Kommandozeile gesperrt und CNI kann nichts einrichten.

Einschränkungen am Gerät: VLAN-Namen höchstens 16 Zeichen, Portnamen nur Buchstaben, Ziffern, `-` und `_`. CNI kürzt das selbst und sagt dir unter **Änderungen** Bescheid.

## HP 1810G-24 / 1810-8G

Der 1810 hat **keine Kommandozeile** und SNMP nur lesend. In seiner Weboberfläche:

- Management-IP setzen.
- **SNMP** einschalten und die Community eintragen.

CNI zeigt den 1810 dann ganz normal an. Wenn du VLANs oder Ports änderst, bekommst du statt Befehlen eine **nummerierte Schrittliste mit Menüpfad** für die Weboberfläche (siehe [VLANs und Ports](06-vlans-und-ports.md#hp-1810-schrittliste-statt-befehle)).

## Alle anderen Switche („Universal“)

Jeder verwaltete Switch, der SNMP spricht, lässt sich mit CNI **überwachen** – auch ohne eigenen Treiber: Ports, Traffic, Fehler, Clients, VLANs, Nachbarn auf der Karte, Monitor und Meldungen. CNI liest dafür nur Standard-Tabellen, die praktisch jeder Hersteller anbietet; fehlt eine, nimmt es eine ältere Ersatz-Tabelle.

Im Switch: Management-IP setzen, **SNMP** einschalten, LLDP an lassen. Entweder eine v2c-Community oder einen **SNMPv3-Benutzer** anlegen – v3 trägst du in CNI unter **System → Switche → Bearbeiten → SNMP erweitert** ein.

**Ändern per SNMP:** Damit CNI dort VLANs anlegt/löscht, Ports tagged/untagged setzt, die PVID, Portnamen und Port an/aus, braucht es einen **Schreibzugang**: eine Schreib-Community (v2c) oder einen v3-Benutzer mit Schreibrecht. Danach unter **System → Switche** auf **Schreibtest** drücken. Der Test schreibt das Kontakt-Feld unverändert zurück und legt kurz ein leeres Test-VLAN (4090 abwärts) an und löscht es wieder – im Betrieb ändert sich nichts.

- Test bestanden → CNI setzt Änderungen selbst (unter „Änderungen“ steht dann „Per SNMP setzen“).
- Kein Schreibzugang oder Test nicht bestanden → CNI zeigt die Änderungen als **Schrittliste für die Weboberfläche**, wie beim HP 1810.
- **Speichern:** Für „dauerhaft speichern“ gibt es per SNMP keinen Standardbefehl. Die meisten Switche übernehmen SNMP-Änderungen sofort; sonst in der Weboberfläche speichern.
- IGMP, IP-Adressen, QoS, Jumbo-Frames, PTP und Switch-Funktionen sind nicht standardisiert – die macht CNI hier nicht.

Tipp: Die Schreib-Community ist ein Passwort. Lieber SNMPv3 mit Verschlüsselung (SHA + AES) nehmen und den Zugriff am Switch aufs Management-VLAN beschränken.

## Checkliste pro Switch

- [ ] IP im Management-VLAN, vom CNI-Rechner aus anpingbar
- [ ] SNMP an, Community bekannt
- [ ] SSH an, Benutzer und Passwort bekannt (nicht beim HP 1810)
- [ ] LLDP an
- [ ] Uplinks: Management-VLAN tagged

## CNI-Rechner ins Management-VLAN

**Windows-Laptop:** An einen Port, der im Management-VLAN **untagged** ist, und der Netzwerkkarte eine feste IP geben (z. B. `10.99.0.5 / 255.255.255.0`).

**Raspberry Pi, Variante A – ein VLAN:** Pi an einen Port, der in VLAN 99 untagged ist, und ihm eine feste IP geben. Am einfachsten in CNI: **System → Pi → Netzwerk-Port → Feste Adresse**, z. B. `10.99.0.2/24` (siehe [Einstellungen des Raspberry Pi](10-dhcp-und-meldungen.md#einstellungen-des-raspberry-pi)). Oder auf der Kommandozeile:

```bash
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 10.99.0.2/24
sudo nmcli con up "Wired connection 1"
```

**Raspberry Pi, Variante B – mehrere VLANs (Trunk):** Pi an einen Port, auf dem VLAN 99 und die Show-VLANs **tagged** anliegen. Dann sieht CNI auch die IP-Adressen der Geräte in den Show-VLANs und kann dort DHCP-Server sein:

```bash
sudo nmcli con add type vlan con-name mgmt99 dev eth0 id 99 \
  ipv4.method manual ipv4.addresses 10.99.0.2/24 ipv4.never-default yes
```

Achtung: Ein Interface in einem Show-VLAN heißt, der Pi ist dort auch erreichbar – dann ein Web-Passwort setzen (siehe [Installation](02-installation.md#raspberry-pi)).

Weiter: [4. Erste Schritte →](04-erste-schritte.md)
