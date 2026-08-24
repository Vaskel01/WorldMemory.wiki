# Installation and Requirements

## Requirements

- Paper server compatible with API `26.2`
- Java version supported by your Paper build
- WorldMemory `0.1.0-alpha.53.1`

The packaged integration policy marks these as required:

- **WorldEdit**
- **WorldGuard**
- **Citizens**

These are soft dependencies in `plugin.yml`, but `integrations.yml` marks them as required for the intended WorldMemory production setup.

Optional/health-checked integrations:

- MythicMobs
- PlaceholderAPI
- LuckPerms
- ProtocolLib
- BetonQuest

The current JAR reports their health at startup. Not every optional integration has a dedicated user-facing WorldMemory subsystem yet.

## Install

1. Put the WorldMemory JAR in `plugins/`.
2. Install the required integrations.
3. Start Paper once so WorldMemory creates its data/config structure.
4. Review `plugins/WorldMemory/config.yml` and `database.yml`.
5. Fully restart after changing module toggles.
6. Run:

```text
/wm doctor
/wm status
/wm integrations
```

## Database is optional for development

The packaged `database.yml` starts with:

```yaml
enabled: false
```

When disabled, WorldMemory uses temporary in-memory persistence and prints a warning:

```text
Persistence mode = MEMORY. Database is disabled; ALL WorldMemory progress resets on server restart.
```

That is expected for local world-building/testing. Enable PostgreSQL before relying on persistent player progression.

## Updating

WorldMemory currently contains state/config evolution protections, but it is still an alpha build. Before replacing a JAR:

1. Stop the server cleanly.
2. Back up `plugins/WorldMemory/`.
3. Replace the JAR.
4. Start the server.
5. Run `/wm doctor` and `/nguard doctor`.
6. Run `/studio validate` before reloading authored narrative content.
