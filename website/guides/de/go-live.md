---
title: "Auf YouTube, X, Twitch, Kick, Facebook oder einem anderen Server live gehen"
description: "Streamen Sie, was Live View zeigt, die Straße und ihre Fahransicht, auf YouTube, X, Twitch, Kick, Facebook oder einen RTMP-Server, in 720p oder 1080p. Einmal einrichten, dann aus Live View live gehen."
topic: screens
order: 5
kind: walkthrough
lede: "**Live gehen** streamt, was Live View zeigt, die Straße und ihre Fahransicht, von Ihrem Handy auf YouTube, X, Twitch, Kick, Facebook oder einen beliebigen RTMP-Server, in 720p oder 1080p. Richten Sie es einmal in den Einstellungen ein und starten Sie es dann aus Live View."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View funktioniert"
    text: "CommaView auf Ihrem Android-Handy, iPhone oder iPad, gekoppelt mit Ihrem comma. Noch nicht? [CommaView einrichten](/de/guides/setup)."
  - title: "Ein Ziel zum Streamen"
    text: "Melden Sie sich bei YouTube an oder holen Sie sich einen Streamschlüssel von YouTube, X, Twitch, Kick, Facebook oder einem anderen RTMP-Server."
  - title: "Internet auf dem Handy"
    text: "Hat das WLAN des comma kein Internet, nutzt der Stream die mobilen Daten Ihres Handys: etwa 1,4 GB pro Stunde bei 720p."
howItWorks:
  - title: "Ihr comma"
    text: "Sendet Live View wie gewohnt an Ihr Handy."
  - title: "Ihr Handy"
    text: "Streamt, was Live View zeichnet: 20 Bilder pro Sekunde, 720p oder 1080p."
    edge: "Internet"
  - title: "YouTube, X, Twitch, Kick, Facebook oder Ihr Server"
    text: "Zeigt es allen, die Sie zusehen lassen."
