# 4. Erste Schritte

[← Handbuch](README.md)

## Demo-Modus

Zum Ausprobieren ohne Switche: Startmenü → **CNI Demo**, Menü **CNI → Demo-Modus starten** oder **System → Allgemein → Demo ansehen**.

Die Demo simuliert das Netz einer größeren Produktion mit acht Switchen: einen Ring aus vier Aruba 2530-24G (FOH, Bühne links und rechts, Dimmercity) mit 32 Netzen, dazu einen Netgear AV-Line als Intercom-Switch, einen TP-Link, einen HP 1810 und einen ohne eigenen Treiber, den CNI als „Universal“ führt – mit Geräten, Verkehr und einer Fehlermeldung. Unter **System → Pi** gibt es außerdem einen simulierten Raspberry Pi.

Die Demo öffnet sich in einem eigenen Fenster, fängt jedes Mal frisch an und lässt deine echten Einstellungen und Projekte in Ruhe. Du kannst dort alles anklicken und „anwenden“ – es passiert nur in der Simulation. Erkennbar am gelben **Demo** neben dem Logo.

## Zugangsdaten eintragen

**System → Switche → Zugangsdaten (Standard)** (unterste Karte): Community, SSH-Benutzer, Passwort und SSH-Port, die für **alle** Switche gelten.

![Zugangsdaten für alle Switche](bilder/system-zugangsdaten.png)

Haben einzelne Switche andere Zugangsdaten (z. B. Mietgeräte), unter **Switche** beim jeweiligen Switch auf **Bearbeiten** und dort eigene Werte eintragen. Leere Felder übernehmen den Standard. Eigene Zugangsdaten hängen an der **IP-Adresse**, nicht am Namen – sie bleiben also, wenn der Switch umbenannt wird.

Passwörter zeigt CNI nie wieder an; ein leeres Passwortfeld heißt „unverändert“.

Hier stellst du bei Bedarf auch den **Gerätetyp** fest ein. Normal steht er auf **Automatisch erkennen** – CNI liest den Typ aus der SNMP-Gerätebeschreibung. Nur wenn ein Switch falsch erkannt wird, den Typ von Hand wählen.

## Switche hinzufügen

Drei Wege:

**Per IP** – **System → Switche → Switch hinzufügen**: IP eintragen, **Verbindung testen**, dann **Hinzufügen**. Bleibt das Namensfeld leer, heißt der Switch so, wie er sich selbst nennt (sein Name am Switch); antwortet er nicht, nach seiner IP.

![Switch per IP hinzufügen](bilder/system-switch-hinzufuegen.png)

**Per Suche, ohne Projekt** – **System → Switche → Gefundene Switche → Switche suchen** zeigt alle Switche mit SNMP im Suchbereich. **Hinzufügen** nimmt einen Switch mit seinem Namen am Switch auf (ist der Name in CNI schon vergeben, heißt er nach seiner IP). Braucht er andere Zugangsdaten als den Standard, übernimmt **Eigene Zugangsdaten …** IP und Namen ins Formular **Switch hinzufügen** darunter.

![Gefundene Switche direkt hinzufügen](bilder/system-gefundene-switches.png)

**Per Suche im Projekt** – **Projekt → Switche suchen** findet alle Switche mit SNMP im Suchbereich (ab Werk das eigene Netz; weitere Netze stellst du dort unter **Suchbereich → Ändern** ein). Jedem gefundenen Switch gibst du eine Rolle aus dem Projekt (siehe [Projekte](08-projekte.md)).

## Erreichbar? Verbindung testen

In der Liste unter **System → Switche** zeigt der Punkt vor jedem Switch, ob CNI ihn gerade erreicht – ohne dass du etwas drückst: **grün** = SNMP und SSH in Ordnung, **gelb** = SNMP geht, SSH nicht (der Grund steht daneben), **rot** = nicht erreichbar.

