---
slug: elevator
title: Elevator System
description: Configure un ascensor de teletransporte local con puertas de suelo animadas.
---

:::info
Actualizado para Elevator 1.0.1.
:::

## Requisitos

Instala primero [ValenCommons](./valencommons/install).

## Instalar

1. Importa el archivo `.unitypackage` de Elevator en tu proyecto.
2. Busca `Packages/com.valenvrc.elevator/Runtime/Elevator System.prefab`.
3. Arrastra el prefab a la escena.
4. Duplicar un piso incluido y moverlo al nuevo nivel.
5. Añadir el piso a la matriz **Floors** del Elevator System en orden de botón.

Cada planta necesita un punto de teletransporte, un punto para el Canvas, un Animator para la puerta y un trigger hijo. Los botones se crean en tiempo de ejecución.

| Ajuste | Función |
| --- | --- |
| Debug Mode | Imprime mensajes de diagnóstico adicionales. |
| Floors | Destinos en orden. |
| New Floor Sound | Se reproduce al llegar. |
| Door Sound | Se reproduce cuando se abre o se cierra una puerta configurada. |
| Animation Duration | Retraso entre el cierre de la puerta actual y el teletransporte. |

Mantenga el contenido de lienzo incluido y las referencias prefabricadas del botón de suelo asignadas.
