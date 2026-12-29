# Discord bot connects but commands are missing

The [Discord starter](https://github.com/CrateHost-in/discord-bot-starter) registers commands for one server. Registration and gateway connectivity can fail independently.

## Before deployment

Use a dedicated Discord application and a test server. Set DISCORD_TOKEN in the runtime secret store and GUILD_ID to the server ID. Check the runtime without printing any values.

```sh
python -c 'import os, discord; print(discord.__version__); print("token set", bool(os.getenv("DISCORD_TOKEN"))); print("guild numeric", os.getenv("GUILD_ID","").isdecimal())'
```

Run this in the same container and environment as the bot. If a check fails, fix the runtime configuration first.

## Registration checklist

1. Compare the application's ID in the developer portal with the installed bot. Confirm the test server ID separately.
2. Check installation scopes and the channel's Use Application Commands permission.
3. For this starter, set SYNC_COMMANDS=1 and restart one instance. This replaces that application's guild command set. Never do this on a shared application without reviewing all commands.
4. Look for “Synced guild commands” followed by “Connected as”. Remove the sync flag for routine restarts.
5. Try /ping and /status in the selected server. If the commands appear but time out, inspect handler exceptions and whether the process is still running.

For a failed rollout, stop the new process before starting the previous revision. If command definitions changed, sync once from the restored revision. Rotate any token that appeared in logs.

[Discord interaction API](https://discordpy.readthedocs.io/en/stable/interactions/api.html) · [CrateHost bot hosting](https://cratehost.in/bot-hosting)
