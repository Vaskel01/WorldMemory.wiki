# World Builder Tools

The `/wm builder` workspace speeds up coordinate-heavy content authoring.

## Position context

```text
/wm builder here
/wm builder look [distance]
/wm builder regions
```

Use these to inspect current coordinates, facing, block data, WorldGuard regions and nearby WorldMemory context.

## Nearby content

```text
/wm builder nearby [radius]
```

Finds nearby anchors, animation targets/triggers and legacy gates.

## Cuboid selection

```text
/wm builder pos1 [here|look]
/wm builder pos2 [here|look]
/wm builder selection
/wm builder clear
```

The selection report includes normalized bounds, dimensions and volume.

## Generate YAML

```text
/wm builder target-template <target-id>
/wm builder trigger-template <trigger-id> [timeline]
/wm builder anchor-template <anchor-id> [zone]
```

These generate copyable starter YAML using your current selection/location.

## Navigation

```text
/wm builder goto <content-id>
```

Can resolve several content types so builders do not need to manually search YAML for coordinates.

## Recommended loop

```text
build in world
→ select/inspect with /wm builder
→ generate or edit YAML
→ /wm validate
→ /wm reload --check
→ reload
→ /wm inspect
→ play-test
```
