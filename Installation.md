## Choose a package

For the Panorama menus, use the **full CS2-AdvancedAdmin bundle**. The standalone ServerBotManager adds commands to a compatible SimpleAdmin installation and keeps its existing menu system. The Steam Workshop item supplies only the interface.

Linux x86-64 with SteamRT3 is the tested server platform. Windows server support has not been verified.

## Before changing files

Stop the intended CS2 instance and its watchdog. Back up `game/csgo` and your database. On multi-instance hosts, confirm the path and port. If you already run SimpleAdmin, read the migration section below first.

## Guided Linux installation

Open an interactive SSH terminal as the server owner in the server root or its `game` directory. The launcher needs curl and CA certificates. It checks for Python 3.9 or later and offers to install Python if missing.

```sh
(setup=$(curl -fsSL --retry 3 https://raw.githubusercontent.com/dAn0id/CS2-AdvancedAdmin/main/setup.sh) && sh -c "$setup")
```

1. Confirm the instance. Choose **Preserve** to keep existing shared settings or compare the [other profiles](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Workshop).
2. Choose **Recommended** to keep detected dependencies and verify the admin package. **Custom** lets you select components.
3. Review the proposed changes, then type `INSTALL`. Save the backup path printed by the installer.
4. Start CS2, wait for Steam and the admin cache, then complete the checks below.

## Manual installation

Paths below start in `game/csgo`. Extract packages separately and merge their directory trees without nesting `addons/addons`.

1. Install [Metamod:Source](https://www.sourcemm.net/) 2.0. Under `SearchPaths` in `gameinfo.gi`, add `Game csgo/addons/metamod` once directly above `Game csgo`.
2. Install [CounterStrikeSharp](https://github.com/roflmuffin/CounterStrikeSharp/releases) 1.0.381 or later with the .NET 10 runtime. Add [AnyBaseLib](https://github.com/NickFox007/AnyBaseLibCS2/releases) and [PlayerSettings](https://github.com/NickFox007/PlayerSettingsCS2/releases). The installer uses 0.9.4 for both.
3. Install [MultiAddonManager](https://github.com/Source2ZE/MultiAddonManager/releases) for your Steam runtime. [Register the Workshop item](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Workshop) before the first launch.
4. Extract the full [server ZIP](https://github.com/dAn0id/CS2-AdvancedAdmin/releases/latest). Keep the `CS2-SimpleAdmin` folder names for compatibility with the shared API.
5. Set `sv_hibernate_when_empty 0` once in `cfg/server.cfg` so startup timers run on empty servers. This may raise idle CPU use.

## Migrating from SimpleAdmin

Back up the old core, shared API, modules, configuration and database together. SQLite normally lives at `addons/counterstrikesharp/plugins/CS2-SimpleAdmin/cs2-simpleadmin.sqlite`. For MySQL, take a database backup before migrations run.

Move the old plugin and API directories outside the loader paths. Install the matching new core and API together. Restore a copy of the database before startup and check [server identity and permissions](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Permissions). Keep MenuManager if another plugin still needs it. The installer recognizes the final Panorama preview by file hashes and stops on unfamiliar conflicting binaries.

## Verify the first launch

Run `meta list`, `css_plugins list`, `mm_extra_addons` and `css_aa_status` in the server console. Look for `Server ready: True`. Assign [admin access](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Permissions), connect and type `!admin`. If a check fails, use [Doctor](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Doctor).
