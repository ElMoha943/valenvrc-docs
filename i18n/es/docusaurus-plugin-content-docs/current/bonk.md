---
slug: bonk
title: Bonk Stick
description: Teletransporta a un jugador cercano al golpear la zona de su cabeza con el objeto.
---

:::info
Actualizado para Bonk 1.1.2.
:::

## Requisitos

Instala primero [ValenCommons](./valencommons/install).

## Instalar

1. Importa el archivo `.unitypackage` de Bonk en tu proyecto.
2. Busca `Packages/com.valenvrc.bonk/Runtime/Bonk.prefab`.
3. Arrastra el prefab a la escena.
4. Mueve **Jail Point** al destino de los jugadores golpeados.

## Configuración

| Ajuste | Función |
| --- | --- |
| Jail Point | Destino de teletransporte requerido. |
| Bonk Sound | Sonido jugado para un éxito registrado. |
| Miss Sound | Sonido usado por el swing check. |
| Distance | Distancia máxima entre la cabeza de un jugador y **Hit Target**. |
| Hit Effect | Partículas opcionales jugadas en un golpe registrado. |
| Hit Target | Punto de detección al final del modelo mantenido. |

Al cambiar el modelo, alinea **Hit Target** con el extremo de impacto y mantenlo como hijo del objeto para que se muevan juntos. El componente `PickupInvoke` envía la acción de uso a Bonk.
