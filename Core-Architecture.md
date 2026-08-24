# Core Architecture

WorldMemory is organized as composable runtime services rather than one monolithic story engine.

```text
WorldMemoryPlugin
  └─ WorldMemoryBootstrap
      ├─ Integration health
      ├─ Config/database/content
      ├─ Profile + instance services
      ├─ Ash + Recall/Anchor services
      ├─ Remnants
      ├─ Animation Core
      ├─ Quest Runtime
      ├─ Co-op Reliability
      ├─ Runtime Recovery
      ├─ Performance Runtime
      ├─ World Builder Tools
      └─ Narrative stack
```

## Narrative stack

```text
NarrativeCore
  └─ NarrativeBridge
      ├─ NarrativeComposition
      ├─ NarrativeFlow
      ├─ NarrativeActors
      └─ NarrativeSessions

NarrativeDirector    -> cinematic editor/runtime extensions
NarrativeScenes      -> multi-character staged scenes
NarrativePresentation-> native dialog/subtitle renderer
NarrativeStudio      -> unified authoring workspace
NarrativeHardening   -> guard/repair/safe reload
```

## Design principles in the current build

- **YAML-first authoring** — content is data, not hardcoded story logic.
- **Renderer-independent narrative** — the story graph owns logic; presentation adapters display it.
- **Blocking narrative actions** — cutscenes/dialogues/animations can pause story execution until they finish.
- **Safe development workflow** — validate/preflight before swapping live content.
- **Physical-world authority** — recovery and checkpoint logic tries to avoid silently damaging terrain.
- **Owner-scoped progression** — co-op can credit the effective host/owner when appropriate.
