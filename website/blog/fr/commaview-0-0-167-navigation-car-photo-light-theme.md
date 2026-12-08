---
title: "CommaView 0.0.167 : la navigation pour tous les membres, la photo de votre voiture et un thème clair"
description: "CommaView 0.0.167 ouvre la navigation à tous les membres, avec Envoyer au comma et les lieux partagés depuis les cartes, garde la photo de votre voiture et ajoute un thème clair."
date: 2026-11-28
slug: commaview-0-0-167-navigation-car-photo-light-theme
tags:
  - navigation
  - light theme
  - languages
  - openpilot
heroLabel: "Notes de version"
draft: false
---

CommaView 0.0.167 est disponible pour tous les membres de la bêta. La **navigation** sort de l'accès anticipé pour tous les membres, avec **Envoyer au comma** pour les forks qui naviguent eux-mêmes et les lieux partagés depuis Google Maps ou Apple Maps. **La photo de votre voiture** est gardée sur le comma pour chaque téléphone associé, CommaView a un **thème clair**, et Live View suit le nouvel écran du comma four d'openpilot 0.11.3 et le plus récent de sunnypilot.

Il est accompagné du runtime `v0.0.63-beta`. Mettez d'abord à jour CommaView, puis le runtime depuis l'application quand elle le propose, et redémarrez le comma quand elle le demande. Il inclut tout ce qu'apportait la 0.0.166.

## La navigation pour tous les membres

La navigation n'est plus derrière une option : chaque membre connecté a Où allez-vous ?, la recherche, l'aperçu de l'itinéraire et le guidage virage par virage dans Live View.

**Les itinéraires demandent votre propre clé Stadia Maps**, ajoutée dans Paramètres › Cartes et navigation (**Obtenir une clé Stadia Maps** ouvre leur inscription). CommaView ne calcule plus d'itinéraires avec une clé à lui. Sans la vôtre, Où allez-vous ?, la recherche, les lieux et Envoyer au comma fonctionnent toujours, et l'aperçu de l'itinéraire vous invite à en ajouter une, avec **Ajouter votre clé**. Votre clé est scellée sur votre téléphone, exclue des sauvegardes, et ne va qu'à Stadia Maps.

- **Un lieu partagé depuis une appli de cartes.** Partagez un lieu depuis Google Maps ou Apple Maps vers CommaView, et l'accueil ouvre son aperçu d'itinéraire sur la carte du comma. Une adresse sans position ouvre la recherche avec l'adresse déjà saisie, et les liens courts sont d'abord suivis jusqu'au lieu.
- **Envoyer au comma.** Sous Démarrer, dans l'aperçu de l'itinéraire, quand le fork de votre comma a sa propre navigation qui accepte une destination : StarPilot, carrotpilot et la navigation (alpha) d'openpilot. Il demande d'abord, en disant ce que le fork fait à la conduite avec un itinéraire, avec ses réglages actuels (StarPilot peut ralentir pour les virages ; carrotpilot peut tourner tout seul), puis envoie le lieu, et le fork planifie son propre itinéraire. Là où la navigation (alpha) d'openpilot est désactivée, **Activer la navigation (alpha)** l'active ; là où le fork n'a rien pour calculer un itinéraire, **Envoyer votre clé Mapbox** place votre propre clé là où il en lit une. Terminer le trajet efface la destination du comma.
- **Envoyer chaque trajet à ce comma.** Un interrupteur sous Envoyer au comma, pour chaque comma : une fois que vous acceptez ce que le fork fait à la conduite, chaque trajet que vous lancez lui est envoyé et effacé quand il se termine. Si les réglages du fork en font plus sur la conduite par la suite, l'envoi se met en pause jusqu'à ce que vous acceptiez à nouveau.
- **Le guidage dans votre langue.** La carte de virage et la voix parlent allemand, espagnol, français, japonais, coréen, portugais, turc, ukrainien ou chinois simplifié, dans vos unités de distance. Les services d'itinéraire n'ont ni le thaï ni le chinois traditionnel, donc le guidage y reste en anglais, et Paramètres › Cartes et navigation le dit. Où allez-vous ? à la voix écoute dans la langue de l'application.
- **Un seul thème de carte pour toutes les cartes.** Paramètres › Cartes et navigation › Thème de carte règle désormais toutes les cartes que l'application dessine. Son nouveau choix, **Comme l'app**, est celui par défaut.

Envoyer une destination au comma demande le runtime `v0.0.63-beta`. Envoyer au comma n'a pas encore roulé sur chaque fork qu'il prend en charge ; dites-nous comment il se comporte sur le vôtre.

## La photo de votre voiture

Dans Paramètres de l'appareil, le crayon sur l'image de la voiture choisit une photo de votre propre voiture. Elle est enregistrée sur le comma, donc chaque téléphone associé affiche la même image, et chaque téléphone en garde une copie pour quand le comma n'est pas là. **Utiliser l'image de CommaView** revient à la nôtre.

