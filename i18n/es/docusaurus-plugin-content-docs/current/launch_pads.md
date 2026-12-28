---
slug: launch-pads
title: Launch Pads
description: Inicie el jugador local hacia un punto de destino.
---

:::info
Actualizado para Launch Pads 1.0.1.
:::

## Requisitos

Instala primero [ValenCommons](./valencommons/install).

## Instalar

1. Importa el archivo `.unitypackage` de Launch Pads en tu proyecto.
2. Busca `Packages/com.valenvrc.launchpads/Runtime/LaunchPad.prefab`.
3. Arrastra el prefab a la escena.
4. Mover **Target Point** a la zona de aterrizaje prevista.

| Ajuste | Función |
| --- | --- |
| Target Point | Fin previsto del lanzamiento. |
| Arc Height | Altura máxima añadida al arco. |
| Launch Duration | Tiempo de vuelo; los valores más bajos producen un lanzamiento más rápido. |
| Launch Sound | Sonido de lanzamiento local opcional. |

:::tip
Activa los gizmos en la vista Scene para previsualizar el arco calculado.
:::

:::note
Los jugadores pueden maniobrar en el aire, así que el punto de aterrizaje puede variar.
:::
