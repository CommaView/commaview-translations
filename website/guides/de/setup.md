---
title: "CommaView einrichten"
description: "Installieren Sie CommaView über Google Play oder TestFlight, bereiten Sie Ihr comma 3X oder comma four vor und lassen Sie die geführte Einrichtung die Runtime installieren und Ihr comma koppeln."
topic: start
order: 1
kind: walkthrough
lede: "CommaView besteht aus zwei Teilen: der App auf Ihrem Android-Handy, Tablet oder Infotainment, iPhone oder iPad, und ihrer kleinen Runtime auf Ihrem comma. Installieren Sie die App, dann bringt die geführte Einrichtung in der App die Runtime auf Ihr comma, prüft sie und koppelt es. Das dauert ein paar Minuten, in P und mit deaktiviertem openpilot."
parked: true
updated: 2026-12-26
needs:
  - title: "Ein comma 3X oder comma four"
    text: "Mit openpilot oder einem [unterstützten Fork](/de/guides/forks). Das comma 3 wird nicht unterstützt: Sein openpilot-Release ist upstream eingefroren und zeichnet seinen Bildschirm anders, deshalb kann CommaView seine Einblendungen nicht zeigen. [Warum das comma 3 nicht unterstützt wird](/#faq-comma-3)."
  - title: "Ein Handy und Ihre Einladung"
    text: "Android 8 oder neuer mit Google Play oder ein iPhone oder iPad, und die E-Mail-Adresse, an die Ihre Einladung ging. CommaView ist in der Beta: Sie melden sich mit dem eingeladenen Konto an."
  - title: "Dasselbe Netzwerk"
    text: "Ihr Handy und das comma in einem lokalen Netzwerk: Ihr WLAN, der Hotspot Ihres Handys, der eigene Hotspot des comma oder ein anderes Netz, in das beide können. Im Auto? [Ohne WLAN zu Hause verbinden](/de/guides/connect-in-the-car#step-network). Der Hotspot des comma bietet kein Internet. Wechseln Sie erst zu ihm, wenn das comma Ihre GitHub-Schlüssel abgerufen hat."
  - title: "Ein GitHub-Konto (Geführte Einrichtung)"
    text: "Das comma lässt SSH-Schlüssel des GitHub-Benutzernamens herein, den Sie ihm geben. CommaView erstellt den Schlüssel; Sie fügen ihn während der Einrichtung bei GitHub hinzu."
howItWorks:
  - title: "Ihr Handy"
    text: "Erstellt einen SSH-Schlüssel, den Sie bei GitHub hinzufügen."
    edge: "SSH"
  - title: "Ihr comma"
    text: "Holt den Schlüssel über Ihren GitHub-Benutzernamen. CommaView installiert seine Runtime neben Ihrem Fork."
    edge: "lokales Netzwerk"
  - title: "CommaView"
    text: "Prüft, ob die Runtime antwortet, und speichert Ihr comma. Ab dann verbindet es sich von selbst neu."
