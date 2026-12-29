# Hosting guides

Short operational runbooks from [CrateHost](https://cratehost.in/). Start with the symptom you can reproduce.

| Symptom | First check | Guide |
| --- | --- | --- |
| API latency spikes on an idle VPS | Compare quota counters with request latency | [Linux CPU diagnosis](linux-cpu.md) |
| Bot is online but slash commands are missing | Check the registration scope | [Discord deployment](discord.md) |
| Minecraft starts with an unfamiliar spawn after migration | Compare world paths before letting players join | [World recovery](minecraft.md) |
| A model fits on one machine but spills onto CPU on another | Compare loaded models and context sizes | [Ollama placement](ollama.md) |

Examples use a Linux shell. Run experiments in staging. When reporting an issue include versions, timestamps, expected results and redacted errors. Keep credentials, player data and private addresses out of issues.
