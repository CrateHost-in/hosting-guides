# Restore a Minecraft Java world without overwriting the original

A fresh spawn after migration can mean that the server generated a new world at a different path. Stop the instance and preserve both directory trees before retrying.

## Identify the expected layout

From the original server directory run

```sh
grep '^level-name=' server.properties
find . -maxdepth 4 -name level.dat -print
```

Record the exact server build, loader, Java version and plugin versions. Check for separate dimension folders and custom world containers. If a plugin stores inventories in a database, arrange a matching database snapshot and isolate the copy from production.

## Rehearse the restore

From [minecraft-world-backup](https://github.com/CrateHost-in/minecraft-world-backup), verify a trusted copy of the archive. Choose a new staging directory for each attempt.

```sh
python3 worldzip.py verify survival.zip &&
mkdir restore-test &&
python3 -m zipfile -e survival.zip restore-test &&
find restore-test -name level.dat -print
```

Compare the paths with the inventory above. A nested world/world/level.dat is a common clue that the archive was unpacked one level too deep.

## Acceptance checks

Start a private staging instance using the original server version and restored configuration. Keep the public endpoint closed. Confirm a known build at recorded coordinates, player inventory and one portal round trip. Save, stop cleanly and start again to check persistence.

Keep the original directory and database available for rollback. A rollback after players resume will discard newer progress unless you reconcile it. Schedule upgrades separately from recovery.

[Paper migration notes](https://docs.papermc.io/paper/migration/) · [CrateHost Minecraft hosting](https://cratehost.in/minecraft)
