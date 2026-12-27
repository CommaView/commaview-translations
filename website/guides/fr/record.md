---
title: "Créer un extrait d’un trajet"
description: "Une fois garé, choisissez une séquence encore disponible sur le comma et découpez-la sur votre téléphone."
topic: recordings
order: 1
kind: walkthrough
lede: "Une fois garé, choisissez une séquence encore disponible sur le comma et découpez-la sur votre téléphone. Vous pouvez le faire même sans [copie en direct](/fr/guides/live-copy)."
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "Trajets"
    body: "Garez-vous. Laissez le comma allumé et le téléphone jumelé sur son réseau. Ouvrez **Trajets**."
    screen: drives-list
  - id: start
    title: "Retrouver le trajet"
    body: "Choisissez le trajet par date et heure. Faites glisser le doigt sur la chronologie pour voir l’aperçu."
    screen: drive-editor
  - id: recording
    title: "Utiliser un moment enregistré"
    body: "Un passager peut toucher deux fois la vidéo dans [Live View](/fr/guides/live-view#step-controls) pour marquer un moment. Une fois garé, touchez un moment marqué **Gardé** dans le trajet pour créer un extrait autour de ce point."
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "Régler le début et la fin"
    body: "Aucun moment ? Allez à la scène et touchez **Nouvel extrait à …**. Faites glisser les poignées aux deux extrémités de la sélection. Pour inclure le HUD, limitez l’extrait à 10 minutes."
    screen: clip-trim
  - id: export
    title: "Exporter"
    body: "Si le journal manque, exportez la vidéo de la route seule si elle est encore disponible. Touchez **Exporter 1 extrait**. **Image** → Avec le HUD / Vidéo route seule\n\n**Fichiers** → Un fichier par extrait / Tous en un fichier\n\nJoints avec le HUD, les extraits peuvent venir d'au plus 12 minutes du trajet. Exportez un fichier par extrait, ou choisissez la vidéo route seule.\n\nPour lancer l’exportation, touchez **Exporter**."
    warn: "Un extrait avec HUD peut montrer l’habitacle. Si **Caméra conducteur** apparaît, cette option reprend le réglage de Live View. Désactivez-la avant l’export pour exclure l’habitacle."
    screen: clip-export
  - id: watch
    title: "Extraits"
    body: "Une fois l’export terminé, ouvrez **Trajets › Extraits** et touchez la vidéo. [Partager l’extrait](/fr/guides/export-share#step-actions)"
    screen: drives-clips
check: "La vidéo montre la séquence choisie."
fixes:
  - q: "Aucun trajet pour l'instant"
    a: "Si un filtre masque le trajet, touchez **Afficher tous les trajets**. Vérifiez la connexion et mettez à jour CommaView sur le comma si l’app le demande."
related: [export-share, live-copy, live-view]
---
