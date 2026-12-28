---
slug: bonk
title: Bonk Stick
description: Téléportez un joueur proche en touchant la zone de sa tête avec l’objet tenu en main.
---

:::info
Mise à jour pour Bonk 1.1.2.
:::

## Prérequis

Installez d’abord [ValenCommons](./valencommons/install).

## Installer

1. Importez le fichier `.unitypackage` de Bonk dans votre projet.
2. Repérez `Packages/com.valenvrc.bonk/Runtime/Bonk.prefab`.
3. Faites glisser le prefab dans la scène.
4. Déplacez **Jail Point** à la destination des joueurs touchés.

## Paramètres

| Paramètre | Fonction |
| --- | --- |
| Jail Point | Destination de téléportation requise. |
| Bonk Sound | Son joué pour un coup enregistré. |
| Miss Sound | Son utilisé par le swing check. |
| Distance | Distance maximale entre la tête d'un joueur et **Hit Target**. |
| Hit Effect | Particules optionnelles jouées sur un coup enregistré. |
| Hit Target | Point de détection à la fin du modèle retenu. |

Si vous remplacez le modèle, alignez **Hit Target** sur l’extrémité qui frappe et gardez-le comme enfant pour qu’il suive l’objet. Le composant `PickupInvoke` transmet l’action d’utilisation à Bonk.
