# Permissions and Integrations

## Permissions

| Permission | Default | Purpose |
|---|---|---|
| `worldmemory.play` | everyone | Base `/wm` and `/narrative` access |
| `worldmemory.instance.enter` | everyone | Enter an instance |
| `worldmemory.coop.use` | everyone | `/converge` |
| `worldmemory.coop.invite` | everyone | Send Convergence invites |
| `worldmemory.settings` | everyone | Player settings foundation |
| `worldmemory.remnant.messages` | everyone | Remnant message access |
| `worldmemory.admin` | op | Parent admin permission |
| `worldmemory.admin.player` | op | Player administration |
| `worldmemory.admin.instance` | op | Instance administration |
| `worldmemory.admin.progression` | op | Ash/quest progression administration |
| `worldmemory.admin.remnant` | op | Remnant administration |
| `worldmemory.builder` | op | Builder tools |
| `worldmemory.devtools` | op | Diagnostics/animation/content developer tools |
| `worldmemory.content.reload` | op | Safe content reload |
| `worldmemory.narrative.admin` | op | Scene/studio/guard narrative tooling |

`worldmemory.admin` grants the four admin children plus `worldmemory.narrative.admin`.

## Integration health

Use:

```text
/wm integrations
/wm doctor
```

Packaged integration policy:

### Required
- WorldEdit
- WorldGuard
- Citizens

### Optional
- MythicMobs
- PlaceholderAPI
- LuckPerms
- ProtocolLib
- BetonQuest

### Current concrete uses

- **WorldEdit** — schematic-backed Recall/Ash Anchor structure placement.
- **WorldGuard** — quest `enter_zone` objective checks and builder region inspection.
- **Citizens** — NPC identity/dialogue integration and actor-oriented workflows.

The remaining optional dependencies are health-checked/soft-dependent in the current build; do not assume every one has a complete dedicated WorldMemory feature path yet.
