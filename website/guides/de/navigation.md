---
title: "Mit CommaView navigieren"
description: "Routen mit Ihrem eigenen Schlüssel für Stadia Maps oder Mapbox, Abbiegekarte, Sprachansagen und Winkel auf der Spur in Live View, und der Ort an die eigene Navigation Ihres comma."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navigation** führt Sie in Live View zu einem Ort. Suchen Sie ihn auf der Startseite mit **Wohin?** oder teilen Sie ihn aus Google Maps oder Apple Maps, wählen Sie eine Route und tippen Sie auf **Start**. Folgen Sie dann der Abbiegekarte, den Sprachansagen in Ihrer Sprache und den Winkeln, die CommaView auf Ihre Spur malt, mit der Karte in der Ecke des Videos. Routen kommen von Stadia Maps, oder von Mapbox mit Live-Verkehr, mit Ihrem eigenen Schlüssel, verschlüsselt auf Ihrem Handy. **An comma senden** übergibt den Ort an die eigene Navigation Ihres Forks. Die Führung ist nur eine Anzeige und steuert nie das Auto."
appVersion: "0.0.167"
parked: true
updated: 2026-12-13
needs:
  - title: "Angemeldet"
    text: "CommaView 0.0.167 oder neuer, angemeldet mit Ihrem Beta-Konto. Abgemeldet wird Navigation nicht angeboten."
  - title: "Ein Schlüssel für Stadia Maps oder ein Mapbox-Token"
    text: "Aus Ihrem eigenen Konto bei Stadia Maps oder Mapbox. Routen werden unter Ihrem Konto und dessen Bedingungen angefragt. Der kostenlose Tarif von Mapbox deckt etwa 100.000 Routen im Monat ab."
  - title: "Standort des Autos an"
    text: "Die Führung folgt dem GPS Ihres comma. Schalten Sie auf der Startseite **Standort des Autos** für Ihr comma ein."
  - title: "Internet auf Ihrem Handy"
    text: "Für Suchen und Routen. Sie laufen über mobile Daten, wenn das WLAN des comma kein Internet hat."
howItWorks:
  - title: "Wohin?"
    text: "Findet Orte in der Nähe Ihres comma, aus den Daten von OpenStreetMap (Photon)."
    edge: "Ihr Schlüssel"
  - title: "Stadia Maps oder Mapbox"
    text: "Plant die Routen, angefragt von Ihrem Handy mit Ihrem Schlüssel: die von Mapbox mit Live-Verkehr. Nichts läuft über CommaView."
  - title: "Live View"
    text: "Führt Sie ab der Position Ihres comma: Abbiegekarte, Winkel auf Ihrer Spur, Karte und Sprachansagen."