**Testen** (bei jedem Switch in der Liste) prüft die Verbindung sofort noch einmal, nacheinander:

1. **SNMP** – antwortet der Switch, welcher Typ ist er?
2. **SSH** – klappt die Anmeldung? (nicht beim HP 1810)

Das Ergebnis steht direkt darunter. Was die Fehlermeldungen bedeuten, steht in [Fehlersuche](11-fehlersuche.md).

## Firmware der Switche

Unter **System → Switche** steht in der Karte **Firmware**, welchen Stand jeder Switch selbst nennt – nach Modell sortiert.

![Firmware-Übersicht](bilder/system-firmware.png)

- **Hervorgehoben** ist ein Switch, der einen anderen Stand hat als die übrigen desselben Modells. Das ist oft der Grund, wenn sich gleiche Switche verschieden verhalten.
- Bei zwei Switchen mit zwei verschiedenen Ständen zeigt CNI beide – welcher „richtig“ ist, weiß es nicht.
- Ein Strich heißt: Dieser Switch nennt seinen Stand nicht in der Gerätebeschreibung (manche TP-Link).
- Der [Systemcheck](05-netz-und-clients.md#systemcheck-vor-der-show) nennt abweichende Stände als Hinweis.
- CNI zeigt den Stand nur an. Firmware einspielen kann es nicht.

## Switche entfernen und neuer Job

Wenn sich etwas ändert oder die Produktion vorbei ist: **System → Switche**.

![Switche entfernen](bilder/system-switches.png)

- **Entfernen** beim einzelnen Switch: CNI überwacht und konfiguriert ihn nicht mehr. Optional auch seine eigenen Zugangsdaten löschen.
- **Alle entfernen** (oben in der Karte „Switche“) für einen neuen Job: CNI vergisst alle Switche. Vorausgewählt sind „eigene Zugangsdaten einzelner Switche löschen“ und „Räume löschen“.

Dabei gilt:

- **Am Switch selbst ändert sich nichts.** Er wird nur aus CNI herausgenommen.
- **Erhalten bleiben:** Projekte, Standard-Configs, Backups und die Standard-Zugangsdaten.
- Offene Meldungen des Switches verschwinden, vorgemerkte Änderungen für ihn werden verworfen.
- Auch Switche aus der `config.yaml` bleiben entfernt – auch nach einem Neustart.
- **Wieder hinzufügen** geht jederzeit per IP oder über **Projekt → Switche suchen**.

Typischer Ablauf beim neuen Job: **Alle entfernen** → Projekt für den neuen Job wählen oder anlegen → **Switche suchen** → Rollen zuweisen (siehe [Projekte](08-projekte.md)).

## Anzeige einstellen

Unter **System → Allgemein → Anzeige**:

- **Darstellung:** System / Hell / Dunkel.
- **Navigation:** Automatisch / Unten / Oben. „Automatisch“ setzt die Bereiche (Netz, VLANs, Clients, Projekt, System) am Handy als Leiste mit Zeichen nach unten und am großen Bildschirm als Reiter nach oben.
- **Durchsatz messen:** alle 1, 2 oder 5 Sekunden. Kürzer = feinere Kurven, etwas mehr Last am Switch. 1 s ist für unsere Switche kein Problem.
- **Durchsatz anzeigen in:** bit/s oder Byte/s – gilt für alle Kurven und Zahlen in CNI. Die Wahl merkt sich das Gerät, an dem du sie triffst.

## Am Handy

Die Oberfläche passt sich ans Handy an. Tippen statt Klicken, lange drücken statt Ziehen – Details jeweils in den Kapiteln.

<img src="bilder/handy-netz.png" width="300" alt="CNI am Handy: Übersicht"> <img src="bilder/handy-ports.png" width="300" alt="CNI am Handy: Port-Matrix">

Weiter: [5. Netz und Clients →](05-netz-und-clients.md)
