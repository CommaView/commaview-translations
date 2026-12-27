---
title: "CommaView auf einem Tablet oder Bildschirm im Auto nutzen"
description: "Live View von CommaView auf einem größeren Bildschirm: Android-Infotainment, Android-AI-Box am Bildschirm des Autos oder Tablet in einer Halterung. Installation, Netzwerk, Kopplung und Layout."
topic: screens
order: 3
kind: walkthrough
lede: "Die Bildschirme von comma 3X und comma four sind klein. CommaView zeigt Live View Ihres comma auf einem größeren: einem Android-Infotainment, einer Android-AI-Box am Bildschirm des Autos oder einem Handy oder Tablet in einer Halterung. Der Bildschirm im Auto führt seine eigene Kopie von CommaView aus, gekoppelt mit Ihrem comma."
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 oder neuer, oder ein iPad"
    text: "Ein Infotainment, eine AI-Box, ein Handy oder Tablet mit Android 8 oder neuer, auf dem Sie eine App installieren können. Ein iPad oder iPhone in einer Halterung geht auch."
  - title: "Ihre Einladung"
    text: "Die E-Mail-Adresse, an die Ihre CommaView-Einladung ging, zum Anmelden auf my.commaview.com und in der App."
  - title: "CommaView auf Ihrem Handy"
    text: "Am einfachsten: Richten Sie Ihr comma zuerst von Ihrem Handy aus ein und koppeln Sie dann den Bildschirm im Auto. [CommaView einrichten](/de/guides/setup)."
howItWorks:
  - title: "Ihr comma"
    text: "Sendet Live View über ein lokales Netzwerk, nicht über das Internet."
    edge: "Hotspot oder WLAN"
  - title: "Der Bildschirm im Auto"
    text: "Führt sein eigenes CommaView aus, gekoppelt mit Ihrem comma."