steps:
  - id: open
    title: "Karten & Navigation öffnen"
    body: |
      Tippen Sie auf **Einstellungen**, dann auf **Karten & Navigation**. Angemeldet ist das die Zeile, wo früher „Offline-Karten“ stand.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Karten & Navigation**."
  - id: get-key
    title: "Stadia Maps oder Mapbox wählen und einen Schlüssel holen"
    body: |
      Unter **Routenplanung** legt **Routen von** fest, wer Ihre Routen plant: **Stadia Maps** („OpenStreetMap-Routen, wie bisher“) oder **Mapbox** („Live-Verkehr, mit Ihrem eigenen Mapbox-Token“). Beide brauchen einen Schlüssel aus Ihrem eigenen Konto.
    tabs:
      - label: "Stadia Maps"
        body: |
          Unter **Ihr Schlüssel für Stadia Maps** meldet **API-Schlüssel** den Wert **Nicht hinzugefügt**. Tippen Sie auf **Schlüssel bei Stadia Maps holen**: Das öffnet die Registrierung von Stadia in Ihrem Browser. Registrieren Sie sich und kopieren Sie dann Ihren API-Schlüssel aus Ihrem Stadia-Maps-Dashboard.
        screen: settings-maps-navigation
        pins:
          - target: own-key-panel
            text: "**Ihr Schlüssel für Stadia Maps**: „Routen brauchen deinen eigenen Stadia-Maps-Schlüssel…“"
          - target: get-key
            text: "**Schlüssel bei Stadia Maps holen** öffnet die Registrierung von Stadia."
          - target: add-key
            text: "**Hinzufügen**, sobald Sie Ihren Schlüssel kopiert haben."
        note: "Die Website von Stadia ist nicht abgebildet: Sie gehört Stadia. Ihr Dashboard zeigt Nutzung, Tarif und Limits Ihres Schlüssels."
      - label: "Mapbox"
        body: |
          Wählen Sie **Mapbox** unter **Routen von**. Tippen Sie auf **Mapbox-Token holen**: Registrieren Sie sich bei mapbox.com und kopieren Sie dann ein Token aus Ihrem Mapbox-Konto. Ein **Öffentliches Token (pk.)** ist für Routen hier und für die Navigation von openpilot und carrot auf Ihrem comma. Ein **Geheimes Token (sk.)** ist für die Navigation von StarPilot auf Ihrem comma. Seine Bereiche müssen Directions enthalten.
        screen: settings-maps-navigation-mapbox
        note: "Bis Sie ein Mapbox-Token hinzufügen, kommen Routen von Stadia Maps. **Ihr Mapbox-Konto** öffnet account.mapbox.com, für Tokens, Nutzung und Abrechnung."
  - id: add-key
    title: "Einfügen, dann „Prüfen und speichern“"
    body: |
      Tippen Sie zurück in CommaView auf **Hinzufügen**. Tippen Sie auf **Einfügen**, um Ihren Schlüssel ins Feld zu setzen, dann auf **Prüfen und speichern**. Um den Schlüssel zu prüfen, fragt CommaView eine kurze Route zwischen zwei festen Punkten an, nichts von Ihnen. Ist er angenommen, erscheint er maskiert, etwa **•••• e1f0**.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Wird bei Stadia Maps geprüft…**, dann zeigt **API-Schlüssel** Ihren Schlüssel maskiert.
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "**Ihr Stadia-Maps-API-Schlüssel**, maskiert."
          - target: paste
            text: "**Einfügen** aus der Zwischenablage."
          - target: check-and-save
            text: "**Prüfen und speichern**."
      - label: "Mapbox"
        body: |
          Tippen Sie neben **Öffentliches Token (pk.)** oder **Geheimes Token (sk.)** auf **Hinzufügen**, fügen Sie es ein und lassen Sie es prüfen: „Mapbox hat Ihren Schlüssel akzeptiert.“ Ein öffentliches Token im Feld des geheimen, oder umgekehrt, wird abgelehnt, bevor etwas gesendet wird.
        screen: mapbox-token-dialog
    note: "„Nur auf diesem Handy, verschlüsselt. Wird vor dem Speichern mit einer kurzen Route geprüft.“ Ihre Schlüssel sind nie in einem Support-Paket oder einem Absturzbericht und gehen nie an CommaView."
  - id: where-to
    title: "Auf der Startseite auf „Wohin?“ tippen"
    body: |
      Tippen Sie im Stand auf der Startseite unter der Karte Ihres comma auf **Wohin?**. Geben Sie einen Ort oder eine Adresse ein, oder tippen Sie aufs Mikrofon, um ihn zu sagen, in der Sprache der App: „bring mich zur Arbeit“ funktioniert, und „take me to work“ ebenso. Haben Sie sie gespeichert, sind **Zuhause** und **Arbeit** auf der Karte nur ein Tippen entfernt.

      Schon in Google Maps oder Apple Maps gefunden? Teilen Sie ihn und wählen Sie **Mit CommaView navigieren** (auf iPhone und iPad **CommaView**): Seine Routenvorschau öffnet sich auf der Startseite.
    screen: home-where-to
    clip: navigation-search
    pins:
      - target: search
        text: "**Wohin?** öffnet die Suche."
      - target: voice
        text: "**Wohin? per Sprache**."
      - target: home-chip
        text: "**Zuhause**, sobald Sie es gespeichert haben."
  - id: pick
    title: "Den Ort wählen"
    body: |
      Die Ergebnisse liegen in der Nähe Ihres comma, jedes mit Adresse und Entfernung, danach Ihre gespeicherten und letzten Orte. Tippen Sie auf den gewünschten.
    screen: navigation-search
    pins:
      - target: search-field
        text: "**Orte oder Adressen suchen**."
      - target: first-result
        text: "Ein Ergebnis, mit Adresse und Entfernung von Ihrem comma."
    note: "Während das Auto fährt, ist Tippen aus: „Tippen ist während der Fahrt aus. Nutzen Sie Sprache oder einen gespeicherten Ort.“"
  - id: start
    title: "Eine Route wählen und auf „Start“ tippen"
    body: |
      Die Routenvorschau zeigt die Route auf einer Karte, Fahrzeit, Entfernung und Ankunftszeit. Jede Route hat einen Chip: **Schnellste**, **Route 2** und so weiter. Tippen Sie auf **Start**: Die Führung beginnt und Live View öffnet sich.

      **Als Zuhause speichern** und **Als Arbeit speichern** behalten den Ort für ein Tippen auf der Startseite.
    screen: navigation-route-preview
    pins:
      - target: routes
        text: "Die Routen: **Schnellste**, **Route 2**…"
      - target: start
        text: "**Start**."
      - target: save-home
        text: "**Als Zuhause speichern**, und daneben **Als Arbeit speichern**."
  - id: follow
    title: "In Live View folgen"
    body: |
      Die Abbiegekarte zeigt das nächste Abbiegen: den Pfeil, die Entfernung, die Anweisung und den Schritt danach, sowie die Ankunftszeit. Etwa 20 Sekunden vor jedem Abbiegen kommt eine Sprachansage, eine weitere kurz davor und eine bei der Ankunft, in der Sprache der App und in Ihren Entfernungseinheiten.

      In der eigenen Fahransicht von CommaView wird die Route in die Straße selbst gezeichnet: Winkel auf Ihrer Spur und quer über die Ausfahrt der Abbiegung, mit der Karte in die Ecke des Videos eingeblendet.

      Verpassen Sie eine Abbiegung, kommt innerhalb von Sekunden eine neue Route. Die Fahrt endet von selbst, sobald Sie angekommen sind und ausgeschaltet haben.
    tabs:
      - label: "CommaView-Ansicht"
        body: |
          Ist **Fahransicht** auf die eigene von CommaView gestellt, zeigen die Winkel den Weg auf Ihrer Spur und quer über die Ausfahrt, und ist **Karte in Live View** auf **In der Ecke** gestellt, sitzt die Karte in der Ecke des Videos, sodass die Straße die volle Breite behält.
        screen: car-live-view-navigation-corner
        pins:
          - target: chevrons
            text: "Winkel auf Ihrer Spur und quer über die Ausfahrt der Abbiegung."
          - target: map-corner
            text: "Die Karte, in die Ecke des Videos eingeblendet."
          - target: turn-card
            text: "Die Abbiegekarte."
      - label: "Handy"
        body: |
          Hochkant liegen Abbiegekarte und Karte unter dem Video.
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "Die Abbiegekarte."
          - target: end
            text: "**Navigation beenden**."
          - target: mute
            text: "**Sprachansage stummschalten**."
          - target: map-button
            text: "**Karte** blendet die Karte für die Fahrt aus und wieder ein."
      - label: "Bildschirm im Auto"
        body: |
          Auf einem Infotainment mit Platz neben dem Video liegen Karte und Abbiegekarte dort in einem eigenen Bereich. Wo kein Platz ist, blendet die CommaView-Ansicht die Karte in die Ecke des Videos ein. Ziehen Sie den Trenner, um die Breite des Bereichs zu ändern.
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "Die Abbiegekarte."
          - target: divider
            text: "Der Trenner, um die Breite der Karte zu ändern."
          - target: map-button
            text: "**Karte**."
    warn: "Richten Sie die Fahrt im Stand ein. Tippen Sie während der Fahrt nicht in CommaView herum: Abbiegekarte und Stimme sind dafür da, dass Sie es nicht müssen, und die Warnungen von openpilot und Ihrem Auto haben Vorrang."
  - id: send
    title: "Den Ort an Ihr comma senden, wenn Ihr Fork einen annimmt"
    body: |
      Unter **Start** bietet die Routenvorschau **An comma senden** für Forks an, deren eigene Navigation ein Ziel annimmt: StarPilot, carrotpilot und die Navigation (Alpha) von openpilot, mit der von sunnypilot darauf aufbauend. Andere Forks zeigen es nicht.

      Tippen Sie darauf. CommaView fragt zuerst und sagt, was der Fork mit seinen aktuellen Einstellungen am Fahren ändert, etwa vor Kurven abbremsen. Tippen Sie auf **Senden**: „An Ihren comma gesendet. StarPilot plant dort seine eigene Route.“ Der Fork plant mit seinem eigenen Dienst, seine Route kann also von der von CommaView abweichen. **Vom comma entfernen** nimmt das Ziel wieder herunter, und das Beenden der Fahrt entfernt es ebenfalls.

      Hat der Fork noch nichts, womit er routen kann, legt **Ihren Mapbox-Schlüssel senden** Ihr eigenes Mapbox-Token dort auf das comma, wo der Fork eines liest: das geheime Token (sk.) für StarPilot, das öffentliche (pk.) für die Navigation von openpilot und carrot. Es bleibt auf dem comma, bis Sie es löschen. Ist die Navigation (Alpha) von openpilot aus, schaltet **Navigation (Alpha) einschalten** sie ein.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Senden**."
    note: "**Jede Fahrt an dieses comma senden**, unter „An comma senden“, sendet jede Fahrt, wenn Sie auf „Start“ tippen. Es pausiert von selbst, wenn sich die Fahreinstellungen des Forks ändern, bis Sie erneut zustimmen."