steps:
  - id: settings
    title: "Einstellungen › Livestream öffnen"
    body: |
      Öffnen Sie **Einstellungen** und tippen Sie auf **Livestream**. Bis Sie ihn eingerichtet haben, steht in der Zeile **Einrichten**.
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**Livestream**."
  - id: destination
    title: "Wählen, wohin gestreamt wird"
    tabs:
      - label: "Mit YouTube anmelden"
        body: |
          Tippen Sie auf **Mit YouTube anmelden**. Die Anmeldung von Google öffnet sich in Ihrem Browser, wo Sie Konto und Kanal wählen. Angemeldet erstellt „Live gehen“ jede Übertragung auf Ihrem Kanal, und YouTube startet sie von selbst: kein Streamschlüssel, nichts in YouTube Studio zu drücken. Die Karte **Ziel** zeigt dann Ihren Kanal, **Angemeldet**.
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "Mit YouTube anmelden"
        note: "Die Anmeldeseiten von Google sind nicht abgebildet."
      - label: "Ein Streamschlüssel oder Server"
        body: |
          Tippen Sie auf **Streamschlüssel nutzen** (oder **Ziel einrichten**), wählen Sie die **Plattform**, **YouTube**, **X**, **Twitch**, **Kick**, **Facebook** oder **Anderer Server**, und fügen Sie den Streamschlüssel ein. Für YouTube: In YouTube Studio auf Erstellen › Livestream starten › Stream gehen, den Streamschlüssel kopieren und dort Autostart einschalten, damit jede Übertragung startet, sobald das Video ankommt. Für einen anderen Server fügen Sie auch seine `rtmp://`- oder `rtmps://`-Adresse ein. Tippen Sie auf **Ziel speichern**.

          - **X** — Kopieren Sie die RTMPS-URL und den Streamschlüssel derselben Quelle in Media Studio Producer. Starten Sie jede Übertragung in Media Studio Producer, sobald „Live gehen“ streamt.
          - **Twitch** — Bei Twitch unter Creator Dashboard › Einstellungen › Stream den primären Streamschlüssel kopieren. Twitch geht live, sobald der Stream ankommt.
          - **Kick** — Kopieren Sie im Creator Dashboard die Stream-URL und den Schlüssel daneben. Kick geht live, sobald der Stream ankommt.
          - **Facebook** — Wählen Sie in Live Producer von Facebook „Streaming-Software“, aktivieren Sie einen dauerhaften Streamschlüssel und kopieren Sie ihn. Ohne ändert sich der Schlüssel nach jedem Stream. Gehen Sie in Live Producer von Facebook live, sobald der Stream dort ankommt.
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**Plattform**."
          - target: stream-key
            text: "Der Streamschlüssel. Er bleibt nur auf diesem Handy und wird nur an den Server gesendet, für den er ist."
          - target: save
            text: "**Ziel speichern**."
        note: "`rtmp://` sendet Ihren Streamschlüssel unverschlüsselt. Nutzen Sie `rtmps://`, wenn Ihr Server es anbietet."
  - id: choices
    title: "Zuschauer, Qualität und Ton prüfen"
    body: |
      - **Wer zusehen kann** (bei YouTube angemeldet): **Öffentlich**, **Nicht gelistet** oder **Privat**. Voreingestellt ist **Nicht gelistet**. Mit einem YouTube-Streamschlüssel wählen Sie es in YouTube Studio. Wer zusieht, sieht, wo Sie fahren. Auf X, Twitch oder Kick können alle zusehen. Wählen Sie in Live Producer, wer zusehen kann, bevor Sie dort live gehen.
      - **Titel und Beschreibung** (bei YouTube angemeldet): wie jede Übertragung heißt, mit Chips für Datum, Auto und mehr.
      - **Qualität**: 720p oder 1080p, jeweils mit den ungefähren mobilen Daten pro Stunde.
      - **Ton**: aus, wenn Sie nicht das Mikrofon Ihres comma oder dieses Handys wählen. Alle im Auto sind zu hören, auch Beifahrer. Der Ton geht nur in Ihren Stream und Ihre Live-Kopien, nie an CommaView.
      - **Mikrofon bei Anrufen stummschalten** Standardmäßig aktiv. Nur Anrufe auf diesem Gerät werden erkannt, manche gar nicht. Musik allein schaltet das Mikrofon nicht stumm.

      **Bevor Sie live gehen** fasst alles zusammen: Datenverbrauch, Fahrerkamera und wann der Stream stoppt.
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**Ton**."
  - id: go
    title: "In Live View auf „Live gehen“ tippen"
    body: |
      Öffnen Sie [Live View](/de/guides/live-view#step-open) und tippen Sie auf **Live gehen**. Kurz steht dort, dass der Stream startet, dann zeigt es, wie lange Sie schon live sind. Starten Sie es, bevor Sie losfahren, und lassen Sie es dann in Ruhe.

      Prüfen Sie das Mikrofonsymbol neben dem Timer. Tippen Sie für die Steuerung auf den Timer. Tippen Sie vor privaten Gesprächen oder Anrufen auf einem anderen Gerät auf **Ton aus**. Das schaltet auch eine gleichzeitige Live-Kopie stumm. Bei automatischer Stummschaltung können Sie erst nach Gesprächsende mit **Ton an** den Ton wieder einschalten. Auf kleinen Bildschirmen finden Sie die Tasten unter [Mehr](/de/guides/live-view#step-controls).
    warn: "Der Stream zeigt die Fahrerkamera, sobald **Fahrercam** an ist, und **Fahrercam** meldet dann **Live**. Schalten Sie **Fahrercam** aus, um die Fahrerkamera aus dem Stream zu halten."
    screen: phone-live-view-go-live
  - id: share
    title: "Den Zuschauer-Link teilen"
    body: |
      In **Details** meldet die Zeile des Streams **Live** und wie lange, mit der Senderate, den verbrauchten Daten und dem Netz. Bei YouTube angemeldet teilt **Link teilen** darunter den `youtu.be`-Link Ihrer Übertragung.
  - id: stop
    title: "Den Stream nach dem Parken stoppen"
    body: |
      Tippen Sie auf den Timer, wählen Sie **Livestream stoppen** und bestätigen Sie. Der Stream stoppt auch, wenn Sie Live View verlassen, und von selbst eine Minute, nachdem sein Video stoppt. Unter Android läuft er weiter, wenn Sie die App wechseln oder das Handy sperren, und seine Benachrichtigung hat **Stoppen**. Auf iPhone und iPad schalten Sie zuerst **Bei ausgeschaltetem Bildschirm weiterlaufen** unter Einstellungen › Livestream ein: CommaView nutzt dann den Standort des Handys, solange Sie streamen, und läuft so bei ausgeschaltetem Bildschirm oder mit einer anderen App im Vordergrund weiter.
check: "**Live gehen** in Live View zeigt einen laufenden Timer in den Live-Farben, Details meldet **Live**, und Ihre Übertragung läuft auf YouTube, X, Twitch, Kick, Facebook oder Ihrem Server."
fixes:
  - q: "In Live View gibt es kein „Live gehen“"
    a: "Der Livestream ist noch nicht eingerichtet: Details meldet **Richten Sie den Livestream in den Einstellungen ein, um von hier live zu gehen**. Oder es steht unter **Mehr**, wenn nicht alle Bedienelemente passen. [Ausgeblendete Bedienelemente einblenden](/de/guides/live-view#step-controls)"
  - q: "„Streamschlüssel unter Einstellungen › Livestream hinzufügen“"
    a: "„Live gehen“ hat kein Ziel. Melden Sie sich unter **Einstellungen › Livestream** bei YouTube an oder fügen Sie dort einen Streamschlüssel hinzu."
  - q: "Die YouTube-Übertragung startet mit einem Streamschlüssel nicht"
    a: "Mit einem Streamschlüssel starten Sie jede Übertragung in YouTube Studio mit „Live gehen“, oder schalten Sie dort Autostart ein. Mit YouTube angemeldet startet sie von selbst."
  - q: "Die Übertragung auf X oder Facebook startet nicht"
    a: "Starten Sie jede Übertragung in Media Studio Producer, sobald „Live gehen“ streamt. Gehen Sie in Live Producer von Facebook live, sobald der Stream dort ankommt."
  - q: "„Der Schlüssel enthält ein Leerzeichen“"
    a: "Kopieren Sie den Schlüssel erneut aus Ihrem Streamingdienst und fügen Sie ihn ein."
  - q: "Kein Ton"
    a: "Browser View kann weiterlaufen. Stoppen Sie stumme Aufnahmen oder Streams, wählen Sie ein Mikrofon und starten Sie erneut."
  - q: "Der Stream stoppt von selbst"
    a: "Bei einem Upload-Abbruch sehen Sie den erneuten Verbindungsversuch. Nach einer Minute ohne Kamerabild endet der Stream. Bei unerwartetem Ende bleibt eine Warnung sichtbar."
  - q: "Ist mein YouTube-Stream nach einem Absturz beendet?"
    a: "Bei YouTube-Anmeldung wartet CommaView nach Start und Neuverbindung auf die Bestätigung von YouTube. Der automatische Stopp ist aus. Beenden Sie nach einem Absturz noch laufende Übertragungen in YouTube Studio. Bei einem Schlüssel gelten Ihre eigenen Einstellungen."
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## Eine Kopie jedes Streams behalten

[MP4-Kopien automatisch in Streamqualität speichern](/de/guides/live-copy#während-sie-live-sind)

## Was im Stream ist und was nicht

- **Darin:** die Straße mit der Fahransicht darüber und die Fahrerkamera, solange **Fahrercam** an ist.
- **Nicht darin:** die Bedienelemente von Live View, Details und Meldungen. Die Karte der Navigation nur mit **Karte im Stream**, wo die Einstellungen das anbieten, und nur die Karte in der Ecke der CommaView-Ansicht. [Die Karte in Live View](/de/guides/navigation#die-karte-in-live-view)
- „Aufnehmen“ und „Live gehen“ sind unabhängig: Sie können eine Fahrt gleichzeitig aufnehmen und streamen.

## Sicherheit

Richten Sie „Live gehen“ im Stand ein und starten Sie es dort, dann lassen Sie es in Ruhe. Bedienen Sie CommaView nicht während der Fahrt: Behalten Sie die Augen auf der Straße und die Hände am Lenkrad, wie openpilot es verlangt. Wer zusieht, sieht, wo Sie fahren.
