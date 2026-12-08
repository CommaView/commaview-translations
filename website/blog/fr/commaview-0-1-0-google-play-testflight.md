---
title: "CommaView 0.1.0 : Google Play, TestFlight pour iPhone et iPad, et les réglages de votre fork"
description: "CommaView 0.1.0 fait passer les membres à Google Play et à TestFlight sur iPhone et iPad, ouvre les réglages de votre fork à tous et répare les enregistrements jamais traités."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "Notes de version"
draft: false
---

CommaView 0.1.0 est disponible pour tous les membres de la bêta. Les membres obtiennent désormais CommaView depuis **Google Play** sur Android et depuis **TestFlight sur iPhone et iPad**, et les boutiques le tiennent à jour. **Les réglages de votre fork** sont dans Paramètres de l'appareil pour tout le monde, et se changent voiture allumée, comme le permet l'écran propre à votre fork. Cette version corrige **les enregistrements jamais traités** (« invalid source snapshot clock »), et son runtime attend au démarrage que les encodeurs vidéo d'openpilot se stabilisent.

Elle est accompagnée du runtime `v0.0.64-beta`. Mettez d'abord à jour CommaView, puis le runtime depuis l'application quand elle le propose, et redémarrez le comma quand elle le demande. Elle inclut tout ce qu'apportaient la 0.0.167 et l'alpha de la 0.0.168.

La version passe de 0.0.168 à 0.1.0 avec l'arrivée dans les boutiques. Désormais, un correctif (0.1.1, 0.1.2) apporte des corrections, et la prochaine version mineure (0.2.0) de nouvelles fonctionnalités.

## Google Play et TestFlight

