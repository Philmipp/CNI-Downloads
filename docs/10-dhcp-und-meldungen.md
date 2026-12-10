# 10. Raspberry Pi, DHCP und Meldungen

[← Handbuch](README.md)

## Einstellungen des Raspberry Pi

Läuft CNI auf einem Raspberry Pi, stellst du unter **System → Pi** ein, was sonst nur auf der Kommandozeile geht: die Adresse des Netzwerk-Ports, das eigene WLAN und die Uhrzeit. Dort fährst du den Pi auch sauber herunter. Unter Windows gibt es die Seite nicht; in der Demo steht dort ein simulierter Pi zum Ausprobieren.

![System → Pi](bilder/system-pi.png)

**Netzwerk-Port** – der Anschluss ins Management-VLAN:

- **Automatisch (DHCP)** oder **Feste Adresse** mit Netzmaske, z. B. `10.10.1.250/23`. Gateway und DNS-Server nur eintragen, wenn der Pi über diesen Anschluss ins Internet soll – im Management-VLAN braucht er beides nicht.
- **Beides** – feste Adresse und zusätzlich DHCP: Der Pi hat an diesem Anschluss immer seine feste Adresse (für das Show-Netz) und holt sich eine zweite per DHCP, sobald im Netz ein DHCP-Server antwortet. Praktisch für Updates: Kabel an ein Netz mit Internet stecken, aktualisieren, zurückstecken – ohne etwas umzustellen. Gateway und DNS-Server kommen dann vom DHCP-Server. Solange kein DHCP-Server da ist, steht am Anschluss „verbunden · sucht DHCP“; das ist in Ordnung.
- Steckt kein Kabel, zeigt CNI, was gespeichert ist. Es gilt, sobald eines steckt.

**Eigenes WLAN** – damit erreichst du CNI vom Handy oder Laptop ohne Kabel:

- Name, Passwort (mindestens 8 Zeichen), Frequenz und Kanal. 2,4 GHz reicht weiter, 5 GHz ist meist weniger gestört (geht nur, wenn am Pi das WLAN-Land eingestellt ist).
- Der Haken **WLAN eingeschaltet** schaltet es aus und wieder an.
- Über den Feldern steht die Adresse, unter der CNI in diesem WLAN erreichbar ist.
- Das Passwort zeigt CNI nie wieder an; ein leeres Feld heißt „unverändert“.

Steckst du später einen USB-Netzwerkadapter oder eine zweite WLAN-Karte an, erscheint dafür von selbst eine weitere Karte. Die VLAN-Anschlüsse des DHCP-Servers stehen zur Ansicht dabei.

### Erst auf Probe, dann behalten

Eine falsche Adresse oder ein vertipptes WLAN-Passwort – und der Pi wäre nicht mehr erreichbar. Deshalb gilt jede Änderung am Netzwerk zuerst **drei Minuten auf Probe**. So lange steht auf jeder Seite eine Leiste:

![Leiste, solange eine Änderung auf Probe gilt](bilder/pi-auf-probe.png)

- Erreichst du CNI weiterhin, drückst du **Behalten**. Erst dann bleibt die Einstellung.
- **Zurücknehmen** stellt sofort die alte wieder her.
- Drückst du nichts – etwa weil du nicht mehr drankommst –, stellt der Pi nach drei Minuten von selbst die alte Einstellung wieder her. Auch dann, wenn er zwischendurch neu startet.
- Änderst du den Anschluss, über den du gerade verbunden bist (dort steht „du bist hier verbunden“), sagt CNI vorher, wo es danach zu finden ist, und wechselt von selbst zur neuen Adresse, sobald der Pi dort antwortet. Beim WLAN heißt das: mit dem neuen Namen und Passwort neu verbinden.

### Uhrzeit und Ausschalten

- **Uhrzeit:** Ohne Internet weiß der Pi nach dem Einschalten die Zeit nicht – dann stimmen die Zeiten bei Backups und Meldungen nicht. **Uhrzeit von diesem Gerät übernehmen** stellt seine Uhr nach deinem Handy oder Laptop.
- **Neu starten** und **Herunterfahren:** Den Pi herunterfahren, bevor du den Strom trennst – sonst kann die Speicherkarte Schaden nehmen. Die Switche laufen weiter, nur CNI ist so lange weg.

Gut zu wissen:

- **Wer CNI öffnen kann, kann auch diese Einstellungen ändern.** Ist der Pi über sein WLAN oder ein Show-VLAN erreichbar, gib dem WLAN ein Passwort und setz ein Passwort für die Oberfläche (nächster Abschnitt).
- Adresse und WLAN brauchen den NetworkManager. Raspberry Pi OS bringt ihn ab „Bookworm“ mit; auf älteren Systemen zeigt CNI dort einen Hinweis.
- Kommt der Pi von einer älteren CNI-Version, ist die Seite nach dem Update von selbst da.

## Passwort für die Oberfläche

Ohne Passwort kann jeder, der im selben Netz ist, CNI bedienen. Am Raspberry Pi setzt du eines unter **System → Allgemein → Zugang zur Oberfläche**:

![Passwort für die Oberfläche setzen](bilder/system-zugang.png)

