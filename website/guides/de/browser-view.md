---
title: "Live View im Browser Ihres Autos zeigen"
description: "Browser View · Ihr Handy überträgt Live View im lokalen WLAN an einen kompatiblen Autobrowser. Im Auto ist keine Installation nötig."
topic: screens
order: 2
kind: walkthrough
lede: "Ihr Handy überträgt Live View im lokalen WLAN an einen kompatiblen Autobrowser. Im Auto ist keine Installation nötig."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View funktioniert"
    text: "CommaView auf Ihrem Android-Handy, iPhone oder iPad, gekoppelt mit Ihrem comma. Noch nicht? [CommaView einrichten](/de/guides/setup)."
  - title: "Ein Browser im Auto"
    text: "Ein Tesla, ein anderes Auto mit Webbrowser oder ein Tablet oder Laptop im Auto."
  - title: "Ein Netzwerk"
    text: "Das Auto und Ihr comma im Hotspot Ihres Handys oder in einem anderen Netz, das alle drei teilen."
howItWorks:
  - title: "Ihr comma"
    text: "Sendet Live View wie gewohnt an Ihr Handy."
  - title: "Ihr Handy"
    text: "Liefert das Bild als Webseite, geschützt durch einen achtstelligen Code."
    edge: "Hotspot"
  - title: "Der Browser des Autos"
    text: "Öffnet die Seite: 20 Bilder pro Sekunde, 720p oder 1080p, bis zu vier Browser."
