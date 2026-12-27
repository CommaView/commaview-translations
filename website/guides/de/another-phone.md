---
title: "Ein weiteres Handy oder Tablet hinzufügen"
description: "Geben Sie einem weiteren Handy, Tablet oder Bildschirm im Auto mit einer 10-Minuten-Einladung einen eigenen Schlüssel zu Ihrem comma, und sehen und entfernen Sie die Handys, die einen haben."
topic: start
order: 4
kind: walkthrough
lede: "Jedes Handy, das Ihr comma ansieht, hat einen eigenen Schlüssel. Um ein weiteres Handy, Tablet oder einen Bildschirm im Auto hinzuzufügen, zeigen Sie eine Einladung auf einem Handy, das Ihr comma schon hat, und tippen oder scannen Sie sie auf dem neuen. Kein SSH, keine neue Einrichtung."
parked: true
updated: 2026-12-26
needs:
  - title: "Ein Handy mit Schlüssel"
    text: "Ein Handy, das bereits mit Ihrem comma gekoppelt ist. [CommaView einrichten](/de/guides/setup#step-choose-comma)"
  - title: "CommaView auf dem neuen Gerät"
    text: "Installiert und angemeldet. [App holen](/de/guides/setup#step-get-the-app)."
  - title: "Dasselbe Netzwerk"
    text: "Beide im selben WLAN wie das comma oder in seinem Hotspot."
howItWorks:
  - title: "Ihr Handy"
    text: "Bittet das comma um eine Einladung: einen Code oder einen QR-Code, 10 Minuten gültig."
  - title: "Das neue Handy"
    text: "Tritt mit der Einladung bei und bekommt einen eigenen Schlüssel."
    edge: "lokales Netzwerk"
  - title: "Ihr comma"
    text: "Teilt jedem Handy mit Schlüssel mit, dass ein neues einen hat."
