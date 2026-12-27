---
title: "Partager et exporter des enregistrements"
description: "Partagez une vidéo enregistrée, ouvrez-la dans une autre application ou exportez la vidéo de la route de votre comma sans HUD."
topic: recordings
order: 3
kind: walkthrough
lede: "Partagez une vidéo enregistrée, ouvrez-la dans une autre application ou exportez la vidéo de la route de votre comma sans HUD."
parked: true
updated: 2026-12-26
needs:
  - title: "Un enregistrement sur votre téléphone"
    text: "[Créer un extrait dans Trajets](/fr/guides/record) · [enregistrer une copie en direct](/fr/guides/live-copy)"
  - title: "Pour un trajet complet"
    text: "Le comma qui l'a enregistré, associé à ce téléphone, garé et à portée, et un runtime qui liste ses trajets."
steps:
  - id: open
    title: "Ouvrir l'enregistrement"
    body: |
      Ouvrez **Trajets** › **Extraits** et touchez une relecture ou un trajet complet. Pour une copie en direct, touchez la vidéo dans **Enregistrements**.
    note: "[Avec le HUD](/fr/guides/record#step-export)"
    screen: drives-clips
  - id: actions
    title: "Ouvrir Actions de l'enregistrement"
    body: |
      Dans le lecteur, touchez **Actions de l'enregistrement**, le bouton Plus à côté de l'heure et de la date.
    screen: recordings-watch
    pins:
      - target: more
        text: "**Actions de l'enregistrement**."
      - text: "**Plein écran** l'affiche sur tout l'écran."
  - id: save-or-share
    title: "Garder ou partager…"
    body: |
      Touchez **Garder ou partager…**. Partagez la vidéo enregistrée et arrêtez-vous là, ou passez à l’étape 5 pour obtenir la vidéo originale sans HUD.
    screen: recordings-watch-menu
    pins:
      - target: save-or-share
        text: "**Garder ou partager…**"
      - target: send
        text: "**Envoyer à…** › **CommaView** · [Envoyer un paquet d'assistance](/fr/guides/support-bundle#step-open-send)"
  - id: share
    title: "Le partager, ou l'ouvrir dans une autre application"
    body: |
      **Partager la relecture** confie la vidéo au menu de partage de votre téléphone, où vous pouvez l'envoyer ou l'enregistrer dans vos fichiers. **Ouvrir dans une autre application** la lit dans un autre lecteur vidéo ; sur iPhone et iPad, il ouvre aussi le menu de partage, avec les applications qui peuvent ouvrir la vidéo.

      **Détails** › **Fichiers**, quand un trajet en a plusieurs, liste chaque fichier à partager séparément, comme chaque partie d'un long trajet complet.
    screen: recordings-save-or-share
    pins:
      - target: share
        text: "**Partager la relecture** : le menu de partage de votre téléphone."
      - target: open-in
        text: "**Ouvrir dans une autre application**."
    note: "Le menu de partage n'est pas illustré : il vient d'Android ou d'iOS, et diffère d'un téléphone à l'autre."
    warn: "Un extrait avec HUD peut montrer l’habitacle. Si **Caméra conducteur** apparaît, cette option reprend le réglage de Live View. Désactivez-la avant l’export pour exclure l’habitacle. Une vidéo peut montrer plus que la route : où et quand vous avez roulé, des plaques d'immatriculation, des visages et des lieux, et la caméra conducteur dans une copie en direct faite avec Caméra cond. activé. Vérifiez-la avant de la partager."
  - id: export
    title: "Exporter un trajet complet"
    body: |
      Pour un trajet enregistré par votre comma, **Actions de l'enregistrement** › **Garder ou partager…** propose **Exporter le trajet complet…**. Cela copie la caméra route du comma pour tout le trajet dans des fichiers MP4 sur votre téléphone, exactement tel que le comma l'a enregistré. Il n'a pas de HUD : [Avec le HUD](/fr/guides/record#step-export) dessine l'écran de conduite sur les parties enregistrées.
    screen: recordings-save-or-share
    pins:
      - target: export-drive
        text: "**Exporter le trajet complet…**"
  - id: export-sheet
    title: "Vérifier la taille, puis toucher Exporter"
    body: |
      La fenêtre indique quelle part du trajet le comma possède, par exemple **23 min · environ 1,7 GB**, et l'espace libre sur votre téléphone. Touchez **Exporter**.

      Rien n'est téléchargé avant que vous touchiez Exporter. À partir de là, le comma garde le trajet pendant la copie ; avant, il peut encore le supprimer pour faire de la place, les plus anciens trajets d'abord.
    screen: recordings-export
    pins:
      - target: export
        text: "**Exporter**."
      - target: cancel
        text: "**Annuler** le laisse."
  - id: whole-drive
    title: "Trouver le trajet complet dans Extraits"
    body: |
      L'export a sa propre ligne, **Trajet complet**, à côté de l'enregistrement depuis lequel vous l'avez demandé. Pendant qu'il attend, il dit pourquoi, par exemple **En attente de votre arrêt**, puis **Sauvegarde depuis le comma** avec sa progression. Une fois sauvegardé, il se lit et se partage comme n'importe quel enregistrement.
    note: "Un trajet de plus de 45 minutes environ de vidéo route est sauvegardé en parties de 3,5 GB : **Fichiers** les liste."
