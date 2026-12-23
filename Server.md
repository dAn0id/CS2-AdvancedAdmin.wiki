Open `!admin` → **Advanced Server**. ServerBotManager requires `@css/root` by default. [Change permissions or presets](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Permissions).

![Advanced Server in the Panorama menu on Dust II](https://raw.githubusercontent.com/dAn0id/CS2-AdvancedAdmin/main/docs/screenshots/advanced-server.jpg)

Use `!roundtime 2` to set two-minute rounds. With `SyncRoundtimeModeCvars` enabled, this also updates the defuse and hostage timers. For a delayed restart use `!advrestart 5`. The core restart aliases remain separate.

## Command reference

Use `!` or `/` in chat. For the console, replace the prefix with `css_`. Square brackets mark optional arguments.

| Feature | Commands | CVar / Behavior |
| :--- | :--- | :--- |
| **Restart Game** | `!advrestart [seconds]`, `!restartround` | `mp_restartgame <seconds>` (default: `2s`, menu presets: `1, 2, 3, 5, 10`) |
| **Warmup** | `!warmup [start\|end\|pause\|unpause\|<sec>]`, `!endwarmup` | Controls warmup (`mp_warmup_start`, `mp_warmup_end`, `mp_warmup_pausetimer`, `mp_warmuptime`) |
| **Match Pause** | `!pause`, `!unpause`, `!matchpause [pause\|unpause]` | Executes `mp_pause_match` / `mp_unpause_match` |
| **Friendly Fire** | `!friendlyfire [on\|off\|1\|0]`, `!ff` | Toggles or sets `mp_friendlyfire` |
| **Alltalk** | `!alltalk [on\|off\|1\|0]`, `!at` | Toggles or sets `sv_alltalk`, `sv_full_alltalk`, `sv_talk_enemy_living`, `sv_talk_enemy_dead` |
| **Freezetime** | `!freezetime [seconds]`, `!ft` | Gets or sets `mp_freezetime` |
| **Buytime** | `!buytime [seconds]`, `!bt` | Gets or sets `mp_buytime` |
| **Buy Anywhere** | `!buyanywhere [0-3\|off\|all\|t\|ct]`, `!ba` | Gets or sets `mp_buy_anywhere` |
| **Limit Teams** | `!limitteams [value]`, `!lt` | Gets or sets `mp_limitteams` (`0` = unlimited) |
| **Auto Team Balance** | `!autoteambalance [on\|off\|1\|0]`, `!atb` | Toggles or sets `mp_autoteambalance` |
| **Roundtime** | `!roundtime [minutes]`, `!rt` | Gets or sets `mp_roundtime` (+ `_defuse` & `_hostage`) |
| **Max Rounds** | `!maxrounds [rounds]`, `!mr` | Gets or sets `mp_maxrounds` (`0` = unlimited) |
| **Time Limit** | `!timelimit [minutes]`, `!tl` | Gets or sets `mp_timelimit` (`0` = unlimited) |
| **Start Money** | `!startmoney [amount]`, `!sm` | Gets or sets `mp_startmoney` |
| **Infinite Ammo** | `!infiniteammo [0-2\|off\|clip\|reserve]`, `!ammo` | Gets or sets `sv_infinite_ammo` |
| **Respawn on Death** | `!respawnondeath [on\|off\|1\|0]`, `!autorespawn`, `!rod` | Toggles or sets `mp_respawn_on_death_ct` & `mp_respawn_on_death_t` |
| **Gravity** | `!svgravity [1-10000]`, `!servergravity`, `!grav` | Gets or sets server-wide `sv_gravity` |
| **Air Accelerate** | `!airaccelerate [value]`, `!aa` | Gets or sets `sv_airaccelerate` |
| **Auto-Bunnyhop** | `!bhop [on\|off\|1\|0]`, `!autobhop`, `!bunnyhop` | Toggles or sets `sv_enablebunnyhopping` & `sv_autobunnyhopping` |
| **Cheats** | `!cheats [on\|off\|1\|0]`, `!svcheats` | Toggles or sets `sv_cheats` |
