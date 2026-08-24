# Directed Multi-Character Scenes

Directed scenes stage multiple actors and players as a single blocking narrative beat.

Files:

```text
content/narrative/scenes/
```

## Example structure

```yaml
id: example.multi_actor_scene

audience:
  radius: 12
  owner-only: false

cast:
  collector: pale_basin.ash_collector
  echo: pale_basin.memory_echo

steps:
  - type: line
    speaker: collector
    text: "You hear it too, then."
    duration-ticks: 45

  - type: actor-look
    target: collector
    look-at: player
    duration-ticks: 12

  - type: sync-camera
    action: move
    ...

  - type: end
```

## Scene actions

Current staged-scene layer supports:

```text
line / actor-line
actor-enter
actor-move
actor-exit
actor-look
camera
sync-camera
dialogue
animation
wait
title
sound
command
refresh-audience
end
```

## NPC-to-NPC dialogue

`line` steps let actors talk to each other without opening the player's choice interface.

## Blocking actions

Actor movement, camera movement, dialogue and animations can block the scene until complete.

## Multiplayer audience

Nearby players can receive the same staged scene and synchronized camera beats. The owner remains authoritative for actual dialogue choices.

## Story/cutscene integration

```yaml
- type: directed-scene
  id: pale_basin.tribunal_arrival
```

The parent narrative waits for the entire staged scene.

## Commands

Use `/scene help`; see [Command Reference](Command-Reference).
