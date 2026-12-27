---
title: "Afficher Live View dans le navigateur de votre voiture"
description: "Browser View · Votre téléphone transmet Live View par Wi-Fi local au navigateur compatible de la voiture. Rien à installer dans la voiture."
topic: screens
order: 2
kind: walkthrough
lede: "Votre téléphone transmet Live View par Wi-Fi local au navigateur compatible de la voiture. Rien à installer dans la voiture."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View fonctionne"
    text: "CommaView sur votre téléphone Android, iPhone ou iPad, associé à votre comma. Pas encore ? [Installer CommaView](/fr/guides/setup)."
  - title: "Un navigateur dans la voiture"
    text: "Une Tesla, une autre voiture avec un navigateur web, ou une tablette ou un ordinateur portable dans la voiture."
  - title: "Un seul réseau"
    text: "La voiture et votre comma sur le point d'accès de votre téléphone, ou sur tout réseau partagé par les trois."
howItWorks:
  - title: "Votre comma"
    text: "Envoie Live View à votre téléphone, comme d'habitude."
  - title: "Votre téléphone"
    text: "Sert l'image sous forme de page web, protégée par un code à huit chiffres."
    edge: "point d'accès"
  - title: "Le navigateur de la voiture"
    text: "Ouvre la page : 20 images par seconde, 720p ou 1080p, jusqu'à quatre navigateurs."
