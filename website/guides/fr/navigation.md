---
title: "Naviguer avec CommaView"
description: "Itinéraires avec votre propre clé Stadia Maps ou Mapbox, prochaine manœuvre, annonces vocales et chevrons dans votre voie dans Live View, et le lieu envoyé à la navigation de votre comma."
topic: navigation
order: 1
kind: walkthrough
lede: "La **navigation** vous guide vers un lieu dans Live View. Cherchez-le depuis l'accueil avec **Où allez-vous ?**, ou partagez-le depuis Google Maps ou Apple Maps, choisissez un itinéraire et touchez **Démarrer**. Suivez ensuite la prochaine manœuvre, les annonces vocales dans votre langue et les chevrons que CommaView peint dans votre voie, avec la carte à côté de la vidéo ou dans un coin de celle-ci. Les itinéraires viennent de Stadia Maps, ou de Mapbox avec le trafic en direct, avec votre propre clé, chiffrée sur votre téléphone. **Envoyer au comma** transmet le lieu à la navigation de votre fork. Le guidage est uniquement affiché et ne contrôle jamais la voiture."
parked: true
updated: 2026-12-26
needs:
  - title: "Connecté"
    text: "CommaView 0.0.167 ou ultérieur, connecté avec votre compte bêta. La navigation n'est pas proposée hors connexion."
  - title: "Une clé Stadia Maps ou un jeton Mapbox"
    text: "De votre propre compte Stadia Maps ou Mapbox. Les itinéraires sont demandés sous votre compte et ses conditions."
  - title: "Position du véhicule activée"
    text: "Le guidage suit le GPS de votre comma. Activez **Position du véhicule** pour votre comma sur l'accueil."
  - title: "Internet sur votre téléphone"
    text: "Pour les recherches et les itinéraires. Ils passent par les données mobiles quand le Wi‑Fi du comma n'a pas Internet."
howItWorks:
  - title: "Où allez-vous ?"
    text: "**Cartes ouvertes** → Photon · Mapbox → Mapbox Search Box"
    edge: "votre clé"
  - title: "Stadia Maps ou Mapbox"
    text: "Calcule les itinéraires, demandés par votre téléphone avec votre clé : ceux de Mapbox avec le trafic en direct. Rien ne passe par CommaView."
  - title: "Live View"
    text: "Vous guide depuis la position de votre comma : la prochaine manœuvre, les chevrons dans votre voie, la carte et les annonces vocales."
