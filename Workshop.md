## Register the interface

Install [MultiAddonManager](https://github.com/Source2ZE/MultiAddonManager) on the server. With CS2 stopped, edit `game/csgo/cfg/multiaddonmanager/multiaddonmanager.cfg`. Add [AdvancedAdmin](https://steamcommunity.com/sharedfiles/filedetails/?id=3861642963) to the existing `mm_extra_addons` line once. Remove that ID from `mm_client_extra_addons` so the server also mounts the files. Preserve all unrelated IDs.

**AdvancedAdmin alone**

```cfg
mm_extra_addons "3861642963"
```

**With WCS2** (first ID)

```cfg
mm_extra_addons "3861001356,3861642963"
```

## Shared profiles

**Preserve** is the default. It registers the item and leaves the settings below alone. Production and Development affect every addon on the instance. Pass `--profile production` or `--profile development` to the launcher or select the profile in the wizard.

| MultiAddonManager setting | Production | Development |
| --- | ---: | ---: |
| `mm_extra_addons_timeout` | 15 | 15 |
| `mm_addon_connection_timeout` | 60 | 60 |
| `mm_addon_mount_download` | 1 | 1 |
| `mm_cache_clients_with_addons` | 1 | 0 |
| `mm_cache_clients_duration` | 3600 | 0 |
| `mm_block_disconnect_messages` | 1 | 1 |
| `mm_addon_debug` | 0 | 1 |

Times are in seconds. Production remembers client downloads for one hour. Development disables that cache and enables debug logs. Both suppress loop shutdown disconnect messages.

## Check a download

After startup, look for `Adding search path` for each ID. Run `mm_print_searchpaths` to inspect mounts. If a download fails before Steam login, check whether the same ID retries after login. You can request a new download with `mm_download_addon 3861642963`.

Steam may still deliver an earlier version. Download on mount does not guarantee a map reload. After the download completes, test a new connection and open `!admin` and `!wcs` separately. If the interface is stale, check the [Doctor report](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Doctor) and schedule a map change when appropriate.
