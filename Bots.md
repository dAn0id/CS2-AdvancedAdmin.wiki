Open `!admin` → **Bot Management**. ServerBotManager requires `@css/root` by default. [Change permissions or presets](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Permissions).

![Bot Management in the Panorama menu on Dust II](https://raw.githubusercontent.com/dAn0id/CS2-AdvancedAdmin/main/docs/screenshots/bot-management.jpg)

Use `!botfill 10` to bring the total population to ten. With one human connected, that means nine bots. To return to normal quota mode and remove the bots, run `!botdeactivate`.

## Command reference

Use `!` or `/` in chat. For the console, replace the prefix with `css_`. Square brackets mark optional arguments.

| Feature | Commands | Description |
| :--- | :--- | :--- |
| **Fill with Bots** | `!botfill [count]`, `!fillbots` | Sets `bot_quota_mode fill` + `bot_quota` (default: `10`; `0` deactivates bots) |
| **Deactivate Bots** | `!botdeactivate`, `!deactivatebots`, `!nobots` | Reverses Fill with Bots (`bot_quota_mode normal`, `bot_quota 0`, kicks all bots) |
| **Add Bot** | `!botadd [random\|ct\|t] [count]`, `!addbot` | Adds random or team-based bots (`bot_add`, `bot_add_ct`, `bot_add_t`) |
| **Kick Bot** | `!botkick [random\|all\|ct\|t\|<name>]`, `!kickbot` | Kicks a random bot, a specific bot by name/menu, or all bots |
| **Kill Bots** | `!botkill [all\|ct\|t\|<name>]`, `!killbot`, `!killbots` | Kills all alive bots, a specific team, or an individual bot |
| **Bot Join After Player** | `!botjoinafterplayer [on\|off\|1\|0]`, `!bjap` | Toggles or sets `bot_join_after_player` |
| **Bot Difficulty** | `!botdifficulty [0-5\|easy\|normal\|hard\|expert]`, `!botdiff` | Gets or sets `bot_difficulty` (`0` = Easy up to `3` = Expert) |
| **Bot Stop (Freeze)** | `!botstop [on\|off\|1\|0]`, `!botfreeze` | Toggles or sets `bot_stop` (freezes/unfreezes bots) |
| **Bot Chatter** | `!botchatter [off\|minimal\|radio\|normal]`, `!botradio` | Gets or sets `bot_chatter` |
| **Bot Weapons** | `!botweapons <all\|knives\|pistols\|snipers>`, `!botweapon` | Sets bot weapon restriction (`bot_all_weapons`, `bot_knives_only`, `bot_pistols_only`, `bot_snipers_only`) |
