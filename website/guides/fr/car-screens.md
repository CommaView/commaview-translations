---
title: "Utiliser CommaView sur une tablette ou un écran de voiture"
description: "Le Live View de CommaView sur un plus grand écran : système multimédia Android, boîtier IA Android sur l'écran de la voiture ou tablette sur support. Installation, réseau, association, disposition."
topic: screens
order: 3
kind: walkthrough
lede: "Les écrans du comma 3X et du comma four sont petits. CommaView affiche le Live View de votre comma sur un plus grand : un système multimédia Android, un boîtier IA Android branché sur l'écran de la voiture, ou un téléphone ou une tablette sur un support. L'écran de voiture exécute sa propre copie de CommaView, associée à votre comma."
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 ou ultérieur, ou un iPad"
    text: "Un système multimédia, un boîtier IA, un téléphone ou une tablette sous Android 8 ou ultérieur, qui vous laisse installer une application. Un iPad ou un iPhone sur un support convient aussi."
  - title: "Votre invitation"
    text: "L'adresse e-mail à laquelle votre invitation CommaView est arrivée, pour vous connecter sur my.commaview.com et dans l'application."
  - title: "CommaView sur votre téléphone"
    text: "Le plus simple : configurez d'abord votre comma depuis votre téléphone, puis associez l'écran de voiture. [Installer CommaView](/fr/guides/setup)."
howItWorks:
  - title: "Votre comma"
    text: "Envoie Live View par un réseau local, pas par Internet."
    edge: "point d'accès ou Wi‑Fi"
  - title: "L'écran de voiture"
    text: "Exécute son propre CommaView, associé à votre comma."