check: "Unter **Karten & Navigation** erscheint Ihr Schlüssel maskiert, und die Routenvorschau meldet **Routen von Stadia Maps** oder **Routing von Mapbox**, dann **Die Führung ist nur Anzeige und steuert nie das Auto.**"
fixes:
  - q: "„Fügen Sie Ihren eigenen Stadia-Maps- oder Mapbox-Schlüssel hinzu, um Routen zu erhalten: Einstellungen › Karten & Navigation.“"
    a: "Es ist noch kein Schlüssel gespeichert. Tippen Sie in der Routenvorschau auf **Schlüssel hinzufügen**, oder folgen Sie [Schritt 2 und 3](#step-get-key). „Wohin?“, Suche und Orte funktionieren auch ohne."
  - q: "„Stadia Maps hat diesen Schlüssel nicht angenommen (401). Prüfen Sie, ob er vollständig aus Ihrem Dashboard kopiert ist.“"
    a: "Kopieren Sie den Schlüssel erneut vollständig aus Ihrem Stadia-Maps-Dashboard und fügen Sie ihn noch einmal ein."
  - q: "„Das ist kein Schlüssel für Stadia Maps.“"
    a: "Was Sie eingefügt haben, sieht nicht wie ein API-Schlüssel aus, deshalb wurde nichts gesendet. Kopieren Sie den API-Schlüssel aus Ihrem Stadia-Maps-Dashboard: Buchstaben, Ziffern und Bindestriche."
  - q: "„Stadia Maps hat diesen Schlüssel abgelehnt (403): Sein Tarif enthält vielleicht kein Routing.“"
    a: "Prüfen Sie Ihren Tarif in Ihrem Stadia-Maps-Dashboard."
  - q: "„Ihr Schlüssel für Stadia Maps ist über seinem Limit (429)“"
    a: "Die Guthaben dieses Monats sind aufgebraucht, oder er hat gerade zu oft angefragt. Prüfen Sie ihn in Ihrem Stadia-Maps-Dashboard. Die App fragt fünf Minuten lang nicht mehr mit ihm an."
  - q: "„Stadia Maps war zum Prüfen des Schlüssels nicht erreichbar. Prüfen Sie die Internetverbindung von diesem Handy und versuchen Sie es erneut.“"
    a: "Ihr Handy hat gerade kein Internet. Versuchen Sie es erneut mit mobilen Daten oder einem WLAN mit Internet."
  - q: "„Mapbox hat diesen Schlüssel nicht akzeptiert (401). Prüfen Sie, ob er vollständig aus Ihrem Mapbox-Konto kopiert ist und Directions zu seinen Bereichen gehört.“"
    a: "Kopieren Sie das Token erneut vollständig aus account.mapbox.com und prüfen Sie, ob seine Bereiche Directions enthalten."
  - q: "„Das ist kein Mapbox-Zugriffstoken.“"
    a: "Mapbox-Tokens beginnen mit pk. (öffentlich) oder sk. (geheim). Kopieren Sie eines aus Ihrem Mapbox-Konto."
  - q: "„Ihr Mapbox-Schlüssel ist über seinem Limit (429)“"
    a: "Er hat zu oft angefragt, oder das Kontingent des Kontos ist aufgebraucht. Prüfen Sie es auf account.mapbox.com."
  - q: "„StarPilot braucht ein geheimes Mapbox-Token (sk.).“"
    a: "Die Navigation von StarPilot liest ein geheimes Token. Fügen Sie unter Einstellungen › Karten & Navigation eines bei **Geheimes Token (sk.)** hinzu und tippen Sie dann erneut auf **Ihren Mapbox-Schlüssel senden**."
  - q: "„Ihr Mapbox-Schlüssel ist auf Ihrem comma. Starten Sie den comma neu, um ihn zu nutzen.“"
    a: "Der Fork liest den Schlüssel beim Start. Starten Sie das comma im Stand neu und senden Sie den Ort dann erneut."
  - q: "Auf der Startseite gibt es kein **Wohin?**"
    a: "Navigation gibt es ab CommaView 0.0.167 für angemeldete Mitglieder. Abgemeldet, oder mit einem Pass, der sich nicht bestätigen lässt, wird sie nicht angeboten. In Festlandchina ist sie aus."
  - q: "Die Abbiegekarte meldet „Standort des Autos ist aus“"
    a: "Die Führung braucht die Position Ihres comma. Schalten Sie auf der Startseite **Standort des Autos** für dieses comma ein."
  - q: "Die Abbiegekarte meldet „Wartet auf GPS“"
    a: "Die Führung beginnt mit der ersten Positionsbestimmung Ihres comma. Geben Sie ihm unter freiem Himmel einen Moment."
  - q: "„Zu weit für eine Fahrt“"
    a: "Die Navigation plant Routen zu Orten bis 1.500 km (930 Meilen) entfernt. Wählen Sie einen Zwischenstopp und fahren Sie von dort weiter."
  - q: "**An comma senden** fehlt"
    a: "Es erscheint nur in der Routenvorschau und nur für einen Fork, dessen Navigation ein Ziel annimmt: StarPilot, carrotpilot oder die Navigation (Alpha) von openpilot oder sunnypilot."
  - q: "„Dein comma ist nicht erreichbar, um ihm diese Fahrt zu senden.“"
    a: "Verbinden Sie dieses Handy mit demselben Netz wie Ihr comma und tippen Sie dann auf **Erneut versuchen**."
  - q: "„Die Navigation (Alpha) von openpilot ist auf Ihrem comma aus.“"
    a: "Tippen Sie im Stand auf **Navigation (Alpha) einschalten**. Bei Release-Builds, die sie bei jedem Start ausschalten, lässt sie sich noch nicht dauerhaft einschalten."
