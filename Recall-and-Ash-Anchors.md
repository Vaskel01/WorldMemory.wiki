# Recall and Ash Anchors

Recall temporarily reconstructs remembered structures from WorldEdit schematics.

## Anchor definition

Bundled example: `content/anchors/procession_bridge.yml`.

```yaml
id: pale_basin.procession_bridge
zone: pale_basin
type: temporary_structure
origin:
  x: 120
  y: 64
  z: -40
cost:
  ash: 25
  saturation: 4
schematics:
  recalled: pale_basin/procession_bridge_recalled.schem
  ruined: pale_basin/procession_bridge_ruined.schem
duration: 30s
```

## Reconstruction styles

The content example documents:

```text
instant
bottom_up
top_down
radial
wave
random_ash
```

Reconstruction can control blocks-per-tick and interval ticks.

## Effects

Anchors support authored:

- reconstruction particles
- start/trail/finish/disappear sounds
- disappear burst
- safe restoration after expiry
- ignored schematic air

## Safe restore

With:

```yaml
recall:
  ignore-air: true
  safe-restore: true
```

WorldMemory captures the pre-Recall block state where the schematic can place blocks, then restores that snapshot when the temporary memory expires. This avoids pasting schematic air over unrelated terrain.

## Physical Anchor interaction

Anchor content can define an interaction hitbox and either direct activation or a chest-style menu:

```yaml
interaction:
  enabled: true
  mode: menu
  center: { x: 120, y: 64, z: -40 }
  radius: { x: 2, y: 3, z: 2 }
```

The menu supports custom items, lore, messages, sounds, cooldown presentation, and placeholders such as `{anchor_name}`, `{ash_cost}`, `{duration}`, `{cooldown_remaining}` and `{resonance}`.

## Commands

```text
/wm anchor inspect <anchor-id>
/wm anchor activate <anchor-id>
```

## Quest integration

Successful Anchor activation emits the quest signal used by `activate_anchor` objectives.
