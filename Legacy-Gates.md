# Legacy Gates

WorldMemory retains a backwards-compatibility gate system for older `content/gates/*.yml` definitions.

Example:

```yaml
id: pale_basin.main_gate
enabled: false
world: ""
lever: { x: 0, y: 0, z: 0 }
gate:
  min: { x: 0, y: 0, z: 0 }
  max: { x: 0, y: 0, z: 0 }
movement:
  distance: 8
  interval-ticks: 2
  close-on-unpower: true
  initial-state: lever
  prevent-collision: true
  apply-physics: false
```

The generic [Animation Core](Animation-Core) is the preferred system for new content because it supports multiple targets, timelines, parallel movement, BlockDisplays, moving platforms, richer triggers and narrative integration.

`modules.gates` remains enabled by default as a compatibility adapter.