related: [live-view, car-screens, overlays]
---

## Die Karte in Live View

**Einstellungen › Karten & Navigation › Karte in Live View** legt fest, wo sie erscheint:

- **Anordnung**: **Automatisch** (neben dem Video, wo Platz ist, sonst in der Ecke), **Neben dem Video** oder **In der Ecke**. Die Ansichten comma 3X, comma four, StarPilot und Surround zeigen die Karte immer neben dem Video.
- **Breite neben dem Video** stellen Sie ein, indem Sie in Live View den Trenner ziehen. **Zurücksetzen** stellt sie zurück.
- **In der Ecke** blendet die Karte in der eigenen Fahransicht von CommaView in die Ecke des Videos ein, neben den Winkeln auf Ihrer Spur.
- **Kartenstil**: **Wie die App** (Standard: hell, solange CommaView hell ist, dunkel, solange es dunkel ist), **Auto** (hell von Sonnenaufgang bis Sonnenuntergang dort, wo Ihr comma ist), **Wie das Handy**, **Hell** oder **Dunkel**. Er gilt für jede Karte: die in Live View, die Standortkarte auf der Startseite, **Standort des Autos** und die Routenvorschau.

## Sprachansagen und Ihre Orte

- **Sprachansagen** schaltet die Ansagen aus und ein. Der Lautsprecher der Abbiegekarte, **Sprachansage stummschalten**, ist dieselbe Einstellung.
- **In Ihrer Sprache**: Abbiegekarte und Stimme folgen der Sprache der App, auf Deutsch, Spanisch, Französisch, Japanisch, Koreanisch, Portugiesisch, Türkisch, Ukrainisch oder vereinfachtem Chinesisch. Die Routendienste haben noch kein Thai und kein traditionelles Chinesisch, dort bleibt die Führung also auf Englisch. Ein Handy ohne Sprachausgabe-Stimme für die Sprache spricht mit seiner englischen; die Seite sagt, wie Sie eine hinzufügen.
- **Ihre Orte**: **Zuhause** und **Arbeit** sowie **Letzte Orte**, auf diesem Handy gespeichert. **Löschen** entfernt die letzten Orte.

