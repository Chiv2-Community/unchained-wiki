# Server moderation

The launcher's running-server view provides **Change Map** and **Start Next Map**. For player commands, use the command interface supported by your plugin build. Keep RCON on the host; never forward TCP 9001 to the internet.

## Identify a player

Open the [in-game console](setup-guide.md#invite-players), enter `ListPlayers` and press Enter. If the game copies the result, paste it into a text editor **on the machine that ran the command**. Check the name and ID together before taking action. Player lists may contain addresses and other identifiers; keep them private.

## Plugin v1.0.1

If your server opens a separate plugin console, type `help` there to see its commands. Enter `ListPlayers` there to request the host's player list. The server passes unrecognized commands to the game. Native commands such as `KickById` depend on the game build. Check the command syntax on your host before acting. The role and ban commands below require a newer plugin.

## Hosts with signed admission and local roles

These commands describe the plugin's development branch, **after v1.0.1**. Check your DLL revision before using them. See [host-managed permissions](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/permissions.md) to grant the appropriate role.

As an authorized admin in the in-game console, use the `PlayFabPlayerId` column. Replace `ABCD1234` with the actual ID. A ban needs a positive whole number of hours or `permanent`.

| Action | Example |
| --- | --- |
| Ban an account for one day | `BanById ABCD1234 24 "Repeated team damage"` |
| Ban by exact name | `BanByName "Example Player" 24` |
| Remove an account ban | `UnbanById ABCD1234` |

`banlist`, `banhistory`, `bandetails`, `BanByIp` and `UnbanByIp` require the dedicated server's own standard input. They aren't RCON, chat or Discord commands. The launcher CLI streams server output but closes the game's input, so typing them in that terminal won't work.

By default, bans are in `unchained\hosting\ban-list.jsonl` inside the server's Saved folder. Role grants are shared across profiles in `%LOCALAPPDATA%\Chivalry 2\unchained\hosting\permissions.json`. Back up both before moving a host. See [ban storage and command details](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/signed-admission.md#ban-list).