steps:
  - id: install
    title: "Bildschirm auswählen"
    body: |
      - **Ein Android-Infotainment.** Ein nachgerüstetes Infotainment mit Android 8 oder neuer: CommaView wird darauf wie auf einem Handy installiert und läuft während der Fahrt auf dem Bildschirm des Autos.
      - **Eine Android-„AI-Box“.** Ein kleiner Android-Computer, der in den kabelgebundenen CarPlay- oder Android-Auto-Anschluss des Autos gesteckt wird und dort seinen eigenen Android-Bildschirm zeichnet. CommaView läuft auf der Box, nicht auf Ihrem Handy. Siehe [CommaView auf einer Android-AI-Box ausführen](/de/guides/ai-box).
      - **Ein Handy oder Tablet in einer Halterung.** Jedes Android-Handy oder -Tablet, ein iPhone oder ein iPad, in einer Armaturenbrett- oder Lüftungshalterung, die Ihnen nicht die Sicht nimmt. Der einfachste Weg, und der, den die meisten nutzen.
      - [Live View im Browser Ihres Autos zeigen](/de/guides/browser-view)

      **Was nicht funktioniert, und warum**

      - **CarPlay und Android Auto vom Handy.** CommaView ist keine CarPlay- oder Android-Auto-App. Diese Plattformen lassen Handy-Apps kein Video zeigen, während das Auto fährt.
      - **Das Handy aufs Auto spiegeln.** Adapter, die den Bildschirm eines Handys über CarPlay oder Android Auto spiegeln, werden nicht unterstützt. Nutzen Sie stattdessen eine Android-AI-Box oder ein Infotainment, das CommaView selbst ausführt.
      - **Google integriert (Android Automotive).** Diese Autos installieren Apps nur aus ihrem eigenen Play Store, und dort ist CommaView nicht.

      [App holen und anmelden](/de/guides/setup#step-get-the-app)

      Android erfordert Google Play. Ist Ihr comma schon eingerichtet, hören Sie nach der Anmeldung auf.

      Während der Beta braucht es ab und zu Internet, um seinen Zugangspass zu erneuern. Geben Sie ihm also zumindest hin und wieder ein WLAN mit Internet.
  - id: network
    title: "Ins selbe Netzwerk wie das comma bringen"
    body: |
      Live View geht über ein lokales Netzwerk direkt vom comma zum Bildschirm im Auto. Beide müssen nur im selben sein, und im Auto ist das meist ein Hotspot. Wählen Sie das Netz, das mit dem Auto von selbst startet: Das ist meist am einfachsten.
    note: "Schalten Sie jedes VPN auf dem Bildschirm im Auto aus. Manche Hotspots halten die Geräte darin voneinander getrennt: Findet der Bildschirm im Auto das comma in einem nicht, versuchen Sie ein anderes. Mehr unter [Im Auto verbinden](/de/guides/connect-in-the-car#step-network)."
  - id: pair
    title: "Mit Ihrem comma koppeln"
    body: |
      Läuft CommaView auf Ihrem comma schon über Ihr Handy, koppeln Sie den Bildschirm im Auto, statt es neu einzurichten. Er bekommt einen eigenen Schlüssel.

      [Auf Ihrem Handy „Weiteres Handy koppeln“ öffnen](/de/guides/another-phone#step-device-settings)

      Ohne Kamera geben Sie die IP-Adresse des comma und die 12 Zeichen im Feld **Einladungscode** ein. Die Bindestriche sind optional.
  - id: fit
    title: "An Ihren Bildschirm anpassen"
    body: |
      Auf einem breiten Bildschirm ordnet sich CommaView als Dashboard an, mit der Navigation in einer Leiste an der Seite. Lassen Sie die Textgröße des Geräts so, dass Sie sie auf einen Blick lesen können: CommaView ordnet sich nach dem Platz an, den es bei dieser Größe hat.

      Die Bedienelemente von Live View liegen auf der Fahrerseite. Bei **Auto** folgt CommaView der Seite, die Ihr comma meldet; um sie selbst festzulegen, wählen Sie **Einstellungen › Anzeige › Fahrerseite**: **Auto**, **Linkslenker** oder **Rechtslenker**. Das spiegelt die Bedienelemente auf jeder Ansicht.
    tabs:
      - label: "Tablet"
        body: "Standardmäßig stehen bei genügend Platz zwei Widgets nebeneinander. Darunter nimmt das Siegerpodest die ganze Breite ein."
      - label: "Infotainment"
        body: "Wenn Platz ist, zeigt die Startseite unter den Wochenwerten die Strecke pro Tag."
        screen: car-home
        pins:
          - target: home-tab
            text: "**Start**"
          - target: open-live-view
            text: "**Live View öffnen**."
      - label: "Über eine AI-Box"
        body: |
          [Die App von Rändern fernhalten, die das Auto abschneidet](/de/guides/ai-box#step-edges)
  - id: live-view
    title: "Live View öffnen und prüfen, ob es läuft"
    body: |
      Tippen Sie bei eingeschaltetem Auto auf **Live View öffnen**. Seine Bedienelemente liegen in einer Leiste neben der Straße, auf der Fahrerseite, kompakt auf einem niedrigen Bildschirm.
    tabs:
      - label: "Tablet"
        body: "**Details** öffnet sich in einem Bereich neben dem Video."
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "Details, neben dem Video."
          - target: record-button
            text: "**Aufnehmen**."
          - target: go-live-button
            text: "**Live gehen**."
      - label: "Infotainment"
        body: "Die Leiste enthält Aufnehmen, den Umschalter der Fahransicht, Fahrercam, Details und Verlassen."
        screen: car-live-view
        pins:
          - target: record-button
            text: "**Aufnehmen**."
          - target: onroad-screen-button
            text: "Der Umschalter der Fahransicht."
          - target: driver-cam-button
            text: "**Fahrercam**."
          - target: details
            text: "**Details**, unter Fahrercam."
          - target: exit
            text: "**Verlassen**."
  - id: auto
    title: "Von selbst öffnen lassen"
    body: |
      Unter **Einstellungen › Anzeige**, bei **Live View wird geöffnet**:

      - [Live View bei Verbindung öffnen](/de/guides/live-view#step-auto) öffnet Live View von selbst, wenn sich Ihr comma bei eingeschaltetem Auto verbindet.
      - **CommaView beim Start dieses Geräts öffnen**, für ein Infotainment, das mit dem Auto neu startet. Eines, das stattdessen schläft, hat vielleicht eine eigene Liste von Apps, die es startet.
      - **CommaView öffnen, wenn sich Bluetooth verbindet**: wenn sich das gewählte Gerät verbindet, Ihr Auto oder, auf einem Infotainment, Ihr Handy.

      Ist **Über anderen Apps einblenden** erlaubt, öffnet sich CommaView von selbst. Sonst bietet eine Benachrichtigung an, es zu öffnen.

      Die letzten beiden gibt es nur unter Android: iOS lässt eine App sich nicht von selbst öffnen. Ein iPad oder iPhone hat dort stattdessen **Live View mit Kurzbefehlen öffnen** und **Bei Verbindung benachrichtigen**.
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "CommaView beim Start dieses Geräts öffnen · CommaView öffnen, wenn sich Bluetooth verbindet"
check: "Bei eingeschaltetem Auto öffnet der Bildschirm im Auto Live View, die Stream-Anzeige meldet **Live**, und jedes Bedienelement liegt innerhalb der Bildschirmränder."
fixes:
  - q: "Kann ich einen Bildschirm im Auto und mein Handy mit demselben comma nutzen?"
    a: "Ja: Koppeln Sie jedes Gerät mit dem comma. Immer nur eines hat Live View, verlassen Sie Live View also zuerst auf dem anderen. Live View meldet **Live View ist auf einem anderen Gerät offen** und startet von selbst, sobald Sie auf dem anderen Gerät zur Startseite zurückgehen."
  - q: "Der Bildschirm im Auto findet das comma nicht"
    a: "[IP-Adresse des comma finden](/de/guides/comma-not-found#step-address)"
  - q: "Nach einem Runtime-Update bekommt der Bildschirm im Auto kein Video mehr"
    a: "[Zuerst CommaView aktualisieren](/de/guides/update-runtime#step-app-first) · Die Übergangsfrist gilt nur für bestehende Kopplungen und kann vorzeitig enden. [Handys mit einer älteren CommaView-Version](/de/guides/another-phone#handys-mit-einer-älteren-commaview-version)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## Getestete Hardware

Bildschirme im Auto, mit denen das CommaView-Team gefahren ist. CommaView sollte auf jedem Gerät mit Android 8 oder neuer laufen, aber diese haben wir geprüft:

| Gerät | Art | Was wir geprüft haben |
| --- | --- | --- |
| **Doro-Infotainment** (Qualcomm QCM6125, Android 13, 1280 × 720) | Infotainment | Live View auf Stadtfahrten (Oktober 2026). |
| **Dasaita-Infotainment, 10,2″** (1280 × 720, in einem Toyota RAV4 von 2013–2018; [mehr](/blog/android-head-unit-commaview)) | Infotainment | Live View während der Fahrt; Hochladen von Aufnahmen im Stand. |

**Helfen Sie beim Testen.** Jeder Bildschirm im Auto ist anders. Nutzen Sie CommaView auf einem Infotainment oder einer Box, [erzählen Sie uns, wie es lief](#erzählen-sie-uns-von-ihrem-bildschirm-im-auto), und wir nehmen es hier auf, sobald wir es geprüft haben.

## Erzählen Sie uns von Ihrem Bildschirm im Auto

Senden Sie es uns vom Bildschirm im Auto selbst, damit der Bericht sein Modell und seine Bildschirmgröße enthält:

1. Öffnen Sie in CommaView auf dem Infotainment oder der Box **Einstellungen › Support & Diagnose** und tippen Sie auf **Problem melden oder Idee senden**.
2. Wählen Sie **Idee** und schalten Sie dann **Dieses Gerät: Diagnose** ein (bei einer Idee ist es aus): Daraus erfahren wir Marke, Modell und Bildschirmgröße.
3. Nennen Sie in der Notiz Ihr Auto, das Infotainment oder die Box (Marke und Modell), wie es verbunden ist (wessen Hotspot oder WLAN) und was funktioniert hat und was nicht. Tippen Sie dann auf **Senden**.

Was Sie gesendet haben und unsere Antworten finden Sie unter „Your feedback“ auf [my.commaview.com](https://my.commaview.com/feedback). Noch nicht in der Beta, oder die App startet nicht? Erzählen Sie es uns im [CommaView-Discord](https://discord.gg/UuMhz9K8ft).

## Sicherheit

- Installieren, koppeln und richten Sie das Layout im Stand ein. Prüfen Sie, ob Live View läuft, bevor Sie losfahren.
- Bedienen Sie CommaView nicht während der Fahrt. Behalten Sie die Augen auf der Straße und die Hände am Lenkrad, wie openpilot es verlangt.
- Die Warnungen Ihres comma und die Instrumente Ihres Autos haben Vorrang. CommaView zeigt nur, was das comma sieht.
- Befestigen Sie ein Handy oder Tablet so, dass es weder die Sicht noch einen Airbag behindert, und beachten Sie die örtlichen Regeln zu Bildschirmen im Auto.
