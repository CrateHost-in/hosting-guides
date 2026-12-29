# Hosting guides

Operational guides from [CrateHost](https://cratehost.in/) for diagnosing deployment failures, testing restores and comparing resource use. Choose the symptom closest to what you see.

## Linux and self-hosted inference

### [API latency rises while the VPS looks idle](linux-cpu.md)

Compare request latency with CPU quota enforcement and per-core steal time during the same minute. Use the result to decide whether to investigate worker concurrency, host contention or an upstream dependency.

[Collect a CPU sample](https://github.com/CrateHost-in/cgroup-pulse) · [CrateHost VPS](https://cratehost.in/vps)

### [The same Ollama model uses different amounts of VRAM on two hosts](ollama.md)

Capture both model lists during inference. Check the digest, context length and other loaded models before changing quantization or hardware.

[Inspect an Ollama snapshot](https://github.com/CrateHost-in/ollama-footprint)

## Discord and Minecraft

### [The Discord bot connects but slash commands are missing](discord.md)

Check the application ID, server scope and channel permissions before syncing commands. The guide includes a rollback procedure for a failed deployment.

[Python bot starter](https://github.com/CrateHost-in/discord-bot-starter) · [CrateHost bot hosting](https://cratehost.in/bot-hosting)

### [Minecraft generates a new world after migration](minecraft.md)

Compare the configured world name with the restored directory layout. Rehearse recovery on a private instance before players reconnect.

[World backup utility](https://github.com/CrateHost-in/minecraft-world-backup) · [CrateHost Minecraft hosting](https://cratehost.in/minecraft)

## Reporting a problem

Include the guide name, software versions, command, expected result and redacted output. Remove tokens, private addresses and player data before opening an issue.
