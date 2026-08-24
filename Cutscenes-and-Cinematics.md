# Cutscenes and Cinematics

Cutscene files live under:

```text
content/cutscenes/
```

## Core steps

Cutscenes can use:

- wait
- message/text
- title
- sound
- command
- dialogue
- animation
- quest-signal
- camera
- directed-scene
- end

The timeline/editor extension adds blocking cinematic actions including:

- `player-move`
- `look-at`
- `npc-move`
- `npc-look`
- `fade`
- `letterbox` hook

## Camera

```yaml
- type: camera
  action: move
  x: 8.5
  y: 72.0
  z: -10.5
  yaw: 35
  pitch: 8
  duration-ticks: 80
  easing: smooth
```

Supported actions include enter/move/exit. WorldMemory restores the player's prior state/location when the cinematic ends.

## Editor tools

Capture your current viewpoint:

```text
/narrative camera here 80
```

Persistent camera markers:

```text
/cinematic mark bridge_wide
/cinematic marks
/cinematic camera bridge_wide 80 smooth
/cinematic lookat bridge_wide collector_closeup 80 smooth
```

## Timeline preview

```text
/cinematic timeline <id>
/cinematic play <id> [step]
```

Starting from a later step is useful when iterating on long scenes.

## In-game recording

```text
/cinematic record start <id>
/cinematic record add ...
/cinematic record show
/cinematic record undo
/cinematic record export [force]
/cinematic record cancel
```

Forced export backs up an existing file before replacement.

## Letterbox limitation

A vanilla Paper server cannot reliably draw true black cinematic bars. The current runtime exposes command hooks in `content/narrative/presentation.yml` so a future resource-pack/HUD layer can implement them without changing cutscene files.
