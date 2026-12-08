---
title: "So funktionieren CommaView-Releases"
description: "Wie die CommaView-App und die Runtime auf Ihrem comma veröffentlicht werden: erst Alphas, dann eine Beta, Updates über Google Play und TestFlight, passende Runtimes und Updates, die auf P warten."
topic: account
order: 2
kind: reference
lede: "CommaView hat zwei Teile, die zusammen aktualisiert werden: die App und die kleine Runtime auf Ihrem comma. So kommt ein Release zu Ihnen, und so bleiben Updates sicher."
updated: 2026-12-08
steps:
  - id: version
    title: "Sehen, welche Version Sie haben"
    body: |
      Einstellungen › **Über** zeigt die Version der App und ob sie **Aktuell** ist oder ein Update bereitsteht, mit dessen Version. Auf Android fragt CommaView bei Google Play nach neuen Releases und sagt Ihnen, wenn eines bereit ist.
    screen: support-about
    pins:
      - target: version
        text: "Die Version der App."
      - target: up-to-date
        text: "**Aktuell**, oder das Release, das für Sie bereitsteht."
  - id: app-update
    title: "Die App über ihren Store aktualisieren"
    body: |
      CommaView kommt auf Android über Google Play und auf iPhone und iPad über TestFlight, und diese installieren seine Updates. Hat Google Play auf Android eine neuere Version, erscheint **Update** oben auf der Startseite und unter **Über** und öffnet das Update in Google Play. Auf iPhone und iPad meldet TestFlight einen neuen Build und installiert ihn.

      CommaView vor Dezember 2026 von unserer Website installiert? Es bietet ein letztes Update an, das es zu Google Play bringt und Ihre commas, Einstellungen und Aufnahmen behält.
  - id: runtime
    title: "Dann die Runtime Ihres comma aktualisieren"
    body: |
      Jedes App-Release nennt die Runtime, mit der es getestet wurde. Ist die App aktualisiert, bietet die Startseite diese Runtime mit **Runtime-Update bereit** an. Runtime-Updates starten immer in der App, nie von selbst. [Die Runtime Ihres comma aktualisieren](/de/guides/update-runtime) beschreibt jeden Schritt.
    screen: home-runtime-update
    pins:
      - target: update-card
        text: "**Runtime-Update**: die installierte und die verfügbare Runtime."
related: [update-runtime, uninstall, setup]
---

## Erst Alpha, dann Beta

- Jede Version erscheint zuerst als Reihe von Alphas für wenige Tester.
- Bewährt sich eine Alpha, wird sie zur Beta dieser Version und geht an alle Eingeladenen.
- Google Play und TestFlight geben Ihnen das Release, das für Sie passt: [my.commaview.com](https://my.commaview.com) zeigt, wo Sie es bekommen.

## Signiert und abgestimmt

- Jede App aus Google Play oder TestFlight ist ein signierter Release-Build, nie ein Debug-Build.
- Jedes App-Release nennt die Runtime, mit der es getestet wurde, und die App installiert genau diese auf Ihrem comma.
- Einer älteren App wird nie eine Runtime angeboten, mit der sie nicht getestet wurde. Hat ein comma eine neuere Runtime, als die App installiert, sagt sie das: Aktualisieren Sie CommaView und versuchen Sie es erneut.

## Ihr comma sicher aktualisieren

- Runtime-Updates starten auf der Startseite oder in den Einstellungen des Geräts, nie von selbst.
- Updates unterbrechen nie eine Fahrt. Fährt das Auto, reiht das sichere Update das Update ein, und das comma installiert es, sobald das Auto in P ist und openpilot deaktiviert. Sie müssen das Auto nicht ausschalten.
- Nach einem Runtime-Update braucht das comma einen Neustart, bevor CommaView wieder streamt. Die App bittet Sie darum.
- Sie können die Runtime jederzeit in den Einstellungen des Geräts entfernen: [CommaView entfernen](/de/guides/uninstall).

## Wo Sie davon erfahren

- Die App sagt Ihnen, wenn ein neues Release bereit ist.
- [Neuigkeiten](/whats-new) listet jede Änderung.
- Über wichtige Änderungen informieren wir Sie per E-Mail, und Sie können jederzeit Feedback aus der App senden (Einstellungen › **Support & Diagnose**).
