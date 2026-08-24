# WorldMemory Wiki

> **Current documented build:** `WorldMemory 0.1.0-alpha.53.1`  
> **Server API:** Paper `26.2`  
> **Plugin type:** Server-side instanced narrative/action-adventure engine

WorldMemory is a Paper plugin for building a narrative-driven Minecraft adventure using YAML-authored content. The current build combines world instancing, Recall/Ash Anchors, generic world animations, quests, co-op, crash recovery, builder tools, and a complete **Narrative Core V1** with dialogue, actors, cutscenes, staged scenes, cinematic authoring, conversation flow, and hardening tools.

This wiki was generated from the actual `0.1.0-alpha.53.1` JAR and its bundled configuration/content examples.

## Current feature areas

| Area | Current capability |
|---|---|
| Core | Module toggles, dependency health, profiles, content reporting, diagnostics |
| Instances | Per-owner world instances from folder templates, guest membership, unload handling |
| Memory Ash | Wallet/capacity/saturation model with admin controls and transaction persistence |
| Recall | Temporary schematic reconstruction through Ash Anchors with particles, sounds, safe rollback |
| Remnants | Death-created personal remnants, Ash loss, previous-remnant sharing model |
| Animations | Cuboid targets, sounds, waits, smooth BlockDisplay translation, parallel steps, collision protection, moving platforms, triggers |
| Quests | YAML quest stages/objectives, NPC/Anchor/WorldGuard signals, owner-scoped co-op progress |
| Co-op | Invitations, host/guest sessions, reconnect grace, capacity/race protection, party management |
| Content tools | Validation, atomic/safe reloads, backups, scoped reloads, inspection |
| Recovery | Dirty-shutdown detection, animation journals, orphan display cleanup, checkpoints |
| Performance | Movement fast path, trigger indexes, WorldGuard cache, runtime counters |
| World Builder | In-game coordinate/selection tools, nearby content discovery, YAML starter generation |
| Narrative Core | Stories, variables, conditions, checkpoints, dialogue, cutscenes, quests/animations as blocking actions |
| Actors | Relationships, flags, emotion/pose, actor cues, history, conditional dialogue |
| Conversation Flow | Weighted variants, once/cooldown gates, call/return, ambient barks, graph validation |
| Narrative Sessions | Priority queues, interruption/resume, cross-file dialogue composition, shared audiences |
| Cinematics | Camera keyframes, timeline preview, in-game recording, actor movement/look, fade hooks |
| Directed Scenes | Multi-character staged scenes, NPC↔NPC lines, blocking actor/camera/dialogue/animation beats |
| Narrative Studio | Unified `/studio` authoring workspace |
| Narrative Guard | Loop/cycle protection, stuck runtime diagnostics, safe reload/rollback, orphan camera repair |

## Default module profile

The packaged `config.yml` is a development profile:

```yaml
modules:
  instances: false
  ash: false
  recall: true
  remnants: false
  coop: false
  quests: true
  narrative: true
  animations: true
  gates: true
```

A feature being present in the JAR does **not** mean it is enabled by default. See [Configuration](Configuration).

## Start here

- [Installation and Requirements](Installation-and-Requirements)
- [Configuration](Configuration)
- [Command Reference](Command-Reference)
- [Content File Reference](Content-File-Reference)
- [Narrative Core](Narrative-Core)
- [Narrative Studio](Narrative-Studio)
- [Troubleshooting](Troubleshooting)
