---
slug: counter
title: Counter
description: Muestra un valor no negativo sincronizado con dígitos de siete segmentos.
---

:::info
Actualizado para Counter 1.1.0.
:::

## Requisitos

Instala primero [ValenCommons](./valencommons/install).

## Instalar

1. Importa el archivo `.unitypackage` de Counter en tu proyecto.
2. Busca `Packages/com.valenvrc.counter/Runtime/7SegCounter.prefab`.
3. Arrastra el prefab a la escena.

## Configuración

| Ajuste | Función |
| --- | --- |
| Instant Increment | Actualiza cada dígito inmediatamente. Cuando se desactiva, la pantalla cuenta hacia el objetivo un paso por marco. |
| Input Field | `TMP_InputField` leído por `UpdateValue()`. |
| Seven Seg Parents | Padre que contiene los objetos de dígito. |

`UpdateValue()` abraza el valor sincronizado desde cero hasta el valor más grande que los dígitos disponibles pueden mostrar. Duplicar o eliminar hijos de dígitos para cambiar ese rango, luego mantenerlos en orden menos significativo para el orden más significativo.
