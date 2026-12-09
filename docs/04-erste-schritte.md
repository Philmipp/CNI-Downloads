# 4. Erste Schritte

[← Handbuch](README.md)

## Demo-Modus

Zum Ausprobieren ohne Switches: Startmenü → **CNI Demo**, Menü **CNI → Demo-Modus starten** oder **System → Allgemein → Demo ansehen**.

Die Demo simuliert das Netz einer größeren Produktion mit acht Switches: einen Ring aus vier Aruba 2530-24G (FOH, Bühne links und rechts, Dimmercity) mit 32 Netzen, dazu einen Netgear AV-Line als Intercom-Switch, einen TP-Link, einen HP 1810 und einen ohne eigenen Treiber, den CNI als „Universal“ führt – mit Geräten, Verkehr und einer Fehlermeldung. Unter **System → Pi** gibt es außerdem einen simulierten Raspberry Pi.

Die Demo öffnet sich in einem eigenen Fenster, fängt jedes Mal frisch an und lässt deine echten Einstellungen und Projekte in Ruhe. Du kannst dort alles anklicken und „anwenden“ – es passiert nur in der Simulation. Erkennbar am gelben **Demo** neben dem Logo.

## Zugangsdaten eintragen

**System → Switches → Zugangsdaten (Standard)**: Community, SSH-Benutzer, Passwort und SSH-Port, die für **alle** Switches gelten.

![Zugangsdaten für alle Switches](bilder/system-zugangsdaten.png)

Haben einzelne Switches andere Zugangsdaten (z. B. Mietgeräte), unter **Switches** beim jeweiligen Switch auf **Bearbeiten** und dort eigene Werte eintragen. Leere Felder übernehmen den Standard. Eigene Zugangsdaten hängen an der **IP-Adresse**, nicht am Namen – sie bleiben also, wenn der Switch umbenannt wird.

Passwörter zeigt CNI nie wieder an; ein leeres Passwortfeld heißt „unverändert“.

Hier stellst du bei Bedarf auch den **Gerätetyp** fest ein. Normal steht er auf **Automatisch erkennen** – CNI liest den Typ aus der SNMP-Gerätebeschreibung. Nur wenn ein Switch falsch erkannt wird, den Typ von Hand wählen.

## Switches hinzufügen

Drei Wege:

**Per IP** – **System → Switches → Switch hinzufügen**: IP und Namen eintragen, **Verbindung testen**, dann **Hinzufügen**.

![Switch per IP hinzufügen](bilder/system-switch-hinzufuegen.png)

**Per Suche, ohne Projekt** – **System → Switches → Gefundene Switches → Switches suchen** zeigt alle Switches mit SNMP im Suchbereich. **Hinzufügen** nimmt einen Switch mit seinem Namen am Switch auf (ist der Name in CNI schon vergeben, heißt er nach seiner IP). Braucht er andere Zugangsdaten als den Standard, übernimmt **Eigene Zugangsdaten …** IP und Namen ins Formular **Switch hinzufügen** darunter.

![Gefundene Switches direkt hinzufügen](bilder/system-gefundene-switches.png)

**Per Suche im Projekt** – **Projekt → Switches suchen** findet alle Switches mit SNMP im Suchbereich (ab Werk das eigene Netz; weitere Netze stellst du dort unter **Suchbereich → Ändern** ein). Jedem gefundenen Switch gibst du eine Rolle aus dem Projekt (siehe [Projekte](08-projekte.md)).

## Verbindung testen

**Verbindung testen** (bei jedem Switch unter System → Switches) prüft nacheinander:

1. **SNMP** – antwortet der Switch, welcher Typ ist er?
2. **SSH** – klappt die Anmeldung? (nicht beim HP 1810)

Das Ergebnis steht direkt darunter. Was die Fehlermeldungen bedeuten, steht in [Fehlersuche](11-fehlersuche.md).

## Switches entfernen und neuer Job

Wenn sich etwas ändert oder die Produktion vorbei ist: **System → Switches**.

![Switches entfernen](bilder/system-switches.png)

- **Entfernen** beim einzelnen Switch: CNI überwacht und konfiguriert ihn nicht mehr. Optional auch seine eigenen Zugangsdaten löschen.
- **Alle entfernen** (oben in der Karte „Switches“) für einen neuen Job: CNI vergisst alle Switches. Vorausgewählt sind „eigene Zugangsdaten einzelner Switches löschen“ und „Räume löschen“.

Dabei gilt:

- **Am Switch selbst ändert sich nichts.** Er wird nur aus CNI herausgenommen.
- **Erhalten bleiben:** Projekte, Standard-Configs, Backups und die Standard-Zugangsdaten.
- Offene Meldungen des Switches verschwinden, vorgemerkte Änderungen für ihn werden verworfen.
- Auch Switches aus der `config.yaml` bleiben entfernt – auch nach einem Neustart.
- **Wieder hinzufügen** geht jederzeit per IP oder über **Projekt → Switches suchen**.

Typischer Ablauf beim neuen Job: **Alle entfernen** → Projekt für den neuen Job wählen oder anlegen → **Switches suchen** → Rollen zuweisen (siehe [Projekte](08-projekte.md)).

## Anzeige einstellen

Unter **System → Allgemein → Anzeige**:

- **Darstellung:** System / Hell / Dunkel.
- **Navigation:** Automatisch / Unten / Oben. „Automatisch“ setzt die Bereiche (Netz, VLANs, Clients, Projekt, System) am Handy als Leiste mit Zeichen nach unten und am großen Bildschirm als Reiter nach oben.
- **Durchsatz messen:** alle 1, 2 oder 5 Sekunden. Kürzer = feinere Kurven, etwas mehr Last am Switch. 1 s ist für unsere Switches kein Problem.

## Am Handy

Die Oberfläche passt sich ans Handy an. Tippen statt Klicken, lange drücken statt Ziehen – Details jeweils in den Kapiteln.

<img src="bilder/handy-netz.png" width="300" alt="CNI am Handy: Übersicht"> <img src="bilder/handy-ports.png" width="300" alt="CNI am Handy: Port-Matrix">

Weiter: [5. Netz und Clients →](05-netz-und-clients.md)