steps:
  - id: hotspot
    title: "Ein Netzwerk"
    body: |
      Prüfen Sie in den WLAN-Einstellungen des Autos, ob Auto, Handy und comma im selben Netz sind. [Im Auto ohne WLAN zu Hause verbinden](/de/guides/connect-in-the-car#step-network)
  - id: start
    title: "Browser View in den Details von Live View starten"
    body: |
      [Live View](/de/guides/live-view#step-details) → **Details** → **Browser View**

      Tippen Sie in **Details** auf **Browser View**. Lesen Sie die Karte im neuen Fenster und tippen Sie unten auf **Starten**.
    screen: live-view-browser-view
  - id: vpn
    title: "Auf den Kurzlink warten"
    body: |
      Warten Sie, bis das Handy das Zertifikat für lokales HTTPS eingerichtet hat. Öffnen Sie **Details** für direkte Adressen und Verbindungsstatus.
    screen: live-view-browser-view-on
  - id: open
    title: "Den Kurzlink im Browser des Autos eingeben"
    body: |
      Die Karte zeigt einen Kurzlink mit Ihrem achtstelligen Code, etwa `commaview.app/48291374`. Geben Sie ihn im Browser des Autos ein und tippen Sie auf **Öffnen**. Ist das Auto online und CommaView angemeldet, findet die Seite Ihr Handy und öffnet Live View über eine sichere Verbindung.
    warn: "**Kein Internet im Auto?** Der Kurzlink braucht es. Nutzen Sie stattdessen die eigene Adresse des Handys: siehe [Kein Internet im Auto](#kein-internet-im-auto)."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "Die Seite als Lesezeichen speichern"
    body: |
      Die Adresse der Seite bleibt gleich. Öffnen Sie also beim nächsten Mal, wenn das Auto online ist, das Lesezeichen, statt den Kurzlink einzugeben. Ein neuer Code macht das alte Lesezeichen ungültig.
check: "Prüfen Sie, ob das Bild läuft. Unter **Details** sehen Sie Browseranzahl und Bildrate. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **Stoppen** beendet Browser View."
fixes:
  - q: "„Wartet auf den Browser des Autos“, und nichts öffnet sich"
    a: "Prüfen Sie in den WLAN-Einstellungen des Autos, ob Auto, Handy und comma im selben Netz sind. [Im Auto ohne WLAN zu Hause verbinden](/de/guides/connect-in-the-car#step-network)"
  - q: "„Aktivieren Sie den Hotspot von diesem Handy“"
    a: "Das Handy ist weder in einem WLAN noch hat es einen Hotspot, den das Auto teilen könnte. Die Adresse erscheint innerhalb von 5 Sekunden, nachdem eines davon eingeschaltet ist."
  - q: "Eine Warnung, an der Sie nicht vorbeikommen"
    a: "Nutzen Sie den Kurzlink, während das Auto online ist, oder das einfache Bild ([Kein Internet im Auto](#kein-internet-im-auto))."
  - q: "Das Bild stoppt in D"
    a: "Das Auto kann die Bildausgabe anhalten (`0 fps · hidden`). Geben Sie Modell und Softwareversion an. [Ein Support-Paket senden](/de/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## Kein Internet im Auto

**Browser View** → **Details**

Verwenden Sie nur Adressen vom Handy. Bei HTTPS kann eine Zertifikatswarnung erscheinen. HTTP liefert ein einfaches Bild ohne Verschlüsselung. Nutzen Sie es nur in einem vertrauenswürdigen Netz.

## Optionen auf der Karte

- **Bild von Browser View: 720p oder 1080p.** 1080p ist schärfer und belastet Handy und Hotspot mehr. 720p, bis Sie etwas wählen.
- **Mit Live View starten.** Browser View startet bei jedem Öffnen von Live View. Stoppen Sie es, bleibt es gestoppt, bis Live View das nächste Mal öffnet.
- **Neuer Code.** Erstellt einen neuen achtstelligen Code, damit eine Adresse, die jemand anderes gesehen hat, nicht mehr funktioniert. Öffnen Sie die neue Adresse im Auto.
- **Bedienung im Auto.** Das Menü unten rechts lässt sich verschieben. Fit zeigt das ganze Bild, Fill kann Ränder abschneiden. Blenden Sie Bedienelemente ein oder aus oder wählen Sie, falls verfügbar, Vollbild. Bei aktiver Bedienung speichert ein Doppeltipp einen Moment. [Eine Fahrt in Live View aufnehmen](/de/guides/record#step-recording)
- **Die Fahrerkamera** erscheint auch im Auto, solange **Fahrercam** in Live View an ist.

## Während es läuft

- **Unter Android läuft Browser View weiter, wenn das Handy gesperrt ist** oder in einer anderen App. Seine Benachrichtigung meldet „Live View wird in Browser View gezeigt“, und ihr **Stoppen** beendet es.
- **Auf iPhone und iPad läuft Browser View, solange CommaView auf dem Bildschirm ist.** Damit es bei gesperrtem Handy oder in einer anderen App weiterläuft, schalten Sie **Bei ausgeschaltetem Bildschirm weiterlaufen** unter Einstellungen › Livestream ein: CommaView nutzt dann den Standort des Handys, solange Browser View läuft.
- **Wenn Sie Live View verlassen, endet es**, wie auch „Live gehen“ und Live-Kopien.
- Browser View bleibt stumm. Neue Streams und Live-Kopien können das gewählte [Mikrofon](/de/guides/go-live#step-choices) nutzen. [Fehlt der Ton](/de/guides/go-live#fixes), starten Sie die betroffene Ausgabe mit Ton neu. Browser View kann offen bleiben.

## Datenschutz und Sicherheit

- Das Bild geht nur an Browser im Hotspot oder WLAN Ihres Handys, die den Code haben. Nie über mobile Daten und nie über die Server von CommaView.
- Zehn falsche Codes in einer Minute von einem Gerät sperren es für eine Minute aus, und ein Gerät, das schon zusieht, sieht weiter zu.
- Während Browser View läuft, sendet Ihr Handy dem Kontodienst von CommaView seinen Code, seine Ports und die private Adresse des Hotspots oder WLANs, damit der Kurzlink Ihr Handy findet. Wer den Code hat, kann diese Angaben und den `commaview.app`-Namen Ihres Handys sehen, solange Browser View läuft und bis zu 2 Stunden, nachdem es unerwartet gestoppt hat; keine davon öffnet etwas ohne den Hotspot oder das WLAN Ihres Handys. Sie werden 30 Tage nach der letzten Nutzung von Browser View gelöscht. Der `commaview.app`-Name Ihres Handys und das Datum seines letzten Zertifikats bleiben, solange Ihr Konto besteht. Zertifikate sind öffentlich, deshalb bleibt dieser Name in Certificate-Transparency-Logs; er sagt nichts über Sie, Ihr Auto oder Ihr comma. Einzelheiten stehen in [der Datenschutz-Erklärung](/privacy).

## Fragen

**Brauche ich eine AI-Box oder ein neues Infotainment?** Nein. Browser View nutzt den Browser, den Ihr Auto schon hat. Hat Ihr Auto stattdessen CarPlay oder Android Auto, kann eine [Android-AI-Box](/blog/android-ai-box-commaview) CommaView direkt auf dem Bildschirm des Autos ausführen. [CommaView auf einer Android-AI-Box ausführen](/de/guides/ai-box)

**Verbraucht es meine mobilen Daten?** Das Bild nicht: Es geht über den Hotspot vom Handy zum Auto. Die Seite des Kurzlinks und die eigene Nutzung des Hotspots durch das Auto schon.

## Sicherheit

Richten Sie Browser View im Stand ein und lassen Sie es dann in Ruhe. Bedienen Sie CommaView nicht während der Fahrt: Behalten Sie die Augen auf der Straße und die Hände am Lenkrad, wie openpilot es verlangt. Die Warnungen Ihres comma und die Instrumente Ihres Autos haben Vorrang. CommaView zeigt nur, was das comma sieht.