## Ein Ort aus einer anderen App

Teilen Sie in Google Maps oder Apple Maps einen Ort und wählen Sie **Mit CommaView navigieren** (auf iPhone und iPad **CommaView**). Seine Routenvorschau öffnet sich auf der Startseite, auf der Karte Ihres comma; eine Adresse ohne Position öffnet die Suche mit ihr bereits eingetippt. Kurzlinks (maps.app.goo.gl) werden zuerst bis zum Ort verfolgt.

## Mapbox

**Routen von › Mapbox** plant Routen mit Live-Verkehr über Ihr eigenes Mapbox-Konto. Ihre Tokens bleiben verschlüsselt auf Ihrem Handy und gehen nur an Mapbox und an die Navigation Ihres eigenen comma, nie an CommaView. Ihre Nutzung zählt für Ihr Mapbox-Konto, unter den Bedingungen von Mapbox. Wenn Sie ein Token löschen, wird es vom Handy entfernt; ein Token, das Sie an Ihr comma gesendet haben, bleibt dort, bis Sie es vom comma löschen.

## Datenschutz

Ihr Schlüssel für Stadia Maps und Ihre Mapbox-Tokens bleiben nur auf diesem Handy, verschlüsselt, und werden nie protokolliert oder in ein Support-Paket gelegt. Routen gehen damit von Ihrem Handy an Stadia Maps oder Mapbox; nichts geht an den Kontodienst von CommaView. Suchen gehen an Photon, in der Nähe der Position Ihres comma. Wenn Sie Ihren Schlüssel löschen oder sich abmelden, wird er vom Handy entfernt.

## Sicherheit

Richten Sie eine Fahrt im Stand ein und lassen Sie sich von Abbiegekarte und Stimme führen. Navigation ist nur eine Anzeige: Sie lenkt nie, bremst nie und ändert nichts an dem, was openpilot tut. Bedienen Sie CommaView nicht während der Fahrt: Behalten Sie die Augen auf der Straße und die Hände am Lenkrad, wie openpilot es verlangt.
