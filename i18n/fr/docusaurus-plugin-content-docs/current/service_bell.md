---
slug: service-bell
title: Service Bell
description: Envoyez une alerte synchronisée au personnel sélectionné lorsque quelqu’un sonne.
---

:::info
Mise à jour pour Service Bell 1.3.0.
:::

## Prérequis

Installez d’abord [ValenCommons](./valencommons/install).

## Installer

1. Importez le fichier `.unitypackage` de Service Bell dans votre projet.
2. Repérez `Packages/com.valenvrc.service_bell/Runtime/ServiceBell.prefab`.
3. Faites glisser le prefab dans la scène.
4. Activer **Remote Notification** uniquement pour les utilisateurs qui devraient voir l'alerte du personnel, en utilisant un système de rôle tel que [Bouncer System](./bouncer-system/install) ou [Security Keypad](./security-keypad/install).

## Paramètres

| Paramètre | Fonction |
| --- | --- |
| Ring Cooldown | Délai commun entre deux sonneries, en secondes. |
| Ring Sound | Son émis quand la sonnerie est déclenchée. |
| On Cooldown Sound | Indication locale facultative pendant le délai d’attente. |
| Local Notification | Confirmation pour la personne qui sonne. |
| Remote Notification | Alerte montrée aux utilisateurs pour lesquels cet objet est actif. |

:::info
Modifiez l’interface de notification de l’objet enfant pour changer son texte ou son apparence. La sonnette ne gère pas les rôles.
:::
