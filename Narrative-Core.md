# Narrative Core V1

The Narrative Core is the unified story runtime introduced in alpha.45 and expanded through alpha.53.1.

## What it owns

- dialogue graphs
- story scenes/steps
- cutscene sequencing
- story variables
- conditions/branches
- checkpoints/saves
- quest signals
- animation calls
- camera actions
- localization/text resolution
- blocking execution

## Story format

```yaml
id: example.memory_scene
entry: intro
scenes:
  intro:
    steps:
      - type: title
        title: "WorldMemory"
        subtitle: "Narrative core online"
      - type: wait
        ticks: 10
      - type: dialogue
        id: collector.first_meeting
      - type: set
        variable: met_collector
        value: true
      - type: checkpoint
      - type: end
```

## Story step types

Current core documentation supports:

```text
message / text
dialogue
cutscene
wait
animation
title
sound
command
quest-signal
set / set-var
add / add-var
goto / scene
if / branch
camera
checkpoint
directed-scene
end
```

## Blocking behavior

Dialogue, cutscenes, animations and directed scenes can block the parent story until they finish. This prevents timers from racing ahead of the player's actual narrative state.

## Checkpoints

Narrative checkpoints are written atomically under:

```text
plugins/WorldMemory/narrative/saves/
```

Players can resume with:

```text
/narrative resume
```

## Commands

See [Command Reference](Command-Reference) or use `/narrative help`.
