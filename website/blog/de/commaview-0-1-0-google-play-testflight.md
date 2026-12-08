---
title: "CommaView 0.1.0: Google Play, TestFlight für iPhone und iPad und die Einstellungen Ihres Forks"
description: "CommaView 0.1.0 bringt Mitglieder zu Google Play und zu TestFlight auf iPhone und iPad, öffnet die Einstellungen Ihres Forks für alle und repariert nie verarbeitete Aufnahmen."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "Release Notes"
draft: false
---

CommaView 0.1.0 ist für alle in der Beta da. Mitglieder bekommen CommaView jetzt über **Google Play** auf Android und über **TestFlight auf iPhone und iPad**, und die Stores halten es aktuell. **Die Einstellungen Ihres Forks** stehen für alle in den Einstellungen des Geräts und lassen sich bei eingeschaltetem Auto ändern, soweit der eigene Bildschirm Ihres Forks es erlaubt. Es behebt **Aufnahmen, die nie verarbeitet wurden** („invalid source snapshot clock“), und seine Runtime wartet beim Start, bis sich die Video-Encoder von openpilot eingependelt haben.

Dazu gehört die Runtime `v0.0.64-beta`. Aktualisieren Sie zuerst CommaView, dann die Runtime aus der App, wenn sie es anbietet, und starten Sie das comma neu, wenn die App darum bittet. Alles aus 0.0.167 und aus der Alpha von 0.0.168 ist enthalten.

Mit dem Umzug in die Stores springt die Version von 0.0.168 auf 0.1.0. Ab jetzt bringt ein Patch (0.1.1, 0.1.2) Korrekturen, und die nächste Nebenversion (0.2.0) neue Funktionen.

## Google Play und TestFlight

