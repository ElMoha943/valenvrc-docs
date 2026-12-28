---
sidebar_position: 0
slug: /
title: Bienvenue
description: Documentation des assets et systèmes ValenVRC maintenue par la communauté.
---
Documentation des assets et systèmes ValenVRC maintenue par la communauté.

## Premiers pas

Ces étapes et prérequis sont communs à mes assets.

### Exigences en matière de connaissances

Pour installer et modifier les assets, vous devez connaître les bases de l’éditeur Unity et de son interface.

Recherchez les paquets installés sous `Packages/` dans la fenêtre Project de Unity.

![Dossier des paquets](/img/docs/welcome/packages-folder.png)

Si un paquet manque, cliquez sur l’œil en haut à droite de la fenêtre Project et activez **Show Hidden Packages**.

![Afficher les paquets masqués](/img/docs/welcome/show-hidden-packages.png)

La plupart des prefabs se trouvent dans le dossier `Runtime/` du paquet.

### Exigences relatives à l'installation

- Vérifiez les versions compatibles de Unity et du SDK VRChat Worlds sur la page d’installation de chaque asset.
- La plupart des assets nécessitent [ValenCommons](./valencommons/install).

### Mise à jour à partir d'une ancienne version

Sauvegardez votre projet et examinez les notes de sortie avant de supprimer les fichiers. Une installation propre préserve généralement les paramètres de la scène, mais les changements de rupture peuvent nécessiter une reconfiguration.

1. Pour une ancienne installation dans `Assets/ValeStuff`, supprimez l’ancien dossier **Public Scripts** et celui de l’asset à mettre à jour.
2. Supprimer l'ancien dossier de paquetage.
3. Réinstaller ValenCommons et toutes les autres dépendances, puis installer le nouveau paquet.

:::tip
La [gestion sémantique des versions](https://semver.org/) permet de repérer les mises à jour susceptibles d’introduire des incompatibilités.
:::

### Activation des licences

Pour les assets payants, retrouvez votre clé de licence sur Jinxxy ou Gumroad et ouvrez `valenvrc/LicenseManager` dans Unity.

![menu de la barre supérieure](/img/docs/welcome/topbar-menu.png)

Si nécessaire, connectez-vous dans le panneau de contrôle VRChat. Vérifiez votre compte, sélectionnez **Store** et **Product**, saisissez votre clé et cliquez sur **Verify License**.

![Gestionnaire de licences](/img/docs/welcome/license-manager.png)

:::warning
Les licences sont liées au premier compte VRChat utilisé pour l’activation et ne sont pas transférables.
:::

:::note
Utilisez la clé Jinxxy complète.
:::

***

## Contribution

Pour proposer une correction ou une traduction, suivez les consignes du [dépôt GitHub](https://github.com/ElMoha943/valenvrc-docs), testez en local et ouvrez une pull request.

## Assistance

Demandez du soutien sur [Discord](https://discord.gg/MyVeCdx6QE). Veuillez éviter les messages directs et les demandes d'amis.

L’assistance est bénévole et limitée à l’asset lui-même. Elle ne couvre pas les problèmes généraux de Unity.

L’assistance est réservée aux clients vérifiés. Si vous avez acheté un monde ou un prefab contenant un asset, contactez son créateur.
