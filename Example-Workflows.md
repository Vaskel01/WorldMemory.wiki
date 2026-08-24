# Example Workflows

## Build and test a moving gate

```text
1. Build the closed gate in-game.
2. /wm builder pos1
3. /wm builder pos2
4. /wm builder target-template gate
5. Put the generated target into content/animations/<file>.yml.
6. Add a lever/right-click trigger and open/close timelines.
7. /wm validate
8. /wm reload animations --check
9. /wm reload animations
10. /wm animation debug <id>
11. Test the trigger.
```

## Build a dialogue-driven quest moment

```text
1. /studio new dialogue pale_basin.collector_warning
2. /studio new quest route_a.collector_warning
3. Edit the dialogue and quest YAML.
4. Link NPC dialogue-entry if it should start on interaction.
5. /studio refs pale_basin.collector_warning
6. /studio validate
7. /nguard doctor
8. /studio reload
9. /studio play pale_basin.collector_warning
10. /wm quest status
```

## Build a cinematic scene

```text
1. /cinematic record start pale_basin.bridge_reveal
2. Move to camera shot 1.
3. /cinematic record add camera 0
4. Move to shot 2.
5. /cinematic record add camera 80 smooth
6. Add dialogue/animation/sound/wait steps.
7. /cinematic record show
8. /cinematic record export
9. /studio validate
10. /studio reload
11. /cinematic timeline pale_basin.bridge_reveal
12. /cinematic play pale_basin.bridge_reveal
```

## Build a multi-character scene

```text
1. /studio new scene pale_basin.tribunal_hearing
2. Define audience and cast aliases.
3. Add line/actor-look/actor-move/sync-camera/dialogue/animation steps.
4. /scene validate
5. /scene timeline pale_basin.tribunal_hearing
6. /scene play pale_basin.tribunal_hearing
7. Call it from a story with type: directed-scene.
```

## Safely update production content

```text
/studio backup
/studio validate
/nguard doctor
/wm reload --check
```

Only perform the actual reload when the preflight is clean and no active narrative session blocks it.
