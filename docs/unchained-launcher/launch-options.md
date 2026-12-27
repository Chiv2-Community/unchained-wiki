# Launch options: Windows launcher and CLI

The Windows launcher (GUI) and the command-line launcher (CLI) both start Chivalry 2. The **plugin** is a DLL that reads options from the game as it starts.

Use the GUI for normal play. Use the CLI if you want to repeat a launch from a terminal or run a server on Linux. You can do either without typing the plugin's own options.

## Where to put an option

| What you want | Where it goes |
| --- | --- |
| Change a setting with a button or field | Use the GUI control or its launcher CLI equivalent below. |
| Add a game or plugin argument to one GUI server | **Servers → select your configuration → Advanced → Additional CLI Arguments**. Enter just the argument, e.g. `--mod-map-batch 64`. |
| Add a game argument for this GUI session | **Settings → Advanced Settings → CLI Arguments**. Preserve existing store arguments. This field also feeds server launches and the original game. |
| Add a game or plugin argument in a terminal | Put it **after** a separate `--` in a `client` or `server` command. Put launcher options **before** `--`. |

For example, `--mod-map-batch 64` asks the plugin to register mod assets in groups of 64 instead of 128. In the GUI, put it in **one** argument field. In the CLI, use the example below. Don't paste the executable, `server` or the separator into a GUI field.

!!! warning "Forwarding adds arguments"
    The launcher also supplies arguments from its controls. Sending a second copy of an option such as `--motd` or `-rcon` can prevent startup. Unknown plugin flags can be silently ignored. Keep the exact spelling and capitalization. Never share your full arguments: they can contain account credentials.

## Run the launcher CLI