- Passwort zweimal eintippen (mindestens 8 Zeichen), **Passwort setzen**. Der Benutzername ist `admin`.
- Danach fragt der Browser einmal nach Benutzername und Passwort, die Android-App auch.
- CNI speichert das Passwort nicht lesbar und zeigt es nie wieder an. **Passwort ändern** und **Passwort entfernen** gehen an derselben Stelle.
- **Vergessen?** Am Pi die Datei `/opt/cni/data/web_auth.json` löschen und CNI neu starten (`sudo systemctl restart cni`) – dann ist CNI wieder ohne Passwort offen.
- Im **Windows-Programm** stellst du das Passwort bei der **Freigabe im Netzwerk** ein (System → Allgemein); das eigene Fenster braucht keins.
- Ein Passwort aus der `config.yaml` (`web: password:`) gilt weiter, solange in der Oberfläche keines gesetzt ist.

## DHCP-Server (nur Raspberry Pi)

Der Pi kann in jedem VLAN DHCP-Server sein – praktisch für Laptops, Tablets und Geräte, die eine Adresse brauchen.

**System → DHCP**: Pro VLAN einen Bereich anlegen:

- IP des Pi in diesem VLAN,
- Vergabebereich (von–bis),
- Lease-Dauer,
- optional Gateway und DNS.

Dann **Speichern & starten**. Vergebene Adressen stehen in der Liste und mit Hostname in der Clientliste.

Voraussetzungen:

- Der Pi hängt an einem Port, auf dem diese VLANs **tagged** anliegen.
- In dem VLAN läuft **kein anderer DHCP-Server**.
- Ist DHCP-Snooping an, muss der Port zum Pi vertrauenswürdig sein (CNI macht das standardmäßig so).

Unter Windows gibt es keinen DHCP-Server in CNI.

## Meldungen

CNI prüft laufend und meldet:

- Switch nicht erreichbar,
- Uplink, Trunk oder geschützter Port getrennt,
- Port verliert immer wieder den Link – drei Mal in zehn Minuten an einem Uplink, vier Mal an einem anderen Port. Das ist fast immer ein **Wackelkontakt**: Kabel, Stecker, Gegenstelle prüfen,
- steigende Fehler auf einem Port,
- Port stark ausgelastet (Schwelle einstellbar, Standard 90 %),
- IGMP ohne Querier,
- Aufspielen fehlgeschlagen,
- optional: SSH-Anmeldung schlägt fehl.

Offene Meldungen zählt die Sprechblase oben rechts; antippen zeigt die Liste. Behebt sich ein Problem (Kabel wieder drin), verschwindet die Meldung von selbst.

**Zur Fehlerstelle:** Meldung antippen – CNI springt dorthin, wo du etwas tun kannst: zum Switch unter **Switche → Ports** (bei einer Meldung zu einem Port öffnet sich gleich dessen Fenster), bei „nicht erreichbar“ und SSH nach **System → Switche**, bei IGMP zur IGMP-Seite.

**Quittieren:** Hast du dich um eine Meldung gekümmert, der Fehler besteht aber noch (der Switch ist absichtlich aus, das Kabel wird später getauscht), tippe in der Liste auf **Quittieren** – oder auf **Alle quittieren**. Die Meldung zählt dann nicht mehr mit und verschwindet aus dem Show-Monitor. Sie steht weiter unter **Quittiert**, bis der Fehler behoben ist; **Wieder zeigen** holt sie zurück. Gibt es nur noch quittierte Meldungen, bleibt die Sprechblase grau und ohne Zahl stehen.

- Quittiert ist für alle, die auf dieses CNI schauen – am Laptop, am Handy und auf dem Monitor. Die Benachrichtigung in der Android-App verschwindet dabei mit.
- Tritt derselbe Fehler später **neu** auf, ist das eine neue Meldung.
- Nach einem Neustart von CNI ist das Quittieren vergessen: Besteht der Fehler dann noch, meldet CNI ihn wieder.

**Einstellen:** **System → Allgemein → Benachrichtigungen** – welche Meldungen du willst, Auslastungs-Schwelle, **Testmeldung senden**.

![Benachrichtigungen einstellen](bilder/system-benachrichtigungen.png)

## Push aufs Handy

**Im selben Netz (ohne Internet):** In der CNI-App beim gespeicherten CNI „Fehler als Benachrichtigung melden“ einschalten – oder in CNI unter **System → Allgemein → Benachrichtigungen** „Auf diesem Handy benachrichtigen“. Die App fragt dann alle 15 Sekunden nach, auch wenn sie geschlossen ist, und meldet zusätzlich, wenn CNI selbst länger nicht erreichbar ist. Das Handy muss im Netz von CNI sein (z. B. im WLAN des Pi).

**Übers Internet (optional, braucht Internet am Pi):** Unter Benachrichtigungen eine ntfy-Adresse eintragen, z. B. `https://ntfy.sh/ein-langes-geheimes-thema`, und in der ntfy-App dasselbe Thema abonnieren. Das Thema wie ein Passwort behandeln – wer es kennt, liest mit.

Weiter: [11. Fehlersuche →](11-fehlersuche.md)
