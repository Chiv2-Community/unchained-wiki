# Install the Windows launcher

These steps cover the [v1.0.2 installer](https://github.com/Chiv2-Community/UnchainedLauncher/releases/tag/v1.0.2). If you're setting up a Linux host or scripting a launch, see [the separate launcher CLI](launch-options.md#run-the-launcher-cli).

## Install

1. Install Chivalry 2 through Steam or Epic Games. Close the game.
2. On the [latest release page](https://github.com/Chiv2-Community/UnchainedLauncher/releases/latest), expand **Assets** and download **UnchainedLauncher.exe**. Leave it in Downloads and run it there.
3. Check the installation you play from. If it is missing, click **Scan for Installations**. You can also choose **Browse for other installation...** and select `Chivalry2Launcher.exe` in your game folder. For a manually added Epic installation, change the store dropdown from **Steam** to **Epic Games Store**.
4. Click **Continue**, keep the latest stable version selected and click **Install**.
5. Check the result for each selected installation. Click **Finish** when all selected installations succeed. For any failures, check the [installation log](#troubleshooting).
6. Open Chivalry 2 from the same store. You should see the launcher's **Home** tab.

!!! warning "If Windows or your browser blocks the file"
    Check that you downloaded the expected asset from `github.com/Chiv2-Community/UnchainedLauncher`. A reputation warning alone doesn't establish whether a file is safe. If your security software reports a threat or you cannot confirm the source, stop and ask for help.

## Play or join a friend

- Choose **Home → Chivalry 2** for the original game.
- Choose **Home → Chivalry 2 Unchained** for mods and community servers. For a listed server, open the in-game server browser and look for the name your friend gave you.
- For an unlisted server, ask for the [address and game port](../server-hosting/setup-guide.md#invite-players). **Servers** in the launcher is for hosting.

To change what loads, see [Mod Setup](mod-setup.md) and [Launch Options](launch-options.md).

## Troubleshooting

- **Installer reports a failure:** Read **Installation Log** and click **Back** to retry the affected installation. Check the selected store and folder before continuing.
- **The game closes during the first scan:** If the plugin reports that build information was saved and asks for a restart, start the game again from the store. For repeated failures, check the logs.
- **Unexpected file prompt:** Choose **Cancel** if you are unsure. Read [how unmanaged files are handled](mod-setup.md#manually-installed-paks) before choosing **Remove**.
- **Still stuck:** Use **Help → Check for Updates**. Select **Help → Open Launcher Directory** and find `unchained-launcher.log`. Ask on [Discord](https://discord.gg/chiv2unchained) with your store, launcher version, steps and the relevant error. Remove tokens, passwords, personal paths and store launch arguments before sharing.

Back up local mods and settings before using **Clean Up Installation**. It can remove files.
