# Host a Chivalry 2 server

Start with a single server and a built-in map. You'll need a Chivalry 2 installation on the host and the [Windows launcher](../unchained-launcher/installation.md). For a terminal or Linux host, use the [CLI example](../unchained-launcher/launch-options.md#host-a-practice-server).

## Start a server in the launcher

!!! warning "Before starting an unlisted server"
    Development plugins with [signed admission](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/signed-admission.md) still register unlisted hosts. Confirm the server browser backend runs **1.4.0 or later**. Older backends publish your server even if you clear **Show in Server Browser**. Plugin v1.0.1 predates signed admission.

1. Open **Servers**. Select an existing configuration or click **+** to create one.
2. Under **Server Details**, give the server a unique name. Check **Local IP Address** with **Detect**. On a machine with a VPN or several adapters, choose the address reachable from your local network.
3. Open **Base Configuration → Map Rotation**. Choose a map, click **Add**, then select the map you want to start on.
4. Open **Advanced**. Clear **Show in Server Browser** for an unlisted test. Leave it checked to advertise the server to other players.
5. Select **Launch Headless Server**. Headless means the host runs without rendering a game window. Review any file prompts. Wait for **Map**, **Game Type** and **Players** to populate on the running server.
6. Use **Change Map** or **Start Next Map** to test the rotation. Click **Shut Down** before editing files or changing ports.

The launcher prepares the first-run INI settings. You can try a server without editing files. Once it works, [add mods](../unchained-launcher/mod-setup.md#use-a-mod-on-a-server) or change [player limits, bots and team balance](configuration.md).

## Network access

The table shows defaults. If you change a port under **Server Details**, use that number in your firewall and connection instructions.

| Setting | Default | Who needs access |
| --- | --- | --- |
| Game port | UDP 7777 | Players connecting to the game |
| Ping / Beacon port | UDP 3075 | Players checking latency |
| A2S / Query port | UDP 7071 | Local status checks. Keep private. |
| RCON port | TCP 9001 | Administration on the host. Keep private. |

- **Same network:** Allow the game and ping ports on the host's private network firewall. LAN play doesn't require router port forwarding.
- **Over the internet:** Allow the game and ping ports in the host firewall. If the host is behind a router doing address translation, forward those two UDP ports to the host's LAN address. Check any hosting-provider firewall too. You need a reachable address; a shared provider address can prevent incoming connections.
- **Multiple servers:** Assign each one its own profile and unused ports. The Epic Games Store may prevent a second instance. If that happens, use a separate machine for the client. Do not expose RCON or A2S to the internet.

## Invite players

Players choose **Home → Chivalry 2 Unchained**. For a listed server, find the server name in the in-game browser. For a direct connection, give them the address reachable from their network and the **game port**.

In the game, open the console with the tilde key (`~`, usually below Esc on a US keyboard) or the number pad minus key. Type `open` followed by the address and game port, then press Enter. For example, on the same LAN:

```text
open 192.168.1.20:7777
```

Internet players need your public address. Test with a friend outside your network. An unlisted server can still accept direct connections. Test any password from another client before sharing the address.

With signed admission enabled, players and host must reach the same server browser backend, even for direct connections.

## Troubleshooting

- **A2S times out:** It can take time to load the map. If status stays blank, check that the game is still running, the query port is unused by other servers and the selected map is installed. Retry with a built-in map and no optional mods.
- **Server runs but isn't listed:** Check **Show in Server Browser** or CLI `--register`. Check the plugin log for registration errors. If players can see the listing but can't join, check the game port, firewall and advertised address.
- **Game port conflicts or severe lag:** Check for another process using UDP 7777. On NFO hosts, try an unused game port such as 7778. Update the firewall, any router forwarding and the address you give players.
- **Launch server is disabled:** **Desync Patch** requires a headless launch and disables the FPS limit control. Use **Launch Headless Server**, or turn off the patch before launching with graphics.
- **Settings stopped working:** Stop that server. Back up the [affected profile](configuration.md#configuration-file-locations) in File Explorer **before** using **Open INI Folder**. Restore known-good files and select **Reload INI**. Keep other profiles, saved data and moderation files intact.

For more help, see [launch options](../unchained-launcher/launch-options.md), [server moderation](moderation.md) and [collecting logs](../unchained-launcher/installation.md#troubleshooting).
