---
slug: launch-pads
title: Launch Pads
description: Lancez le joueur local vers un point cible.
---

:::info
Mise à jour pour Launch Pads 1.0.1.
:::

## Prérequis

Installez d’abord [ValenCommons](./valencommons/install).

## Installer

1. Importez le fichier `.unitypackage` de Launch Pads dans votre projet.
2. Repérez `Packages/com.valenvrc.launchpads/Runtime/LaunchPad.prefab`.
3. Faites glisser le prefab dans la scène.
4. Déplacer **Target Point** vers la zone d'atterrissage prévue.

| Paramètre | Fonction |
| --- | --- |
| Target Point | Fin prévue du lancement. |
| Arc Height | Hauteur maximale ajoutée à l'arc. |
| Launch Duration | Temps de vol; les valeurs inférieures produisent un lancement plus rapide. |
| Launch Sound | Son de lancement local en option. |

:::tip
Activez les gizmos de la vue Scene pour prévisualiser la trajectoire calculée.
:::

:::note
Les joueurs peuvent corriger leur trajectoire en vol. Le point d’arrivée peut donc varier.
:::
