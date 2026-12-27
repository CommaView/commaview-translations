---
title: "Passer en direct sur YouTube, X, Twitch, Kick, Facebook ou un autre serveur"
description: "Diffusez ce que montre Live View, la route et son écran de conduite, sur YouTube, X, Twitch, Kick, Facebook ou tout serveur RTMP, en 720p ou 1080p."
topic: screens
order: 5
kind: walkthrough
lede: "**Passer en direct** diffuse ce que montre Live View, la route et son écran de conduite, de votre téléphone vers YouTube, X, Twitch, Kick, Facebook ou tout serveur RTMP, en 720p ou 1080p. Configurez-le une fois dans Paramètres, puis lancez-le depuis Live View."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View fonctionne"
    text: "CommaView sur votre téléphone Android, iPhone ou iPad, associé à votre comma. Pas encore ? [Installer CommaView](/fr/guides/setup)."
  - title: "Une destination"
    text: "Connectez-vous avec YouTube ou obtenez une clé de flux auprès de YouTube, X, Twitch, Kick, Facebook ou d’un autre serveur RTMP."
  - title: "Internet sur le téléphone"
    text: "Quand le Wi‑Fi du comma n'a pas Internet, la diffusion utilise les données mobiles de votre téléphone : environ 1,4 GB par heure en 720p."
howItWorks:
  - title: "Votre comma"
    text: "Envoie Live View à votre téléphone, comme d'habitude."
  - title: "Votre téléphone"
    text: "Diffuse ce que dessine Live View : 20 images par seconde, 720p ou 1080p."
    edge: "Internet"
  - title: "YouTube, X, Twitch, Kick, Facebook ou votre serveur"
    text: "Le montre à qui vous laissez regarder."
