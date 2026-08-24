# Content Packs, Validation, and Safe Reloads

WorldMemory content lives under:

```text
plugins/WorldMemory/content/
```

The packaged content includes directories for anchors, animations, cutscenes, dialogue, gates, localization, narrative actors/scenes/speakers, NPCs, quests, reactions and zones.

## Manifest version

`content/manifest.yml` is checked against:

```yaml
content:
  required-content-version: "1.0.0"
```

A mismatch is a validation error.

## Dry-run validation

```text
/wm validate
/wm reload --check
/wm content validate
```

These use candidate loaders and do not replace live content.

## Scoped reload

```text
/wm reload all
/wm reload content
/wm reload animations
/wm reload zones
/wm reload anchors
/wm reload gates
/wm reload quests
/wm reload <zone-id>
```

Add `--check` for validation only.

## Atomic/safe behavior

Before committing a reload WorldMemory can:

1. Load candidate content into temporary structures.
2. Validate content and animation definitions.
3. Check manifest/schema version.
4. Abort without touching live state on failure.
5. Create a backup before a committed reload.
6. Restore the previous in-memory registry if commit fails.

Narrative content adds a stricter guard layer; see [Narrative Hardening](Narrative-Hardening).

## Production mode

With:

```yaml
production-mode: true
```

live hot reload is restricted. Validation/dry-run remains available.

## Inspection

```text
/wm inspect <id>
```

can inspect loaded animations, zones, anchors and legacy gates.
