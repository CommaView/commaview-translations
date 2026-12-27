---
title: "Choisir l'écran de conduite et ajouter des packs de superposition"
description: "Choisissez comment Live View dessine la route : l'écran du comma four, celui du comma 3X ou celui de CommaView. Ajoutez ensuite un pack de superposition pour ce que votre fork dessine sur son écran."
topic: screens
order: 6
kind: walkthrough
lede: "[Choisir un écran](/fr/guides/overlays#step-switch) · [Ajouter un pack facultatif](/fr/guides/overlays#step-store)"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View fonctionne"
    text: "CommaView sur votre téléphone, associé à votre comma. Pas encore ? [Installer CommaView](/fr/guides/setup)."
  - title: "Connecté, pour la boutique"
    text: "Les membres parcourent les packs de CommaView. Déconnecté, vous pouvez quand même ajouter un pack depuis un fichier ou un lien."
steps:
  - id: switch
    title: "Changer d'écran dans Live View"
    body: |
      Dans Live View, touchez le bouton qui porte le nom de l’écran actuel jusqu’à voir le modèle voulu.
    note: "Quand il ne tient pas à côté des autres commandes, il est dans **Plus**, sous le nom **Écran de conduite**. Pendant un enregistrement, il est grisé : un enregistrement garde l'écran avec lequel il a commencé."
  - id: display
    title: "Ou le choisir dans Paramètres › Affichage"
    body: |
      Ouvrez **Paramètres › Affichage**. **Écran de conduite** montre six secondes de conduite sans son. Mettez la vidéo en pause ou relancez-la pour comparer les écrans. Avec les animations réduites, elle démarre en pause. À défaut de vidéo, une photo de la route apparaît.

      **Vos styles** → **Nouveau style** → **Nom** → **Partir de** → **Créer**

      Choisissez un modèle, partez de zéro ou copiez un style. Vous pouvez personnaliser chaque widget.
  - id: pick
    title: "Choisir un écran"
    body: |
      Touchez **Écran de conduite** pour ouvrir la liste.

      - **comma four** : MAX au-dessus de la route quand il change, le volant et la confiance à côté.
      - **comma 3X** : une bordure d'état, le cadre MAX, une grande vitesse et les alertes en bas.
      - **CommaView** : une trajectoire fluide, un verrouillage sur le véhicule de tête et la vitesse, l'état et les alertes propres à CommaView.

      En choisir un l'enregistre et change l'aperçu, ses options et Live View. Chaque écran fonctionne sur les deux comma.
    note: "Les alertes, les avertissements et l'état de la surveillance du conducteur utilisent toujours les couleurs de votre comma, quel que soit l'écran choisi."
  - id: store
    title: "Ouvrir la boutique de packs de superposition"
    body: |
      Ouvrez **Paramètres › Packs de superposition**. Si vous avez déjà un pack, **Vos packs** s’ouvre en premier. Touchez **Parcourir** pour en trouver un autre. Sans pack, **Parcourir** s’ouvre en premier.
    tabs:
      - label: "Connecté"
        body: |
          La boutique liste d'abord les packs **Officiels** de CommaView, puis ceux de la **Communauté**, chacun vérifié par CommaView. **Pour votre comma** propose le pack officiel du fork qu'exécute votre comma. Cherchez, ou filtrez la liste avec **Tous**, **Officiels**, **Communauté** et **Pour mes comma**.
      - label: "Depuis un fichier ou un lien"
        body: |
          Quelqu'un a partagé un fichier `.cvpack` ou un lien (GitHub, un gist, une pièce jointe Discord) ? Ouvrez **Vos packs** et, sous **Ajouter un pack vous-même**, touchez **Installer depuis un fichier** ou **Coller un lien**. CommaView n'a pas vérifié un pack ajouté ainsi, et la boîte de dialogue d'installation le dit.
  - id: install
    title: "Installer un pack"
    body: |
      Touchez un pack pour voir son aperçu, les forks sur lesquels il **Fonctionne** et ce qu'il ajoute à Live View. Touchez **Installer**, puis à nouveau **Installer** dans la boîte de dialogue. Le pack va sur ce téléphone et sur vos comma associés.
    note: "Un pack officiel ne fonctionne que sur les forks pour lesquels il est fait. Si aucun de vos comma associés n'en exécute un, la boîte de dialogue le dit ; il s'installe quand même, mais n'apparaît dans Live View que quand l'un d'eux en exécute un."
  - id: drive
    title: "Le voir lors de votre prochain trajet"
    body: |
      Connectez votre téléphone au comma pour transférer le pack. Coupez le contact pour que le pack démarre. Remettez le contact et vérifiez Live View à l’arrêt.

      Pour désactiver un pack, ouvrez **Vos packs** : chaque pack a un seul interrupteur, pour ce téléphone et chaque comma associé ensemble.