steps:
  - id: hotspot
    title: "Un seul réseau"
    body: |
      Dans les réglages Wi-Fi de la voiture, vérifiez que la voiture, le téléphone et le comma partagent le même réseau. [Se connecter en voiture sans Wi‑Fi domestique](/fr/guides/connect-in-the-car#step-network)
  - id: start
    title: "Démarrer Browser View depuis les Détails de Live View"
    body: |
      [Live View](/fr/guides/live-view#step-details) → **Détails** → **Browser View**

      Dans **Détails**, touchez **Browser View**. Lisez la carte du panneau qui s’ouvre, puis touchez **Démarrer** en bas.
    screen: live-view-browser-view
  - id: vpn
    title: "Attendez le lien court"
    body: |
      Laissez le téléphone configurer le certificat HTTPS local. Ouvrez **Détails** pour voir les adresses directes et l’état de la connexion.
    screen: live-view-browser-view-on
  - id: open
    title: "Taper le lien court dans le navigateur de la voiture"
    body: |
      La carte affiche un lien court avec votre code à huit chiffres, par exemple `commaview.app/48291374`. Tapez-le dans le navigateur de la voiture et touchez **Ouvrir**. Avec la voiture en ligne et CommaView connecté, la page trouve votre téléphone et ouvre Live View par une connexion sécurisée.
    warn: "**Pas d'Internet dans la voiture ?** Le lien court en a besoin. Utilisez plutôt l'adresse propre du téléphone : voyez [Pas d'Internet dans la voiture](#pas-dinternet-dans-la-voiture)."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "Ajouter la page aux favoris"
    body: |
      L'adresse de la page ne change pas : la prochaine fois, avec la voiture en ligne, ouvrez le favori au lieu de taper le lien court. Un nouveau code invalide le favori précédent.
check: "Vérifiez que l’image bouge. Consultez le nombre de navigateurs et la cadence dans **Détails**. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **Arrêter** met fin à Browser View."
fixes:
  - q: "« En attente du navigateur de la voiture » et rien ne s'ouvre"
    a: "Dans les réglages Wi-Fi de la voiture, vérifiez que la voiture, le téléphone et le comma partagent le même réseau. [Se connecter en voiture sans Wi‑Fi domestique](/fr/guides/connect-in-the-car#step-network)"
  - q: "« Activez le point d'accès de ce téléphone »"
    a: "Le téléphone n'est ni sur un Wi‑Fi ni sur un point d'accès que la voiture pourrait partager. L'adresse apparaît dans les 5 secondes après l'activation de l'un ou l'autre."
  - q: "Un avertissement qu'on ne peut pas passer"
    a: "Utilisez le lien court avec la voiture en ligne, ou l'image simple ([Pas d'Internet dans la voiture](#pas-dinternet-dans-la-voiture))."
  - q: "L'image s'arrête en marche avant"
    a: "La voiture peut suspendre l’affichage (`0 fps · hidden`). Précisez le modèle et la version du logiciel dans le rapport. [Envoyer un paquet d'assistance](/fr/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## Pas d'Internet dans la voiture

**Browser View** → **Détails**

Utilisez uniquement les adresses du téléphone. HTTPS peut afficher une alerte de certificat. HTTP fournit une image basique sans chiffrement. Réservez-le aux réseaux de confiance.

## Choix sur la carte

- **Image de Browser View : 720p ou 1080p.** Le 1080p est plus net, mais sollicite davantage le téléphone et le point d'accès. 720p tant que vous ne choisissez rien.
- **Démarrer avec Live View.** Browser View démarre à chaque ouverture de Live View. Arrêtez-le et il reste arrêté jusqu'à la prochaine ouverture de Live View.
- **Nouveau code.** Crée un nouveau code à huit chiffres, pour qu'une adresse vue par quelqu'un d'autre cesse de fonctionner. Ouvrez la nouvelle adresse dans la voiture.
- **Commandes dans la voiture.** Déplacez le menu en bas à droite en le faisant glisser. Fit affiche toute l’image, Fill peut rogner les bords. Masquez ou réaffichez les commandes et passez en plein écran si possible. Si les commandes sont actives, touchez deux fois l’image pour enregistrer un moment. [Enregistrer un trajet depuis Live View](/fr/guides/record#step-recording)
- **La caméra conducteur** s'affiche aussi dans la voiture tant que **Caméra cond.** est activé dans Live View.

## Pendant qu'il tourne

- **Sur Android, Browser View continue avec le téléphone verrouillé** ou dans une autre application. Sa notification indique « Affichage de Live View dans Browser View », et son **Arrêter** y met fin.
- **Sur iPhone et iPad, Browser View fonctionne tant que CommaView est à l'écran.** Pour qu'il continue avec le téléphone verrouillé ou dans une autre application, activez **Continuer écran éteint** dans Paramètres › Diffusion en direct : CommaView utilise alors la position du téléphone tant que Browser View fonctionne.
- **Quitter Live View y met fin**, comme au direct et aux copies en direct.
- Browser View reste muet. Une nouvelle diffusion ou copie en direct peut utiliser le [micro](/fr/guides/go-live#step-choices) choisi. [Si le son manque](/fr/guides/go-live#fixes), relancez cette diffusion ou copie avec le son sans fermer Browser View.

## Confidentialité et sécurité

- L'image ne va qu'aux navigateurs sur le point d'accès ou le Wi‑Fi de votre téléphone qui ont le code. Jamais par les données mobiles, et jamais par les serveurs de CommaView.
- Dix codes erronés en une minute depuis un appareil le bloquent pendant une minute, et un appareil qui regarde déjà continue.
- Pendant que Browser View tourne, votre téléphone envoie au service de compte de CommaView son code, ses ports et l'adresse privée du point d'accès ou du Wi‑Fi, pour que le lien court trouve votre téléphone. Toute personne qui a le code peut les voir, ainsi que le nom `commaview.app` de votre téléphone, pendant que Browser View tourne et jusqu'à 2 heures après un arrêt inattendu ; aucun ne permet d'ouvrir quoi que ce soit sans le point d'accès ou le Wi‑Fi de votre téléphone. Ils sont supprimés 30 jours après la dernière utilisation de Browser View. Le nom `commaview.app` de votre téléphone et la date de son dernier certificat restent tant que votre compte existe. Les certificats sont publics, donc ce nom reste dans les journaux Certificate Transparency ; il ne dit rien de vous, de votre voiture ni de votre comma. [La politique de confidentialité](/privacy) donne les détails.

## Questions

**Ai-je besoin d'un boîtier IA ou d'un nouveau système multimédia ?** Non. Browser View utilise le navigateur que votre voiture a déjà. Si votre voiture a plutôt CarPlay ou Android Auto, un [boîtier IA Android](/blog/android-ai-box-commaview) peut faire tourner CommaView sur l'écran de la voiture lui-même. [Faire tourner CommaView sur un boîtier IA Android](/fr/guides/ai-box)

**Est-ce que cela consomme mes données mobiles ?** L'image non : elle va du téléphone à la voiture par le point d'accès. La page du lien court et l'usage du point d'accès par la voiture elle-même, oui.

## Sécurité

Configurez Browser View garé, puis n'y touchez plus. Ne manipulez pas CommaView en conduisant : gardez les yeux sur la route et les mains sur le volant, comme openpilot le demande. Les alertes de votre comma et les instruments de votre voiture passent en premier. CommaView ne montre que ce que voit le comma.
