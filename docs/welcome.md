---
sidebar_position: 0
slug: /
title: Welcome
description: Community-maintained documentation for ValenVRC assets and systems.
---
Community-maintained documentation for ValenVRC assets and systems.

## Common Steps

To start with, here are some common steps and requirements of all my assets.

### Knowledge Requirements

Please note that the assets require a minimum understanding of Unity's editor and UI for installation and modification.

Look for installed packages under `Packages/` in the Unity Project window.

![Packages Folder](/img/docs/welcome/packages-folder.png)

If a package is missing, use the eye icon in the upper right of the Project window to enable **Show Hidden Packages**.

![Show Hidden Packages Button](/img/docs/welcome/show-hidden-packages.png)

Most prefabs are in the package’s `Runtime/` folder.

### Requirements For Installation

- Check the asset’s installation page for compatible Unity and VRChat Worlds SDK versions.
- Most assets require [ValenCommons](./valencommons/install).

### Updating from an old version

Back up your project and review the release notes before removing any files. A clean install usually preserves scene settings, but breaking changes can require reconfiguration.

1. For legacy installations under `Assets/ValeStuff`, remove the old **Public Scripts** folder and the folder for the asset you are updating.
2. Remove the old package folder.
3. Reinstall ValenCommons and any other dependencies, then install the new package.

:::tip
My assets use [Semantic Versioning](https://semver.org/) so you can get a general idea of if a version contains breaking changes just by looking at its version number.
:::

### Licensing Activation

For paid assets, find your license key on Jinxxy or Gumroad and open `valenvrc/LicenseManager` in Unity.

![topbar menu](/img/docs/welcome/topbar-menu.png)

Sign in through the VRChat Control Panel if prompted. Confirm your account, select **Store** and **Product**, enter your key and press **Verify License**.

![License Manager](/img/docs/welcome/license-manager.png)

:::warning
Licenses get tied to the first VRChat account they are activated on. Licenses are not transferable.
:::

:::note
Use your full Jinxxy license key.
:::

***

## Contributing

To contribute a correction or translation, follow the guidelines in the [GitHub repository](https://github.com/ElMoha943/valenvrc-docs), test locally and open a pull request.

## Support

Request support on [Discord](https://discord.gg/MyVeCdx6QE). Please avoid direct messages and friend requests.

Support is voluntary and limited to issues with the asset itself. General Unity problems are outside its scope.

Only verified customers can request support. If you bought a world or prefab that includes an asset, contact its creator.
