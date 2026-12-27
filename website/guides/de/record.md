---
title: "Einen Clip aus einer Fahrt erstellen"
description: "Wählen Sie nach dem Parken einen Abschnitt aus dem Video auf dem comma und schneiden Sie ihn auf dem Handy zu."
topic: recordings
order: 1
kind: walkthrough
lede: "Wählen Sie nach dem Parken einen Abschnitt aus dem Video auf dem comma und schneiden Sie ihn auf dem Handy zu. Das geht auch ohne [Live-Kopie](/de/guides/live-copy)."
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "Fahrten"
    body: "Parken Sie zuerst. Lassen Sie das comma eingeschaltet und das gekoppelte Handy im selben Netz. Öffnen Sie **Fahrten**."
    screen: drives-list
  - id: start
    title: "Fahrt suchen"
    body: "Wählen Sie die Fahrt nach Datum und Uhrzeit. Ziehen Sie über die Zeitleiste, um die Vorschau zu prüfen."
    screen: drive-editor
  - id: recording
    title: "Gespeicherten Moment verwenden"
    body: "Ein Beifahrer kann das Video in [Live View](/de/guides/live-view#step-controls) doppelt antippen, um einen Moment zu markieren. Tippen Sie nach dem Parken in der Fahrt auf einen mit **Gespeichert** markierten Moment, um daraus einen Clip zu erstellen."
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "Anfang und Ende festlegen"
    body: "Kein Moment? Gehen Sie zur Szene und tippen Sie auf **Neuer Clip bei …**. Ziehen Sie die Griffe an beiden Enden der Auswahl. Für das HUD sind höchstens 10 Minuten möglich."
    screen: clip-trim
  - id: export
    title: "Exportieren"
    body: "Fehlt das Protokoll, wählen Sie das reine Straßenvideo, solange es verfügbar ist. Tippen Sie auf **1 Clip exportieren**. **Bild** → Mit HUD / Nur Straßenvideo\n\n**Dateien** → Eine Datei pro Clip / Alle in einer Datei\n\nMit HUD zusammengefügte Clips dürfen aus höchstens 12 Minuten der Fahrt stammen. Exportieren Sie eine Datei pro Clip oder wählen Sie nur das Straßenvideo.\n\nTippen Sie zum Starten auf **Exportieren**."
    warn: "Ein HUD-Clip kann den Innenraum zeigen. **Fahrerkamera** übernimmt die Einstellung aus Live View. Schalten Sie sie vor dem Export aus, um den Innenraum auszublenden."
    screen: clip-export
  - id: watch
    title: "Clips"
    body: "Öffnen Sie danach **Fahrten › Clips** und tippen Sie auf das Video. [Clip teilen](/de/guides/export-share#step-actions)"
    screen: drives-clips
check: "Die Wiedergabe zeigt den gewählten Abschnitt."
fixes:
  - q: "Noch keine Fahrten"
    a: "Blendet ein Filter die Fahrt aus, tippen Sie auf **Alle Fahrten zeigen**. Prüfen Sie die Verbindung und aktualisieren Sie CommaView auf dem comma, wenn Sie dazu aufgefordert werden."
related: [export-share, live-copy, live-view]
---
