---
title: "Wenn die Einrichtung anhält"
description: "Was die Meldungen der CommaView-Einrichtung bedeuten, in der Reihenfolge der Einrichtung: SSH, die Installation, dann die Kopplung. Finden Sie Ihre Meldung und was zu tun ist."
topic: troubleshooting
order: 1
kind: fixes
lede: "Suchen Sie die angezeigte Meldung. Eine geführte Neuinstallation nutzt SSH. Läuft CommaView schon auf dem comma, können Sie Ihr Handy mit einer Einladung ohne SSH koppeln."
parked: true
updated: 2026-12-26
needs:
  - title: "In P"
    text: "Das Auto in P mit deaktiviertem openpilot, und eingeschaltet: Ohne Dauerstrom-Kabel schaltet sich mit dem Auto auch das comma aus."
  - title: "Ein Netzwerk"
    text: "Ihr Handy im selben WLAN wie das comma oder in seinem Hotspot. Dass ein Laptop das comma erreicht, beweist nicht, dass Ihr Handy es kann."
steps:
  - id: read
    title: "Lesen, was die Einrichtung meldet, und die Details kopieren"
    body: |
      Scheitert die Installation, sagt die Einrichtung, was schiefging, ob Ihr comma auf den alten Stand zurückgesetzt wurde und was zu tun ist. Suchen Sie diesen Satz unten unter [Wenn es nicht funktioniert](#fixes).

      **Details kopieren** kopiert den Bericht, den der Support liest: die Version der App, das Release, die letzte Phase des Installationsprogramms und seine ganze Ausgabe. Fügen Sie ihn in eine E-Mail an support@commaview.com ein, wenn die Meldung das sagt. Der Installationsbericht ist vom Supportpaket getrennt.
    tabs:
      - label: "Die Installation ist gescheitert"
        body: "Die Einrichtung sagt, was gescheitert ist, und bietet **Details kopieren** an."
      - label: "SSH ist gescheitert"
        body: "Bevor etwas installiert wird, sagt die Einrichtung, warum sie nicht auf das comma kam, etwa **SSH-Anmeldung fehlgeschlagen**, und was zu prüfen ist."
  - id: address
    title: "Die Adresse des comma prüfen"
    body: |
      Das comma hat in jedem Netz eine andere Adresse: in Ihrem WLAN zu Hause, in einem Hotspot, in einem VPN. Nutzen Sie die Adresse für das Netz, in dem Ihr Handy gerade ist. [Ihr comma auswählen](/de/guides/setup#step-choose-comma)
  - id: pair-code
    title: "Mit einem neuen Code koppeln"
    body: |
      Auf einem gekoppelten Telefon erhalten Sie über [Einladung zeigen](/de/guides/another-phone#step-show-invitation) eine neue Einladung.

      **Nach manueller Installation** — Geben Sie alle 12 Zeichen der Einladung innerhalb von 10 Minuten und vor dem Neustart des comma ein. Bindestriche sind optional. Für eine neue Einladung führen Sie `/data/commaview/commaviewd phones screen-invite` per SSH auf dem comma aus.
    screen: setup-manual-add
  - id: runs
    title: "Schon installiert? Dann koppeln"
    body: |
      **Startseite** → [comma hinzufügen](/de/guides/another-phone#step-add-comma) → **Adresse und Code eingeben**

      [Vorhandene Installation koppeln](/de/guides/setup#step-choose-comma) — Verwenden Sie die 12-stellige Einladung aus der Einrichtung oder von einem gekoppelten Telefon. Keine Einladung? **Mit SSH neu installieren oder reparieren**
  - id: no-video
    title: "Installiert und gekoppelt, aber kein Video"
    body: |
      [In Live View: warten oder erneut versuchen](/de/guides/comma-not-found#step-live-view)
fixes:
  - q: "„SSH-Anmeldung fehlgeschlagen.“"
    a: "Prüfen Sie, ob der CommaView-Schlüssel bei [GitHub](/de/guides/setup#step-ssh-key) hinzugefügt ist (beliebiger Titel) und SSH auf dem comma aktiviert ist. Haben Sie Ihren GitHub-Benutzernamen auf dem comma eingetragen, bevor Sie den Schlüssel hinzugefügt haben, entfernen Sie ihn und tragen Sie ihn neu ein, damit das comma Ihre Schlüssel erneut abruft. **Erneut versuchen** · [**Vorhandene Installation koppeln**](#step-runs)"
  - q: "„Verbindung zu 192.168.1.50:22 abgelehnt. Prüfen Sie, ob SSH auf Ihrem comma aktiviert ist.“"
    a: "Gehen Sie auf dem comma zu **Einstellungen → Developer** und schalten Sie [SSH](/de/guides/setup#step-comma-ssh) ein."
  - q: "„Zeitüberschreitung bei der Verbindung zu …“ oder „Keine Route zu …“"
    a: "Ihr Handy erreicht diese Adresse nicht. Prüfen Sie, ob Ihr Handy im selben WLAN wie das comma ist oder in seinem Hotspot, ob das comma wach ist (das Auto an) und ob die IP-Adresse die des comma in diesem Netz ist."
  - q: "„Kein comma unter … gefunden. Prüfen Sie die IP-Adresse.“"
    a: "Unter dieser Adresse hat nichts geantwortet. Prüfen Sie die IP-Adresse auf dem comma unter **Einstellungen → Netzwerk**."
  - q: "„Die SSH-Identität dieses comma hat sich seit der letzten Einrichtung geändert.“"
    a: "Haben Sie das comma zurückgesetzt oder neu geflasht, richten Sie es erneut ein."
  - q: "„CommaView konnte seinen SSH-Schlüssel auf diesem Handy nicht erstellen. Versuchen Sie es erneut oder nutzen Sie Ihren eigenen SSH-Schlüssel.“"
    a: "Tippen Sie auf **Erneut versuchen**, oder auf **Eigenen SSH-Schlüssel nutzen**, um ein Schlüsselpaar zu importieren, das Sie schon bei GitHub haben."
  - q: "„Installation wartet.“"
    a: "Das Auto fuhr, deshalb hat das comma die Installation eingereiht, statt die Fahrt zu unterbrechen. Legen Sie P ein, deaktivieren Sie openpilot, lassen Sie das Auto ein oder zwei Minuten eingeschaltet und tippen Sie dann auf **Einrichtung abschließen**. [Sichere Installation starten](/de/guides/setup#step-safe-install)"
  - q: "„Das Auto fährt, daher lief die Installation nicht.“"
    a: "Legen Sie P ein, deaktivieren Sie openpilot und versuchen Sie es erneut."
  - q: "„Auf Ihrem comma läuft schon eine andere Installation, Aktualisierung oder Reparatur von CommaView.“"
    a: "Warten Sie ein paar Minuten, bis sie fertig ist, und versuchen Sie es dann erneut."
  - q: "„Ihr comma konnte CommaView nicht herunterladen.“"
    a: "Prüfen Sie, ob Ihr Handy auch im WLAN des comma Internetzugang hat, oder verbinden Sie das comma mit dem Internet. Versuchen Sie es erneut."
  - q: "„Der Download von CommaView kam unvollständig oder beschädigt auf Ihrem comma an.“"
    a: "Versuchen Sie es erneut. Passiert es wieder, kopieren Sie die Details und senden Sie sie an support@commaview.com."
  - q: "„Ihrem comma ging während der Installation der Speicher aus.“"
    a: "Versuchen Sie es später erneut. Passiert es wieder, kopieren Sie die Details und senden Sie sie an support@commaview.com."
  - q: "„CommaView unterstützt die Fahrsoftware auf Ihrem comma noch nicht.“"
    a: "Auf Ihrem comma läuft Software, auf der CommaView nicht installieren kann. [Prüfen Sie, mit welchen Forks es funktioniert](/de/guides/forks). Um Ihren anzufragen, kopieren Sie die Details und senden Sie sie an support@commaview.com."
  - q: "„CommaView kann seine Ansicht nicht sicher zu … hinzufügen“"
    a: "Ihr Fork ist einer, den CommaView nicht listet, und seine Prüfung hat ergeben, dass sein Bildschirm dort abweicht, wo CommaView sich anschließt. Auf Ihrem comma wurde nichts geändert. Um Ihren Fork anzufragen, kopieren Sie die Details und senden Sie sie an support@commaview.com."
  - q: "„comma 3 wird nicht unterstützt“"
    a: "CommaView funktioniert mit dem comma 3X und dem comma four. Das openpilot-Release des comma 3 ist upstream eingefroren und zeichnet seinen Bildschirm anders, deshalb kann CommaView seine Einblendungen nicht zeigen."
  - q: "„CommaView startete nach der Installation nicht auf Ihrem comma.“"
    a: "Starten Sie Ihr comma neu und versuchen Sie es erneut. Passiert es wieder, kopieren Sie die Details und senden Sie sie an support@commaview.com."
  - q: "„Prüfung fehlgeschlagen. Die CommaView-API unter 192.168.1.50:5002 war nicht erreichbar.“"
    a: "Die Installation ist fertig, aber Ihr Handy erreicht die Runtime nicht. Prüfen Sie, ob Ihr Handy noch im Netz des comma ist, und versuchen Sie es erneut."
  - q: "Kopplungscode konnte nicht eingelöst werden."
    a: "Der Code ist abgelaufen, wurde schon genutzt oder falsch eingegeben. Holen Sie einen neuen ([Mit einem neuen Code koppeln](#step-pair-code))."
  - q: "„Kopplung fehlgeschlagen: Die CommaView-Runtime-API war nicht erreichbar“"
    a: "Ihr Handy erreicht das comma unter dieser Adresse nicht. Prüfen Sie den Hotspot oder das Netz und versuchen Sie es erneut."
  - q: "„CommaView startet nach einem Neustart nicht von selbst“"
    a: "CommaView ist installiert, aber nichts startet es, wenn Ihr comma hochfährt: In `/data/continue.sh` Ihres comma fehlt die Zeile `exec ./launch_openpilot.sh`. Sobald sie da ist, installieren Sie CommaView erneut."
related: [setup, comma-not-found, support-bundle]
---

## Geführte Neuinstallation

1. **SSH** · 22
2. **Die Installation**: Das comma lädt die Runtime herunter und installiert sie. Schlägt der Download fehl, lädt Ihr Handy die Runtime herunter und sendet sie zur Installation an das comma. Lesen Sie ihr Ergebnis, bevor Sie etwas Späteres prüfen.
3. **Die Runtime**, Port 5002 auf dem comma: Die Einrichtung prüft, ob sie antwortet, und koppelt dann mit ihr.
4. **Kopplung**
5. **Live View** · 8200–8202

## Sicherheit

Führen Sie Einrichtung, Installationen und Fehlersuche durch, während das Auto in P ist und openpilot deaktiviert. Richten Sie während der Fahrt nie etwas ein und tippen Sie nicht in der App herum.
