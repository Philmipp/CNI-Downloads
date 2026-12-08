# 10. DHCP und Meldungen

[← Handbuch](README.md)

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
- steigende Fehler auf einem Port,
- Port stark ausgelastet (Schwelle einstellbar, Standard 90 %),
- IGMP ohne Querier,
- Aufspielen fehlgeschlagen,
- optional: SSH-Anmeldung schlägt fehl.

Aktive Meldungen zählt die Sprechblase oben rechts; antippen zeigt die Liste. Behebt sich ein Problem (Kabel wieder drin), verschwindet die Meldung von selbst.

**Einstellen:** **System → Allgemein → Benachrichtigungen** – welche Meldungen du willst, Auslastungs-Schwelle, **Testmeldung senden**.

![Benachrichtigungen einstellen](bilder/system-benachrichtigungen.png)

## Push aufs Handy

**Im selben Netz (ohne Internet):** In der CNI-App beim gespeicherten CNI „Fehler als Benachrichtigung melden“ einschalten – oder in CNI unter **System → Allgemein → Benachrichtigungen** „Auf diesem Handy benachrichtigen“. Die App fragt dann alle 15 Sekunden nach, auch wenn sie geschlossen ist, und meldet zusätzlich, wenn CNI selbst länger nicht erreichbar ist. Das Handy muss im Netz von CNI sein (z. B. im WLAN des Pi).

**Übers Internet (optional, braucht Internet am Pi):** Unter Benachrichtigungen eine ntfy-Adresse eintragen, z. B. `https://ntfy.sh/ein-langes-geheimes-thema`, und in der ntfy-App dasselbe Thema abonnieren. Das Thema wie ein Passwort behandeln – wer es kennt, liest mit.

Weiter: [11. Fehlersuche →](11-fehlersuche.md)
