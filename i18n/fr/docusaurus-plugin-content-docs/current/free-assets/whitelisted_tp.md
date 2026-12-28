---
slug: whitelisted-tp
title: Whitelisted TP
description: Configurer une interaction libre ou déclencher un téléport avec une liste de noms optionnelle.
---

:::info
Mise à jour pour Whitelisted TP 1.3.0.
:::

1. Ajouter **Whitelisted TP** de la [catalogue VPM de Valen](https://valenvrc.com/).
2. Repérez `Packages/com.valenvrc.whitelistedtp/Runtime`.
3. Choisissez `WhitelistedTP.prefab` pour une interaction ou `WhitelistedTPTrigger.prefab` pour une zone de déclenchement.
4. Déplacer **Destination** vers la position cible.

| Paramètre | Fonction |
| --- | --- |
| Use Whitelist | Nécessite un nom d'affichage autorisé ou un contournement activé. |
| Whitelist | Noms d’affichage autorisés, en respectant la casse. |
| Master Bypass | Permet le maître d'instance actuel. |
| Owner Bypass | Autorise le propriétaire réseau du GameObject de téléportation. Le propriétaire de l’instance n’est pas vérifié. |
| Destination | Position et rotation appliquées au joueur local. |

Pour une interaction personnalisée, placez `WhitelistedTP` sur un objet avec un collider. Pour une zone, utilisez `WhitelistedTPTrigger` avec un collder de déclenchement.
