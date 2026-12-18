---
title: "CommaView stellt sich vor: lokales Kamera-Streaming für comma-Geräte"
description: "CommaView ist eine App für Android, iPhone und iPad: lokales Kamera-Streaming vom comma, Einblendungen im MICI-Stil, Einrichtung der Runtime, Aufnahmen und Wiedergaben."
date: 2026-05-02
updatedDate: 2026-12-13
slug: introducing-commaview
tags:
  - CommaView
  - comma device camera streaming
  - Android app
  - openpilot tools
heroLabel: "Produktnotizen"
draft: false
---

CommaView gibt es, weil der lokale Zugriff auf die Kamera eines comma sich wie ein echtes Produkt anfühlen sollte, nicht wie ein Haufen Skripte, die an einer SSH-Sitzung kleben.

Das Ziel ist einfach: Ihr Android-Gerät, iPhone oder iPad mit Ihrem comma koppeln, die Straßenkamera lokal streamen, nützliche Einblendungen zur Fahrt zeigen und die Einrichtung im besten Sinne langweilig machen.

## Warum lokal zuerst?

CommaView will kein Cloud-Dashboard sein. Die App spricht über Ihre lokale Verbindung mit Ihrem comma und hält den Kern der Arbeit nah an der Hardware.

Das ist wichtig, weil eine App, die die Kamera des comma lokal streamt, schnell, verständlich und datensparsam bleiben kann. Niemand sollte ein Konto brauchen, nur um zu sehen, was das eigene Gerät sieht.

## Was CommaView übernimmt

Die aktuelle Alpha konzentriert sich auf das, was das Testen im Alltag weniger lästig macht:

- lokales Streaming der Straßenkamera auf Android, iPhone und iPad
- Einblendungen im MICI-Stil für Fahrpfad, Spuren, Status und Fahrerüberwachung
- geführte Einrichtung der Runtime für den Dienst `commaviewd` auf dem comma
- Aufnahmen von Fahrten und Export von Wiedergaben
- passende Versionen von App und Runtime, damit Tester zueinander passende Builds installieren

## Zuerst Android, dann iPhone und iPad

CommaView begann auf Android, weil Android für diese Arbeit das praktische Ziel war: Handys, Tablets, lokale Netzwerke und autotaugliche Hardware passen dort gut zusammen.

Seit CommaView 0.1.0 läuft dieselbe App auch auf iPhone und iPad, über TestFlight, gebaut aus demselben gemeinsamen Code.

## Wie es weitergeht

Früher Zugang für Tester hilft, die Installation robuster zu machen, die Kompatibilität der Geräte zu prüfen und die Ausrichtung der Live-Einblendungen für mehr Autos und comma-Setups zu verbessern.

Wenn Sie dabei sein wollen, tragen Sie sich auf der Startseite für den frühen Zugang ein. Im Blog erscheinen Release Notes, Neuigkeiten für Tester und technische Notizen, während CommaView wächst.
