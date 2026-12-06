---
title: "Ihren CommaView-Download prüfen"
description: "Prüfen Sie, ob die heruntergeladene CommaView-App genau die von uns veröffentlichte ist: Vergleichen Sie ihre SHA-256-Prüfsumme mit der auf my.commaview.com, am Computer oder Handy."
topic: account
order: 4
kind: reference
lede: "my.commaview.com zeigt neben jedem Download eine SHA-256-Prüfsumme: einen Fingerabdruck der Datei. Hat die heruntergeladene Datei denselben Fingerabdruck, ist sie genau die Datei, die wir veröffentlicht haben, und unterwegs hat sich nichts verändert. Das ist freiwillig und dauert eine Minute."
updated: 2026-11-28
needs:
  - title: "Die Prüfsumme von my.commaview.com"
    text: "Sie steht auf my.commaview.com unter dem Download-Button, nach **SHA-256**: 64 Buchstaben und Ziffern."
  - title: "Die heruntergeladene Datei"
    text: "Meist unter **Downloads**, mit einem Namen wie `CommaView-1.2.3.apk` (ein Dev-Build: `CommaView-Car-Test-…apk`)."
check: "Der Befehl gibt **OK** (Mac, Linux) oder **True** (Windows) aus, oder die beiden Prüfsummen sind gleich, Zeichen für Zeichen. Dann installieren Sie die App: [CommaView einrichten](/guides/setup)."
fixes:
  - q: "Sie stimmen nicht überein"
    a: "Installieren Sie diese Datei nicht. Löschen Sie sie, laden Sie sie erneut von [my.commaview.com](https://my.commaview.com) herunter und prüfen Sie noch einmal. Prüfen Sie, ob die Version im Dateinamen die auf der Seite angezeigte ist. Stimmt sie dann immer noch nicht, schreiben Sie uns über **Feedback** auf my.commaview.com."
  - q: "„No such file“ oder „cannot find path“"
    a: "Die Datei liegt nicht dort, wo der Befehl sucht, oder heißt anders (ein zweiter Download kann `CommaView-1.2.3 (1).apk` heißen). Verwenden Sie den genauen Namen der Datei, oder ziehen Sie die Datei in das Terminalfenster, um ihren Pfad einzufügen."
  - q: "Muss ich das tun?"
    a: "Nein. Android installiert über ein früheres CommaView nur Apps, die mit unserem Schlüssel signiert sind, und die App prüft die Prüfsumme jedes Updates, das sie selbst herunterlädt, bevor sie die Installation anbietet. Den ersten Download von Hand zu prüfen ist für alle, die sichergehen möchten."
related: [releases, setup]
---

## Auf einem Mac

Öffnen Sie **Terminal** (unter Programme › Dienstprogramme). Geben Sie Folgendes ein, mit dem Namen Ihrer Datei und der Prüfsumme von my.commaview.com, und drücken Sie dann die Return-Taste:

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

Der Befehl gibt die Prüfsumme und den Namen der Datei aus. Vergleichen Sie sie mit der auf my.commaview.com. Oder lassen Sie den Mac vergleichen: Setzen Sie die Prüfsumme von my.commaview.com anstelle von `<Prüfsumme>` ein, dann gibt er `CommaView-1.2.3.apk: OK` aus, wenn sie übereinstimmen.

```sh
echo "<Prüfsumme>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## Unter Linux

In einem Terminal:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

Oder, damit er für Sie vergleicht (er gibt `OK` aus):

```sh
echo "<Prüfsumme>  CommaView-1.2.3.apk" | sha256sum -c
```

## Unter Windows

Öffnen Sie **PowerShell** (suchen Sie über Start danach). Dann:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

Die Prüfsumme erscheint in Großbuchstaben: Das ist in Ordnung, Groß- und Kleinschreibung spielt keine Rolle. Oder, damit er für Sie vergleicht (er gibt `True` aus):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<Prüfsumme>"
```

## Auf einem Android-Handy

Android hat kein eigenes Prüfsummen-Werkzeug. Eine Prüfsummen-App aus Google Play (suchen Sie nach „hash checker“ oder „checksum“) erledigt das: Öffnen Sie die APK darin, wählen Sie **SHA-256** und fügen Sie die Prüfsumme von my.commaview.com zum Vergleich ein.

Auf dem Handy können Sie das auch auslassen: Die App prüft jedes Update selbst, und [So funktionieren CommaView-Releases](/guides/releases#signed-and-matched) erklärt, wie Releases signiert werden.