Melden Sie sich unter [my.commaview.com](https://my.commaview.com) an: **Get the app** zeigt Ihre Links zu den Stores, den Test bei Google Play auf Android und TestFlight auf iPhone und iPad, mit den Schritten für jeden. Unsere Website bietet die App nicht mehr zum Herunterladen an.

- **Auf Android** installiert und aktualisiert Google Play CommaView. Der Update-Hinweis der App bleibt und öffnet Google Play. Google Play lädt Tester über ihr Google-Konto ein, deshalb bekommt ein Konto ohne Google-Adresse zuerst **Google-Konto hinzufügen**.
- **Schon von unserer Website installiert?** Ihre App bietet ein letztes Update von der Website an, das **CommaView zieht zu Google Play um** zeigt. Es ist dieselbe App: Play aktualisiert sie an Ort und Stelle, und Ihre commas, Einstellungen und Aufnahmen bleiben.
- **Auf iPhone und iPad** installiert TestFlight CommaView. Es ist dieselbe App aus einem gemeinsamen Code, und sie ist neuer als die für Android: Sagen Sie uns auf [Discord](https://discord.gg/UuMhz9K8ft) oder über Problem melden, was fehlt oder falsch ist.
- **Auf beiden testen.** Ein Mitglied auf einer Plattform kann auf der Kontoseite die andere anfragen.
- **Anmelden** mit Google, Apple oder einem E-Mail-Code auf jeder Plattform. Melden Sie sich auf jedem Handy auf dieselbe Weise an: Eine Anmeldung mit Apple, die Ihre E-Mail-Adresse verbirgt, oder eine Apple-ID, deren E-Mail-Adresse nicht die Ihres Google-Kontos ist, erstellt ein separates Konto.

[Die Datenschutz-Erklärung](/privacy) (auf Englisch) sagt, was Google und Apple bekommen, um Sie hereinzulassen.

## Die Einstellungen Ihres Forks

Die eigenen Einstellungen Ihrer Fahrsoftware stehen in den Einstellungen des Geräts, unter ihrem Namen: **sunnypilot-Einstellungen**, **StarPilot-Einstellungen** und so weiter. Sie begannen bei Testern und sind jetzt für alle eingeschaltet. CommaView zeigt sie so, wie der Fork sie beschreibt, und das comma prüft jede Änderung.

- **Bei eingeschaltetem Auto.** Mit der Runtime `v0.0.64-beta` sperrt sich eine Einstellung nicht mehr, solange das Auto an ist: Jede folgt dem eigenen Bildschirm des Forks, markiert mit „Nur bei ausgeschaltetem Auto“ oder „Nur wenn openpilot aus ist“, wo der Fork sie sperrt, und der Rest ändert sich sofort.
- **Änderungen, die warten.** Eine Änderung, die das Auto noch nicht annehmen kann, wartet auf dem comma und wird vorgenommen, sobald das Auto es erlaubt, zum Beispiel sobald Sie geparkt haben. Eine Karte zeigt, was wartet, mit Rückgängig.
- **Änderungen, die zuerst fragen.** Eine Änderung am Fahren oder am Datenschutz öffnet ein Fenster, das sagt, was sie tut, bevor Sie bestätigen.
- **Sicherungen.** Sichern Sie die Einstellungen Ihres Forks und stellen Sie sie wieder her, nur auf Ihrem Handy gespeichert.
- **Große Bildschirme.** Auf einem Tablet oder dem Bildschirm eines Autos bleibt das Menü links neben der Seite, die Sie öffnen.

Jeder Fork, den CommaView listet, hat seine Einstellungen so eingeordnet. Sagen Sie uns auf [Discord](https://discord.gg/UuMhz9K8ft), wenn sich einer Ihrer Forks anders verhält als sein eigener Bildschirm.

## Aufnahmen, die sich nicht verarbeiten ließen

Eine Aufnahme konnte jedes Mal bei „Download“ stehen bleiben, mit „invalid source snapshot clock“, meist eine von der ersten Fahrt nach einem Neustart des comma. Das comma speicherte die Daten des Autos darin ohne Uhrzeit, und die App lehnte die ganze Aufnahme ab. CommaView verarbeitet diese Aufnahmen jetzt, auch die, die schon auf Ihrem comma sind, und die Runtime `v0.0.64-beta` speichert sie nicht mehr so.

## Eine robustere Runtime

- **Video nach einem Start.** Bei manchen Starts fiel der Video-Encoder von openpilot ein paar Sekunden nach dem Start zurück und blieb für den Rest dieses Starts stehen, sodass Live View und die eigenen Aufnahmen von openpilot bis zu einem Neustart kein Video hatten. Am häufigsten zeigte es sich beim ersten Start nach einem Runtime-Update. Die Runtime wartet jetzt beim Start, bis die Encoder gleichmäßig laufen (oder openpilot offroad ist oder 2 Minuten vergangen sind), bevor sie startet. Wir glauben, dass das es behebt; ist Live View nach einem Start schwarz, senden Sie einen Bericht über Einstellungen › Support & Diagnose.
- **Robustere Dienste.** Ein Stream-Port, der sich nicht öffnen lässt, bringt die Video-Brücke nicht mehr zum Absturz, eine fehlgeschlagene Telemetrie-Verbindung schließt sich allein, statt jeden Zuschauer mitzureißen, und die Log-Rotation verliert nicht mehr, was während der Rotation geschrieben wird.
- **Das letzte Handy entfernen.** Lässt sich das letzte Handy des comma nicht entfernen, erfährt CommaView das jetzt, statt es als entfernt anzuzeigen.
- **Das neueste Staging von openpilot.** Die Staging-Builds von openpilot haben die Einstellung für den experimentellen Modus absichtlich entfernt, deshalb blendet CommaView sie dort aus.

## Außerdem in 0.1.0

- **Android 16.** Die App zielt auf Android 16, wie Google Play es verlangt.
- **Wiedergabe exportieren.** Ein Handy ohne HEVC-Encoder exportiert in H.264, und ein volles Handy sagt „Nicht genug freier Speicher“.
- **Berichte sagen, welcher Build sie gesendet hat**, und von welchem System, damit wir einen TestFlight-Build vom anderen unterscheiden können.

## Früher Zugang

Routen aus Ihrem eigenen Mapbox-Konto, Live gehen auf X, Twitch, Kick und Facebook, Nur Video für FrogPilot und KisaPilot, das Erstellen von Overlay-Paketen und Surround bleiben hinter Feature-Flags bei einer kleinen Gruppe von Testern. Wenn Sie beim Testen helfen möchten, melden Sie sich auf unserem [Discord](https://discord.gg/UuMhz9K8ft), und erzählen Sie uns dann, wie sie sich auf Ihren Fahrten schlagen.

## So aktualisieren Sie

CommaView ist in einer Beta nur mit Einladung. Wenn Sie dabei sind, melden Sie sich unter [my.commaview.com](https://my.commaview.com) an und folgen Sie **Get the app** für Ihr Handy; eine von unserer Website installierte App bietet ihr letztes Update von selbst an und sagt, wohin es geht. Aktualisieren Sie dann die Runtime Ihres comma aus der App, und starten Sie das comma neu, wenn sie darum bittet.

## Weiterlesen

- [Wie Releases von CommaView funktionieren](/de/guides/releases)
- [Welche openpilot-Forks mit CommaView laufen](/de/forks)
- [Neuigkeiten](/de/whats-new) in jedem Release

CommaView ist inoffiziell und nicht mit comma.ai, Google, Apple oder den genannten Forks verbunden. Es ist Beta-Software und kein Sicherheitssystem: Lassen Sie sich davon nie vom Fahren ablenken.

Google Play und das Google-Play-Logo sind Marken von Google LLC. TestFlight, iPhone und iPad sind Marken von Apple Inc.