steps:
  - id: device-settings
    title: "Auf Ihrem Handy „Weiteres Handy koppeln“ öffnen"
    body: |
      Öffnen Sie auf dem Handy, das Ihr comma schon hat, auf der Startseite die **Einstellungen des Geräts** des comma, dann **Weiteres Handy koppeln**.
    screen: device-settings
    pins:
      - target: pairing-row
        text: "**Weiteres Handy koppeln**: ein kurzlebiger Code, damit sich ein anderes Handy oder Tablet verbinden kann."
  - id: show-invitation
    title: "Eine Einladung zeigen"
    body: |
      Unter **Handys mit Schlüssel** zeigt **Weiteres Handy hinzufügen** eine Einladung für ein Handy, das dieses comma noch nicht hat. Tippen Sie auf **Einladung zeigen**.
    screen: device-pairing
    clip: invitation
    pins:
      - target: show-invitation
        text: "**Einladung zeigen**."
      - text: "Die Handys mit einem Schlüssel zu diesem comma, dieses zuerst."
  - id: invitation
    title: "Die Einladung auf dem Bildschirm lassen"
    body: |
      **Weiteres Handy hinzufügen** zeigt einen Code in drei Gruppen, einen QR-Code und die IP-Adresse des comma. Die Einladung gilt 10 Minuten und nur einmal. Ist sie abgelaufen, zeigen Sie eine neue. Geben Sie alle 12 Zeichen in drei Vierergruppen ein. Die Bindestriche sind optional.
    screen: invitation-dialog
    pins:
      - target: code
        text: "Der Code, den Sie auf dem neuen Handy eingeben."
      - target: qr
        text: "Oder der QR-Code zum Scannen."
      - text: "**Läuft ab in …**: 10 Minuten ab dem Anzeigen."
  - id: add-comma
    title: "Auf dem neuen Handy das comma hinzufügen"
    body: |
      Tippen Sie auf dem neuen Handy unter **comma verbinden** auf **comma mit CommaView koppeln**. Ist dort schon ein comma, tippen Sie stattdessen auf der Startseite auf **comma hinzufügen**.

      Ihr comma erscheint unter **In diesem Netz**. Tippen Sie darauf, oder tippen Sie auf **QR-Code scannen** und scannen Sie die Einladung. Steht es nicht in der Liste, tippen Sie auf **Adresse und Code eingeben**. [IP-Adresse des comma finden](/de/guides/comma-not-found#step-address)
    screen: add-comma
    pins:
      - target: found-comma
        text: "Ihr comma, in diesem Netz gefunden."
      - target: scan-qr
        text: "**QR-Code scannen**, um die Einladung zu scannen."
      - target: enter-address
        text: "**Adresse und Code eingeben**, wenn es nicht in der Liste steht."
  - id: pair
    title: "Einladung eingeben und koppeln"
    body: |
      Prüfen Sie die **comma-IP**, geben Sie die Einladung unter **Einladungscode** ein (oder tippen Sie auf die QR-Schaltfläche, um sie zu scannen) und tippen Sie auf **comma koppeln**. Das neue Handy bekommt einen eigenen Schlüssel und zeigt Ihr comma auf der Startseite.
    screen: pair-comma-dialog
  - id: new-key
    title: "Auf Ihren anderen Handys bestätigen"
    body: |
      Jedes Handy mit Schlüssel erfährt: **Ein neues Handy hat einen Schlüssel**, mit seinem Namen und dem Zeitpunkt. Tippen Sie auf **Es ist meins**. Gehört es nicht Ihnen, tippen Sie auf **Entfernen**; **Handys prüfen** öffnet **Weiteres Handy koppeln**, wo jedes Handy mit Schlüssel aufgelistet ist.
    screen: new-phone-key-alert
    pins:
      - target: mine
        text: "**Es ist meins**, für Ihr eigenes Handy oder Tablet."
      - target: review
        text: "**Handys prüfen** listet jedes Handy mit Schlüssel auf."
check: "Das neue Handy zeigt Ihr comma auf der Startseite und öffnet Live View. Auf Ihrem ersten Handy führt **Weiteres Handy koppeln** es unter **Handys mit Schlüssel** auf."
fixes:
  - q: "„Mit dieser Einladung ließ sich nicht beitreten“"
    a: "Prüfen Sie die IP-Adresse und alle 12 Zeichen. Ist die Einladung abgelaufen oder schon genutzt, tippen Sie auf dem gekoppelten Handy auf [Einladung zeigen](/de/guides/another-phone#step-show-invitation)."
  - q: "„Die Runtime dieses comma stammt aus der Zeit vor Handy-Schlüsseln“"
    a: "Aktualisieren Sie zuerst die Runtime des comma: [Die Runtime Ihres comma aktualisieren](/de/guides/update-runtime#step-app-first). Zeigen Sie dann die Einladung."
  - q: "„Dieses comma ist nicht erreichbar“"
    a: "Beide Handys müssen im selben WLAN wie das comma sein oder in seinem Hotspot. [Im Auto verbinden](/de/guides/connect-in-the-car)."
  - q: "Kein gekoppeltes Handy zur Hand?"
    a: "[CommaView einrichten](/de/guides/setup#step-choose-comma)"
related: [car-screens, update-runtime, connect-in-the-car, setup]
blogPost: commaview-0-0-166-languages-browser-view
---

## Ein Handy entfernen

Öffnen Sie auf einem Handy mit Schlüssel die **Einstellungen des Geräts** des comma, dann **Weiteres Handy koppeln**. Wählen Sie das Handy in der Liste aus und tippen Sie auf **Entfernen**. Es erreicht dieses comma erst wieder, wenn es erneut hinzugefügt wird, mit einer Einladung oder durch eine neue Einrichtung des comma.

## Handys mit einer älteren CommaView-Version

[Aktualisieren Sie zuerst CommaView auf allen Geräten, auch auf Bildschirmen im Auto.](/de/guides/update-runtime#step-app-first)

Bereits gekoppelte Handys können das gemeinsame Token noch 90 Tage nutzen, nachdem das erste Handy einen Schlüssel erhalten hat. Aktualisieren Sie in dieser Zeit jedes Handy und verbinden Sie es erneut, damit es einen eigenen Schlüssel erhält.

**Jetzt stoppen** sperrt Handys ohne Schlüssel sofort. Prüfen Sie zuerst die Liste.
