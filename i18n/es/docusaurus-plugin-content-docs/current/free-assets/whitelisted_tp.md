---
slug: whitelisted-tp
title: Whitelisted TP
description: Configure una interacción libre o active el teletransporte con una lista de nombres opcional.
---

:::info
Actualizado para Whitelisted TP 1.3.0.
:::

1. Añadir **Whitelisted TP** del [catálogo VPM de Valen](https://valenvrc.com/).
2. Busca `Packages/com.valenvrc.whitelistedtp/Runtime`.
3. Elija `WhitelistedTP.prefab` para una interacción o `WhitelistedTPTrigger.prefab` para un área de disparo.
4. Mueva **Destination** a la posición de destino.

| Ajuste | Función |
| --- | --- |
| Use Whitelist | Requiere un nombre de visualización permitido o bypass habilitado. |
| Whitelist | Nombres visibles autorizados, respetando mayúsculas y minúsculas. |
| Master Bypass | Permite el maestro de instancia actual. |
| Owner Bypass | Permite el acceso al propietario de red del GameObject de teletransporte. No comprueba quién es el propietario de la instancia. |
| Destination | Posición y rotación aplicada al jugador local. |

Para una interacción personalizada, coloque `WhitelistedTP` en un objeto con un colisionador. Para un área, utilice `WhitelistedTPTrigger` con un colisionador de trigger.
