---
title: "CommaView 0.0.167: Navigation für alle Mitglieder, das Foto Ihres Autos und ein helles Design"
description: "CommaView 0.0.167 öffnet die Navigation für alle Mitglieder, mit An comma senden und Orten aus Karten-Apps, behält das Foto Ihres Autos auf dem comma und bringt ein helles Design."
date: 2026-11-28
slug: commaview-0-0-167-navigation-car-photo-light-theme
tags:
  - navigation
  - light theme
  - languages
  - openpilot
heroLabel: "Release Notes"
draft: false
---

CommaView 0.0.167 ist für alle in der Beta da. Die **Navigation** verlässt den frühen Zugang und ist für alle Mitglieder da, mit **An comma senden** für Forks, die selbst navigieren, und Orten, die Sie aus Google Maps oder Apple Maps teilen. **Das Foto Ihres Autos** wird auf dem comma für jedes gekoppelte Handy gespeichert, CommaView hat ein **helles Design**, und Live View folgt dem neuen Bildschirm des comma four in openpilot 0.11.3 und dem neuesten von sunnypilot.

Dazu gehört die Runtime `v0.0.63-beta`. Aktualisieren Sie zuerst CommaView, dann die Runtime aus der App, wenn sie es anbietet, und starten Sie das comma neu, wenn die App darum bittet. Alles aus 0.0.166 ist enthalten.

## Navigation für alle Mitglieder

Die Navigation steckt nicht mehr hinter einem Flag: Jedes angemeldete Mitglied bekommt Wohin?, die Suche, die Routenvorschau und Abbiegehinweise in Live View.

**Routen brauchen Ihren eigenen Schlüssel für Stadia Maps**, hinzugefügt unter Einstellungen › Karten & Navigation (**Schlüssel bei Stadia Maps holen** öffnet deren Anmeldung). CommaView berechnet keine Routen mehr mit einem eigenen Schlüssel. Ohne Ihren funktionieren Wohin?, die Suche, Orte und An comma senden weiter, und die Routenvorschau bittet Sie, einen hinzuzufügen, mit **Schlüssel hinzufügen**. Ihr Schlüssel wird auf Ihrem Handy versiegelt, aus Sicherungen herausgehalten und geht nur an Stadia Maps.

- **Ein Ort aus einer Karten-App.** Teilen Sie einen Ort aus Google Maps oder Apple Maps mit CommaView, und die Startseite öffnet seine Routenvorschau auf der Karte des comma. Eine Adresse ohne Position öffnet die Suche mit ihr als Eingabe, und Kurzlinks werden zuerst bis zum Ort verfolgt.
- **An comma senden.** Unter Start in der Routenvorschau, wenn der Fork Ihres comma eine eigene Navigation hat, die ein Ziel annimmt: StarPilot, carrotpilot und die Navigation (Alpha) von openpilot. Es fragt zuerst und nennt, was der Fork mit seinen aktuellen Einstellungen beim Fahren mit einer Route tut (StarPilot kann für Kurven abbremsen; carrotpilot kann selbst abbiegen), sendet dann den Ort, und der Fork plant seine eigene Route. Ist die Navigation (Alpha) von openpilot aus, schaltet **Navigation (Alpha) einschalten** sie ein; hat der Fork nichts, womit er Routen berechnen kann, legt **Ihren Mapbox-Schlüssel senden** Ihren eigenen Schlüssel dorthin, wo er einen liest. Wenn Sie die Fahrt beenden, wird das Ziel des comma gelöscht.
- **Jede Fahrt an dieses comma senden.** Ein Schalter unter An comma senden, für jedes comma: Sobald Sie zustimmen, was der Fork beim Fahren tut, wird jede Fahrt, die Sie starten, an ihn gesendet und gelöscht, wenn sie endet. Tun die Einstellungen des Forks später mehr beim Fahren, pausiert das Senden, bis Sie erneut zustimmen.
- **Hinweise in Ihrer Sprache.** Die Abbiegekarte und die Stimme sprechen Deutsch, Spanisch, Französisch, Japanisch, Koreanisch, Portugiesisch, Türkisch, Ukrainisch oder vereinfachtes Chinesisch, in Ihren Entfernungseinheiten. Die Routendienste haben kein Thai und kein traditionelles Chinesisch, deshalb bleiben die Hinweise dort auf Englisch, und Einstellungen › Karten & Navigation sagt das. Wohin? per Sprache hört in der Sprache der App zu.
- **Ein Kartenstil für jede Karte.** Einstellungen › Karten & Navigation › Kartenstil gilt jetzt für jede Karte, die die App zeichnet. Die neue Wahl **Wie die App** ist die Voreinstellung.

Ein Ziel an das comma zu senden braucht die Runtime `v0.0.63-beta`. Mit An comma senden ist noch nicht auf jedem unterstützten Fork jemand gefahren; sagen Sie uns, wie es sich auf Ihrem schlägt.

## Das Foto Ihres Autos

In den Einstellungen des Geräts wählt der Stift am Bild des Autos ein Foto Ihres eigenen Autos. Es wird auf dem comma gespeichert, sodass jedes damit gekoppelte Handy dasselbe Bild zeigt, und jedes Handy behält eine Kopie für die Zeit, in der das comma nicht da ist. **Bild von CommaView verwenden** kehrt zu unserem zurück.

