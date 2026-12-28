---
slug: elevator
title: Elevator System
description: Configurez un ascenseur local avec des portes animées.
---

:::info
Mise à jour pour Elevator 1.0.1.
:::

## Prérequis

Installez d’abord [ValenCommons](./valencommons/install).

## Installer

1. Importez le fichier `.unitypackage` de Elevator dans votre projet.
2. Repérez `Packages/com.valenvrc.elevator/Runtime/Elevator System.prefab`.
3. Faites glisser le prefab dans la scène.
4. Dupliquer un plancher inclus et le déplacer au nouveau niveau.
5. Ajoutez le plancher au tableau **Floors** du Elevator System dans l'ordre des boutons.

Chaque étage nécessite un point de téléportation, un point pour le Canvas, un Animator de porte et une zone de détection enfant. Les boutons sont créés à l’exécution.

| Paramètre | Fonction |
| --- | --- |
| Debug Mode | Imprime des messages diagnostiques supplémentaires. |
| Floors | Destinations dans l’ordre. |
| New Floor Sound | Se joue à l’arrivée. |
| Door Sound | Joue quand une porte configurée s'ouvre ou se ferme. |
| Animation Duration | Retard entre la fermeture de la porte actuelle et le téléportage. |

Conservez le contenu de toile inclus et les références prefab à button de plancher assignées.