The [v1.0.2 release](https://github.com/Chiv2-Community/UnchainedLauncher/releases/tag/v1.0.2) includes the GUI installer. **UnchainedLauncher.CLI** is a separate project on the launcher's `main` branch. Follow the [CLI build instructions](https://github.com/Chiv2-Community/UnchainedLauncher/blob/main/UnchainedLauncher.CLI/README.md#build) first.

Open PowerShell in the published `out-cli` folder. Check that help lists the commands:

```powershell
.\UnchainedLauncher.CLI.exe --help
.\UnchainedLauncher.CLI.exe client --help
.\UnchainedLauncher.CLI.exe server --help
```

These Windows examples use Steam. Sign in and replace `C:\Games\Chivalry 2` with the folder **containing** `TBL`. For **Epic on Windows**, use the [store-launched GUI](installation.md). `--platform EGS` alone doesn't supply fresh Epic launch arguments. The CLI can retrieve them automatically only on Proton.

### Play with Unchained

!!! warning "Check the folder before removing files"
    The CLI checks both the client profile and the game's shared `TBL\Content\Paks` folder. **Remove** can delete manually installed paks and matching `.sig` files. Choose **Cancel** and back up unfamiliar files first.

```powershell
.\UnchainedLauncher.CLI.exe client --chivalry2-path "C:\Games\Chivalry 2" --platform Steam
```

This starts an Unchained client with the default plugin and framework. The CLI uses the mods in the command for that launch. Repeat your choices each time.

### Host a practice server

!!! warning "Unlisted servers with signed admission"
    If you use a development plugin with [signed admission](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/signed-admission.md), confirm the server browser backend runs **1.4.0 or later** before launching. Older backends list the server publicly even when you omit `--register`. Plugin v1.0.1 predates signed admission.

```powershell
.\UnchainedLauncher.CLI.exe server --chivalry2-path "C:\Games\Chivalry 2" --platform Steam --name "Practice" --saved-dir-suffix Practice --starting-map FFA_Courtyard --description "Welcome to practice" -- --mod-map-batch 64
```

This starts a headless server. The terminal shows server output. Press **Ctrl+C** to stop it. To request a public listing, insert `--register` **before** the separator. To use the normal asset batch size, remove `-- --mod-map-batch 64`.

For **Linux**, initialize the game once through Steam or Heroic, then close it. From the Linux publish folder, use a Linux path and executable:

```bash
./UnchainedLauncher.CLI server --chivalry2-path "/games/Chivalry 2" --platform Steam --saved-dir-suffix Practice
```

The CLI needs Proton, an initialized prefix and `setsid`. For detection problems, see [Linux and Proton](https://github.com/Chiv2-Community/UnchainedLauncher/blob/main/UnchainedLauncher.CLI/README.md#linux-and-proton).

## Match server controls to flags

The **CLI** column shows what to type before `--`. The last column explains the result. The launcher supplies those game arguments for you.

| Windows launcher | CLI | What the game or plugin receives |
| --- | --- | --- |
| Server name | `--name "Practice"` | Game server name. CLI default: `Unchained Server`. |
| Server Description | `--description "Welcome"` | `--motd "Welcome"` for the welcome message. Avoid `=` in descriptions. |
| Password | `--password VALUE` | `ServerPassword=VALUE`. Test from a second client before relying on access restrictions. |
| Base Configuration → Map Rotation | `--starting-map FFA_Courtyard` | `--next-map-name FFA_Courtyard`. The CLI takes one starting map. |
| Advanced → Show in Server Browser | `--register` | Public listing. Enabled on new GUI configurations; opt in on CLI. |
| Local IP Address → Detect | `--local-ip 192.168.1.20` | Local address for registration. Use the host's actual IPv4 address. Omit for automatic selection. |
| Game port | `--game-port 7777` | `Port=7777` for players. |
| Ping port | `--ping-port 3075` | `GameServerPingPort=3075` (Beacon Port). |
| A2S port | `--query-port 7071` | `GameServerQueryPort=7071` for server status. |
| RCON port | `--rcon-port 9001` | `-rcon 9001` for local administration. The plugin uses its presence to identify a server. |
| Launch Headless Server | `--headless true` | `-nullrhi` for no rendering. CLI default. |
| Turn off Desync Patch, then Launch server | `--headless false --no-desync-patch` | Run with graphics for troubleshooting. |
| Profile based on the server name | `--saved-dir-suffix Practice` | `-saveddirsuffix=Practice` selects `Saved_Practice`. |

Keep all four ports different. See [hosting and firewall settings](../server-hosting/setup-guide.md#network-access) before inviting players. A listing alone doesn't make a server reachable.

## Choose plugin updates and the server browser

These settings affect both clients and servers. Use the **Settings** tab in the Windows launcher or put the CLI flags before `--`.

| Windows launcher | CLI | When to use it |
| --- | --- | --- |
| General Settings → clear **Enable Automatic Plugin Updates and Downloads** | `--no-plugin-update` | Use an existing install or cache. A missing required DLL can prevent launch. |
| General Settings → **Enable Unstable Plugin Releases** | `--allow-unstable-plugin` | Test prereleases with downloads enabled. This doesn't build a DLL from source. |
| Advanced Settings → **Server Browser Backend** (read-only in v1.0.2) | `--server-browser-backend https://browser.example` | For a custom service, substitute its real URL on both client and server. Leave this out to use the community service. |

## Configure a host

**Discord:** Open **Servers → Advanced → Discord Integration**. Supply **Bot Token** and at least one numeric channel ID. For example, **General Channel ID** corresponds to `--discord-general-channel-id ID` with `--discord-bot-token TOKEN` before `--`. Clear **Mention Admins** or pass `--discord-mention-admins false` to suppress mentions. Keep the token out of shared command history, screenshots and logs.

**Bans:** Clearing **Advanced → Use Backend Banlist** corresponds to `--no-backend-banlist` before `--`. This suppresses a legacy flag. Newer builds enforce local bans independently.

### Separate admin access for a practice server

This requires a development plugin with [host-managed permissions](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/permissions.md). Check the revision in the plugin startup log. The registered v1.0.1 DLL predates these options.

By default, profiles share role grants but have separate ban lists. To isolate the practice server's roles, create a private folder writable by the server account. Substitute your path below.

- **GUI:** Put `--permissions-file "C:\Chiv2Host\Practice\permissions.json"` in that server's **Advanced → Additional CLI Arguments**.
- **CLI:** In the [practice command](#host-a-practice-server), replace the final `-- --mod-map-batch 64` with `-- --permissions-file "C:\Chiv2Host\Practice\permissions.json"`.

A new file starts with no remote grants. Follow [role assignments](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/permissions.md#role-assignments) to grant access to a verified player. For Discord commands, the development plugin uses [role mappings](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/discord-delivery.md) instead of **Admin Role ID**. A mention alone grants no commands.

## Select a mod and its server actor

In the GUI, [enable the mod and select its actors](mod-setup.md#use-a-mod-on-a-server). In the CLI, look up the exact release tag and the **Blueprints** section:

```powershell
.\UnchainedLauncher.CLI.exe mod-query versions Chiv2-Community/Sharingan
.\UnchainedLauncher.CLI.exe mod-query get Chiv2-Community/Sharingan --version v0.0.0
```

`--mod` selects a pak. `--server-mod` enables its server actor by class path. This example uses Sharingan, a debugging mod with one server actor and no declared dependencies:

```powershell
.\UnchainedLauncher.CLI.exe server --chivalry2-path "C:\Games\Chivalry 2" --platform Steam --mod Chiv2-Community/Sharingan:v0.0.0 --server-mod /Game/Mods/AgMods/Sharingan/Sharingan.Sharingan_C
```

For multiple paks or actors, use each flag once followed by space-separated values. The launcher converts actor paths into the plugin's comma-separated `--server-mods` list. For native plugins use `dll-query` and `--dll` only with code you trust.

## If a setting has no effect

- **Unknown launcher option:** Run `server --help` or `client --help`. Move game-only arguments after `--`. Check that you're running `UnchainedLauncher.CLI.exe`.
- **Game exits after a scan:** If the plugin reports “Build info saved. Please restart the application,” rerun the same command. A Proton client retries once automatically.
- **Wrong settings or locked profile:** CLI servers default to `Saved_UnchainedCLI` and clients to `Saved_unchained`. Choose a different suffix for each simultaneous launch. Stick to letters, digits and underscores.
- **No separate console:** The CLI sends game output to the terminal and suppresses a second console. Look under the profile's `Logs` folder for `unchained.log`. For custom logging, forward `--log4rs-yaml "C:\Logs\logging.yaml"` after creating that file. See [logging examples](https://github.com/Chiv2-Community/UnchainedPlugin/blob/main/docs/logging.md).
- **Version mismatch:** Building the CLI doesn't install a development DLL. Signed admission, `--permissions-file` and `--discord-role-map` require a plugin build that supports them.

See the [launcher CLI guide](https://github.com/Chiv2-Community/UnchainedLauncher/blob/main/UnchainedLauncher.CLI/README.md) for registry, DLL, Discord and logging controls. Check the [plugin launch options](https://github.com/Chiv2-Community/UnchainedPlugin/blob/e9ac8789fcf31fad964eb007760adc65da026386/docs/launch-options.md) for game arguments supported by the development DLL.
