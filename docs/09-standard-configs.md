# 9. Standard-Configs und Zurücksetzen

[← Handbuch](README.md)

Nach der Produktion sollen die Switches wieder so aussehen wie in eurem Lager-Standard. Unter **System → Standard** hinterlegst du dafür eure Standard-Configs und setzt Switches mit einem Klick darauf zurück.

Das Zurücksetzen geht bei **Aruba-Switches**. Netgear, TP-Link und HP 1810 setzt du über ihre eigene Weboberfläche zurück.

![Standard-Configs](bilder/system-standard.png)

## Standard-Configs hinterlegen

Beliebig viele, z. B. eine pro Switch:

- **Dateien hochladen** – mehrere auf einmal; der Name kommt aus dem Hostnamen in der Datei.
- **Von Switch übernehmen** / **Von allen Switches übernehmen** – speichert die aktuelle Config jedes Switches als dessen Vorlage. Am besten einmal machen, wenn alle Switches frisch im Lager-Standard sind.
- **★** markiert eine Vorlage als **„für alle“** – sie gilt für Switches ohne eigene Vorlage.
- **Anzeigen** zeigt den Inhalt, **✕** löscht die Vorlage.

## Welche Vorlage bekommt welcher Switch?

Die erste passende Regel gewinnt:

1. von Hand gewählt (Auswahl „Vorlage“ beim Switch),
2. eine IP-Adresse in der Vorlage = Management-IP des Switches,
3. Hostname in der Vorlage = Hostname des Switches,
4. die Vorlage „für alle“.

Pro Switch siehst du die gewählte Vorlage und ob der Switch ihr entspricht oder wie viele Zeilen abweichen. **Vorschau** zeigt genau, was sich ändert und was erhalten bleibt.

## Zurücksetzen

Switches auswählen → **Auf Standard zurücksetzen**. CNI

- sichert die aktuelle Config als Backup,
- baut für jeden Switch die neue Config:
  - **eigene Vorlage** (die IP des Switches steht drin): alles aus der Vorlage, auch Hostname und IPs – ein für die Produktion in „FOH“ umbenannter Switch heißt danach wieder wie im Standard,
  - **Vorlage „für alle“**: Hostname, Aliase, VLAN-IPs und Gateway des Switches bleiben erhalten,
- lässt den Switch die Config per TFTP vom CNI-Rechner holen; **der Switch startet dabei neu**,
- arbeitet die Switches nacheinander ab: die weit entfernten zuerst, den Switch, an dem CNI hängt, zuletzt. Bei einem Fehler stoppt die Reihe,
- prüft nach dem Neustart, ob der Switch jetzt der Vorlage entspricht.

**Schutz:** Ein anderes Modell als in der Vorlage oder ein fehlendes Management-VLAN in der Vorlage blockiert das Zurücksetzen.

**Windows:** Die Firewall muss CNI erlauben (beim ersten Start „Zulassen“), sonst kommt der Switch nicht an die Datei.

## SSH-Schlüssel

Normalerweise meldet sich CNI mit Benutzer und Passwort an. Nehmen eure Switches nur SSH-Schlüssel an:

- **Euren vorhandenen Team-Schlüssel** auf dem CNI-Rechner hinterlegen – an den Switches ändert sich nichts. Auf dem Pi ersetzt er `/opt/cni/data/cni_rsa`; unter Windows trägst du den Pfad zur Schlüsseldatei in der `config.yaml` unter `defaults:` bei `ssh_key_file:` ein. Im Zweifel den fragen, der CNI bei euch betreut.
- Oder den **Schlüssel von CNI** (Pi: unten auf dieser Seite, **Kopieren**) auf die Switches und in eure Standard-Configs eintragen.

CNI probiert immer zuerst den Schlüssel und dann das Passwort.

Weiter: [10. Raspberry Pi, DHCP und Meldungen →](10-dhcp-und-meldungen.md)
