---
title: "Comment se font les versions de CommaView"
description: "Comment l'application CommaView et le runtime de votre comma sont publiés : alphas, puis bêta, mises à jour via Google Play et TestFlight, runtimes assortis et mises à jour qui attendent P."
topic: account
order: 2
kind: reference
lede: "Mettez d’abord CommaView à jour. Le runtime de votre comma ne nécessite une mise à jour que si l’application vous la propose."
updated: 2026-12-26
steps:
  - id: version
    title: "Voir quelle version vous avez"
    body: |
      Ouvrez Paramètres › **À propos** pour voir la version installée. Sur Android, la ligne suivante indique **À jour** ou affiche la mise à jour disponible.
    screen: support-about
    pins:
      - target: version
        text: "La version de l'application."
      - target: up-to-date
        text: "**À jour**, ou la version prête pour vous."
  - id: app-update
    title: "Mettre à jour l'application depuis sa boutique"
    body: |
      Sur Android, touchez **Mettre à jour** lorsque le bouton apparaît en haut de l’accueil ou dans **À propos**. Suivez les instructions de Google Play. Sur iPhone ou iPad, ouvrez TestFlight et installez la dernière version de CommaView qui vous est proposée. Sur un écran étroit, seule l’icône de mise à jour peut apparaître.

      Si une ancienne version Android installée depuis notre site propose une dernière mise à jour, suivez les instructions pour passer à Google Play. Vous conserverez vos commas, vos paramètres et vos enregistrements.
  - id: runtime
    title: "Vérifier si une mise à jour est proposée sur l’accueil"
    body: |
      Si l’accueil affiche **Mise à jour du runtime prête**, vérifiez les [prérequis](/fr/guides/update-runtime), puis [consultez la mise à jour](/fr/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## D'abord l'alpha, puis la bêta

- Chaque version sort d'abord sous forme d'une série d'alphas pour quelques testeurs.
- Quand une alpha tient la route, elle devient la bêta de cette version et va à toutes les personnes invitées.
- Google Play et TestFlight vous donnent la version qui vous convient : [my.commaview.com](https://my.commaview.com) indique où l'obtenir. [Installer CommaView pour la première fois](/fr/guides/setup#step-get-the-app)

## Signée et assortie

- Chaque application de Google Play ou de TestFlight est une version signée, jamais une version de débogage.
- Chaque version de l'application nomme le runtime avec lequel elle a été testée, et l'application installe exactement celui-là sur votre comma.
- Une application plus ancienne ne se voit jamais proposer un runtime avec lequel elle n'a pas été testée. Si le runtime d'un comma est plus récent que celui que l'application installe, elle le dit : mettez à jour CommaView, puis réessayez.

## Mettre à jour votre comma en toute sécurité

- [Mises à jour en attente](/fr/guides/update-runtime#step-queued) · [Redémarrer votre comma](/fr/guides/update-runtime#step-reboot)
- Vous pouvez retirer le runtime depuis Paramètres de l'appareil à tout moment : [Retirer CommaView](/fr/guides/uninstall).

## Où vous en entendez parler

- L'application vous prévient quand une nouvelle version est prête.
- [Nouveautés](/whats-new) liste chaque changement.
- Nous vous écrivons pour les changements importants, et vous pouvez envoyer un commentaire depuis l'application à tout moment (Paramètres › **Assistance et diagnostics**).
