---
title: "Die Runtime Ihres comma aktualisieren"
description: "Aktualisieren Sie die Runtime über die Startseite oder die Geräteeinstellungen. Lassen Sie das comma am Strom."
topic: account
order: 1
kind: walkthrough
lede: "Aktualisieren Sie die Runtime über die Startseite oder die Geräteeinstellungen. Lassen Sie das comma am Strom."
updated: 2026-12-26
needs:
  - title: "Handy und comma zusammen"
    text: "Im selben WLAN wie das comma oder in seinem Hotspot."
  - title: "Das Auto an"
    text: "Lassen Sie das Auto eingeschaltet und in P. Ohne Dauerstrom-Kabel schaltet sich mit dem Auto auch das comma aus."
howItWorks:
  - title: "CommaView"
    text: "Zeigt die installierte und die verfügbare Runtime-Version an."
  - title: "Ihr comma"
    text: "Anhalten, auf P schalten und openpilot deaktivieren. 10 Sekunden geparkt bleiben."
    edge: "Neustart"
  - title: "Live View"
    text: "Startet wieder, sobald das comma neu gestartet ist."
steps:
  - id: app-first
    title: "Zuerst CommaView aktualisieren"
    body: |
      [Aktualisieren Sie die App](/de/guides/releases#step-app-update), bevor Sie ein Runtime-Update annehmen.
    note: "Aktualisieren Sie CommaView auf jedem Handy, Tablet und Bildschirm im Auto, das dieses comma ansieht, bevor Sie seine Runtime aktualisieren."
  - id: open
    title: "Das Runtime-Update öffnen"
    tabs:
      - label: "Auf der Startseite"
        body: "Vergleichen Sie **Installiert** und **Verfügbar**. Tippen Sie unter **Runtime-Update bereit** auf **Runtime aktualisieren**. Das comma erhält den Auftrag sofort und wartet bei Bedarf. Meldet die Startseite eine veraltete Runtime, tippen Sie auf **Update ansehen**, falls angeboten. Prüfen Sie den Fahrzeugstatus. Tippen Sie bei Bereitschaft auf **Runtime aktualisieren**, sonst auf **Update einreihen**."
        screen: home-runtime-update-review
      - label: "In den Einstellungen des Geräts"
        body: "Öffnen Sie die **Einstellungen des Geräts** des comma, dann **Runtime** (dort steht **Update**, wenn eines bereit ist). Die Seite zeigt die installierte und die verfügbare Runtime. Tippen Sie auf **Jetzt aktualisieren**."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**Jetzt aktualisieren**."
  - id: install
    title: "Update installieren / Update einreihen"
    body: |
      **In den Einstellungen des Geräts** · Tippen Sie bei Bereitschaft auf **Update installieren**, bei Fahrt oder unbekanntem Fahrzeugstatus auf **Update einreihen**.

      Anhalten, auf P schalten und openpilot deaktivieren. 10 Sekunden geparkt bleiben. Achten Sie bei der Live-Prüfung auf **Gang** → **Parkstellung** und openpilot → **Inaktiv**. Das comma prüft jede Sekunde. Bei Signalausfall beginnt der Countdown von vorn. Bei ausgeschalteter Zündung dauert es etwa eine Minute. Erkennt das comma ein getrenntes Fahrzeug, entfällt die Wartezeit.

      Vor dem Absenden aktualisieren sich die Prüfungen alle zwei Sekunden. Beim Warten sehen Sie den Balken und die vom comma gemeldeten Sekunden.
  - id: queued
    title: "Im Hintergrund ausführen"
    body: |
      Wählen Sie beim Warten **Im Hintergrund ausführen**, bei einer Pause **Schließen**. Tippen Sie zum Öffnen auf die Karte der Startseite. Nach zwei Minuten übernimmt die Startseite die ausgeblendete Anzeige aus den Geräteeinstellungen. Der Auftrag bleibt bestehen.

      **Update pausiert** — Das Fahrzeugsignal fehlt. Das comma prüft weiter. Bleiben Sie für den neuen Countdown in Parkstellung.

      **Neu verbinden…** — Verbinden Sie sich erneut mit dem comma und prüfen Sie die Startseite. Die Installation läuft eventuell noch.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "Laufen lassen"
    body: |
      **Download** → **Installation** → **comma neu starten**

      Das comma lädt das Release herunter, prüft, ob es vollständig und unverändert ist, installiert es und startet CommaView neu, und die App zeigt jeden Schritt. Unter Android können Sie die App wechseln oder Ihr Handy sperren: Das Update läuft weiter, und seine Benachrichtigung zeigt den Fortschritt. Auf iPhone und iPad hält iOS eine App außerhalb des Bildschirms nur eine Weile am Laufen, lassen Sie CommaView also geöffnet; endet das Update, während es nicht auf dem Bildschirm ist, meldet es eine Benachrichtigung.

      Bis das comma mit der Installation beginnt, stoppt **Update abbrechen** es, und auf Ihrem comma ändert sich nichts.
    screen: runtime-update-progress
  - id: reboot
    title: "Zum Abschluss das comma neu starten"
    body: |
      Nach einem Runtime-Update braucht das comma einen Neustart, bevor CommaView wieder von ihm streamt: openpilot lädt den neuen Bildschirmcode von CommaView erst, wenn das comma neu startet. Die App startet es nie von selbst neu.

      Tippen Sie auf der Karte der Startseite auf **comma neu starten** oder im Dialog auf **comma jetzt neu starten**, während das Auto aus ist oder in P. openpilot hält etwa eine Minute an. Sie können es auch am comma selbst neu starten: **Einstellungen → Gerät → Neustart**.
check: "**Aktuell** · Nach dem Neustart läuft Live View mit seinen Einblendungen."
fixes:
  - q: "„Die Runtime dieses comma ist neuer als die dieser App“"
    a: "Aktualisieren Sie CommaView und versuchen Sie es erneut. Auf dem comma wurde nichts geändert."
  - q: "„Update nötig“"
    a: "Diese App und die Runtime dieses comma sind nicht neu genug füreinander. Aktualisieren Sie zuerst CommaView, dann die Runtime."
  - q: "„Das comma hat … nicht installiert: Es nutzt …, das CommaView nicht listet“"
    a: "Die bisherige Runtime bleibt installiert. Prüfen Sie die [Optionen für nicht aufgeführte Forks](/de/guides/forks#step-unlisted). [Wählen Sie Ihr comma bei der Einrichtung aus](/de/guides/setup#step-choose-comma) und wählen Sie **Mit SSH neu installieren oder reparieren**, falls angeboten."
  - q: "„Das Auto wurde bei jedem Start wieder eingeschaltet, daher hat das comma aufgehört, es zu versuchen“"
    a: "Wurde der Start fünfmal durch Losfahren unterbrochen, parken Sie und tippen Sie auf **Erneut versuchen**."
  - q: "„Runtime-Update zurückgesetzt“"
    a: "Das comma hat die bisherige Runtime wiederhergestellt. Versuchen Sie es erneut, und wenn es wieder fehlschlägt, [senden Sie ein Support-Paket](/de/guides/support-bundle)."
  - q: "„CommaView aktualisiert oder deinstalliert bereits eine Runtime“"
    a: "Es läuft immer nur ein Runtime-Auftrag. Versuchen Sie es erneut, wenn er abgeschlossen ist."
  - q: "Keine Einblendungen oder Telemetrie nach dem Update"
    a: "Das comma ist noch nicht neu gestartet. Starten Sie es neu, während das Auto aus ist oder in P."
related: [releases, uninstall, another-phone]
---
