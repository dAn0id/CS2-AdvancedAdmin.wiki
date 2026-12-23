## Check a running Linux server

Wait for the server to finish loading. Run this read-only check as the service user from the server root or `game` directory.

```sh
(setup=$(curl -fsSL --retry 3 https://raw.githubusercontent.com/dAn0id/CS2-AdvancedAdmin/main/setup.sh) && sh -c "$setup" setup.sh doctor)
```

To verify the expected profile and inspect the current console log, use a local checkout and supply both paths.

```sh
python3 -I setup.py doctor --game /srv/cs2/game --profile production --console-log /path/to/current-console.log
```

Doctor checks installed files, CSS version, registration, Workshop files, process ID, cache status and the latest reported HUD state. The optional console log adds mount and loader checks. It reads up to 4 MiB per file from the two newest CSS logs and the supplied console log.

Exit code `0` means required checks passed. Warnings can still appear. A nonzero result indicates a failure or insufficient evidence. If you automate this check, run it after startup completes.

| Symptom | Next step |
| --- | --- |
| Metamod missing after an update | Check `gameinfo.gi` and restore the [search path](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Installation) if Valve replaced it. |
| Signature or loader failure | Verify Metamod, CounterStrikeSharp gamedata and MultiAddonManager against the current engine build. |
| Server ready but no admin menu | Check `css_plugins list` and [permissions](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Permissions). Reconnect with the Workshop item mounted. |
| HUD idle | Expected before first use. Open `!admin` and check `css_aa_status` again. |
| HUD unknown | Check the current process and recent CSS logs. A missing startup record can leave the result inconclusive. |
| Cursor stuck | Type `!adminclose` in chat. |
| Missing navigation icons | Check the [Workshop download](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Workshop). Steam can serve an older build after an upload. |

After an engine update, verify paging, **Go back**, **Overview**, cancellation and close on a real client. A server log alone cannot verify rendering.

## Roll back

Stop the instance and save any new data. The installer stores replaced files under `game/.advancedadmin-backup-*/` relative to `game/csgo`. Review `new-files.txt` and remove only unchanged files that no other plugin uses. Restore matching plugin, API, configuration and database versions together. Automatic file rollback does not cover SQL migrations or runtime data.
