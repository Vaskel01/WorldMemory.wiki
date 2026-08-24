# Remnants

The current remnant runtime is tied to player death and persistence.

## Current behavior

When the remnants module is enabled, the death listener can:

- calculate Ash lost on death
- create a personal remnant record at the death location
- store route/chapter/zone context
- store a message key and death cause
- optionally mark the previous personal remnant as shared
- record the Ash loss transaction

Packaged config:

```yaml
remnants:
  enabled: true
  default-message-key: "remnant.message.default"
  share-previous-on-death: true
```

Remember that the top-level module toggle `modules.remnants` is `false` in the development profile.

## Command

```text
/wm remnant
```

The current command exposes stored remnant information/count for the player.

## Persistence model

The database includes:

- `remnants`
- `remnant_interactions`
- `phantom_recordings`

`phantom_recordings` exists in the schema as foundation, but the audited current JAR does not expose a complete player-facing phantom playback/recording subsystem. Do not document it as a finished gameplay feature yet.

## Reaction YAML

A bundled `content/reactions/remnants_peaceful.yml` demonstrates a reaction data format. There is no dedicated reaction-runtime class in the current alpha.53.1 JAR, so treat reactions as authored/foundation content rather than a guaranteed active trigger engine.