check: "Le menu de partage de votre téléphone s'ouvre avec la vidéo. Pour un trajet complet, sa ligne se lit, et l'information **Sauvegarde** du lecteur indique **Le trajet complet · sur ce téléphone**."
fixes:
  - q: "**Exporter le trajet complet…** n'est pas dans **Garder ou partager…**"
    a: "Il est proposé pour un trajet enregistré par votre comma, tant que ce comma est associé à ce téléphone et que son runtime liste ses trajets. [Mettez à jour le runtime du comma](/fr/guides/update-runtime) s'il est plus ancien. Une copie en direct n'a pas de trajet du comma à exporter."
  - q: "**Exporter le trajet complet…** est grisé : « Déjà exporté », « Export en cours » ou « Sa copie s'est arrêtée : Réessayer la sauvegarde sur sa ligne »"
    a: "Le trajet a déjà été exporté, ou son export est en route. S'il s'est arrêté, ouvrez la ligne **Trajet complet** et choisissez **Réessayer la sauvegarde** dans son menu."
  - q: "« Le comma n'a pas ce trajet, il ne peut donc pas être exporté. »"
    a: "Le comma l'a supprimé pour faire de la place aux trajets plus récents. Rien ne peut le récupérer."
  - q: "« Ce trajet est plus ancien que les 50 que liste le comma, il est donc introuvable pour la copie. »"
    a: "Votre comma liste ses 50 trajets les plus récents, et celui-ci est plus ancien : l'export ne peut donc pas le trouver."
  - q: "« Environ 2,2 GB libres requis. Libérez d'abord de l'espace. »"
    a: "Supprimez les trajets dont vous n'avez plus besoin, ou choisissez un autre stockage dans **Paramètres › Enregistrement**, puis rouvrez la fenêtre."
  - q: "Le trajet complet indique « En attente de votre arrêt », « En attente du comma » ou « En attente pendant que Live View est ouvert »"
    a: "Il n'est copié que pendant que le comma est garé, à portée de votre téléphone, et n'affiche pas Live View. Il reprend tout seul dès que c'est possible."
  - q: "« Aucun lecteur vidéo trouvé »"
    a: "Il n'y a pas d'autre application vidéo sur cet appareil pour **Ouvrir dans une autre application**. Lisez-la dans Extraits, ou utilisez **Partager** pour l'enregistrer dans vos fichiers."
  - q: "« Cette relecture ne peut pas être lue ici. Essayez une autre application. »"
    a: "Utilisez **Ouvrir dans une autre application**, ou partagez-la vers une application qui la lit."
related: [record, live-copy, support-bundle]
---

## En partager plusieurs à la fois

Appuyez longuement sur un trajet pour le sélectionner, puis touchez-en d'autres pour les ajouter. La barre du bas indique combien sont sélectionnés. Son menu **Plus** propose **Partager**, qui confie toutes les vidéos sélectionnées ensemble au menu de partage de votre téléphone, et la barre propose **Supprimer**. Un trajet qui n'a pas encore de vidéo sur votre téléphone est laissé de côté, et l'action indique combien elle en prend.

## Récupérer les nouveaux trajets automatiquement

**Paramètres › Trajets › Récupérer les nouveaux trajets** rapatrie la caméra route de chaque nouveau trajet sans rien toucher : sur Android, environ toutes les demi-heures, tant que votre téléphone et votre comma sont sur un Wi‑Fi que vous choisissez sous **Réseaux Wi-Fi** et que la voiture est garée. Chaque trajet récupéré est une ligne **Depuis le comma** dans Extraits, sans HUD, comme un trajet complet. **Espace pour les trajets récupérés** plafonne la place qu'ils prennent : 10, 20 ou 50 GB, ou **Aucune limite**. Ils ne sont jamais supprimés pour faire de la place. Sur iOS, CommaView recherche les trajets quand l’application est ouverte et parfois en arrière-plan.

## Où ils vont

Les fichiers partagés ne vont que là où vous les envoyez.
