---
title: "Vérifier votre téléchargement de CommaView"
description: "Assurez-vous que l'application CommaView téléchargée est exactement celle que nous avons publiée : comparez sa somme de contrôle SHA-256 avec celle de my.commaview.com, sur ordinateur ou téléphone."
topic: account
order: 4
kind: reference
lede: "my.commaview.com affiche une somme de contrôle SHA-256 à côté de chaque téléchargement : une empreinte du fichier. Si le fichier téléchargé a la même empreinte, c'est exactement le fichier que nous avons publié, rien n'a changé en route. C'est facultatif, et cela prend une minute."
updated: 2026-11-28
needs:
  - title: "La somme de contrôle de my.commaview.com"
    text: "Elle se trouve sous le bouton de téléchargement sur my.commaview.com, après **SHA-256** : 64 lettres et chiffres."
  - title: "Le fichier téléchargé"
    text: "En général dans **Téléchargements**, avec un nom comme `CommaView-1.2.3.apk` (une version de développement : `CommaView-Car-Test-…apk`)."
check: "La commande affiche **OK** (Mac, Linux) ou **True** (Windows), ou les deux sommes de contrôle sont identiques, caractère pour caractère. Installez-la ensuite : [Installer CommaView](/guides/setup)."
fixes:
  - q: "Elles ne correspondent pas"
    a: "N'installez pas ce fichier. Supprimez-le, téléchargez-le à nouveau depuis [my.commaview.com](https://my.commaview.com) et vérifiez encore. Vérifiez que la version dans le nom du fichier est celle affichée sur la page. Si cela ne correspond toujours pas, écrivez-nous depuis **Feedback** sur my.commaview.com."
  - q: "« No such file » ou « cannot find path »"
    a: "Le fichier n'est pas là où la commande le cherche, ou porte un autre nom (un deuxième téléchargement peut s'appeler `CommaView-1.2.3 (1).apk`). Utilisez le nom exact du fichier, ou faites glisser le fichier dans la fenêtre du terminal pour saisir son chemin."
  - q: "Est-ce obligatoire ?"
    a: "Non. Android n'installe par-dessus un CommaView antérieur que des applications signées avec notre clé, et l'application vérifie la somme de contrôle de chaque mise à jour qu'elle télécharge elle-même avant de proposer de l'installer. Vérifier le premier téléchargement à la main, c'est pour qui veut en être sûr."
related: [releases, setup]
---

## Sur un Mac

Ouvrez **Terminal** (dans Applications › Utilitaires). Tapez ceci, avec le nom de votre fichier et la somme de contrôle de my.commaview.com, puis appuyez sur la touche Retour :

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

La commande affiche la somme de contrôle et le nom du fichier. Comparez-la avec celle de my.commaview.com. Ou laissez le Mac les comparer : mettez la somme de contrôle de my.commaview.com à la place de `<somme>`, et la commande affiche `CommaView-1.2.3.apk: OK` quand elles correspondent.

```sh
echo "<somme>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## Sous Linux

Dans un terminal :

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

Ou, pour qu'il compare à votre place (il affiche `OK`) :

```sh
echo "<somme>  CommaView-1.2.3.apk" | sha256sum -c
```

## Sous Windows

Ouvrez **PowerShell** (cherchez-le depuis Démarrer). Puis :

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

La somme de contrôle s'affiche en majuscules : ce n'est pas grave, les majuscules ne comptent pas. Ou, pour qu'il compare à votre place (il affiche `True`) :

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<somme>"
```

## Sur un téléphone Android

Android n'a pas d'outil de somme de contrôle intégré. Une application de somme de contrôle de Google Play (cherchez « hash checker » ou « checksum ») s'en charge : ouvrez-y l'APK, choisissez **SHA-256** et collez la somme de contrôle de my.commaview.com pour comparer.

Sur le téléphone, vous pouvez vous en passer : l'application vérifie elle-même chaque mise à jour, et [Comment se font les versions de CommaView](/guides/releases#signed-and-matched) explique comment les versions sont signées.
