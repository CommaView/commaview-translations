---
title: "Mettre à jour le runtime de votre comma"
description: "Mettez à jour le runtime depuis l’accueil ou les paramètres de l’appareil. Laissez le comma sous tension."
topic: account
order: 1
kind: walkthrough
lede: "Mettez à jour le runtime depuis l’accueil ou les paramètres de l’appareil. Laissez le comma sous tension."
updated: 2026-12-26
needs:
  - title: "Le téléphone et le comma ensemble"
    text: "Sur le même Wi‑Fi que le comma, ou sur son point d'accès."
  - title: "La voiture allumée"
    text: "Laissez la voiture allumée, en position P. Sans câble d'alimentation permanente, l'éteindre éteint aussi le comma."
howItWorks:
  - title: "CommaView"
    text: "Affiche la version installée du runtime et la version disponible."
  - title: "Votre comma"
    text: "Arrêtez-vous, passez en P et désactivez openpilot. Restez en P pendant 10 secondes."
    edge: "redémarrage"
  - title: "Live View"
    text: "Reprend une fois le comma redémarré."
steps:
  - id: app-first
    title: "Mettre d'abord à jour CommaView"
    body: |
      [Mettez à jour l’application](/fr/guides/releases#step-app-update) avant d’accepter la mise à jour du runtime.
    note: "Mettez à jour CommaView sur chaque téléphone, tablette et écran de voiture qui regarde ce comma avant de mettre à jour son runtime."
  - id: open
    title: "Ouvrir la mise à jour du runtime"
    tabs:
      - label: "Depuis l'accueil"
        body: "Comparez **Installé** et **Disponible**. Dans **Mise à jour du runtime prête**, touchez **Mettre à jour le runtime** pour envoyer la demande immédiatement. Le comma attend si nécessaire. Si l’accueil indique que le runtime est trop ancien, touchez **Consulter la mise à jour** si cette option apparaît. Vérifiez l’état de la voiture. Touchez **Mettre à jour le runtime** si elle est prête ou **Mettre en attente** pour attendre."
        screen: home-runtime-update-review
      - label: "Depuis Paramètres de l'appareil"
        body: "Ouvrez les **Paramètres de l'appareil** du comma, puis **Runtime** (il affiche **Mettre à jour** quand une mise à jour est prête). La page affiche le runtime installé et le runtime disponible. Touchez **Mettre à jour**."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**Mettre à jour**."
  - id: install
    title: "Installer la mise à jour / Mettre en attente"
    body: |
      **Depuis Paramètres de l'appareil** · Touchez **Installer la mise à jour** si tout est prêt ou **Mettre en attente** si la voiture roule ou si son état est inconnu.

      Arrêtez-vous, passez en P et désactivez openpilot. Restez en P pendant 10 secondes. Vérifiez les indicateurs en direct, **Rapport** → **Position P** et openpilot → **Désactivé**. Le comma les vérifie chaque seconde. Une perte de signal remet le compte à rebours à zéro. Contact coupé, comptez environ une minute. Si le comma confirme qu’aucune voiture n’est branchée, il n’attend pas.

      Avant l’envoi, les contrôles sont actualisés toutes les deux secondes. Pendant l’attente, suivez la barre et les secondes indiquées par le comma.
  - id: queued
    title: "Exécuter en arrière-plan"
    body: |
      Choisissez **Exécuter en arrière-plan** pendant l’attente ou **Ignorer** en pause. Touchez la carte d’accueil pour la rouvrir. Après deux minutes, l’accueil prend le relais si vous avez fermé la fenêtre des paramètres. La demande reste en attente.

      **Mise à jour en pause** — Le signal du véhicule est perdu. Le comma poursuit ses contrôles. Restez en position P pour le nouveau compte à rebours.

      **Reconnexion…** — Reconnectez-vous au comma et consultez l’accueil avant de réessayer. L’installation est peut-être en cours.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "La laisser se faire"
    body: |
      **Téléchargement** → **Installation** → **Redémarrer le comma**

      Le comma télécharge la version, vérifie qu'elle est complète et intacte, l'installe et redémarre CommaView, et l'application affiche chaque étape. Sur Android, vous pouvez changer d'application ou verrouiller votre téléphone : la mise à jour continue, et sa notification montre où elle en est. Sur iPhone et iPad, iOS ne garde qu'un moment en marche une application qui n'est plus à l'écran : laissez donc CommaView ouvert ; si la mise à jour se termine alors qu'il n'est plus à l'écran, une notification le dit.

      Tant que le comma n'a pas commencé l'installation, **Annuler la mise à jour** l'arrête, et rien ne change sur votre comma.
    screen: runtime-update-progress
  - id: reboot
    title: "Redémarrer le comma pour terminer"
    body: |
      Après une mise à jour du runtime, le comma doit redémarrer avant que CommaView diffuse à nouveau depuis lui : openpilot ne charge le nouveau code d'écran de CommaView qu'au redémarrage du comma. L'application ne le redémarre jamais d'elle-même.

      Touchez **Redémarrer le comma** sur la carte de l'accueil, ou **Redémarrer le comma** dans la boîte de dialogue, avec la voiture éteinte ou en position P. openpilot s'arrête environ une minute. Vous pouvez aussi le redémarrer depuis le comma lui-même : **Paramètres → Appareil → Redémarrer**.
check: "**À jour** · Après le redémarrage, Live View s'affiche avec ses surimpressions."
fixes:
  - q: "« Le runtime de ce comma est plus récent que celui de cette application »"
    a: "Mettez à jour CommaView, puis réessayez. Rien n'a été changé sur le comma."
  - q: "« Mise à jour nécessaire »"
    a: "Cette application et le runtime de ce comma ne sont pas assez récents l'un pour l'autre. Mettez d'abord à jour CommaView, puis le runtime."
  - q: "« Le comma n'a pas installé … : il exécute …, que CommaView ne liste pas »"
    a: "Le runtime précédent reste installé. Consultez les [options pour les forks non répertoriés](/fr/guides/forks#step-unlisted). [Choisissez votre comma lors de la configuration](/fr/guides/setup#step-choose-comma) et touchez **Réinstaller ou réparer via SSH** si cette option apparaît."
  - q: "« La voiture a redémarré à chaque lancement, donc le comma a cessé d'essayer »"
    a: "Si la voiture repart au démarrage de l’installation cinq fois de suite, garez-vous et touchez **Réessayer**."
  - q: "« Mise à jour du runtime annulée »"
    a: "Le comma a remis le runtime qu'il avait. Réessayez, et si cela échoue encore, [envoyez un paquet d'assistance](/fr/guides/support-bundle)."
  - q: "« CommaView met déjà à jour ou désinstalle un runtime »"
    a: "Une seule opération sur le runtime à la fois. Réessayez quand elle sera terminée."
  - q: "Pas de surimpressions ni de télémétrie après la mise à jour"
    a: "Le comma n'a pas encore redémarré. Redémarrez-le avec la voiture éteinte ou en position P."
related: [releases, uninstall, another-phone]
---