steps:
  - id: install
    title: "Choisir un écran"
    body: |
      - **Un système multimédia Android.** Un système multimédia de seconde monte sous Android 8 ou ultérieur : CommaView s'y installe comme sur un téléphone, et tourne sur l'écran de la voiture pendant que vous roulez.
      - **Un « boîtier IA » Android.** Un petit ordinateur Android qui se branche sur le port CarPlay ou Android Auto filaire de la voiture et y affiche son propre écran Android. CommaView tourne sur le boîtier, pas sur votre téléphone. Voyez [Faire tourner CommaView sur un boîtier IA Android](/fr/guides/ai-box).
      - **Un téléphone ou une tablette sur un support.** N'importe quel téléphone ou tablette Android, un iPhone ou un iPad, sur un support de tableau de bord ou de grille d'aération qui ne gêne pas votre vue. La solution la plus simple, et celle que la plupart des gens utilisent.
      - [Afficher Live View dans le navigateur de votre voiture](/fr/guides/browser-view)

      **Ce qui ne fonctionne pas, et pourquoi**

      - **CarPlay et Android Auto depuis votre téléphone.** CommaView n'est pas une application CarPlay ou Android Auto. Ces plateformes ne laissent pas les applications du téléphone afficher de la vidéo pendant que la voiture roule.
      - **La recopie de votre téléphone vers la voiture.** Les adaptateurs qui recopient l'écran d'un téléphone par CarPlay ou Android Auto ne sont pas pris en charge. Utilisez plutôt un boîtier IA Android ou un système multimédia qui exécute CommaView lui-même.
      - **Google intégré (Android Automotive).** Ces voitures n'installent des applications que depuis leur propre Play Store, où CommaView n'est pas.

      [Obtenir l'application et se connecter](/fr/guides/setup#step-get-the-app)

      Sur Android, Google Play est nécessaire. Si votre comma est déjà configuré, arrêtez-vous après la connexion à votre compte.

      Pendant la bêta, il a besoin d'Internet de temps en temps pour renouveler son pass d'accès : donnez-lui donc au moins de temps en temps un Wi‑Fi avec Internet.
  - id: network
    title: "Le mettre sur le même réseau que le comma"
    body: |
      Live View va directement du comma à l'écran de voiture par un réseau local. Ils doivent seulement être sur le même, et en voiture, c'est généralement un point d'accès. Choisissez celui qui démarre tout seul avec la voiture : c'est généralement le plus simple.
    note: "Désactivez tout VPN sur l'écran de voiture. Certains points d'accès isolent les appareils connectés : si l'écran de voiture ne trouve pas le comma sur l'un, essayez-en un autre. Plus d'infos dans [Se connecter en voiture](/fr/guides/connect-in-the-car#step-network)."
  - id: pair
    title: "L'associer à votre comma"
    body: |
      Si votre comma exécute déjà CommaView depuis votre téléphone, associez l'écran de voiture au lieu de tout reconfigurer. Il reçoit sa propre clé.

      [Sur votre téléphone, ouvrir Associer un autre téléphone](/fr/guides/another-phone#step-device-settings)

      Sans caméra, saisissez l’adresse IP du comma et les 12 caractères du **Code d’invitation**. Les traits d’union sont facultatifs.
  - id: fit
    title: "L'adapter à votre écran"
    body: |
      Sur un écran large, CommaView se dispose en tableau de bord, avec la navigation dans un rail sur le côté. Gardez la taille de texte de l'appareil lisible d'un coup d'œil : CommaView se dispose selon la place qu'il a à cette taille.

      Les commandes de Live View sont du côté du conducteur. En **Auto**, CommaView suit le côté que signale votre comma ; pour le régler vous-même, choisissez **Paramètres › Affichage › Poste de conduite** : **Auto**, **Conduite à gauche** ou **Conduite à droite**. Cela inverse les commandes sur chaque écran.
    tabs:
      - label: "Tablette"
        body: "Par défaut, deux widgets se partagent la première ligne si la place le permet. En dessous, le podium occupe toute la largeur."
      - label: "Système multimédia"
        body: "S’il y a assez de place, l’accueil affiche la distance par jour sous les totaux de la semaine."
        screen: car-home
        pins:
          - target: home-tab
            text: "**Accueil**"
          - target: open-live-view
            text: "**Ouvrir Live View**."
      - label: "Par un boîtier IA"
        body: |
          [Éloigner l'application des bords que la voiture coupe](/fr/guides/ai-box#step-edges)
  - id: live-view
    title: "Ouvrir Live View et vérifier qu'il s'affiche"
    body: |
      Touchez **Ouvrir Live View**, voiture allumée. Ses commandes sont dans un rail à côté de la route, du côté du conducteur, compact sur un écran bas.
    tabs:
      - label: "Tablette"
        body: "**Détails** s'ouvre dans un panneau à côté de la vidéo."
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "Les Détails, à côté de la vidéo."
          - target: record-button
            text: "**Enregistrer**."
          - target: go-live-button
            text: "**En direct**."
      - label: "Système multimédia"
        body: "Le rail contient Enregistrer, le sélecteur d'écran de conduite, Caméra cond., Détails et Quitter."
        screen: car-live-view
        pins:
          - target: record-button
            text: "**Enregistrer**."
          - target: onroad-screen-button
            text: "Le sélecteur d'écran de conduite."
          - target: driver-cam-button
            text: "**Caméra cond.**"
          - target: details
            text: "**Détails**, sous Caméra cond."
          - target: exit
            text: "**Quitter**."
  - id: auto
    title: "Le laisser s'ouvrir tout seul"
    body: |
      Dans **Paramètres › Affichage**, sous **Ouverture de Live View** :

      - [Ouvrir Live View à la connexion](/fr/guides/live-view#step-auto) ouvre Live View tout seul quand votre comma se connecte avec la voiture allumée.
      - **Ouvrir CommaView au démarrage de cet appareil**, pour un système multimédia qui redémarre avec la voiture. Celui qui se met plutôt en veille a peut-être sa propre liste d'applications à lancer.
      - **Ouvrir CommaView à la connexion Bluetooth** : quand l'appareil que vous choisissez se connecte, votre voiture ou, sur un système multimédia, votre téléphone.

      Avec **Superposition sur d'autres applis** autorisé, CommaView s'ouvre tout seul. Sinon, une notification propose de l'ouvrir.

      Les deux dernières n'existent que sur Android : iOS ne laisse pas une application s'ouvrir toute seule. Un iPad ou un iPhone y propose à la place **Ouvrir Live View avec Raccourcis** et **Notifier à la connexion**.
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "Ouvrir CommaView au démarrage de cet appareil · Ouvrir CommaView à la connexion Bluetooth"
check: "Voiture allumée, l'écran de voiture ouvre Live View, l'indicateur du flux affiche **Direct**, et chaque commande est à l'intérieur des bords de l'écran."
fixes:
  - q: "Puis-je utiliser un écran de voiture et mon téléphone avec le même comma ?"
    a: "Oui : associez chacun au comma. Un seul a Live View à la fois, alors quittez d'abord Live View sur l'autre. Live View indique **Live View est ouvert sur un autre appareil** et démarre tout seul dès que vous revenez à l'accueil sur l'autre."
  - q: "L'écran de voiture ne trouve pas le comma"
    a: "[Trouver l’adresse IP du comma](/fr/guides/comma-not-found#step-address)"
  - q: "L'écran de voiture n'a plus de vidéo après une mise à jour du runtime"
    a: "[Mettre d'abord à jour CommaView](/fr/guides/update-runtime#step-app-first) · Le délai de grâce concerne uniquement les appareils déjà associés et peut prendre fin plus tôt. [Téléphones avec une ancienne version de CommaView](/fr/guides/another-phone#téléphones-avec-une-ancienne-version-de-commaview)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## Matériel testé

Les écrans de voiture avec lesquels l'équipe CommaView a roulé. CommaView devrait tourner sur tout appareil sous Android 8 ou ultérieur, mais voici ceux que nous avons vérifiés :

| Appareil | Type | Ce que nous avons vérifié |
| --- | --- | --- |
| **Système multimédia Doro** (Qualcomm QCM6125, Android 13, 1280 × 720) | Système multimédia | Live View en trajets urbains (octobre 2026). |
| **Système multimédia Dasaita 10,2″** (1280 × 720, dans un Toyota RAV4 2013–2018 ; [en savoir plus](/blog/android-head-unit-commaview)) | Système multimédia | Live View en conduite ; envoi des enregistrements, garé. |

**Aidez-nous à tester.** Chaque écran de voiture est différent. Si vous utilisez CommaView sur un système multimédia ou un boîtier, [dites-nous comment ça s'est passé](#parlez-nous-de-votre-écran-de-voiture), et nous l'ajouterons ici une fois vérifié.

## Parlez-nous de votre écran de voiture

Envoyez-le-nous depuis l'écran de voiture lui-même, pour que le rapport contienne son modèle et la taille de son écran :

1. Dans CommaView sur le système multimédia ou le boîtier, ouvrez **Paramètres › Assistance et diagnostics** et touchez **Signaler un problème ou proposer une idée**.
2. Choisissez **Idée**, puis activez **Cet appareil : diagnostics** (une idée les laisse désactivés) : ils nous donnent sa marque, son modèle et la taille de son écran.
3. Dans la note, indiquez votre voiture, le système multimédia ou le boîtier (marque et modèle), comment il est connecté (quel point d'accès, ou quel Wi‑Fi), et ce qui a marché ou non. Touchez ensuite **Envoyer**.

Vous retrouverez ce que vous avez envoyé, et nos réponses, sous Your feedback sur [my.commaview.com](https://my.commaview.com/feedback). Pas encore dans la bêta, ou l'application ne démarre pas ? Dites-le-nous sur le [Discord de CommaView](https://discord.gg/UuMhz9K8ft).

## Sécurité

- Installez, associez et réglez la disposition à l'arrêt. Vérifiez que Live View s'affiche avant de rouler.
- Ne manipulez pas CommaView en conduisant. Gardez les yeux sur la route et les mains sur le volant, comme openpilot le demande.
- Les alertes de votre comma et les instruments de votre voiture passent en premier. CommaView ne montre que ce que voit le comma.
- Fixez un téléphone ou une tablette là où il ne gêne ni votre vue ni un airbag, et respectez les règles locales sur les écrans en voiture.
