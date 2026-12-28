---
slug: avatar-enforcer
title: Avatar Enforcer
description: Exiger un avatar configuré pendant qu'un utilisateur est dans le monde.
---

:::info
Mise à jour pour Avatar Enforcer 1.2.0.
:::

## Installer

1. Importez le fichier `.unitypackage` de Avatar Enforcer dans votre projet.
2. Repérez `Packages/com.valenvrc.avatar_enforcer/Runtime/AvatarEnforcer.prefab`.
3. Faites glisser le prefab dans la scène.
4. Attribuer le piédestal d'avatar qui contient l'avatar requis.

## Paramètres

| Paramètre | Fonction |
| --- | --- |
| Debug Mode | Imprime des messages diagnostiques supplémentaires. |
| Change On Join | Applique l'avatar de piédestal lorsque l'utilisateur local se joint. |
| Change On Avatar Change | Réapplique après que l'utilisateur local change d'avatar. |
| Change On Enable | S'applique lorsque le composant devient activé. |
| Master Bypass | Exempte le maître d'instance actuel. |
| Whitelist | Affichage exact des noms exemptés de l'exécution. |
| Pedestal | `VRCAvatarPedestal` qui définit l'avatar requis. |

Les noms d’affichage sont sensibles à la casse.