check: |
  Rouvrez Live View pour vérifier que votre choix est conservé.

  Dans les [Détails](/fr/guides/live-view#step-details) de Live View, la ligne **Packs de superposition** nomme le pack et indique qu'il est **en cours**.
fixes:
  - q: "Le sélecteur d'écran de conduite est grisé"
    a: "Un enregistrement est en cours. Arrêtez-le, ou attendez qu'il se termine, puis changez d'écran."
  - q: "Les Détails indiquent que le pack n'est « pas pour ce fork »"
    a: "Le pack est fait pour l'écran d'un autre fork et ne dessine rien sur le vôtre. Les packs officiels indiquent pour quels forks ils sont faits sous **Fonctionne sur**. [Identifier votre fork](/fr/guides/forks#step-details)"
  - q: "Le pack n'est pas encore dans Live View"
    a: "Il arrive sur votre comma quand votre téléphone s'y connecte, et y démarre quand la voiture est éteinte. Éteignez puis rallumez la voiture avec votre téléphone sur le réseau du comma, puis ouvrez Live View."
  - q: "« Connectez-vous pour voir les packs de CommaView »"
    a: "La boutique liste les packs de CommaView pour les membres connectés. Touchez **Se connecter**. Les packs déjà sur le téléphone continuent de fonctionner pendant que vous êtes déconnecté."
  - q: "« Impossible de joindre my.commaview.com »"
    a: "Vérifiez la connexion Internet de ce téléphone, puis touchez **Réessayer**. **Vos packs** liste toujours tout ce qui est sur le téléphone."
related: [live-view, record, forks]
blogPost: commaview-0-0-166-languages-browser-view
---

## Les options de chaque écran

Sous l'aperçu, **Paramètres › Affichage** affiche les options propres à l'écran choisi :

- **Options de comma four** : **Cadrage de l'aperçu** (reproduire exactement le cadre du comma four, montrer davantage de la caméra, ou la rogner pour remplir cet écran) et **Panneau de confiance compact** (un panneau et une bille plus petits, pour plus de vidéo).
- **Options de CommaView** : **Cadrage** (**Remplir l'écran** rogne la caméra pour remplir un écran horizontal ; **Caméra entière** la montre en entier, avec des bandes noires si besoin) et **Réduire les animations**, qui garde immobiles la trajectoire, la vitesse et le verrouillage de CommaView.
- **comma 3X** : aucune. Il est dessiné comme le comma le dessine.

Ensuite, **Sur chaque écran** : **Poste de conduite**, qui inverse les commandes, **Thème**, **Contraste plein jour** pour le soleil et l'éblouissement, et **Bords de l'écran** pour un écran de voiture qui coupe les bords de l'image ([écrans de voiture](/fr/guides/ai-box#step-edges)).

## D'où vient une surimpression

CommaView ne devine pas quoi dessiner. Le runtime de votre comma envoie, à côté de la vidéo, les mêmes données de conduite que lit l'écran d'openpilot (la trajectoire, les voies, le véhicule de tête, les vitesses, les alertes, la surveillance du conducteur), et l'application les dessine sur votre téléphone, alignées avec la caméra affichée. Quand ces données sont en retard, manquantes ou destinées à une autre caméra, CommaView laisse cette partie de côté plutôt que de dessiner quelque chose qui pourrait être faux.

## Sécurité

Choisissez l'écran et installez les packs garé. Ne manipulez pas CommaView en conduisant : gardez les yeux sur la route et les mains sur le volant, comme openpilot le demande. Une surimpression est faite pour être regardée, pas pour aider à conduire : les alertes de votre comma et les instruments de votre voiture passent en premier. L'icône de surveillance du conducteur n'est pas une preuve d'attention.
