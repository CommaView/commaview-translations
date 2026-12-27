---
title: "So funktionieren CommaView-Releases"
description: "Wie die CommaView-App und die Runtime auf Ihrem comma veröffentlicht werden: erst Alphas, dann eine Beta, Updates über Google Play und TestFlight, passende Runtimes und Updates, die auf P warten."
topic: account
order: 2
kind: reference
lede: "Aktualisieren Sie zuerst CommaView. Ihr comma braucht nur dann ein Runtime-Update, wenn die App eines anbietet."
updated: 2026-12-26
steps:
  - id: version
    title: "Sehen, welche Version Sie haben"
    body: |
      Unter Einstellungen › **Über** sehen Sie Ihre App-Version. Auf Android steht darunter **Aktuell** oder ein verfügbares Update.
    screen: support-about
    pins:
      - target: version
        text: "Die Version der App."
      - target: up-to-date
        text: "**Aktuell**, oder das Release, das für Sie bereitsteht."
  - id: app-update
    title: "Die App über ihren Store aktualisieren"
    body: |
      Tippen Sie auf Android oben auf der Startseite oder unter **Über** auf **Update**, wenn die Schaltfläche erscheint. Folgen Sie den Anweisungen in Google Play. Öffnen Sie auf dem iPhone oder iPad TestFlight und installieren Sie den neuesten verfügbaren Build von CommaView. Auf schmalen Bildschirmen ist eventuell nur das Update-Symbol zu sehen.

      Bietet eine ältere Android-Version von unserer Website ein letztes Update an, folgen Sie den Anweisungen zum Wechsel zu Google Play. Ihre commas, Einstellungen und Aufnahmen bleiben erhalten.
  - id: runtime
    title: "Auf der Startseite nach einem Runtime-Update sehen"
    body: |
      Steht auf der Startseite **Runtime-Update bereit**, prüfen Sie die [Voraussetzungen](/de/guides/update-runtime) und dann [das Update](/de/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## Erst Alpha, dann Beta

- Jede Version erscheint zuerst als Reihe von Alphas für wenige Tester.
- Bewährt sich eine Alpha, wird sie zur Beta dieser Version und geht an alle Eingeladenen.
- Google Play und TestFlight geben Ihnen das Release, das für Sie passt: [my.commaview.com](https://my.commaview.com) zeigt, wo Sie es bekommen. [CommaView zum ersten Mal installieren](/de/guides/setup#step-get-the-app)

## Signiert und abgestimmt

- Jede App aus Google Play oder TestFlight ist ein signierter Release-Build, nie ein Debug-Build.
- Jedes App-Release nennt die Runtime, mit der es getestet wurde, und die App installiert genau diese auf Ihrem comma.
- Einer älteren App wird nie eine Runtime angeboten, mit der sie nicht getestet wurde. Hat ein comma eine neuere Runtime, als die App installiert, sagt sie das: Aktualisieren Sie CommaView und versuchen Sie es erneut.

## Ihr comma sicher aktualisieren

- [Updates in der Warteschlange](/de/guides/update-runtime#step-queued) · [comma neu starten](/de/guides/update-runtime#step-reboot)
- Sie können die Runtime jederzeit in den Einstellungen des Geräts entfernen: [CommaView entfernen](/de/guides/uninstall).

## Wo Sie davon erfahren

- Die App sagt Ihnen, wenn ein neues Release bereit ist.
- [Neuigkeiten](/whats-new) listet jede Änderung.
- Über wichtige Änderungen informieren wir Sie per E-Mail, und Sie können jederzeit Feedback aus der App senden (Einstellungen › **Support & Diagnose**).
