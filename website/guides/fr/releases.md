---
title: "Comment se font les versions de CommaView"
description: "Comment l'application CommaView et le runtime de votre comma sont publiés : alphas, puis bêta, mises à jour via Google Play et TestFlight, runtimes assortis et mises à jour qui attendent P."
topic: account
order: 2
kind: reference
lede: "CommaView a deux parties qui se mettent à jour ensemble : l'application et le petit runtime sur votre comma. Voici comment une version vous parvient, et comment les mises à jour restent sûres."
updated: 2026-12-08
steps:
  - id: version
    title: "Voir quelle version vous avez"
    body: |
      Paramètres › **À propos** affiche la version de l'application, et si elle est **À jour** ou si une mise à jour est disponible, avec sa version. Sur Android, CommaView demande à Google Play s'il y a une nouvelle version et vous prévient quand elle est prête.
    screen: support-about
    pins:
      - target: version
        text: "La version de l'application."
      - target: up-to-date
        text: "**À jour**, ou la version prête pour vous."
  - id: app-update
    title: "Mettre à jour l'application depuis sa boutique"
    body: |
      CommaView vient de Google Play sur Android et de TestFlight sur iPhone et iPad, qui installent ses mises à jour. Sur Android, quand Google Play a une version plus récente, **Mettre à jour** apparaît en haut de l'accueil et dans **À propos**, et ouvre la mise à jour dans Google Play. Sur iPhone et iPad, TestFlight vous signale un nouveau build et l'installe.

      Vous avez installé CommaView depuis notre site avant décembre 2026 ? Il propose une dernière mise à jour, qui le fait passer à Google Play et garde vos commas, paramètres et enregistrements.
  - id: runtime
    title: "Puis mettre à jour le runtime de votre comma"
    body: |
      Chaque version de l'application nomme le runtime avec lequel elle a été testée. Une fois l'application à jour, l'accueil propose ce runtime avec **Mise à jour du runtime prête**. Les mises à jour du runtime partent toujours de l'application, jamais d'elles-mêmes. [Mettre à jour le runtime de votre comma](/fr/guides/update-runtime) détaille chaque étape.
    screen: home-runtime-update
    pins:
      - target: update-card
        text: "**Mise à jour du runtime** : le runtime installé et le runtime disponible."
related: [update-runtime, uninstall, setup]
---

## D'abord l'alpha, puis la bêta

- Chaque version sort d'abord sous forme d'une série d'alphas pour quelques testeurs.
- Quand une alpha tient la route, elle devient la bêta de cette version et va à toutes les personnes invitées.
- Google Play et TestFlight vous donnent la version qui vous convient : [my.commaview.com](https://my.commaview.com) indique où l'obtenir.

## Signée et assortie

- Chaque application de Google Play ou de TestFlight est une version signée, jamais une version de débogage.
- Chaque version de l'application nomme le runtime avec lequel elle a été testée, et l'application installe exactement celui-là sur votre comma.
- Une application plus ancienne ne se voit jamais proposer un runtime avec lequel elle n'a pas été testée. Si le runtime d'un comma est plus récent que celui que l'application installe, elle le dit : mettez à jour CommaView, puis réessayez.

## Mettre à jour votre comma en toute sécurité

- Les mises à jour du runtime partent de l'accueil ou de Paramètres de l'appareil, jamais d'elles-mêmes.
- Les mises à jour n'interrompent jamais un trajet. Si la voiture roule, la mise à jour sûre met la mise à jour en attente et le comma l'installe dès que la voiture est en position P avec openpilot désengagé. Inutile d'éteindre la voiture.
- Après une mise à jour du runtime, le comma doit redémarrer avant que CommaView diffuse à nouveau. L'application vous le demande.
- Vous pouvez retirer le runtime depuis Paramètres de l'appareil à tout moment : [Retirer CommaView](/fr/guides/uninstall).

## Où vous en entendez parler

- L'application vous prévient quand une nouvelle version est prête.
- [Nouveautés](/whats-new) liste chaque changement.
- Nous vous écrivons pour les changements importants, et vous pouvez envoyer un commentaire depuis l'application à tout moment (Paramètres › **Assistance et diagnostics**).
