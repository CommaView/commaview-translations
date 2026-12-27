---
title: "Débloquer une configuration qui s'arrête"
description: "Ce que signifient les messages de configuration de CommaView, dans l'ordre de la configuration : SSH, l'installation, puis l'association. Trouvez votre message et quoi faire."
topic: troubleshooting
order: 1
kind: fixes
lede: "Repérez le message affiché. Une nouvelle installation guidée utilise SSH. Si CommaView fonctionne déjà sur le comma, une invitation suffit pour associer le téléphone sans SSH."
parked: true
updated: 2026-12-26
needs:
  - title: "En position P"
    text: "La voiture en position P avec openpilot désengagé, et allumée : sans câble d'alimentation permanente, l'éteindre éteint aussi le comma."
  - title: "Un seul réseau"
    text: "Votre téléphone sur le même Wi‑Fi que le comma, ou sur son point d'accès. Un ordinateur portable qui joint le comma ne prouve pas que votre téléphone le peut."
steps:
  - id: read
    title: "Lire ce que dit la configuration, et copier les détails"
    body: |
      Quand l'installation échoue, la configuration dit ce qui n'a pas marché, si votre comma a été remis dans son état d'origine, et quoi faire. Trouvez cette phrase plus bas, sous [Si ça ne marche pas](#fixes).

      **Copier les détails** copie le rapport que lit l'assistance : la version de l'application, la version publiée, la dernière étape de l'installateur et toute sa sortie. Collez-le dans un e-mail à support@commaview.com quand le message le demande. Le rapport d’installation est distinct du dossier d’assistance.
    tabs:
      - label: "L'installation a échoué"
        body: "La configuration dit ce qui a échoué et propose **Copier les détails**."
      - label: "SSH a échoué"
        body: "Avant toute installation, la configuration dit pourquoi elle n'a pas pu accéder au comma, par exemple **Échec de l'authentification SSH**, et quoi vérifier."
  - id: address
    title: "Vérifier l'adresse du comma"
    body: |
      Le comma a une adresse différente sur chaque réseau : votre Wi‑Fi domestique, un point d'accès, un VPN. Utilisez celle du réseau où se trouve votre téléphone en ce moment. [Choisir votre comma](/fr/guides/setup#step-choose-comma)
  - id: pair-code
    title: "Associer avec un nouveau code"
    body: |
      Sur un téléphone associé, touchez [Afficher l'invitation](/fr/guides/another-phone#step-show-invitation) pour obtenir une nouvelle invitation.

      **Après une installation manuelle** — Saisissez les 12 caractères de l’invitation dans les 10 minutes, avant le redémarrage du comma. Les tirets sont facultatifs. Pour une nouvelle invitation, exécutez `/data/commaview/commaviewd phones screen-invite` sur le comma via SSH.
    screen: setup-manual-add
  - id: runs
    title: "Déjà installé ? Associez plutôt"
    body: |
      **Accueil** → [Ajouter un comma](/fr/guides/another-phone#step-add-comma) → **Saisir l'adresse et le code**

      [Associer une installation existante](/fr/guides/setup#step-choose-comma) — Utilisez l’invitation à 12 caractères de la configuration ou d’un téléphone associé. Pas d’invitation ? **Réinstaller ou réparer via SSH**
  - id: no-video
    title: "Installé et associé, mais pas de vidéo"
    body: |
      [Dans Live View : attendre, ou réessayer](/fr/guides/comma-not-found#step-live-view)
fixes:
  - q: "« Échec de l'authentification SSH. »"
    a: "Vérifiez que la clé CommaView est sur [GitHub](/fr/guides/setup#step-ssh-key) (titre quelconque) et que SSH est activé sur le comma. Si vous avez saisi votre nom d'utilisateur GitHub sur le comma avant d'ajouter la clé, supprimez-le et saisissez-le à nouveau, pour que le comma récupère de nouveau vos clés. **Réessayer** · [**Associer une installation existante**](#step-runs)"
  - q: "« Connexion refusée à 192.168.1.50:22. Vérifiez que SSH est activé sur votre comma. »"
    a: "Sur le comma, allez dans **Paramètres → Developer** et activez [SSH](/fr/guides/setup#step-comma-ssh)."
  - q: "« Délai de connexion dépassé vers … » ou « Aucune route vers … »"
    a: "Votre téléphone ne joint pas cette adresse. Vérifiez que votre téléphone est sur le même Wi‑Fi que le comma, ou sur son point d'accès, que le comma est réveillé (voiture allumée), et que l'adresse IP est celle du comma sur ce réseau."
  - q: "« Aucun comma trouvé à … Vérifiez l'adresse IP. »"
    a: "Rien n'a répondu à cette adresse. Vérifiez l'IP dans **Paramètres → Réseau** sur le comma."
  - q: "« L'identité SSH de ce comma a changé depuis sa dernière configuration. »"
    a: "Si vous avez réinitialisé ou reflashé le comma, relancez la configuration."
  - q: "« CommaView n'a pas pu créer sa clé SSH sur ce téléphone. Réessayez, ou utilisez votre propre clé SSH. »"
    a: "Touchez **Réessayer**, ou **Utiliser ma propre clé SSH** pour importer une paire de clés que vous avez déjà sur GitHub."
  - q: "« Installation en attente. »"
    a: "La voiture roulait, donc le comma a mis l'installation en attente au lieu d'interrompre le trajet. Mettez la voiture en position P avec openpilot désengagé, laissez-la allumée une minute ou deux, puis touchez **Terminer la configuration**. [Lancer l'installation sûre](/fr/guides/setup#step-safe-install)"
  - q: "« La voiture roule, donc l'installation n'a pas eu lieu. »"
    a: "Mettez la voiture en position P avec openpilot désengagé, puis réessayez."
  - q: "« Une autre installation, mise à jour ou réparation de CommaView est déjà en cours sur votre comma. »"
    a: "Attendez quelques minutes qu'elle se termine, puis réessayez."
  - q: "« Votre comma n'a pas pu télécharger CommaView. »"
    a: "Vérifiez que votre téléphone a accès à Internet même sur le Wi‑Fi du comma, ou connectez le comma à Internet. Réessayez."
  - q: "« Le téléchargement de CommaView est arrivé incomplet ou endommagé sur votre comma. »"
    a: "Réessayez. Si cela se reproduit, copiez les détails et envoyez-les à support@commaview.com."
  - q: "« Votre comma a manqué d'espace de stockage pendant l'installation. »"
    a: "Réessayez plus tard. Si cela se reproduit, copiez les détails et envoyez-les à support@commaview.com."
  - q: "« CommaView ne prend pas encore en charge le logiciel de conduite de votre comma. »"
    a: "Votre comma exécute un logiciel sur lequel CommaView ne peut pas s'installer. [Vérifiez avec quels forks il fonctionne](/fr/guides/forks). Pour demander le vôtre, copiez les détails et envoyez-les à support@commaview.com."
  - q: "« CommaView ne peut pas ajouter sa vue de façon sûre dans … »"
    a: "Votre fork fait partie de ceux que CommaView ne liste pas, et sa vérification a trouvé que son écran diffère là où CommaView s'y branche. Rien n'a été changé sur votre comma. Pour demander votre fork, copiez les détails et envoyez-les à support@commaview.com."
  - q: "« Le comma 3 n'est pas pris en charge »"
    a: "CommaView fonctionne avec le comma 3X et le comma four. La version d'openpilot du comma 3 est figée en amont et dessine son écran autrement, donc CommaView ne peut pas afficher ses surimpressions."
  - q: "« CommaView n'a pas démarré sur votre comma après l'installation. »"
    a: "Redémarrez votre comma, puis réessayez. Si cela se reproduit, copiez les détails et envoyez-les à support@commaview.com."
  - q: "« Échec de la vérification. Impossible de joindre l'API CommaView à 192.168.1.50:5002. »"
    a: "L'installation est terminée, mais votre téléphone ne joint pas le runtime. Vérifiez que votre téléphone est toujours sur le réseau du comma, puis réessayez."
  - q: "Le code d'association n'a pas pu être utilisé."
    a: "Le code a expiré, a déjà servi ou a été mal tapé. Obtenez-en un nouveau ([Associer avec un nouveau code](#step-pair-code))."
  - q: "« Échec de l'association : l'API du runtime CommaView était injoignable »"
    a: "Votre téléphone ne joint pas le comma à cette adresse. Vérifiez le point d'accès ou le réseau, puis réessayez."
  - q: "« CommaView ne démarrera pas tout seul après un redémarrage »"
    a: "CommaView est installé, mais rien ne le lance au démarrage de votre comma : le fichier `/data/continue.sh` de votre comma n'a pas de ligne `exec ./launch_openpilot.sh`. Une fois qu'il en a une, réinstallez CommaView."
related: [setup, comma-not-found, support-bundle]
---

## Nouvelle installation guidée

1. **SSH** · 22
2. **L'installation** : Le comma télécharge et installe le runtime. Si le téléchargement échoue, votre téléphone télécharge le runtime et l’envoie au comma pour installation. Lisez son résultat avant tout le reste.
3. **Le runtime**, port 5002 sur le comma : la configuration vérifie qu'il répond, puis s'associe à lui.
4. **Association**
5. **Live View** · 8200–8202

## Sécurité

Faites la configuration, les installations et le dépannage avec la voiture en position P et openpilot désengagé. Ne configurez jamais et ne manipulez jamais l'application en conduisant.
