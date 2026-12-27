---
title: "Enregistrer une copie en direct de ce que montre Live View"
description: "Touchez Enregistrer dans Live View pour garder la route et l’écran de conduite au format MP4 sur votre téléphone. Vous pourrez lire la copie une fois la sauvegarde terminée."
topic: recordings
order: 2
kind: walkthrough
lede: "Touchez **Enregistrer** dans Live View pour garder la route et l’écran de conduite au format MP4 sur votre téléphone. Pour garder une partie du trajet une fois garé, [créez un extrait dans Trajets](/fr/guides/record#step-make-replay)."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View fonctionne"
    text: "CommaView sur votre téléphone, associé à votre comma. Pas encore ? [Installer CommaView](/fr/guides/setup)."
howItWorks:
  - title: "Live View"
    text: "Dessine la route et l'écran de conduite, comme toujours."
    edge: "pendant que vous roulez"
  - title: "Votre téléphone"
    text: "Encode ce que dessine Live View dans un MP4, à 20 images par seconde."
  - title: "Enregistrements"
    text: "Vous pourrez lire la copie une fois la sauvegarde terminée."
steps:
  - id: choose
    title: "Paramètres › Enregistrement › Stockage"
    body: |
      Touchez **Paramètres**, puis **Enregistrements**. Environ 1,4 GB par heure en 720p, ou 2,3 GB par heure en 1080p. Une copie en direct laisse toujours 500 MB libres.
  - id: quality
    title: "Choisir sa qualité et son son"
    body: |
      **Qualité de la copie en direct** est en **720p** tant que vous ne choisissez pas **1080p**. **Son** est désactivé sauf si vous choisissez un micro : celui du comma, ou celui de ce téléphone. C'est le même Son que dans Paramètres › Diffusion en direct.

      [Browser View](/fr/guides/browser-view#step-start) reste muet. La première diffusion ou copie en direct utilise le son choisi. Si elle a démarré sans son, arrêtez la diffusion et l’enregistrement muets, choisissez un micro et recommencez. Laissez Browser View ouvert.

      Si vous diffusez avec un micro, touchez le minuteur du direct pour ouvrir [Commandes de diffusion](/fr/guides/go-live#step-go). Touchez **Couper le son** pour couper le son du direct et de la copie. Après un appel, touchez **Activer le son** pour rétablir le son.
    note: "Une copie en direct montre ce que montre Live View, y compris l'incrustation de la caméra conducteur tant que **Caméra cond.** est activé. Désactivez Caméra cond. dans Live View pour laisser la caméra conducteur de côté. [Choisissez la caméra avant d’enregistrer. Les commandes se verrouillent au démarrage de l’enregistrement.](/fr/guides/live-view#step-controls)"
  - id: record
    title: "Toucher Enregistrer dans Live View"
    body: |
      Voiture allumée et toujours en position P, ouvrez **Live View** et touchez **Enregistrer**. Le minuteur démarre. Touchez à nouveau Enregistrer pour arrêter.

      Sur Android, l'enregistrement continue quand vous changez d'application ou verrouillez le téléphone, avec une notification, **Enregistrement d'une copie en direct**, qui affiche son minuteur et **Arrêter**. Sur iPhone et iPad, activez d'abord **Continuer écran éteint** dans Paramètres › Enregistrement : CommaView utilise alors la position du téléphone pendant l'enregistrement, et continue ainsi de fonctionner écran éteint ou avec une autre application au premier plan. Fermer Live View y met fin.
    warn: "Lancez l'enregistrement avant de partir, ou laissez un passager s'en charger. Ne manipulez pas CommaView en conduisant."
    screen: phone-live-view-save-moment
  - id: find
    title: "La trouver dans Enregistrements"
    body: |
      Ouvrez **Enregistrements** et cherchez le jour du trajet. Attendez la fin de la sauvegarde, puis vérifiez la durée et la taille du fichier.
    screen: phone-recordings
  - id: watch
    title: "La regarder, la partager ou la supprimer"
    body: |
      Touchez la copie pour la regarder. Ses informations ajoutent **Version** (**Copie en direct**), **Qualité** et **Son**. [Actions de l'enregistrement](/fr/guides/export-share#step-actions)
check: "La copie se lit dans Enregistrements dès qu'elle est sauvegardée, et la **Version** du lecteur indique **Copie en direct**."
fixes:
  - q: "Espace insuffisant pour une copie en direct"
    a: "Libérez de l’espace sur le téléphone ou changez de stockage dans **Paramètres › Enregistrement › Stockage**."
  - q: "« Copie en direct arrêtée : ce téléphone est presque plein. Elle est sauvegardée dans Enregistrements ; elle laisse toujours 500 MB libres. »"
    a: "Ce qui a été enregistré est gardé. Libérez de l'espace avant le prochain trajet."
  - q: "« Copie en direct arrêtée : aucune vidéo du comma depuis une minute. Ce qui a été enregistré est dans Enregistrements. »"
    a: "Le téléphone a perdu le comma pendant une minute, donc la copie s'est terminée. Vérifiez que votre téléphone reste sur le Wi‑Fi ou le point d'accès du comma. Voyez [CommaView ne trouve pas votre comma](/fr/guides/comma-not-found)."
  - q: "« Cette copie en direct a atteint 3,5 GB, le maximum d'un fichier : elle continue dans une nouvelle dans Enregistrements. »"
    a: "Rien n'est perdu : le trajet continue dans une deuxième copie en direct, sur sa propre ligne dans Enregistrements."
  - q: "La ligne indique « 1,2 GB libres requis pour sauvegarder »"
    a: "Libérez l’espace indiqué sur la ligne. CommaView garde les parties et les assemble automatiquement dès qu’il y a assez de place."
  - q: "Son information **Sauvegarde** indique « Récupérée après la fermeture de l'application : sa dernière minute peut manquer »"
    a: "L'application s'est fermée pendant l'enregistrement, donc la copie a été reconstituée à partir de ce qui avait été écrit : tout sauf, au plus, la dernière minute."
  - q: "« CommaView ne peut diffuser et enregistrer que lorsqu'il est à l'écran : Android ne l'a pas laissé fonctionner en arrière-plan. »"
    a: "C'est un message d'Android : Android a empêché CommaView de fonctionner en arrière-plan. Gardez Live View à l'écran pendant l'enregistrement."
related: [record, export-share, go-live]
---

## Pendant un direct

Une copie en direct et le [direct](/fr/guides/go-live#garder-une-copie-de-chaque-diffusion) partagent un même encodeur. Une copie lancée pendant que vous diffusez a la qualité de la diffusion. **Garder chaque diffusion en direct**, dans Paramètres › Enregistrement, garde un MP4 de chaque direct, tel qu'il a été envoyé, sans Enregistrer. Couper le micro du direct coupe aussi le son de la copie. Même après le direct, elle peut rester muette jusqu’à la fin de l’enregistrement. Le choix du micro reste mémorisé.

## Confidentialité

CommaView ne met pas la copie en ligne et ne la partage pas avec les autres téléphones associés. **Envoyer à CommaView** envoie les données propres du comma pour un trajet, jamais une copie en direct. Le son n'est dans une copie que si vous avez choisi un micro, et la caméra conducteur seulement tant que Caméra cond. est activé.

## Sécurité

Choisissez vos réglages et lancez Enregistrer garé. Ne manipulez pas CommaView en conduisant : gardez les yeux sur la route et les mains sur le volant, comme openpilot le demande.
