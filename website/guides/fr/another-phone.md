---
title: "Ajouter un autre téléphone ou une tablette"
description: "Donnez à un autre téléphone, une tablette ou un écran de voiture sa propre clé pour votre comma avec une invitation de 10 minutes, et voyez ou retirez les téléphones qui en ont une."
topic: start
order: 4
kind: walkthrough
lede: "Chaque téléphone qui regarde votre comma a sa propre clé. Pour ajouter un autre téléphone, une tablette ou un écran de voiture, affichez une invitation sur un téléphone qui a déjà votre comma, puis tapez-la ou scannez-la sur le nouveau. Pas de SSH, pas de nouvelle configuration."
parked: true
updated: 2026-12-26
needs:
  - title: "Un téléphone avec une clé"
    text: "Un téléphone déjà associé à votre comma. [Installer CommaView](/fr/guides/setup#step-choose-comma)"
  - title: "CommaView sur le nouvel appareil"
    text: "Application installée et session ouverte. [Obtenir l'application](/fr/guides/setup#step-get-the-app)."
  - title: "Le même réseau"
    text: "Les deux sur le même Wi‑Fi que le comma, ou sur son point d'accès."
howItWorks:
  - title: "Votre téléphone"
    text: "Demande une invitation au comma : un code ou un code QR, valable 10 minutes."
  - title: "Le nouveau téléphone"
    text: "Rejoint avec l'invitation et reçoit sa propre clé."
    edge: "réseau local"
  - title: "Votre comma"
    text: "Prévient chaque téléphone qui a une clé qu'un nouveau en a une."
steps:
  - id: device-settings
    title: "Sur votre téléphone, ouvrir Associer un autre téléphone"
    body: |
      Sur le téléphone qui a déjà votre comma, ouvrez les **Paramètres de l'appareil** du comma depuis l'accueil, puis **Associer un autre téléphone**.
    screen: device-settings
    pins:
      - target: pairing-row
        text: "**Associer un autre téléphone** : un code temporaire pour connecter un autre téléphone ou une tablette."
  - id: show-invitation
    title: "Afficher une invitation"
    body: |
      Sous **Téléphones avec une clé**, **Ajouter un autre téléphone** affiche une invitation pour un téléphone qui n'a pas encore ce comma. Touchez **Afficher l'invitation**.
    screen: device-pairing
    clip: invitation
    pins:
      - target: show-invitation
        text: "**Afficher l'invitation**."
      - text: "Les téléphones qui ont une clé pour ce comma, celui-ci en premier."
  - id: invitation
    title: "Garder l'invitation à l'écran"
    body: |
      **Ajouter un autre téléphone** affiche un code en trois groupes, un code QR et l'adresse IP du comma. Il est valable 10 minutes et ne sert qu'une fois. Quand il expire, affichez-en un nouveau. Saisissez les 12 caractères en trois groupes de quatre. Les traits d’union sont facultatifs.
    screen: invitation-dialog
    pins:
      - target: code
        text: "Le code à taper sur le nouveau téléphone."
      - target: qr
        text: "Ou le code QR à scanner."
      - text: "**Expire dans …** : 10 minutes à partir de son affichage."
  - id: add-comma
    title: "Sur le nouveau téléphone, ajouter le comma"
    body: |
      Sur le nouveau téléphone, touchez **Associer un comma qui exécute CommaView** sur **Connectez votre comma**. S'il a déjà un comma, touchez plutôt **Ajouter un comma** sur l'accueil.

      Votre comma apparaît sous **Sur ce réseau**. Touchez-le, ou touchez **Scanner le code QR** et scannez l'invitation. S'il n'est pas listé, touchez **Saisir l'adresse et le code**. [Trouver l’adresse IP du comma](/fr/guides/comma-not-found#step-address)
    screen: add-comma
    pins:
      - target: found-comma
        text: "Votre comma, trouvé sur ce réseau."
      - target: scan-qr
        text: "**Scanner le code QR** pour scanner l'invitation."
      - target: enter-address
        text: "**Saisir l'adresse et le code** quand il n'est pas listé."
  - id: pair
    title: "Taper l'invitation et associer"
    body: |
      Vérifiez l'**IP du comma**, tapez l'invitation dans **Code d’invitation** (ou touchez le bouton QR pour la scanner), puis touchez **Associer le comma**. Le nouveau téléphone reçoit sa propre clé et affiche votre comma sur l'accueil.
    screen: pair-comma-dialog
  - id: new-key
    title: "Confirmer sur vos autres téléphones"
    body: |
      Chaque téléphone qui a une clé est prévenu : **Un nouveau téléphone a une clé**, avec son nom et l'heure. Touchez **C'est le mien**. S'il n'est pas à vous, touchez **Supprimer** ; **Voir les téléphones** ouvre **Associer un autre téléphone**, où chaque téléphone avec une clé est listé.
    screen: new-phone-key-alert
    pins:
      - target: mine
        text: "**C'est le mien**, pour votre propre téléphone ou tablette."
      - target: review
        text: "**Voir les téléphones** liste chaque téléphone qui a une clé."
check: "Le nouveau téléphone affiche votre comma sur l'accueil et ouvre Live View. Sur votre premier téléphone, **Associer un autre téléphone** le liste sous **Téléphones avec une clé**."
fixes:
  - q: "« Impossible de rejoindre avec cette invitation »"
    a: "Vérifiez l’adresse IP et les 12 caractères. Si l’invitation a déjà servi ou a expiré, touchez [Afficher l'invitation](/fr/guides/another-phone#step-show-invitation) sur le téléphone associé."
  - q: "« Le runtime de ce comma est antérieur aux clés de téléphone »"
    a: "Mettez d'abord à jour le runtime du comma : [Mettre à jour le runtime de votre comma](/fr/guides/update-runtime#step-app-first). Affichez ensuite l'invitation."
  - q: "« Impossible de joindre ce comma »"
    a: "Les deux téléphones doivent être sur le même Wi‑Fi que le comma, ou sur son point d'accès. [Se connecter en voiture](/fr/guides/connect-in-the-car)."
  - q: "Aucun téléphone associé à portée de main ?"
    a: "[Installer CommaView](/fr/guides/setup#step-choose-comma)"
related: [car-screens, update-runtime, connect-in-the-car, setup]
blogPost: commaview-0-0-166-languages-browser-view
---

## Retirer un téléphone

Sur un téléphone qui a une clé, ouvrez les **Paramètres de l'appareil** du comma, puis **Associer un autre téléphone**. Sélectionnez le téléphone dans la liste, puis touchez **Supprimer**. Il ne peut plus joindre ce comma tant qu'il n'est pas ajouté à nouveau, avec une invitation ou en reconfigurant le comma.

## Téléphones avec une ancienne version de CommaView

[Mettez d’abord CommaView à jour sur tous les appareils, y compris les écrans de voiture.](/fr/guides/update-runtime#step-app-first)

Les téléphones déjà associés peuvent utiliser le jeton partagé pendant 90 jours à partir du moment où le premier reçoit une clé. Pendant ce délai, mettez chaque téléphone à jour et reconnectez-le pour qu’il reçoive sa propre clé.

**Arrêter maintenant** bloque immédiatement les téléphones sans clé. Vérifiez d’abord la liste.
