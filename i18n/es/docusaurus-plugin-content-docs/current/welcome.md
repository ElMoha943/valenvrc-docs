---
sidebar_position: 0
slug: /
title: Bienvenida
description: Documentación de los assets y sistemas de ValenVRC mantenida por la comunidad.
---
Documentación de los assets y sistemas de ValenVRC mantenida por la comunidad.

## Primeros pasos

Estos pasos y requisitos son comunes a mis assets.

### Requisitos de conocimientos

Para instalar y modificar los assets necesitas conocimientos básicos del editor de Unity y su interfaz.

Busca los paquetes instalados en `Packages/` dentro de la ventana Project de Unity.

![Carpeta de paquetes](/img/docs/welcome/packages-folder.png)

Si falta un paquete, pulsa el icono del ojo arriba a la derecha en la ventana Project y activa **Show Hidden Packages**.

![Mostrar paquetes ocultos](/img/docs/welcome/show-hidden-packages.png)

La mayoría de los prefabs se encuentran en la carpeta `Runtime/` del paquete.

### Requisitos para la instalación

- Consulta la guía de instalación de cada asset para comprobar las versiones compatibles de Unity y VRChat Worlds SDK.
- La mayoría de los assets requieren [ValenCommons](./valencommons/install).

### Actualizando de una versión antigua

Haga una copia de seguridad de su proyecto y revise las notas de la versión antes de eliminar cualquier archivo. Una instalación limpia generalmente preserva la configuración de la escena, pero romper cambios puede requerir reconfiguración.

1. Si instalaste una versión antigua en `Assets/ValeStuff`, elimina la carpeta antigua **Public Scripts** y la carpeta del asset que estás actualizando.
2. Quitar la carpeta de paquetes vieja.
3. Reinstalar ValenCommons y cualquier otra dependencia, a continuación, instalar el nuevo paquete.

:::tip
El [versionado semántico](https://semver.org/) te ayuda a identificar las actualizaciones que pueden incluir cambios incompatibles.
:::

### Activación de licencias

Para los assets de pago, busca la clave de licencia en Jinxxy o Gumroad y abre `valenvrc/LicenseManager` en Unity.

![menú de la barra superior](/img/docs/welcome/topbar-menu.png)

Si se te solicita, inicia sesión en el panel de control de VRChat. Confirma tu cuenta, selecciona **Store** y **Product**, introduce la clave y pulsa **Verify License**.

![Administrador de licencias](/img/docs/welcome/license-manager.png)

:::warning
Las licencias quedan vinculadas a la primera cuenta de VRChat con la que se activan y no se pueden transferir.
:::

:::note
Usa la clave completa de Jinxxy.
:::

***

## Contribución

Para enviar correcciones o traducciones, sigue las instrucciones del [repositorio de GitHub](https://github.com/ElMoha943/valenvrc-docs), prueba los cambios localmente y abre una pull request.

## Soporte

Solicite soporte en [Discord](https://discord.gg/MyVeCdx6QE). Por favor evite mensajes directos y solicitudes de amigos.

La asistencia es voluntaria y se limita al propio asset. No cubre problemas generales de Unity.

Solo los clientes verificados pueden solicitar asistencia. Si compraste un mundo o prefab que incluye un asset, contacta con su creador.
