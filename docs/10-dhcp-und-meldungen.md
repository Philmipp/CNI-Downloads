# 10. Raspberry Pi, DHCP und Meldungen

[← Handbuch](README.md)

## Einstellungen des Raspberry Pi

Läuft CNI auf einem Raspberry Pi, stellst du unter **System → Pi** ein, was sonst nur auf der Kommandozeile geht: die Adresse jedes Netzwerk-Anschlusses, das WLAN und die Uhrzeit. Dort fährst du den Pi auch sauber herunter. Unter Windows gibt es die Seite nicht; in der Demo steht dort ein simulierter Pi zum Ausprobieren.

![System → Pi](bilder/system-pi.png)

Ganz oben steht **So erreichst du CNI**: jeder Anschluss des Pi mit dem Netz, in dem er steckt, und der Adresse, unter der du CNI dort öffnest. „du bist hier“ markiert den Anschluss, über den du gerade verbunden bist.

**Netzwerk-Port** – der Anschluss ins Management-VLAN:

- **Automatisch (DHCP)** oder **Feste Adresse** mit Netzmaske, z. B. `10.10.1.250/23`. Gateway und DNS-Server nur eintragen, wenn der Pi über diesen Anschluss ins Internet soll – im Management-VLAN braucht er beides nicht.
- **Beides** – feste Adresse und zusätzlich DHCP: Der Pi hat an diesem Anschluss immer seine feste Adresse (für das Show-Netz) und holt sich eine zweite per DHCP, sobald im Netz ein DHCP-Server antwortet. Praktisch für Updates: Kabel an ein Netz mit Internet stecken, aktualisieren, zurückstecken – ohne etwas umzustellen. Gateway und DNS-Server kommen dann vom DHCP-Server. Solange kein DHCP-Server da ist, steht am Anschluss „verbunden · sucht DHCP“; das ist in Ordnung.
- Steckt kein Kabel, zeigt CNI, was gespeichert ist. Es gilt, sobald eines steckt.

