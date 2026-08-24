# Performance and Diagnostics

## Main diagnostics

```text
/wm status
/wm doctor
/wm integrations
/wm database
```

`/wm doctor` reports plugin/version, persistence, content health, integrations, animation definitions/runtime and schema health.

## Animation diagnostics

```text
/wm animation debug <id>
```

Shows definition/runtime details such as targets, timelines, triggers, state, offsets, tasks and active movement.

## Performance runtime

```text
/wm perf
/wm perf status
/wm perf reset
```

Counters include:

- PlayerMove packets
- block crossings
- movement packets skipped by the fast path
- animation trigger-index queries/candidates/rebuilds
- stand-on scans
- WorldGuard cache queries/hits/misses
- cache sizes

## Current optimizations

- quest/WorldGuard movement work only after crossing into a new block
- spatial index for coordinate-based animation triggers
- stand-on prefilter by world/trigger type
- bounded 1-second WorldGuard block-region cache
- trigger index invalidation when animation definitions change
