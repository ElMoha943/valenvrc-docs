---
slug: counter
title: Counter
description: Affiche une valeur non négative synchronisée avec des chiffres à sept segments.
---

:::info
Mise à jour pour Counter 1.1.0.
:::

## Prérequis

Installez d’abord [ValenCommons](./valencommons/install).

## Installer

1. Importez le fichier `.unitypackage` de Counter dans votre projet.
2. Repérez `Packages/com.valenvrc.counter/Runtime/7SegCounter.prefab`.
3. Faites glisser le prefab dans la scène.

## Paramètres

| Paramètre | Fonction |
| --- | --- |
| Instant Increment | Mise à jour immédiate de chaque chiffre. Lorsque désactivé, l'affichage compte vers la cible une étape par image. |
| Input Field | `TMP_InputField` lire par `UpdateValue()`. |
| Seven Seg Parents | Parent contenant les objets numériques. |

`UpdateValue()` bloque la valeur synchronisée de zéro à la plus grande valeur que les chiffres disponibles peuvent afficher. Dupliquer ou supprimer les enfants à chiffres pour changer cette plage, puis les garder dans l'ordre le moins significatif à la plus significative.