**WLAN** – die Karte hat zwei Seiten: **Eigenes WLAN** (der Pi spannt selbst eines auf) und **Vorhandenes WLAN** (der Pi tritt einem bei, siehe [nächster Abschnitt](#den-pi-aus-einem-zweiten-netz-bedienen)). Ein Funkmodul kann immer nur eines von beiden.

Eigenes WLAN – damit erreichst du CNI vom Handy oder Laptop ohne Kabel:

- Name, Passwort (mindestens 8 Zeichen), Frequenz und Kanal. 2,4 GHz reicht weiter, 5 GHz ist meist weniger gestört (geht nur, wenn am Pi das WLAN-Land eingestellt ist).
- Der Haken **WLAN eingeschaltet** schaltet es aus und wieder an.
- Über den Feldern steht die Adresse, unter der CNI in diesem WLAN erreichbar ist.
- Das Passwort zeigt CNI nie wieder an; ein leeres Feld heißt „unverändert“.

Die VLAN-Anschlüsse des DHCP-Servers stehen zur Ansicht dabei.

### Den Pi aus einem zweiten Netz bedienen

Der eingebaute Netzwerk-Port steckt im Management-Netz der Switche – und du willst CNI vom Büro-, Regie- oder Hausnetz aus bedienen (oder dem Pi für Updates Internet geben)? Dafür bekommt der Pi einen zweiten Anschluss in dieses Netz. Es gibt zwei Wege:

**USB-Netzwerkadapter:** Adapter in den Pi stecken, Kabel ins zweite Netz. Unter **System → Pi** erscheint von selbst eine Karte **USB-Netzwerkadapter**. Dort stellst du die Adresse genauso ein wie am eingebauten Port – meist passt **Automatisch (DHCP)**. Die Adresse, die er bekommen hat, steht oben bei „So erreichst du CNI“.

**Vorhandenes WLAN:** In der Karte **WLAN** auf **Vorhandenes WLAN** umschalten, **WLANs suchen**, das WLAN antippen, Passwort eintragen, **Verbinden**.

![Der Pi tritt einem vorhandenen WLAN bei](bilder/pi-wlan.png)

- Das eigene WLAN des Pi geht dafür aus. Klappt die Verbindung nicht (falsches Passwort, außer Reichweite), läuft es sofort wieder.
- Wie jede Netzwerk-Änderung gilt der Wechsel erst [auf Probe](#erst-auf-probe-dann-behalten). **Am einfachsten machst du ihn über das Netzwerkkabel** – dann bleibst du verbunden und drückst einfach **Behalten**. Bist du dabei über das eigene WLAN des Pi verbunden, verlierst du die Verbindung und musst ihn im anderen WLAN wiederfinden (App: „Im Netz suchen“); schaffst du das nicht in drei Minuten, ist das eigene WLAN wieder da.
- Findet die Suche dein WLAN nicht, trag den Namen von Hand ein – solange das eigene WLAN läuft, sieht der Pi oft nicht alle. Versteckte WLANs und WLANs mit Benutzername und Passwort (Firmen-WLAN, „802.1X“) kann CNI nicht einrichten.
- Der Pi merkt sich das WLAN. Ist es beim Einschalten nicht in Reichweite, soll er wieder sein eigenes aufmachen – so bleibt er auch unterwegs erreichbar.
- **Zurück:** auf **Eigenes WLAN** umschalten und **Übernehmen**. Der Pi verlässt das andere WLAN und verbindet sich danach auch nicht mehr von selbst damit.

Worauf du achten musst:

- **Die beiden Netze brauchen verschiedene Adressbereiche.** Haben Management-Netz und zweites Netz denselben (z. B. beide `192.168.1.x`), weiß der Pi nicht, über welchen Anschluss er ein Gerät erreicht – Switche erscheinen dann als „nicht erreichbar“. CNI warnt oben auf der Seite, wenn das so ist.
- **Im zweiten Netz kann jeder CNI öffnen**, der dort die Adresse kennt. Setz ein [Passwort für die Oberfläche](#passwort-für-die-oberfläche) – CNI erinnert daran, sobald der Pi in mehreren Netzen steckt und keines gesetzt ist.
- Der Pi leitet von sich aus nichts zwischen den beiden Netzen weiter: Aus dem zweiten Netz bedienst du CNI, die Switche selbst erreichst du von dort nicht. Eine Firewall ist er aber nicht.

### Erst auf Probe, dann behalten

Eine falsche Adresse oder ein vertipptes WLAN-Passwort – und der Pi wäre nicht mehr erreichbar. Deshalb gilt jede Änderung am Netzwerk zuerst **drei Minuten auf Probe**. So lange steht auf jeder Seite eine Leiste:

![Leiste, solange eine Änderung auf Probe gilt](bilder/pi-auf-probe.png)

- Erreichst du CNI weiterhin, drückst du **Behalten**. Erst dann bleibt die Einstellung.
- **Zurücknehmen** stellt sofort die alte wieder her.
- Drückst du nichts – etwa weil du nicht mehr drankommst –, stellt der Pi nach drei Minuten von selbst die alte Einstellung wieder her. Auch dann, wenn er zwischendurch neu startet.
- Änderst du den Anschluss, über den du gerade verbunden bist (dort steht „du bist hier verbunden“), sagt CNI vorher, wo es danach zu finden ist, und wechselt von selbst zur neuen Adresse, sobald der Pi dort antwortet. Beim WLAN heißt das: mit dem neuen Namen und Passwort neu verbinden.
- Beim Wechsel zwischen eigenem und vorhandenem WLAN kommt ohne „Behalten“ das WLAN zurück, das vorher lief.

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

## Zugang nur zum Ansehen

Für Kollegen, FOH oder einen Bildschirm, die zuschauen, aber nichts verstellen sollen: ein zweites Passwort unter **System → Allgemein → Zugang nur zum Ansehen**.

![Zugang nur zum Ansehen](bilder/nur-ansehen-karte.png)

- Anmelden mit dem Benutzer **ansicht** und dem Passwort von dort. Den Zugang gibt es nur neben einem Passwort für CNI selbst (am Pi: „Zugang zur Oberfläche“, unter Windows: „Freigabe im Netzwerk“).
- Zu sehen sind **Übersicht**, **Karte**, die **Fronten** der einzelnen Switche (mit deren PoE- und Glasfaser-Werten), **PoE** und **Glasfaser**, dazu der Show-Monitor und die Meldungen.

  ![Die Nur-Ansicht](bilder/nur-ansehen.png)

- Unter **Switche** steht jeder Switch groß, wie er im Rack aussieht. Ein Port lässt sich antippen: Es zeigt, was dort angeschlossen ist und wie viel gerade läuft – ohne Einstellungen.

  ![Fronten in der Nur-Ansicht](bilder/nur-ansehen-fronten.png)

- **Ändern geht nicht** – auch nicht quittieren, sperren oder PoE schalten. CNI lehnt das für diesen Zugang selbst ab; es hängt nicht nur daran, dass die Knöpfe fehlen.
- Configs, Backups, Zugangsdaten, Projekte und die Clientliste als eigene Seite sieht dieser Zugang nicht.
- **So sieht es aus** zeigt dir die Ansicht, ohne dich umzumelden. Zurück: oben auf „Vorschau“ tippen.
- Das Fenster des Windows-Programms selbst hat immer den vollen Zugang.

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
- zwei Geräte mit derselben IP-Adresse,
- der Switch meldet selbst: Loop erkannt, Lüfter, Netzteil, Temperatur, PoE-Fehler (nur wenn er seine Meldungen an CNI schickt – nächster Abschnitt),
- nach einem Stromausfall war eine Datei von CNI beschädigt, und CNI hat den letzten guten Stand genommen,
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

**Windows-Programm:** Ist das Fenster minimiert oder hinter anderen Programmen, zeigt Windows eine neue Meldung zusätzlich als Benachrichtigung unten rechts. Abschalten oder ausprobieren: der Haken **Windows-Benachrichtigung** in derselben Karte (mit „testen“). Das Programm muss dafür laufen – ist das Fenster geschlossen, meldet nichts mehr. Die Benachrichtigung erscheint unter dem Namen „Windows PowerShell“; darüber löst CNI sie aus.

## Switche melden selbst

Normalerweise fragt CNI die Switche alle paar Sekunden ab. Die Switche können ihre Meldungen zusätzlich von sich aus an CNI schicken (Syslog). Das bringt drei Dinge:

- **„Link weg“ kommt sofort an.** CNI liest den Switch dann gleich neu, statt bis zur nächsten Abfrage zu warten.
- **Ganz kurze Aussetzer zählen mit.** Ein Wackelkontakt, der zwischen zwei Abfragen kommt und geht, fiel sonst nicht auf.
- **Loop, Lüfter, Netzteil, Temperatur und PoE-Fehler** erfährt CNI überhaupt nur so – und meldet sie weiter.

**System → Allgemein → Switche melden selbst** zeigt, ob der Empfang läuft und welcher Switch schon schickt:

![Switche melden selbst](bilder/switche-melden.png)

- **Aruba:** **Bei … einrichten** merkt je Switch eine Zeile vor (`logging <Adresse von CNI>`). Wie immer kommt sie erst nach der Vorschau unter **Änderungen** auf den Switch.
- **Netgear, TP-Link, HP 1810, andere:** In der Weboberfläche des Switches als **Syslog-Server** die Adresse eintragen, die in der Karte steht.
- **Standard-Config:** Dieselbe Zeile gehört in eure Standard-Config. Sonst ist sie nach dem Zurücksetzen weg.
- Die letzten Meldungen eines Switches stehen unter **Switche → Ports** in **Meldungen des Switches** (die letzten 200, bis CNI neu startet).

  ![Meldungen eines Switches](bilder/switch-meldungen.png)

- CNI hört auf Port 514 (UDP). Unter Windows muss die Firewall das Programm zulassen (dieselbe Frage wie beim ersten Start). Anderer Port oder ganz aus: `syslog_port` in der `config.yaml` (0 = aus).
- Wechselt CNI seine Adresse (anderer Pi, Laptop statt Pi), schicken die Switche weiter an die alte. Die Karte zeigt dann „schickt noch nichts an CNI“ – einmal neu einrichten.
- Meldungen von Adressen, die CNI nicht als Switch kennt, zeigt die Karte unten. Der Inhalt einer Meldung wird nur angezeigt, nie ausgeführt.

Noch nicht an echten Switchen erprobt: Die Muster, an denen CNI „Link weg“, Loop und die anderen Arten erkennt, stammen aus den Handbüchern der Hersteller.

## Wenn dem Pi der Strom wegbleibt

Auf einer Produktion zieht früher oder später jemand den Stecker. CNI schreibt seine eigenen Dateien deshalb so, dass dabei nichts kaputtgeht:

- Eine Datei wird immer **ganz oder gar nicht** ersetzt. Eine halbe Switch-Liste oder leere Einstellungen gibt es nicht.
- Vom Stand davor bleibt eine **Reserve** liegen (`….bak` im Datenordner). Ist eine Datei nach einem Stromausfall trotzdem leer oder beschädigt, nimmt CNI die Reserve und meldet das („Beschädigte Datei – letzter guter Stand genommen“). Dann kurz prüfen, ob die letzte Änderung noch da ist.
- Das gilt für Switch-Liste, Einstellungen, Zugangsdaten, Projekte, Räume, gesperrte Ports, DHCP-Bereiche, Standard-Configs und den Verlauf – auf dem Pi wie unter Windows.
- Ein **Update** tauscht das Programm in einem Schritt: Bleibt dabei der Strom weg, ist entweder noch das alte oder schon das neue da.

Was das nicht ist: ein Schreibschutz für die ganze SD-Karte. Das Betriebssystem des Pi schreibt weiter wie gewohnt. Eine Sicherung von CNI (System → Backups → **CNI sichern**) vor einer Produktion bleibt eine gute Idee.

## Push aufs Handy

**Im selben Netz (ohne Internet):** In der CNI-App beim gespeicherten CNI „Fehler als Benachrichtigung melden“ einschalten – oder in CNI unter **System → Allgemein → Benachrichtigungen** „Auf diesem Handy benachrichtigen“. Die App fragt dann alle 15 Sekunden nach, auch wenn sie geschlossen ist, und meldet zusätzlich, wenn CNI selbst länger nicht erreichbar ist. Das Handy muss im Netz von CNI sein (z. B. im WLAN des Pi).

**Übers Internet (optional, braucht Internet am Pi):** Unter Benachrichtigungen eine ntfy-Adresse eintragen, z. B. `https://ntfy.sh/ein-langes-geheimes-thema`, und in der ntfy-App dasselbe Thema abonnieren. Das Thema wie ein Passwort behandeln – wer es kennt, liest mit.

Weiter: [11. Fehlersuche →](11-fehlersuche.md)
