# Set up mods

Use **Mod Manager** in the [Windows launcher](installation.md) to choose pak mods. If you use a terminal, see [selecting mods on the CLI](launch-options.md#select-a-mod-and-its-server-actor).

## Enable a registered mod

1. Open **Mod Manager**. Select **Refresh Mod List** if a new release is missing.
2. Find your mod. Clicking its name opens the project's page. Click **Enable** or select a specific version from the dropdown. When you see **Disable**, the mod is enabled.
3. Check the other entries. A **Dependency** is included because another mod needs it. To stop using a mod you selected, click **Disable**.
4. Choose **Home → Chivalry 2 Unchained**. The launcher prepares the selected files at launch. Review any download or file prompts.

**Refresh Mod List** fetches the catalog. **Update Mods** checks for updates to your selections. Review versions before launching, especially if you need to match a server.

## Use a mod on a server

Installing a pak makes its content available. Some mods also need a **server actor**, a piece of game logic the host must activate.

1. Enable the mod, then select your configuration under **Servers**.
2. Under **Server Mod Actors**, check the actors the author recommends for that server. A map-only mod may have no actor.
3. For custom maps, add the map to **Base Configuration → Map Rotation**. [Launch the server](../server-hosting/setup-guide.md) and check the running map and mod behavior.

## Manually installed paks

Only use files from a source you trust. Keep a backup outside the game folders. For the v1.0.2 GUI, **Help → Open Pak Directory** opens the installation's pak folder. Follow the mod author's instructions. Use **Scan unmanaged mods** when available to discover local actors and maps.

If the launcher finds files it doesn't manage, check the listed folder and names:

- **Keep** leaves the files in place. The launcher may recognize and manage a matching release.
- **Remove** deletes the listed paks and matching `.sig` files.
- **Cancel** stops the launch so you can check the files or back them up.

Avoid installing the same mod manually and through **Mod Manager**. If a managed mod is causing problems, disable it in the launcher and relaunch. A native plugin (`.dll`) can run code on your machine. A pak approval does not authorize a DLL.