steps:
  - id: open
    title: "Ouvrir Cartes et navigation"
    body: |
      Touchez **Paramètres**, puis **Cartes et navigation**. Mettez le trajet en pause pour comparer les dispositions de la carte. Seul l’aperçu est concerné.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Cartes et navigation**."
  - id: get-key
    title: "Choisir Stadia Maps ou Mapbox, et obtenir une clé"
    body: |
      **Fournisseur de cartes** · Choisissez les cartes ouvertes pour Stadia. Si votre compte et votre appareil prennent en charge Mapbox, ce choix change à la fois la carte, la recherche et les itinéraires.
    tabs:
      - label: "Stadia Maps"
        body: |
          Sous **Votre clé Stadia Maps**, **Clé API** indique **Non ajoutée**. Touchez **Obtenir une clé Stadia Maps** : cela ouvre l'inscription de Stadia dans votre navigateur. Inscrivez-vous, puis copiez votre clé API depuis votre tableau de bord Stadia Maps.
      - label: "Mapbox"
        body: |
          Copiez un jeton public depuis account.mapbox.com. Un **Jeton public (pk.)** sert aux itinéraires ici, et à la navigation d'openpilot et de carrot sur votre comma. Seule la navigation de StarPilot sur votre comma nécessite le jeton secret facultatif (sk.). Ses droits doivent inclure Directions.
        note: "**Votre compte Mapbox** ouvre account.mapbox.com, pour les jetons, l'usage et la facturation."
  - id: add-key
    title: "La coller, puis Vérifier et enregistrer"
    body: |
      **Coller** → **Vérifier et enregistrer** → •••• e1f0
    tabs:
      - label: "Stadia Maps"
        body: |
          **Votre clé Stadia Maps** → **Ajouter**. **Vérification auprès de Stadia Maps…**, puis **Clé API** affiche votre clé masquée. **Itinéraires selon le trafic** · Cette option consomme des crédits supplémentaires à chaque calcul ou recalcul. Vérifiez votre forfait.
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "**Votre clé API Stadia Maps**, masquée."
          - target: paste
            text: "**Coller** depuis le presse-papiers."
          - target: check-and-save
            text: "**Vérifier et enregistrer**."
      - label: "Mapbox"
        body: |
          **Jeton public (pk.)** · Confirmez uniquement si vous acceptez de transmettre vos recherches, position approximative, itinéraires et demandes de cartes à Mapbox. **Utiliser Mapbox**. **Mise à jour automatique du trafic** · Vérifier le trafic et chercher des itinéraires plus rapides toutes les 5 minutes pendant le guidage. Chaque vérification envoie une requête à Mapbox Directions.
  - id: where-to
    title: "Toucher Où allez-vous ? sur l'accueil"
    body: |
      Garé, touchez **Où allez-vous ?** sur l'accueil, sous la carte de votre comma. Tapez un lieu ou une adresse, ou touchez le micro pour le dire, dans la langue de l'app : « emmène-moi au travail » fonctionne, tout comme « take me to work ». Une fois enregistrés, **Domicile** et **Travail** sont à un toucher sur la carte.

      Dans Google Maps ou Apple Maps, partagez un lieu et choisissez **Naviguer avec CommaView** (**CommaView** sur iPhone et iPad). Son aperçu d'itinéraire s'ouvre sur l'accueil, sur la carte de votre comma ; une adresse sans position ouvre la recherche avec l'adresse déjà saisie. Les liens courts (maps.app.goo.gl) sont d'abord suivis jusqu'au lieu.
    screen: home-where-to
    pins:
      - target: search
        text: "**Où allez-vous ?** ouvre la recherche."
      - target: voice
        text: "**Où allez-vous ? par la voix**."
      - target: home-chip
        text: "**Domicile**, une fois enregistré."
  - id: pick
    title: "Choisir le lieu"
    body: |
      Les résultats sont près de votre comma, chacun avec son adresse et sa distance, puis viennent vos lieux enregistrés et récents. Touchez celui que vous voulez.

      Vérifiez que le repère correspond à l’adresse. Agrandissez la carte si besoin, comparez les durées et choisissez un itinéraire. **Agrandir la carte**
    note: "La saisie est désactivée quand la voiture roule : « La saisie est désactivée quand la voiture roule. Utilisez la voix ou un lieu enregistré. »"
  - id: start
    title: "Choisir un itinéraire et toucher Démarrer"
    body: |
      **Démarrer** → Live View. **Enregistrer les cartes de ce trajet** · Gérez ces sections dans Cartes hors ligne.

      Pour la recherche standard, **Enregistrer comme domicile** et **Enregistrer comme travail** gardent le lieu à un toucher sur l'accueil. Pour les résultats Mapbox, ces boutons enregistrent uniquement les termes de recherche. Sélectionnez à nouveau un résultat la prochaine fois.
  - id: follow
    title: "Le suivre dans Live View"
    body: |
      Au départ, Live View affiche le prochain virage. Le réglage du haut-parleur reste valable pour les prochains trajets. En cas d’arrêt involontaire, vous avez huit secondes pour reprendre. **Trajet terminé** → **Reprendre**

      Touchez la carte standard pour voir tout l’itinéraire en bleu. Un repère indique la destination si elle est visible. Touchez **Recentrer** ou attendez dix secondes pour suivre à nouveau la voiture au contour bleu.

      Mapbox · **Autres itinéraires** → **Choisir cet itinéraire** / **Garder**. **Ajouter un arrêt** → **Gérer l’arrêt** → **Remplacer l’arrêt** / **Retirer l’arrêt**. Sur Mapbox, les tronçons orange signalent des ralentissements. Touchez le retard pour consulter le détail du trafic et la dernière estimation. L’absence de données ne garantit pas une circulation fluide.

      À l’approche de la destination, touchez **Stationnement** ou **Recharge** pour afficher des lieux numérotés sur la carte. Chaque recherche peut utiliser jusqu’à sept requêtes sur votre compte Mapbox. Comparez le temps de trajet en voiture jusqu’à chaque lieu et la distance à pied jusqu’à la destination initiale. La distance à vol d’oiseau est indiquée séparément. Vérifiez la disponibilité et la compatibilité de la prise.

      Choisissez un lieu et confirmez **Itinéraire vers …** pour modifier la destination dans l’app. **Après le stationnement** affiche la destination initiale. Touchez **Annuler** pendant le guidage pour la rétablir. L’app ne mémorise pas le lieu temporaire et ne l’envoie pas à votre comma.
    tabs:
      - label: "Écran CommaView"
        body: |
          Avec **Écran de conduite** réglé sur celui de CommaView, les chevrons montrent le chemin dans votre voie et en travers de la sortie, et avec **Carte de Live View** réglée sur **Dans le coin**, la carte se place dans le coin de la vidéo, pour que la route garde toute la largeur.
      - label: "Téléphone"
        body: |
          En mode portrait, la carte se trouve sous la vidéo et la prochaine manœuvre se superpose à la carte.
      - label: "Écran de voiture"
        body: |
          Faites glisser la séparation pour redimensionner la carte. Dans le coin, le guidage peut remplacer la caméra du conducteur. Réactivez-la lors du partage.
    warn: "Préparez le trajet garé. Ne manipulez pas CommaView en conduisant : la prochaine manœuvre et la voix sont là pour que vous n'ayez pas à le faire, et les alertes d'openpilot et de votre voiture passent en premier."
  - id: send
    title: "Envoyer le lieu à votre comma, si votre fork en accepte un"
    body: |
      Sous **Démarrer**, l'aperçu de l'itinéraire propose **Envoyer au comma** pour les forks dont la navigation accepte une destination : StarPilot, carrotpilot, et la navigation (alpha) d'openpilot, avec celle de sunnypilot qui en découle. Les autres forks ne l'affichent pas. Les résultats temporaires de Mapbox ne peuvent pas être envoyés, même automatiquement.

      Touchez-le. CommaView demande d'abord et dit ce que le fork change à la conduite avec ses réglages actuels, comme ralentir dans les virages. Touchez **Envoyer** : « Envoyé à votre comma. StarPilot y planifie son propre itinéraire. » Le fork calcule l'itinéraire avec son propre service : son itinéraire peut donc différer de celui de CommaView. **Effacer du comma** le retire, et terminer le trajet le retire aussi.

      Quand le fork n'a encore rien pour calculer un itinéraire, **Envoyer votre clé Mapbox** met votre propre jeton Mapbox sur le comma, là où le fork en lit un : le jeton secret (sk.) pour StarPilot, le public (pk.) pour la navigation d'openpilot et de carrot. Il reste sur le comma jusqu'à ce que vous l'effaciez. Quand la navigation (alpha) d'openpilot est désactivée, **Activer la navigation (alpha)** l'active.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Envoyer**."
    note: "**Envoyer chaque trajet à ce comma**, sous Envoyer au comma, envoie les destinations compatibles quand vous touchez Démarrer. Il se met en pause tout seul si les réglages de conduite du fork changent, jusqu'à ce que vous donniez à nouveau votre accord."
