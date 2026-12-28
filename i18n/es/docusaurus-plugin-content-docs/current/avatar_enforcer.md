---
slug: avatar-enforcer
title: Avatar Enforcer
description: Requiere un avatar configurado mientras un usuario está en el mundo.
---

:::info
Actualizado para Avatar Enforcer 1.2.0.
:::

## Instalar

1. Importa el archivo `.unitypackage` de Avatar Enforcer en tu proyecto.
2. Busca `Packages/com.valenvrc.avatar_enforcer/Runtime/AvatarEnforcer.prefab`.
3. Arrastra el prefab a la escena.
4. Asignar el pedestal de avatar que contiene el avatar requerido.

## Configuración

| Ajuste | Función |
| --- | --- |
| Debug Mode | Imprime mensajes de diagnóstico adicionales. |
| Change On Join | Aplica el avatar pedestal cuando el usuario local se une. |
| Change On Avatar Change | Reaplicarlo después de que el usuario local cambie de avatar. |
| Change On Enable | Se aplica cuando el componente se activa. |
| Master Bypass | Exonera el maestro de instancia actual. |
| Whitelist | Nombres exactos eximidos de la aplicación. |
| Pedestal | `VRCAvatarPedestal` que define el avatar requerido. |

Los nombres visibles distinguen mayúsculas y minúsculas.