steps:
  - id: settings
    title: "Ouvrir Paramètres › Diffusion en direct"
    body: |
      Ouvrez **Paramètres** et touchez **Diffusion en direct**. Tant que vous ne l'avez pas configurée, sa ligne indique **Configurer**.
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**Diffusion en direct**."
  - id: destination
    title: "Choisir où diffuser"
    tabs:
      - label: "Se connecter avec YouTube"
        body: |
          Touchez **Se connecter avec YouTube**. La connexion Google s'ouvre dans votre navigateur, où vous choisissez le compte et la chaîne. Une fois connecté, le direct crée chaque diffusion sur votre chaîne et YouTube la démarre tout seul : pas de clé de flux, rien à appuyer dans YouTube Studio. La carte **Destination** affiche alors votre chaîne, **Connecté**.
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "Se connecter avec YouTube"
        note: "Les pages de connexion de Google ne sont pas illustrées."
      - label: "Une clé de flux ou un serveur"
        body: |
          Touchez **Utiliser une clé de flux** (ou **Configurer la destination**), choisissez la **Plateforme**, **YouTube**, **X**, **Twitch**, **Kick**, **Facebook** ou **Autre serveur**, et collez la clé de flux. Pour YouTube : dans YouTube Studio, Créer › Passer au direct › Diffusion, copiez la clé de flux, et activez-y le démarrage automatique pour que chaque diffusion démarre à l'arrivée de la vidéo. Pour un autre serveur, collez aussi son adresse `rtmp://` ou `rtmps://`. Touchez **Enregistrer la destination**.

          - **X** — Copiez l’URL RTMPS et la clé de flux de la même source dans Media Studio Producer. Démarrez chaque diffusion dans Media Studio Producer une fois En direct en cours.
          - **Twitch** — Sur Twitch, Tableau de bord des créateurs › Paramètres › Stream, puis copiez votre clé de stream principale. Twitch passe en direct à l'arrivée du flux.
          - **Kick** — Dans le Creator Dashboard, copiez la Stream URL et la clé affichée à côté. Kick passe en direct à l'arrivée du flux.
          - **Facebook** — Dans Live Producer de Facebook, choisissez le logiciel de streaming, activez une clé de stream permanente et copiez-la. Sans cela, la clé change après chaque diffusion. Passez en direct dans Live Producer de Facebook une fois le flux arrivé.
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**Plateforme**."
          - target: stream-key
            text: "La clé de flux. Elle reste uniquement sur ce téléphone, et n'est envoyée qu'au serveur auquel elle est destinée."
          - target: save
            text: "**Enregistrer la destination**."
        note: "`rtmp://` envoie votre clé de flux sans chiffrement. Utilisez `rtmps://` si votre serveur le propose."
  - id: choices
    title: "Vérifier qui peut regarder, la qualité et le son"
    body: |
      - **Qui peut regarder** (connecté à YouTube) : **Publique**, **Non répertoriée** ou **Privée**. Par défaut **Non répertoriée**. Avec une clé de flux YouTube, choisissez-le dans YouTube Studio. Toute personne qui regarde voit où vous roulez. Sur X, Twitch ou Kick, tout le monde peut regarder. Choisissez qui peut regarder dans Live Producer avant d'y passer en direct.
      - **Titre et description** (connecté à YouTube) : le nom de chaque diffusion, avec des puces pour la date, la voiture et plus.
      - **Qualité** : 720p ou 1080p, avec à peu près les données mobiles consommées par heure pour chacune.
      - **Son** : désactivé sauf si vous choisissez le micro de votre comma ou celui de ce téléphone. Tout le monde dans la voiture est entendu, passagers compris. Il ne va que dans votre diffusion et vos copies en direct, jamais à CommaView.
      - **Couper le micro pendant les appels** Activé par défaut. Seuls les appels sur cet appareil sont détectés et certains peuvent passer inaperçus. La musique seule ne coupe pas le micro.

      **Avant de passer en direct** résume tout : la consommation de données, la caméra conducteur et quand la diffusion s'arrête.
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**Son**."
  - id: go
    title: "Toucher En direct dans Live View"
    body: |
      Ouvrez [Live View](/fr/guides/live-view#step-open) et touchez **En direct**. Il indique d'abord le démarrage, puis depuis combien de temps vous êtes en direct. Lancez-le avant de partir, puis n'y touchez plus.

      Vérifiez l’icône du micro près du compteur. Touchez le compteur pour ouvrir les commandes. Avant une conversation privée ou un appel sur un autre appareil, touchez **Couper le son**. La copie en direct en cours sera aussi muette. Si le micro a été coupé automatiquement, attendez la fin de l’appel puis touchez **Activer le son** pour rétablir le son. Sur petit écran, cherchez les commandes dans [Plus](/fr/guides/live-view#step-controls).
    warn: "La diffusion montre la caméra conducteur dès que **Caméra cond.** est activé, et **Caméra cond.** affiche alors **Direct**. Désactivez **Caméra cond.** pour garder la caméra conducteur hors de la diffusion."
    screen: phone-live-view-go-live
  - id: share
    title: "Partager le lien pour regarder"
    body: |
      Dans **Détails**, la ligne de la diffusion indique **Diffusion** et depuis combien de temps, avec le débit envoyé, les données utilisées et le réseau. Connecté à YouTube, **Partager le lien** en dessous partage le lien `youtu.be` de votre diffusion.
  - id: stop
    title: "Arrêter la diffusion une fois garé"
    body: |
      Touchez le compteur, choisissez **Arrêter la diffusion** et confirmez. La diffusion s'arrête aussi quand vous quittez Live View, et toute seule une minute après l'arrêt de sa vidéo. Sur Android, elle continue quand vous changez d'application ou verrouillez le téléphone, et sa notification propose **Arrêter**. Sur iPhone et iPad, activez d'abord **Continuer écran éteint** dans Paramètres › Diffusion en direct : CommaView utilise alors la position du téléphone pendant la diffusion, et continue ainsi de fonctionner écran éteint ou avec une autre application au premier plan.
check: "**En direct** dans Live View affiche un minuteur qui défile dans les couleurs du direct, les Détails indiquent **Diffusion**, et votre diffusion se lit sur YouTube, X, Twitch, Kick, Facebook ou votre serveur."
fixes:
  - q: "Il n'y a pas d'En direct dans Live View"
    a: "La diffusion en direct n'est pas encore configurée : les Détails indiquent **Configurez la diffusion en direct dans Paramètres pour passer en direct d'ici**. Ou il est dans **Plus**, quand les commandes ne tiennent pas toutes. [Afficher les commandes masquées](/fr/guides/live-view#step-controls)"
  - q: "« Ajoutez votre clé de flux dans Paramètres › Diffusion en direct »"
    a: "Le direct n'a nulle part où diffuser. Connectez-vous avec YouTube, ou ajoutez une clé de flux, dans **Paramètres › Diffusion en direct**."
  - q: "La diffusion YouTube ne démarre pas avec une clé de flux"
    a: "Avec une clé de flux, démarrez chaque diffusion avec Passer au direct dans YouTube Studio, ou activez-y le démarrage automatique. Connecté avec YouTube, elle démarre toute seule."
  - q: "La diffusion sur X ou Facebook ne démarre pas"
    a: "Démarrez chaque diffusion dans Media Studio Producer une fois En direct en cours. Passez en direct dans Live Producer de Facebook une fois le flux arrivé."
  - q: "« Cette clé contient un espace »"
    a: "Copiez à nouveau la clé depuis votre service de diffusion et collez-la."
  - q: "Pas de son"
    a: "Vous pouvez laisser Browser View ouvert. Arrêtez l’enregistrement ou le direct sans son, choisissez un micro et recommencez."
  - q: "La diffusion s'arrête toute seule"
    a: "Si l’envoi est interrompu, la tentative de reconnexion s’affiche. Une minute sans vidéo de la caméra met fin au direct. En cas d’arrêt inattendu, un avertissement reste affiché."
  - q: "Mon direct YouTube a-t-il pris fin après un plantage ?"
    a: "Avec la connexion YouTube, CommaView attend la confirmation de YouTube au démarrage et après une reconnexion. L’arrêt automatique est désactivé. Si l’appli plante, terminez tout direct encore actif dans YouTube Studio. Avec une clé, vos réglages s’appliquent."
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## Garder une copie de chaque diffusion

[Enregistrer automatiquement des copies MP4 à la qualité du direct](/fr/guides/live-copy#pendant-un-direct)

## Ce qui est dans la diffusion, et ce qui n'y est pas

- **Dedans :** la route et l'écran de conduite dessiné par-dessus, et la caméra conducteur tant que **Caméra cond.** est activé.
- **Pas dedans :** les commandes, les Détails et les messages de Live View. La carte de la navigation seulement avec **Carte dans la diffusion** activé, là où Paramètres le propose, et seulement la carte dans le coin de l'écran CommaView. [La carte dans Live View](/fr/guides/navigation#la-carte-dans-live-view)
- Enregistrer et le direct sont indépendants : vous pouvez enregistrer et diffuser un trajet en même temps.

## Sécurité

Configurez et lancez le direct garé, puis n'y touchez plus. Ne manipulez pas CommaView en conduisant : gardez les yeux sur la route et les mains sur le volant, comme openpilot le demande. Toute personne qui regarde voit où vous roulez.
