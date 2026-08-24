# Animation Core

The generic Animation Core is the main world-mechanism system used for gates, lifts, bridges, moving walls, platforms, and similar structures.

## Definitions

Animation files live in:

```text
content/animations/
```

Basic structure:

```yaml
id: pale_basin.tribunal_gate
enabled: true
world: "world"
state:
  initial: zero

targets: {}
triggers: {}
animations: {}
```

## Targets

Cuboid targets support:

- min/max coordinates
- `ignore-air`
- `include-materials`
- `exclude-materials`
- wildcard material filters such as `DARK_OAK_*`

## Step types currently demonstrated/handled

- `sound`
- `wait`
- `translate`
- `parallel`
- reverse timelines through `reverse-of`

`translate` supports:

```yaml
offset: { x: 0, y: 8, z: 0 }
duration-ticks: 50
easing: ease_in_out
renderer: block_display
prevent-collision: true
apply-physics: false
hide-at-end: true
carry-players: true
```

### Smooth movement

The BlockDisplay renderer temporarily represents solid structure blocks as displays, interpolates movement, then materializes the structure again when appropriate.

`animations.max-display-blocks` limits how many blocks use the smooth renderer at once.

### Moving platforms

`carry-players: true` keeps riders synchronized with moving platforms, as used by the bundled cavern lift.

### Collision protection

When `prevent-collision: true`, WorldMemory checks path/destination occupancy and stops the movement rather than overwriting terrain. Collision diagnostics report the exact blocked coordinate, phase, and material.

### Parallel movement

Split gates can move both halves simultaneously:

```yaml
- type: parallel
  steps:
    - type: translate
      target: left_half
      ...
    - type: translate
      target: right_half
      ...
```

## Triggers

Current trigger support includes authored coordinate/target triggers such as:

- lever
- button/coordinate-style triggers
- right-click
- redstone-style trigger lookup
- stand-on target trigger

Trigger features include:

- one-shot
- delays
- powered/unpowered timelines for levers
- `cancel-vanilla`

## Commands

```text
/wm animation list
/wm animation status <id>
/wm animation play <id> <timeline>
/wm animation materials <id> <target>
/wm animation reset <id>
/wm animation reload
/wm animation debug <id>
```

## Runtime safety

- animation reset/rollback
- orphan display cleanup
- crash journals/checkpoints
- one-shot state checkpointing
- safe content reload preflight
- spatial trigger indexes/performance counters