- La changer demande que le comma soit connecté et ait le runtime `v0.0.63-beta`. Loin du comma, le crayon le dit.
- Une photo en paysage, de profil ou de trois quarts avant, avec toute la voiture dans le cadre, convient le mieux à la carte. Le menu le dit.
- La photo est enregistrée sans sa position ni les autres détails de l'appareil photo. Le comma la reconnaît par une empreinte de la voiture, donc votre VIN ne lui parvient jamais. Il garde les photos de 8 voitures au plus, et en refuse une nouvelle quand il manque de place pour les trajets.
- Oublier un comma sur un téléphone supprime la copie de ce téléphone.

## Un thème clair

Paramètres › Affichage › **Thème** : **Auto**, par défaut, est clair du lever au coucher du soleil là où se trouve votre comma, et sombre la nuit. **Comme le téléphone**, **Clair** et **Sombre** font ce qu'ils disent. Ce qui est dessiné par-dessus la vidéo et les cartes reste sombre dans les deux thèmes.

## openpilot 0.11.3 et sunnypilot 2026.003

- **openpilot 0.11.3 sur le comma four.** openpilot 0.11.3 a redessiné l'écran du comma four : un panneau latéral noir à gauche avec l'icône du conducteur, l'indicateur longitudinal et le volant, la caméra à sa droite. Live View suit désormais la version qu'exécute votre comma : un comma en 0.11.3 affiche le nouveau style et les versions antérieures gardent l'ancien.
- **sunnypilot 2026.003.** Sur la version la plus récente de sunnypilot, basée sur openpilot 0.11.3, le comma 3X n'a plus de bouton de mode expérimental, comme le propre écran de sunnypilot. Les versions antérieures de sunnypilot et les forks sur son ancien écran restent comme avant.

Aucun des deux n'a encore roulé avec CommaView. Le runtime est compilé et vérifié avec la nouvelle disposition d'openpilot 0.11.3.

## Aussi dans la 0.0.167

- **Garder la barre d'état.** Paramètres › Affichage › Garder la barre d'état affiche l'heure du téléphone au-dessus de Live View au lieu d'utiliser tout l'écran.
- **La mise à jour du runtime d'abord.** Quand votre comma a une mise à jour du runtime, sa carte passe avant Où allez-vous ? sur l'accueil.
- **Les nouvelles fonctionnalités sans Actualiser l'accès.** L'application récupère d'elle-même ce qui est activé pour votre compte, à la première ouverture après une mise à jour puis au plus toutes les 10 minutes.
- **L'association depuis l'écran du comma.** Sur un comma qui exécute le fork de sunnypilot de CommaView, Paramètres › CommaView sur le comma affiche un code à usage unique : scannez-le dans CommaView, ou tapez-le avec l'adresse du comma. Il fonctionne une fois, pendant 10 minutes. Avec le runtime `v0.0.63-beta`, le fork de sunnypilot de CommaView s'installe en tant que sunnypilot.
- **Les nombres comme votre langue les écrit** : « 1,2 GB » et « 1,2 km » en allemand, français, espagnol, portugais, turc et ukrainien. Il reste moins de mots anglais, et les traductions se lisent mieux.
- **Des images de voitures** pour 16 voitures plus récentes, et deux redessinées.
- **Les packs de superposition** peuvent dessiner le rapport engagé, utiliser leurs propres polices, suivre le thème de l'application et dessiner la courbure de la trajectoire. Le studio de packs fonctionne sur un téléphone.

## Accès anticipé

Les itinéraires de votre propre compte Mapbox (avec le trafic en direct), le direct vers X, Twitch, Kick et Facebook, Vidéo seule pour FrogPilot et KisaPilot, les réglages du fork, la création de packs de superposition et Surround restent derrière des options de fonctionnalité, pour un groupe restreint de testeurs. Si vous voulez aider à les tester, contactez-nous sur notre [Discord](https://discord.gg/UuMhz9K8ft) et préparez-vous à nous dire comment elles se comportent sur vos trajets.

## Comment mettre à jour

CommaView est en bêta sur invitation. Si vous en faites partie, l'application propose d'elle-même la 0.0.167. Mettez à jour CommaView, puis le runtime de votre comma depuis l'application, et redémarrez le comma quand elle le demande.

## Pour aller plus loin

- [Navigation](/fr/guides/navigation)
- [Quels forks d'openpilot fonctionnent avec CommaView](/fr/forks)
- [Les nouveautés](/fr/whats-new) de chaque version

CommaView est non officiel et n'est affilié ni à comma.ai, ni à sunnypilot, StarPilot, carrotpilot ou aux autres forks cités. C'est un logiciel en bêta et non un système de sécurité : ne le laissez jamais vous distraire de la conduite.
