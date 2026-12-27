---
title: "Se connecter en voiture sans Wi‑Fi domestique"
description: "Mettez votre téléphone et votre comma sur un même réseau en voiture : point d'accès du téléphone, du comma ou d'un écran de voiture, et que faire quand CommaView ne joint pas le comma."
topic: start
order: 3
kind: walkthrough
lede: "Live View va directement du comma à votre téléphone par un réseau local, pas par Internet. Peu importe à qui appartient le réseau : votre téléphone et le comma doivent seulement être sur le même. En voiture, c'est généralement un point d'accès."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView installé"
    text: "Votre comma associé à ce téléphone. Pas encore ? [Installer CommaView](/fr/guides/setup)."
  - title: "La voiture allumée"
    text: "Le comma se met en veille quand la voiture est éteinte. Allumez la voiture, en position P."
howItWorks:
  - title: "Votre comma"
    text: "Sert Live View et les enregistrements sur le réseau où il se trouve."
    edge: "un point d'accès"
  - title: "Votre téléphone"
    text: "L’association reste valable quand vous changez de réseau."
steps:
  - id: network
    title: "Mettre le téléphone et le comma sur un même réseau"
    body: |
      Choisissez ce qui convient à votre voiture : celui qui démarre tout seul avec la voiture est généralement le plus simple. Vous connectez le comma à un réseau sur son propre écran, dans **Paramètres › Réseau**.
    tabs:
      - label: "Point d'accès de votre téléphone"
        body: "Activez le point d'accès de votre téléphone et connectez-y le comma. CommaView sur ce même téléphone joint le comma par ce réseau, et le comma y trouve aussi Internet."
      - label: "Point d'accès du comma"
        body: "Activez le point d'accès du comma (openpilot parle de partage de connexion : sur un comma four, **Paramètres › Réseau › Activer le partage de connexion** ; sur un comma 3X, **Paramètres › Réseau › Avancé › Activer le partage de connexion**) et rejoignez-le depuis les paramètres Wi‑Fi de votre téléphone. Le point d'accès du comma ne donne pas Internet."
      - label: "Point d'accès d'un écran de voiture"
        body: "Si un boîtier IA ou un système multimédia peut partager un point d'accès (beaucoup le peuvent avec une carte SIM), activez-le et connectez-y le comma, et votre téléphone si vous en utilisez un. [Écrans de voiture](/fr/guides/car-screens) en dit plus."
  - id: home
    title: "Ouvrir CommaView"
    body: |
      L'accueil affiche votre comma **Connecté** dès qu'il répond sur le nouveau réseau : CommaView le trouve tout seul, même à une nouvelle adresse.

      Toujours hors ligne ? [Vérifiez la connexion](/fr/guides/comma-not-found#step-home). Si un autre VPN bloque l’accès local, suspendez-le et réessayez.
  - id: live-view
    title: "Ouvrir Live View"
    body: |
      Touchez **Ouvrir Live View** sur l'accueil.

      [Commandes de Live View](/fr/guides/live-view#step-open) · [Pas d’image ?](/fr/guides/comma-not-found#step-live-view) · [Autres messages](/fr/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Ouvrir Live View**, le bouton principal de l'accueil."
  - id: address
    title: "S'il reste introuvable, saisir son adresse"
    body: |
      Si le réseau bloque la détection automatique, [saisissez l’adresse IP du comma](/fr/guides/comma-not-found#step-address). Si le point d’accès isole les appareils les uns des autres, changez de point d’accès.
check: "L'accueil affiche votre comma **Connecté**, et Live View montre la route avec la trajectoire dessinée par-dessus."
fixes:
  - q: "CommaView dit avoir besoin d'Internet pour se renouveler"
    a: "Pendant la bêta, CommaView renouvelle de temps en temps son pass d'accès, et le point d'accès du comma ne compte pas comme Internet. Donnez un instant au téléphone des données mobiles ou un Wi‑Fi avec Internet."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
