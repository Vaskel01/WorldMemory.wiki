# Narrative Hardening / Production Guard

Alpha.53 adds runtime protection around the completed Narrative Core V1.

## Runtime protections

- dialogue render-loop budget: **80 node renders / 5 seconds**
- automatic no-choice dialogue-cycle detection
- story scene-chain cycle warnings
- stalled story/cutscene/scene watchdog warnings
- offline narrative-session cleanup after a 60-second grace window
- orphan cinematic-camera detection and repair
- state schema marker and automatic pre-schema backup

## Safe reload

`/nguard reload` and `/studio reload` perform additional checks:

1. Refuse reload while dialogue/story/cutscene/scene runtime is active.
2. YAML syntax preflight.
3. Duplicate-ID preflight.
4. Back up authored content.
5. Snapshot live static collections in memory.
6. Reload and validate.
7. Roll back to previous definitions on hard errors.

## Commands

```text
/nguard status
/nguard doctor
/nguard reload
/nguard repair
/nguard backup
```

Use `/nguard repair` after abnormal disconnect/camera/session problems.

## Important distinction

`/wm doctor` checks overall plugin/runtime health. `/nguard doctor` is narrative-specific and looks for graph/runtime hazards.