Connectez-vous sur [my.commaview.com](https://my.commaview.com) : **Get the app** affiche vos liens vers les boutiques, le test Google Play sur Android et TestFlight sur iPhone et iPad, avec la marche à suivre pour chacun. Notre site ne propose plus l'application en téléchargement.

- **Sur Android**, Google Play installe CommaView et le met à jour. L'avis de mise à jour de l'application reste, et ouvre Google Play. Google Play invite les testeurs par leur compte Google : un compte sans adresse Google voit donc d'abord **Ajouter un compte Google**.
- **Déjà installé depuis notre site ?** Votre application propose une dernière mise à jour depuis le site, qui affiche **CommaView passe à Google Play**. C'est la même application : Play la met à jour sur place, et vos commas, paramètres et enregistrements restent.
- **Sur iPhone et iPad**, TestFlight installe CommaView. C'est la même application, issue d'un code commun, et elle est plus récente que celle d'Android : dites-nous ce qui manque ou ne va pas sur [Discord](https://discord.gg/UuMhz9K8ft) ou depuis Signaler un problème.
- **Tester les deux.** Un membre sur une plateforme peut demander l'autre depuis la page du compte.
- **Connectez-vous** avec Google, Apple ou un code par e-mail sur toutes les plateformes. Connectez-vous de la même façon sur chaque téléphone : une connexion Apple qui masque votre adresse e-mail, ou un identifiant Apple dont l'adresse n'est pas celle de votre compte Google, crée un compte distinct.

La [politique de confidentialité](/privacy) (en anglais) dit ce que Google et Apple reçoivent pour vous laisser entrer.

## Les réglages de votre fork

Les réglages propres à votre logiciel de conduite sont dans Paramètres de l'appareil, sous son nom : **Paramètres de sunnypilot**, **Paramètres de StarPilot**, etc. Ils ont commencé chez les testeurs et sont désormais activés pour tout le monde. CommaView les affiche comme le fork les décrit, et le comma vérifie chaque changement.

- **Voiture allumée.** Avec le runtime `v0.0.64-beta`, un réglage ne se verrouille plus tant que la voiture est allumée : chacun suit l'écran propre au fork, marqué « Seulement voiture éteinte » ou « Seulement quand openpilot est désactivé » là où le fork le verrouille, et les autres changent tout de suite.
- **Des changements qui attendent.** Un changement que la voiture ne peut pas encore accepter attend sur le comma et s'applique dès que la voiture le permet, par exemple une fois garé. Une carte montre ce qui attend, avec Annuler.
- **Des changements qui demandent d'abord.** Un changement touchant la conduite ou la confidentialité ouvre une feuille qui dit ce qu'il fait avant que vous confirmiez.
- **Sauvegardes.** Sauvegardez les réglages de votre fork et restaurez-les, conservés sur votre téléphone seulement.
- **Grands écrans.** Sur une tablette ou l'écran d'une voiture, le menu reste à gauche, à côté de la page que vous ouvrez.

Chaque fork listé par CommaView a ses réglages classés ainsi. Dites-nous sur [Discord](https://discord.gg/UuMhz9K8ft) si l'un des vôtres se comporte autrement que l'écran propre au fork.

## Les enregistrements qui ne se traitaient pas

Un enregistrement pouvait s'arrêter à chaque fois sur « Téléchargement » avec « invalid source snapshot clock », le plus souvent un enregistrement fait lors du premier trajet après un redémarrage du comma. Le comma y enregistrait les détails de la voiture sans heure, et l'application refusait tout l'enregistrement. CommaView traite désormais ces enregistrements, y compris ceux déjà sur votre comma, et le runtime `v0.0.64-beta` ne les enregistre plus ainsi.

## Un runtime plus solide

- **La vidéo après un démarrage.** À certains démarrages, l'encodeur vidéo d'openpilot prenait du retard quelques secondes après son lancement et s'arrêtait pour le reste du démarrage, si bien que Live View et les propres enregistrements d'openpilot n'avaient pas de vidéo jusqu'à un redémarrage. On le voyait surtout au premier démarrage après une mise à jour du runtime. Le runtime attend maintenant, au démarrage, que les encodeurs tournent de façon stable (ou qu'openpilot soit à l'arrêt, ou que 2 minutes passent) avant de se lancer. Nous pensons que cela corrige le problème ; si Live View est noir après un démarrage, envoyez un rapport depuis Paramètres › Assistance et diagnostics.
- **Des services plus solides.** Un port de flux qui ne peut pas s'ouvrir ne fait plus planter le pont vidéo, une connexion de télémétrie qui échoue se ferme seule au lieu d'emporter tous les spectateurs avec elle, et la rotation des journaux ne perd plus ce qui est écrit pendant qu'elle tourne.
- **Retirer le dernier téléphone.** Quand le dernier téléphone du comma ne peut pas être retiré, CommaView en est désormais informé, au lieu de l'afficher comme retiré.
- **Le staging le plus récent d'openpilot.** Les builds de staging d'openpilot ont retiré exprès le réglage du mode expérimental, donc CommaView le masque là.

## Aussi dans la 0.1.0

- **Android 16.** L'application cible Android 16, comme Google Play l'exige.
- **Export de relecture.** Un téléphone sans encodeur HEVC exporte en H.264, et un téléphone plein affiche « Espace libre insuffisant ».
- **Les rapports disent quel build les a envoyés**, et depuis quel système, pour que nous puissions distinguer un build TestFlight d'un autre.

## Accès anticipé

Les itinéraires de votre propre compte Mapbox, le direct vers X, Twitch, Kick et Facebook, Vidéo seule pour FrogPilot et KisaPilot, la création de packs de superposition et Surround restent derrière des options de fonctionnalité, pour un groupe restreint de testeurs. Si vous voulez aider à les tester, contactez-nous sur notre [Discord](https://discord.gg/UuMhz9K8ft) et préparez-vous à nous dire comment elles se comportent sur vos trajets.

## Comment mettre à jour

CommaView est en bêta sur invitation. Si vous en faites partie, connectez-vous sur [my.commaview.com](https://my.commaview.com) et suivez **Get the app** pour votre téléphone ; une application installée depuis notre site propose d'elle-même sa dernière mise à jour et indique où aller. Mettez ensuite à jour le runtime de votre comma depuis l'application, et redémarrez le comma quand elle le demande.

## Pour aller plus loin

- [Comment se font les versions de CommaView](/fr/guides/releases)
- [Quels forks d'openpilot fonctionnent avec CommaView](/fr/forks)
- [Les nouveautés](/fr/whats-new) de chaque version

CommaView est non officiel et n'est affilié ni à comma.ai, ni à Google, Apple ou aux forks cités. C'est un logiciel en bêta et non un système de sécurité : ne le laissez jamais vous distraire de la conduite.

Google Play et le logo Google Play sont des marques de Google LLC. TestFlight, iPhone et iPad sont des marques d'Apple Inc.