steps:
  - id: get-the-app
    title: "App holen und anmelden"
    body: |
      Melden Sie sich unter [my.commaview.com](https://my.commaview.com) mit der E-Mail-Adresse an, an die Ihre Einladung ging. **Get the app** zeigt, woher CommaView für Sie kommt: **Google Play** auf Android, **TestFlight** auf iPhone und iPad.

      - **Auf Android** tippen Sie auf **Get it on Google Play**. Google Play lädt Tester über ihr Google-Konto ein: Nutzen Sie das Konto, das die Seite nennt, oder fügen Sie eines hinzu, wenn Ihr Konto noch keine Google-Adresse hat. Installieren Sie CommaView dann über Google Play, das es aktuell hält.
      - **Auf iPhone oder iPad** installieren Sie Apples App TestFlight, öffnen die Einladung, die Apple Ihnen per E-Mail schickt, und installieren CommaView über TestFlight.

      Eine Einladung kann etwas dauern; die Seite sagt, wann Sie dabei sind.

      Lesen Sie den Hinweis, bestätigen Sie, dass Sie verstehen, dass es inoffizielle Software ist und Sie für den sicheren Gebrauch verantwortlich sind, und tippen Sie auf **Verstanden – weiter**.

      Falls **Share feature usage** angezeigt wird, entscheiden Sie separat, ob Sie nach der Anmeldung mitteilen möchten, welche Funktionen Sie täglich nutzen.

      Die Diagnosefreigabe ist standardmäßig aktiviert. Schalten Sie sie bei Bedarf aus und tippen Sie auf **Weiter**. Dann bittet es Sie, sich anzumelden: Tippen Sie auf **Anmelden** und nutzen Sie die E-Mail-Adresse, an die Ihre Einladung ging. Danach funktioniert es offline, solange sein Zugangspass gültig ist.
    tabs:
      - label: "CommaView verbessern helfen"
        body: "Absturzberichte und welche Fahrsoftware Ihr comma nutzt, nie Videos, Fahrten, Orte oder Namen. Sie können es jederzeit unter Einstellungen › **Datenschutz & Teilen** ändern. Wenn Sie die Diagnose aktivieren und angemeldet sind, enthalten Fehlerberichte eine pseudonyme Konto-ID. So zählt Sentry betroffene Konten geräteübergreifend. Keine Namen oder E-Mail-Adressen."
      - label: "Anmelden"
        body: "Während der Beta braucht CommaView Ihr eingeladenes Konto. **Anmelden** öffnet Ihren Browser. Bleiben Sie nach der Anmeldung ab Android 12 im Browser? Tippen Sie in CommaView auf **Linkeinstellungen öffnen**, falls angezeigt. Aktivieren Sie **Unterstützte Links öffnen** und wählen Sie die angezeigte Domain aus."
        screen: sign-in
        pins:
          - target: sign-in
            text: "**Anmelden** mit der E-Mail-Adresse, an die Ihre Einladung ging."
    note: "Haben Sie CommaView vor Dezember 2026 von unserer Website installiert? Es bietet ein letztes Update an, das es zu Google Play bringt und Ihre commas, Einstellungen und Aufnahmen behält. Installieren Sie auf einem Infotainment oder einer AI-Box am Bildschirm Ihres Autos? [Bildschirme im Auto](/de/guides/car-screens) erklärt das Netzwerk und das Koppeln mit Ihrem comma."
  - id: connect
    title: "Ihr comma einrichten"
    body: |
      Tippen Sie unter **comma verbinden** auf **CommaView auf Ihrem comma einrichten**.
    screen: onboarding-connect
    pins:
      - target: set-up-on-comma
        text: "**CommaView auf Ihrem comma einrichten**, für ein comma, auf dem CommaView noch nicht läuft."
      - target: pair-runs
        text: "Läuft schon CommaView darauf, von einem anderen Handy aus? Dann stattdessen **comma mit CommaView koppeln**: [Ein weiteres Handy oder Tablet hinzufügen](/de/guides/another-phone)."
  - id: setup-path
    body: |
      Sie haben bereits eine 12-stellige Einladung? [Koppeln Sie Ihr comma](#step-choose-comma) und gehen Sie direkt zu [CommaView ist bereit](#step-ready)
    title: "Einrichtungsweg wählen"
    tabs:
      - label: "Geführte Einrichtung"
        body: "Wählen Sie **Geführte Einrichtung** (als empfohlen markiert) und tippen Sie auf **Weiter zur geführten Einrichtung**. CommaView erstellt einen SSH-Schlüssel, führt Sie durch die Verbindung und prüft Ihr comma. Die nächsten Schritte folgen ihr."
        screen: setup-choose-method
        pins:
          - target: guided
            text: "**Geführte Einrichtung**, als empfohlen markiert."
          - target: continue
            text: "**Weiter zur geführten Einrichtung**."
      - label: "Manuelle Einrichtung"
        body: "Nur wenn SSH von Ihrem Computer zum comma als Benutzer `comma` bereits funktioniert. [Manuelle Einrichtung im Terminal](#manuelle-einrichtung-im-terminal)"
        screen: setup-manual-instructions
  - id: ssh-key
    title: "SSH-Schlüssel bei GitHub hinzufügen"
    body: |
      CommaView erstellt einen SSH-Schlüssel für dieses Handy. Tippen Sie auf **Schlüssel kopieren, GitHub öffnen**: Das kopiert den öffentlichen Schlüssel und öffnet die Seite für neue SSH-Schlüssel bei GitHub.

      Fügen Sie den Schlüssel bei GitHub in das Feld **Key** ein, geben Sie ihm einen beliebigen Titel (CommaView trägt einen ein) und speichern Sie mit **Add SSH key**. Kehren Sie zu CommaView zurück und tippen Sie auf **Weiter**.
    screen: setup-ssh-key
    pins:
      - target: copy-key
        text: "**Schlüssel kopieren, GitHub öffnen**. Es meldet „SSH-Schlüssel kopiert. GitHub wird geöffnet…“"
      - target: own-key
        text: "**Eigenen SSH-Schlüssel nutzen** importiert ein Schlüsselpaar, das Sie schon bei GitHub haben."
      - target: continue
        text: "**Weiter**, sobald der Schlüssel bei GitHub gespeichert ist."
    note: "Haben Sie schon ein Schlüsselpaar bei GitHub? **Eigenen SSH-Schlüssel nutzen** importiert es stattdessen. Der private Schlüssel bleibt auf Ihrem Handy."
  - id: comma-ssh
    title: "SSH auf Ihrem comma einschalten"
    body: |
      Gehen Sie auf dem Bildschirm des comma zu **Einstellungen → Developer**:

      1. Tippen Sie beim comma 3X neben **SSH Keys** auf **ADD**, beim comma four auf **ssh keys**. Geben Sie nur Ihren eigenen GitHub-Benutzernamen ein.
      2. Warten Sie, bis das comma Ihre GitHub-Schlüssel abgerufen hat.
      3. Schalten Sie SSH ein.

      Kehren Sie dann zu CommaView zurück und tippen Sie auf **Weiter**.
    note: "Das comma ruft Ihre Schlüssel einmal ab, wenn Sie den Benutzernamen eingeben. Haben Sie ihn eingegeben, bevor Sie den Schlüssel hinzugefügt haben? Entfernen Sie ihn und geben Sie ihn erneut ein, damit das comma die Schlüssel neu abruft."
  - id: choose-comma
    title: "Ihr comma auswählen"
    body: |
      CommaView listet die commas in diesem WLAN, auf denen CommaView schon läuft. Ein comma, das Sie zum ersten Mal einrichten, steht deshalb meist noch nicht dort. Tippen Sie auf **Mein comma fehlt** und geben Sie seine IP-Adresse ein. Tippen Sie dann auf **Weiter**. Ist das Adressfeld bereits geöffnet, geben Sie die IP direkt ein.

      Die IP-Adresse finden Sie auf dem comma unter **Einstellungen → Netzwerk**: beim comma four unter dem Netzwerknamen auf der WLAN-Schaltfläche, beim comma 3X unter **Erweitert**.

      Verwenden Sie die 12-stellige Einladung aus der Einrichtung oder von einem gekoppelten Telefon. Ohne Einladung können Sie SSH nutzen. Eine neuere kompatible Runtime bleibt installiert. [Ein weiteres Handy oder Tablet hinzufügen](/de/guides/another-phone#step-show-invitation)

      **Vorhandene Installation koppeln** — Bestätigen Sie die IP-Adresse des comma, geben Sie die 12-stellige Einladung ein und tippen Sie auf **comma hinzufügen**. Nach erfolgreicher Kopplung überspringen Sie die Installation und gehen direkt zu [CommaView ist bereit](#step-ready)
    screen: setup-continue
  - id: safe-install
    title: "Sichere Installation starten"
    body: |
      Der Dialog **Sichere Installation** nennt das comma, auf dem installiert wird. Lesen Sie den Hinweis und tippen Sie auf **Sichere Installation starten**, sobald der kurze Countdown abgelaufen ist.
    tabs:
      - label: "Das Auto ist in P"
        body: "Ist das Auto in P und openpilot nicht aktiv, installiert CommaView sofort."
        screen: setup-safe-install
        pins:
          - target: start-safe-install
            text: "**Sichere Installation starten**, nach dem Countdown."
      - label: "Das Auto fährt"
        body: "Das comma stellt die Installation zurück und führt sie aus, sobald das Auto in P ist und openpilot deaktiviert, damit keine Fahrt unterbrochen wird. Die Einrichtung zeigt **Installation wartet**: Legen Sie P ein, deaktivieren Sie openpilot, warten Sie ein oder zwei Minuten und tippen Sie dann auf **Einrichtung abschließen**."
        screen: setup-install-queued
        pins:
          - target: finish-setup
            text: "**Einrichtung abschließen**, sobald das Auto in P ist."
    note: "Dann verbindet sich CommaView per SSH mit dem comma, prüft, welches comma es ist, und installiert die Runtime, mit der diese App-Version getestet wurde. Es prüft, ob die Installation antwortet, und speichert Ihr comma auf diesem Handy. Lassen Sie das Handy im selben Netzwerk, bis alles fertig ist."
    warn: "Lassen Sie das Auto eingeschaltet und in P. Ohne Dauerstrom-Kabel schaltet sich mit dem Auto auch das comma aus, und die Installation bricht ab."
  - id: ready
    title: "CommaView ist bereit"
    body: |
      Ihr comma ist installiert, gekoppelt und verbindet sich beim nächsten Start von selbst neu.
    tabs:
      - label: "CommaView ist bereit"
        body: "Tippen Sie auf **Fertig**."
        screen: setup-done
        pins:
          - target: finish
            text: "**Fertig** bringt Sie zur Startseite."
      - label: "Zum Abschluss neu starten"
        body: "Manchmal meldet die Einrichtung **Zum Abschluss neu starten**: Nach einem Neustart streamt das comma auf Ihr Handy. Tippen Sie auf **comma neu starten, abschließen**, während das Auto aus ist oder in P mit deaktiviertem openpilot. openpilot hält während des Neustarts etwa eine Minute an."
        screen: setup-restart-to-finish
        pins:
          - target: restart
            text: "**comma neu starten, abschließen**."
check: "Probieren Sie es in P aus, bevor Sie losfahren. Die Startseite zeigt Ihr Auto mit seinem comma als **Verbunden**, dazu die Runtime und die Adresse des comma. [Live View auf der Startseite öffnen](/de/guides/live-view#step-open) → Prüfen Sie, ob Sie die Straße sehen. Zeigt die App eine Warnung oder bittet um eine Reparatur, klären Sie das vor der Fahrt. Richten Sie alles so ein, dass es während der Fahrt nie Ihre Aufmerksamkeit braucht."
fixes:
  - q: "Keine Verbindung per SSH"
    a: "[Wenn die Einrichtung anhält](/de/guides/setup-troubleshooting#fixes)"
  - q: "Mein comma steht nicht in der Liste"
    a: "[Ihr comma auswählen](#step-choose-comma) · [Die Adresse des comma prüfen](/de/guides/setup-troubleshooting#step-address)"
  - q: "Die Einrichtung meldet, mein comma werde nicht unterstützt"
    a: "Auf einem comma 3 hält die Einrichtung an und bietet **CommaView auf einem comma 3X oder comma four einrichten** an. Auf einem Fork, dessen Bildschirm CommaView seine Ansicht nicht hinzufügen kann, sagt die Einrichtung das und ändert nichts. [Prüfen Sie, ob Ihr comma und Ihr Fork unterstützt werden](/de/guides/forks)."
  - q: "Der Kopplungscode hat nicht funktioniert"
    a: "[Eine Einladung zeigen](/de/guides/another-phone#step-show-invitation) · [Mit einem neuen Code koppeln](/de/guides/setup-troubleshooting#step-pair-code)"
  - q: "Verbunden, aber kein Video"
    a: "[Installiert und gekoppelt, aber kein Video](/de/guides/setup-troubleshooting#step-no-video) · [CommaView findet Ihr comma nicht](/de/guides/comma-not-found)"
related: [forks, connect-in-the-car, another-phone, setup-troubleshooting]
---

## Manuelle Einrichtung im Terminal

Nur wenn SSH von Ihrem Computer zum comma als Benutzer `comma` bereits funktioniert.

1. Wählen Sie in CommaView **Manuelle Einrichtung**, dann **Weiter zur manuellen Einrichtung**. Die App zeigt unter **Über Ihr Terminal installieren** den Befehl für ihre Runtime, bereit zum Kopieren (**Zum Kopieren tippen**). Kopieren Sie den Befehl vom Smartphone samt `--tag` und Versionsnummer, falls angegeben. Das Beispiel unten fordert die Runtime für die aktuelle öffentliche App-Version an.

   ```
   curl -fsSL https://commaview.com/commaviewd/install.sh \
     | ssh comma@COMMA_IP bash
   ```

2. Führen Sie ihn auf einem Computer im selben WLAN wie Ihr comma aus und ersetzen Sie `COMMA_IP` durch die IP-Adresse des comma ([Ihr comma auswählen](#step-choose-comma)). Ihr Computer lädt das Installationsprogramm herunter, und SSH führt es auf dem comma als Benutzer `comma` aus.
3. Wenn das Installationsprogramm fertig ist, startet CommaView auf dem comma und zeigt einen einmaligen Kopplungscode. Geben Sie alle 12 Zeichen der Einladung innerhalb von 10 Minuten und vor dem Neustart des comma ein.
4. Tippen Sie zurück in CommaView auf **Befehl ausgeführt**. Wählen Sie unter **comma hinzufügen** Ihr comma aus oder geben Sie seine IP-Adresse ein, tippen Sie den Kopplungscode ein und tippen Sie auf **comma hinzufügen**. Die App prüft die Runtime und speichert das comma.

Kommen Sie nicht weiter? Fragen Sie im [CommaView-Discord](https://discord.gg/UuMhz9K8ft) oder senden Sie Feedback aus der App. Bittet der Support um Logs, [senden Sie ein Support-Paket](/de/guides/support-bundle).
