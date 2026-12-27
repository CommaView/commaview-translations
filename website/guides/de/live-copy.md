---
title: "Eine Live-Kopie von Live View aufnehmen"
description: "Tippen Sie in Live View auf Aufnehmen, um die Straße und die Fahransicht als MP4 auf Ihrem Handy zu speichern. Nach dem Speichern können Sie die Kopie abspielen."
topic: recordings
order: 2
kind: walkthrough
lede: "Tippen Sie in Live View auf **Aufnehmen**, um die Straße und die Fahransicht als MP4 auf Ihrem Handy zu speichern. Um nach dem Parken einen Ausschnitt zu speichern, [erstellen Sie einen Clip unter Fahrten](/de/guides/record#step-make-replay)."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View funktioniert"
    text: "CommaView auf Ihrem Handy, gekoppelt mit Ihrem comma. Noch nicht? [CommaView einrichten](/de/guides/setup)."
howItWorks:
  - title: "Live View"
    text: "Zeichnet wie immer die Straße und die Fahransicht."
    edge: "während der Fahrt"
  - title: "Ihr Handy"
    text: "Kodiert, was Live View zeichnet, als MP4 mit 20 Bildern pro Sekunde."
  - title: "Aufnahmen"
    text: "Nach dem Speichern können Sie die Kopie abspielen."
