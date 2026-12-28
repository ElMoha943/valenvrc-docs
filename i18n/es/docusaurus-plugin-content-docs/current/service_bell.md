---
slug: service-bell
title: Service Bell
description: Envía una alerta sincronizada al personal seleccionado al tocar el timbre.
---

:::info
Actualizado para Service Bell 1.3.0.
:::

## Requisitos

Instala primero [ValenCommons](./valencommons/install).

## Instalar

1. Importa el archivo `.unitypackage` de Service Bell en tu proyecto.
2. Busca `Packages/com.valenvrc.service_bell/Runtime/ServiceBell.prefab`.
3. Arrastra el prefab a la escena.
4. Activar **Remote Notification** solo para los usuarios que deben ver la alerta del personal, utilizando un sistema de roles como [Bouncer System](./bouncer-system/install) o [Security Keypad](./security-keypad/install).

## Configuración

| Ajuste | Función |
| --- | --- |
| Ring Cooldown | Tiempo de espera compartido entre llamadas, en segundos. |
| Ring Sound | Sonido al tocar el timbre correctamente. |
| On Cooldown Sound | Aviso local opcional mientras el timbre no esté disponible. |
| Local Notification | Confirmación para quien toca el timbre. |
| Remote Notification | Alerta mostrada a los usuarios para los que este objeto está activo. |

:::info
Edita la interfaz de notificaciones del objeto hijo para cambiar el texto o el diseño. El timbre no incluye un gestor de roles.
:::