check: "**Démarrer** → Live View · Couper la voix du guidage / Réactiver la voix du guidage"
fixes:
  - q: "Ajoutez votre clé Stadia Maps pour rechercher des destinations avec les cartes ouvertes."
    a: "[Choisir Stadia Maps ou Mapbox, et obtenir une clé](#step-get-key). Mapbox · Ajoutez votre jeton public Mapbox (pk.) pour rechercher des destinations."
  - q: "« Stadia Maps n'a pas accepté cette clé (401). Vérifiez qu'elle est copiée en entier depuis votre tableau de bord. »"
    a: "Copiez à nouveau la clé en entier depuis votre tableau de bord Stadia Maps, et collez-la encore une fois."
  - q: "« Ce n'est pas une clé Stadia Maps. »"
    a: "Ce que vous avez collé n'a pas la forme d'une clé API, donc rien n'a été envoyé. Copiez la clé API depuis votre tableau de bord Stadia Maps : des lettres, des chiffres et des tirets."
  - q: "« Stadia Maps a refusé cette clé (403) : son forfait n'inclut peut-être pas les itinéraires. »"
    a: "Vérifiez votre forfait dans votre tableau de bord Stadia Maps."
  - q: "« Votre clé Stadia Maps a dépassé sa limite (429) »"
    a: "Ses crédits du mois sont épuisés, ou elle a fait trop de demandes à l'instant. Vérifiez-la dans votre tableau de bord Stadia Maps. L'application ne l'utilise plus pendant cinq minutes."
  - q: "« Impossible de joindre Stadia Maps pour vérifier la clé. Vérifiez la connexion Internet de ce téléphone et réessayez. »"
    a: "Votre téléphone n'a pas Internet pour l'instant. Réessayez avec les données mobiles ou un Wi‑Fi qui accède à Internet."
  - q: "« Mapbox n'a pas accepté cette clé (401). Vérifiez qu'elle est copiée en entier depuis votre compte Mapbox et que ses droits incluent Directions. »"
    a: "Copiez à nouveau le jeton en entier depuis account.mapbox.com, et vérifiez que ses droits incluent Directions."
  - q: "« Ce n'est pas un jeton d'accès Mapbox. »"
    a: "Les jetons Mapbox commencent par pk. (public) ou sk. (secret). Copiez-en un depuis votre compte Mapbox."
  - q: "« Votre clé Mapbox a dépassé sa limite (429) »"
    a: "Elle a fait trop de demandes, ou l'usage du compte est épuisé. Vérifiez-la sur account.mapbox.com."
  - q: "« StarPilot a besoin d'un jeton secret Mapbox (sk.). »"
    a: "Dans Paramètres › Cartes et navigation, touchez **Modifier** à côté de **Jetons Mapbox**. Ajoutez le jeton sous **Jeton secret (sk.), facultatif**, touchez **Vérifier et enregistrer** puis à nouveau **Envoyer votre clé Mapbox**."
  - q: "« Votre clé Mapbox est sur votre comma. Redémarrez le comma pour l'utiliser. »"
    a: "Le fork lit la clé au démarrage. Redémarrez le comma, garé, puis envoyez à nouveau le lieu."
  - q: "Il n'y a pas de **Où allez-vous ?** sur l'accueil"
    a: "La navigation est réservée aux membres connectés depuis CommaView 0.0.167. Déconnecté, ou avec un pass qui ne se vérifie pas, elle n'est pas proposée. Elle est désactivée en Chine continentale."
  - q: "La carte indique « Position du véhicule désactivée »"
    a: "Le guidage a besoin de la position de votre comma. Activez **Position du véhicule** pour ce comma sur l'accueil."
  - q: "La carte indique « En attente du GPS »"
    a: "Le guidage démarre avec la première position de votre comma. Laissez-lui un instant sous un ciel dégagé."
  - q: "« C'est trop loin pour un seul trajet »"
    a: "La navigation calcule des itinéraires vers des lieux jusqu'à 1 500 km (930 miles). Choisissez une étape en chemin, puis repartez de là."
  - q: "**Envoyer au comma** n'est pas là"
    a: "Il n'apparaît que dans l'aperçu de l'itinéraire, et seulement pour un fork dont la navigation accepte une destination : StarPilot, carrotpilot, ou la navigation (alpha) d'openpilot ou de sunnypilot. Les résultats temporaires de Mapbox ne peuvent pas être envoyés, même automatiquement."
  - q: "« Impossible de joindre votre comma pour lui envoyer ce trajet. »"
    a: "Connectez ce téléphone au même réseau que votre comma, puis touchez **Réessayer**. [Mettre le téléphone et le comma sur un même réseau](/fr/guides/connect-in-the-car#step-network)"
  - q: "« La navigation (alpha) d'openpilot est désactivée sur votre comma. »"
    a: "Touchez **Activer la navigation (alpha)**, garé. Sur les versions publiées qui la désactivent à chaque démarrage, elle ne peut pas encore rester activée."