steps:
  - id: choose
    title: "Einstellungen › Aufnahmen › Speicher"
    body: |
      Tippen Sie auf **Einstellungen**, dann auf **Aufnahmen**. Etwa 1,4 GB pro Stunde bei 720p oder 2,3 GB pro Stunde bei 1080p. Eine Live-Kopie lässt immer 500 MB frei.
  - id: quality
    title: "Qualität und Ton wählen"
    body: |
      **Qualität der Live-Kopie** ist **720p**, bis Sie **1080p** wählen. **Ton** ist aus, wenn Sie kein Mikrofon wählen: das des comma oder das dieses Handys. Es ist derselbe Ton wie unter Einstellungen › Livestream.

      [Browser View](/de/guides/browser-view#step-start) bleibt stumm. Der erste Stream oder die erste Live-Kopie übernimmt die Toneinstellung. Fehlt der Ton, stoppen Sie den stummen Stream und die Aufnahme, wählen Sie ein Mikrofon und starten Sie erneut. Browser View kann offen bleiben.

      Tippen Sie bei einem Stream mit Mikrofon auf den Stream-Timer, um [Stream-Steuerung](/de/guides/go-live#step-go) zu öffnen. Mit **Ton aus** schalten Sie Stream und Kopie stumm. Tippen Sie nach einem Anruf auf **Ton an**, um den Ton wieder einzuschalten.
    note: "Eine Live-Kopie zeigt, was Live View zeigt, auch das Bild-im-Bild der Fahrerkamera, solange **Fahrercam** an ist. Schalten Sie „Fahrercam“ in Live View aus, um die Fahrerkamera draußen zu lassen. [Wählen Sie die Kamera vor der Aufnahme. Danach sind die Bedienelemente gesperrt.](/de/guides/live-view#step-controls)"
  - id: record
    title: "In Live View auf „Aufnehmen“ tippen"
    body: |
      Öffnen Sie bei eingeschaltetem Auto, noch in P, **Live View** und tippen Sie auf **Aufnehmen**. Der Timer läuft. Tippen Sie erneut auf „Aufnehmen“, um zu stoppen.

      Unter Android läuft die Aufnahme weiter, wenn Sie die App wechseln oder das Handy sperren, mit einer Benachrichtigung **Live-Kopie wird aufgenommen**, die ihren Timer und **Stoppen** hat. Auf iPhone und iPad schalten Sie zuerst **Bei ausgeschaltetem Bildschirm weiterlaufen** unter Einstellungen › Aufnahmen ein: CommaView nutzt dann den Standort des Handys, solange Sie aufnehmen, und läuft so bei ausgeschaltetem Bildschirm oder mit einer anderen App im Vordergrund weiter. Wenn Sie Live View schließen, endet sie.
    warn: "Starten Sie die Aufnahme, bevor Sie losfahren, oder überlassen Sie sie einem Beifahrer. Tippen Sie während der Fahrt nicht in CommaView herum."
    screen: phone-live-view-save-moment
  - id: find
    title: "In „Aufnahmen“ finden"
    body: |
      Öffnen Sie **Aufnahmen** und suchen Sie das Datum der Fahrt. Warten Sie, bis die Kopie gespeichert ist, und prüfen Sie Dauer und Dateigröße.
    screen: phone-recordings
  - id: watch
    title: "Ansehen, teilen oder löschen"
    body: |
      Tippen Sie auf die Kopie, um sie anzusehen. Ihre Angaben ergänzen **Version** (**Live-Kopie**), **Qualität** und **Ton**. [Aktionen für Aufnahmen](/de/guides/export-share#step-actions)
check: "Die Kopie läuft in „Aufnahmen“, sobald sie gespeichert ist, und ihre **Version** meldet **Live-Kopie**."
fixes:
  - q: "Zu wenig Platz für eine Live-Kopie"
    a: "Geben Sie Platz auf Ihrem Handy frei oder ändern Sie den Speicherort unter **Einstellungen › Aufnahmen › Speicher**."
  - q: "„Live-Kopie gestoppt: Dieses Handy ist fast voll. Sie ist unter Aufnahmen gespeichert; sie lässt immer 500 MB frei.“"
    a: "Das Aufgenommene bleibt erhalten. Geben Sie vor der nächsten Fahrt Speicher frei."
  - q: "„Live-Kopie gestoppt: eine Minute kein Video vom comma. Das Aufgenommene ist unter Aufnahmen gespeichert.“"
    a: "Das Handy hat das comma eine Minute lang verloren, deshalb endete die Kopie. Prüfen Sie, ob Ihr Handy im WLAN oder Hotspot des comma bleibt. Siehe [CommaView findet Ihr comma nicht](/de/guides/comma-not-found)."
  - q: "„Diese Live-Kopie hat 3,5 GB erreicht, das Maximum einer Datei: Sie geht unter Aufnahmen in einer neuen weiter.“"
    a: "Nichts geht verloren: Die Fahrt geht in einer zweiten Live-Kopie weiter, mit einer eigenen Zeile in „Aufnahmen“."
  - q: "Die Zeile meldet „Braucht 1,2 GB frei zum Speichern“"
    a: "Geben Sie den angezeigten Platz frei. CommaView behält die Teile und fügt sie automatisch zusammen, sobald genug Platz vorhanden ist."
  - q: "Ihre Angabe **Gespeichert** meldet „Nach Schließen der App wiederhergestellt: Die letzte Minute fehlt vielleicht“"
    a: "Die App wurde während der Aufnahme geschlossen, deshalb wurde die Kopie aus dem Geschriebenen zusammengesetzt: alles bis auf höchstens die letzte Minute."
  - q: "„CommaView kann nur streamen und aufnehmen, solange es im Vordergrund ist: Android hat es nicht im Hintergrund laufen lassen.“"
    a: "Das ist eine Meldung von Android: Android hat verhindert, dass CommaView im Hintergrund läuft. Lassen Sie Live View während der Aufnahme auf dem Bildschirm."
related: [record, export-share, go-live]
---

## Während Sie live sind

Eine Live-Kopie und [Live gehen](/de/guides/go-live#eine-kopie-jedes-streams-behalten) teilen sich einen Encoder. Eine Kopie, die während eines Streams startet, hat die Qualität des Streams. **Jeden Livestream speichern** unter Einstellungen › Aufnahmen behält von jedem „Live gehen“ eine MP4, so wie sie gesendet wurde, ohne „Aufnehmen“. Wenn Sie den Stream stummschalten, verstummt auch die Kopie. Sie kann nach dem Stream bis zum Aufnahmeende stumm bleiben. Die Mikrofonauswahl bleibt gespeichert.

## Datenschutz

CommaView lädt die Kopie weder hoch noch teilt es sie mit anderen gekoppelten Handys. **An CommaView senden** sendet die eigenen Daten des comma zu einer Fahrt, nie eine Live-Kopie. Ton ist nur in einer Kopie, wenn Sie ein Mikrofon gewählt haben, und die Fahrerkamera nur, solange „Fahrercam“ an ist.

## Sicherheit

Wählen Sie Ihre Einstellungen und starten Sie die Aufnahme im Stand. Bedienen Sie CommaView nicht während der Fahrt: Behalten Sie die Augen auf der Straße und die Hände am Lenkrad, wie openpilot es verlangt.
