# Configuration

WorldMemory's main runtime configuration is `plugins/WorldMemory/config.yml`.

## Core

```yaml
server-id: "paper-26-2-main"
production-mode: false
```

`production-mode: true` restricts dangerous live reload operations. Dry-run validation remains available.

## Modules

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

- `instances` — per-owner template worlds
- `ash` — Memory Ash wallet/cost economy
- `recall` — Ash Anchor Recall structures
- `remnants` — death-remnant system
- `coop` — Convergence party/guest sessions
- `quests` — quest runtime
- `narrative` — dialogue/story/cutscene runtime
- `animations` — generic animation engine
- `gates` — legacy `content/gates/*.yml` adapter

Restart Paper after changing module toggles.

## Narrative defaults

```yaml
narrative:
  default-locale: "en_us"
  auto-npc-dialogue: true
  clickable-choices: true
  save-checkpoints: true
```

## Animation limit

```yaml
animations:
  max-display-blocks: 512
```

Large translations can fall back from the smooth BlockDisplay renderer to a rigid block-step approach.

## Recall development settings

```yaml
recall:
  require-instance: false
  enforce-story-requirements: false
  charge-ash: false
  persist-anchor-state: false
  ignore-air: true
  safe-restore: true
  right-click-anchors: true
  particles-enabled: true
  sounds-enabled: true
  disappear-effects-enabled: true
```

The packaged profile intentionally lets Recall work in the normal Bukkit world without enabling instances/Ash.

## Instances

```yaml
instances:
  lobby-world: "world"
  default-template-id: "route_a"
  default-template-version: 1
  unload-delay-seconds: 90
  template-root: "templates"
  world-prefix: "wm_"
```

## Ash

```yaml
ash:
  starting-ash: 0
  starting-capacity: 100
  death-loss-percent: 25
```

## Remnants

```yaml
remnants:
  enabled: true
  default-message-key: "remnant.message.default"
  share-previous-on-death: true
```

The module toggle still controls whether the runtime is active.

## Co-op

```yaml
coop:
  invite-timeout-seconds: 60
  host-disconnect-grace-seconds: 30
  guest-reconnect-grace-seconds: 60
  max-party-size: 4
```

## Content version

```yaml
content:
  required-content-version: "1.0.0"
  template-version: 1
```

The manifest is validated before safe content reloads.
