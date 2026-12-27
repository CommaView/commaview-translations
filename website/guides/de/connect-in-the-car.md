---
title: "Im Auto ohne WLAN zu Hause verbinden"
description: "Bringen Sie Handy und comma im Auto in ein Netzwerk: den Hotspot Ihres Handys, des comma oder eines Bildschirms im Auto, und was zu tun ist, wenn CommaView das comma nicht erreicht."
topic: start
order: 3
kind: walkthrough
lede: "Live View geht direkt vom comma zu Ihrem Handy, über ein lokales Netzwerk, nicht über das Internet. Wessen Netzwerk das ist, spielt für CommaView keine Rolle: Ihr Handy und das comma müssen nur im selben sein. Im Auto ist das meist ein Hotspot."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView eingerichtet"
    text: "Ihr comma ist mit diesem Handy gekoppelt. Noch nicht? [CommaView einrichten](/de/guides/setup)."
  - title: "Das Auto an"
    text: "Das comma schläft, wenn das Auto aus ist. Schalten Sie das Auto ein, in P."
howItWorks:
  - title: "Ihr comma"
    text: "Stellt Live View und Aufnahmen in dem Netzwerk bereit, in dem es ist."
    edge: "ein Hotspot"
  - title: "Ihr Handy"
    text: "Die Kopplung bleibt beim Netzwechsel erhalten."
steps:
  - id: network
    title: "Handy und comma in ein Netzwerk bringen"
    body: |
      Wählen Sie, was zu Ihrem Auto passt: Am einfachsten ist meist das Netz, das mit dem Auto von selbst startet. Das comma verbinden Sie auf seinem eigenen Bildschirm unter **Einstellungen › Netzwerk** mit einem Netz.
    tabs:
      - label: "Hotspot Ihres Handys"
        body: "Schalten Sie den Hotspot Ihres Handys ein und verbinden Sie das comma damit. CommaView auf demselben Handy erreicht das comma darüber, und das comma bekommt darüber auch Internet."
      - label: "Hotspot des comma"
        body: "Schalten Sie den Hotspot des comma ein (openpilot nennt ihn Tethering: beim comma four **Einstellungen › Netzwerk › Tethering aktivieren**, beim comma 3X **Einstellungen › Netzwerk › Erweitert › Tethering aktivieren**) und verbinden Sie Ihr Handy in seinen WLAN-Einstellungen damit. Der Hotspot des comma bietet kein Internet."
      - label: "Hotspot eines Bildschirms im Auto"
        body: "Kann eine AI-Box oder ein Infotainment einen Hotspot teilen (viele mit SIM-Karte können das), schalten Sie ihn ein und verbinden Sie das comma damit, und Ihr Handy, falls Sie eines nutzen. Mehr unter [Bildschirme im Auto](/de/guides/car-screens)."
  - id: home
    title: "CommaView öffnen"
    body: |
      Die Startseite zeigt Ihr comma als **Verbunden**, sobald es im neuen Netzwerk antwortet: CommaView findet es von selbst, auch unter einer neuen Adresse.

      Noch offline? [Prüfen Sie die Verbindung](/de/guides/comma-not-found#step-home). Blockiert ein anderes VPN den lokalen Zugriff, pausieren Sie es und versuchen Sie es erneut.
  - id: live-view
    title: "Live View öffnen"
    body: |
      Tippen Sie auf der Startseite auf **Live View öffnen**.

      [Live View bedienen](/de/guides/live-view#step-open) · [Kein Bild?](/de/guides/comma-not-found#step-live-view) · [Weitere Meldungen](/de/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Live View öffnen**, die Hauptschaltfläche der Startseite."
  - id: address
    title: "Wird es immer noch nicht gefunden, die Adresse eingeben"
    body: |
      Blockiert das Netzwerk die automatische Suche, [geben Sie die IP-Adresse des comma ein](/de/guides/comma-not-found#step-address). Isoliert der Hotspot die Geräte voneinander, wechseln Sie den Hotspot.
check: "Die Startseite zeigt Ihr comma als **Verbunden**, und Live View zeigt die Straße mit dem Fahrpfad darüber."
fixes:
  - q: "CommaView sagt, es braucht Internet zum Erneuern"
    a: "Während der Beta erneuert CommaView ab und zu seinen Zugangspass, und der Hotspot des comma zählt nicht als Internet. Geben Sie dem Handy kurz mobile Daten oder ein WLAN mit Internet."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
