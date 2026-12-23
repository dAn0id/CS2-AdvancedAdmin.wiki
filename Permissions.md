## Give an admin access

The installer leaves existing permissions intact. For file-based access, merge the example into `game/csgo/addons/counterstrikesharp/configs/admins.json`. Use a unique label and replace `STEAMID64` with the admin’s numeric ID.

```json
{
  "Operator": {
    "identity": "STEAMID64",
    "flags": ["@css/generic"]
  }
}
```

`@css/generic` opens the overview. Individual actions require additional permissions. ServerBotManager defaults to `@css/root` for server and bot controls. Reserve root for trusted operators. To delegate a narrower set of actions, review `BotPermission`, `ServerPermission` and individual command overrides in `admin_overrides.json`.

## Core settings

After first startup, open `addons/counterstrikesharp/configs/plugins/CS2-SimpleAdmin/CS2-SimpleAdmin.json` under `game/csgo`.

- **Server identity.** Set `ServerIp` to the IPv4 address used by `sa_servers` when behind NAT or sharing MySQL. The port comes from `hostport`. Without an explicit address the plugin checks `ip`. With a wildcard binding SQLite falls back to localhost. MySQL loads only global admins when it cannot identify the server.
- **Language.** Use `css_lang en` or `css_lang de` in the game console. For an individual override, add `"PlayerLanguages": { "STEAMID64": "en" }` inside `MenuConfig`. Remove the entry to follow the player's CounterStrikeSharp language again.

## ServerBotManager settings

Edit `CS2-SimpleAdmin_ServerBotManager/CS2-SimpleAdmin_ServerBotManager.json` in the same plugins configuration directory. Restart after changes.

| Key | Effect |
| --- | --- |
| `BotFillTargetCount` | Sets the default total population for `!botfill`, initially 10. |
| `SyncRoundtimeModeCvars` | Updates defuse and hostage timers alongside the main round timer. |
| `AutoRaiseMaxMoney` | Raises the money cap when starting money exceeds it. |
| `*Presets` | Sets menu choices, for example `BotFillPresets` and `RoundtimePresets`. |
| `*Commands` | Defines aliases. An empty list disables that command and hides its entry. |

[All defaults in Config.cs](https://github.com/dAn0id/CS2-AdvancedAdmin/blob/main/Modules/CS2-SimpleAdmin_ServerBotManager/CS2-SimpleAdmin_ServerBotManager/Config.cs)