related: [live-view, car-screens, overlays]
---

## La carte dans Live View

**Paramètres › Cartes et navigation › Carte de Live View** choisit où elle s'affiche :

- **Automatique** · **À côté de la vidéo** · **Sous la vidéo** · **Dans le coin**. À côté de la vidéo si la hauteur est insuffisante. **Réinitialiser les dimensions de la carte**
- [CommaView](/fr/guides/overlays#step-display) · Seul l’écran CommaView peut afficher la carte dans le coin. Sous **Disposition**, choisissez **Taille de la carte en coin**. Avec **Adaptative**, la carte s’agrandit à l’approche d’un virage. **Compacte** / **Adaptative** / **Agrandie**
- Touchez ⓘ sur la carte en coin pour voir les sources. Si le bouton manque de place, ouvrez **Détails** → **Crédits de la carte**.
- **Thème de carte** : **Comme l'app** (par défaut : clair quand CommaView est clair, sombre quand il est sombre), **Auto** (clair du lever au coucher du soleil là où est votre comma), **Comme le téléphone**, **Clair** ou **Sombre**. Il s'applique à toutes les cartes : celle de Live View, la carte de position de l'accueil, **Position du véhicule** et l'aperçu de l'itinéraire.

## Guidage vocal et vos lieux

- **Dans votre langue** : la prochaine manœuvre et la voix suivent la langue de l'app, en allemand, espagnol, français, japonais, coréen, portugais, turc, ukrainien ou chinois simplifié. Les services d'itinéraires n'ont pas encore le thaï ni le chinois traditionnel : le guidage y reste donc en anglais. Un téléphone sans voix de synthèse vocale pour la langue parle avec sa voix anglaise ; la page explique comment en ajouter une.
- **Vos lieux** : **Domicile** et **Travail**, et **Lieux récents**, gardés sur ce téléphone. **Effacer** retire les lieux récents.

## Téléchargements

**Cartes hors ligne** → **Ajouter une carte**. Les téléchargements sont conservés si vous changez de fournisseur. Live View utilise les cartes du fournisseur choisi. La recherche et les nouveaux itinéraires nécessitent Internet. Les cartes ouvertes enregistrées restent visibles sans clé. Le recalcul nécessite Internet. Rouvrez l’application pour reprendre les téléchargements en arrière-plan. Le plafond mobile est réinitialisé le premier du mois.

- **Cartes ouvertes** · **Région entière** / **Choisir sur la carte** → **Vue d’ensemble** / **Détail des rues**. Routes locales et libellés selon disponibilité. Le téléchargement des grandes régions peut prendre des heures. Espace insuffisant. Sélectionnez une zone plus petite ou libérez de l’espace.
- Mapbox · Faites glisser la carte et ajustez le zoom pour cadrer la zone à enregistrer. Les téléchargements Mapbox utilisent votre jeton public et sont décomptés du quota hors ligne de votre compte. Les ressources partagées peuvent modifier la taille. **Limite Mapbox atteinte** → **Choisir une zone plus petite**
- **Cartes hors ligne** → **Pause** / **Reprendre** / **Mettre à jour la carte** / **Supprimer la carte**. **Limitations de vitesse hors ligne** · Ajoutez un pays ou un État américain. Les cartes téléchargées fournissent automatiquement les limitations de vitesse quand la position de votre comma est activée.
- **Cartes automatiques** → **Près de votre véhicule** / **Le long du trajet en cours**. Pendant cette session, la vue en direct utilise la position du véhicule pour télécharger jusqu’à six zones. Seules les cartes automatiques sont remplacées.
- **Préférences de téléchargement** → **Wi-Fi uniquement** / **Wi-Fi ou données mobiles**. **Cartes automatiques · Plafond mensuel de données mobiles** · Estimation pour les deux fournisseurs. Les transferts en cours et le trafic réseau peuvent augmenter la consommation. Plafond atteint · Wi-Fi uniquement.

## Confidentialité

Votre clé Stadia Maps et vos jetons Mapbox sont gardés sur ce téléphone, chiffrés, et ne sont jamais journalisés ni mis dans un paquet d'assistance. Les itinéraires vont de votre téléphone à Stadia Maps ou à Mapbox avec eux ; rien ne va au service de compte de CommaView. La recherche standard utilise Photon près de votre comma. Avec **Mapbox**, les recherches passent par Mapbox Search Box. Mapbox reçoit les termes de recherche et la position à proximité pour Search Box, ainsi que les demandes de cartes. Pour **Stationnement** et **Recharge**, Mapbox reçoit la catégorie et les coordonnées de la destination initiale. Le trajet en voiture utilise la position actuelle et le lieu proposé, le trajet à pied utilise ce lieu et la destination initiale. Effacer votre clé, ou vous déconnecter, la retire du téléphone. Supprimez séparément sur le comma tout jeton que vous lui avez envoyé.

## Sécurité

Préparez un trajet garé, et laissez la prochaine manœuvre et la voix vous guider. Le guidage sur le téléphone ne commande ni la direction ni le freinage. Si vous envoyez une destination à votre comma, votre fork peut ralentir avant les virages. Ne manipulez pas CommaView en conduisant : gardez les yeux sur la route et les mains sur le volant, comme openpilot le demande.