- Zum Ändern muss das comma verbunden sein und die Runtime `v0.0.63-beta` haben. Ohne comma sagt der Stift das.
- Ein Querformatfoto von der Seite oder schräg von vorne, mit dem ganzen Auto im Bild, passt am besten auf die Karte. Das Menü sagt das.
- Das Foto wird ohne seinen Ort und andere Kameradaten gespeichert. Das comma kennt es über einen Hash des Autos, Ihre FIN erreicht es also nie. Es behält Fotos für bis zu 8 Autos und lehnt ein neues ab, solange ihm Platz für Fahrten fehlt.
- Wenn Sie ein comma auf einem Handy vergessen, wird die Kopie dieses Handys gelöscht.

## Ein helles Design

Einstellungen › Anzeige › **Design**: **Auto**, die Voreinstellung, ist hell von Sonnenaufgang bis Sonnenuntergang dort, wo Ihr comma ist, und nachts dunkel. **Wie das Handy**, **Hell** und **Dunkel** tun, was sie sagen. Was über Video und Karten gezeichnet wird, bleibt in beiden Designs dunkel.

## openpilot 0.11.3 und sunnypilot 2026.003

- **openpilot 0.11.3 auf dem comma four.** openpilot 0.11.3 hat den Bildschirm des comma four neu gestaltet: links eine schwarze Seitenleiste mit dem Fahrersymbol, der Anzeige für die Längsregelung und dem Lenkrad, rechts daneben die Kamera. Live View folgt jetzt der Version, die Ihr comma nutzt, sodass ein comma mit 0.11.3 den neuen Look zeigt und frühere Versionen den alten behalten.
- **sunnypilot 2026.003.** In der neuesten Version von sunnypilot, die auf openpilot 0.11.3 aufbaut, hat das comma 3X keinen Knopf für den experimentellen Modus mehr, wie auch der eigene Bildschirm von sunnypilot. Frühere Releases von sunnypilot und die Forks auf seinem früheren Bildschirm sehen aus wie bisher.

Mit keinem von beiden ist bisher jemand mit CommaView gefahren. Die Runtime wird gegen das neue Layout von openpilot 0.11.3 gebaut und geprüft.

## Außerdem in 0.0.167

- **Statusleiste behalten.** Einstellungen › Anzeige › Statusleiste behalten zeigt die Uhr des Handys über Live View, statt den ganzen Bildschirm zu nutzen.
- **Zuerst das Runtime-Update.** Hat Ihr comma ein Runtime-Update, steht seine Karte auf der Startseite vor Wohin?.
- **Neue Funktionen ohne Zugang aktualisieren.** Die App übernimmt von selbst, was für Ihr Konto eingeschaltet ist, beim ersten Öffnen nach einem Update und danach höchstens alle 10 Minuten.
- **Koppeln über den Bildschirm des comma.** Auf einem comma mit dem sunnypilot-Fork von CommaView zeigt Einstellungen › CommaView auf dem comma einen Einmalcode: Scannen Sie ihn in CommaView oder tippen Sie ihn mit der Adresse des comma ein. Er funktioniert einmal, 10 Minuten lang. Mit der Runtime `v0.0.63-beta` installiert sich der sunnypilot-Fork von CommaView als sunnypilot.
- **Zahlen, wie Ihre Sprache sie schreibt**: „1,2 GB“ und „1,2 km“ auf Deutsch, Französisch, Spanisch, Portugiesisch, Türkisch und Ukrainisch. Es sind weniger englische Wörter übrig, und die Übersetzungen lesen sich besser.
- **Autobilder** für 16 neuere Autos, und zwei neu gezeichnet.
- **Overlay-Pakete** können den Gang zeichnen, eigene Schriften nutzen, dem Design der App folgen und die Krümmung des Fahrpfads zeichnen. Das Paket-Studio funktioniert auf einem Handy.

## Früher Zugang

Routen aus Ihrem eigenen Mapbox-Konto (mit Verkehrslage in Echtzeit), Live gehen auf X, Twitch, Kick und Facebook, Nur Video für FrogPilot und KisaPilot, die Fork-Einstellungen, das Erstellen von Overlay-Paketen und Surround bleiben hinter Feature-Flags bei einer kleinen Gruppe von Testern. Wenn Sie beim Testen helfen möchten, melden Sie sich auf unserem [Discord](https://discord.gg/UuMhz9K8ft), und erzählen Sie uns dann, wie sie sich auf Ihren Fahrten schlagen.

## So aktualisieren Sie

CommaView ist in einer Beta nur mit Einladung. Wenn Sie dabei sind, bietet die App 0.0.167 von selbst an. Aktualisieren Sie CommaView, dann die Runtime Ihres comma aus der App, und starten Sie das comma neu, wenn sie darum bittet.

## Weiterlesen

- [Navigation](/de/guides/navigation)
- [Welche openpilot-Forks mit CommaView laufen](/de/forks)
- [Neuigkeiten](/de/whats-new) in jedem Release

CommaView ist inoffiziell und nicht mit comma.ai, sunnypilot, StarPilot, carrotpilot oder den anderen genannten Forks verbunden. Es ist Beta-Software und kein Sicherheitssystem: Lassen Sie sich davon nie vom Fahren ablenken.
