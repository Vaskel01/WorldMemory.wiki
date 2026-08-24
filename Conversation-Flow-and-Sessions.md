# Conversation Flow and Sessions

Alpha.49 and alpha.50 add reusable graph flow, persistent conversation history, priority sessions and cross-file composition.

## Local call/return

```yaml
call_memory_fragment:
  speaker: narrator
  text: ""
  flow:
    call: memory_fragment_start
    return-to: after_memory_fragment
```

Return node:

```yaml
flow:
  return: true
```

## Weighted variants

```yaml
flow:
  variants:
    - id: first_meeting
      node: greeting_first
      weight: 4
      once: true
    - id: repeat_warm
      node: greeting_repeat
      weight: 3
      cooldown-seconds: 15
  fallback: greeting_short
```

## Persistent gates

Flow supports:

- once-only nodes/variants
- cooldowns
- visit counts
- conversation-history conditions
- flow interpolation tokens

## Ambient barks

Actor profiles may define non-blocking proximity barks with radius, chance, priority, cooldown and weighted lines. Barks do not interrupt an active dialogue.

## Cross-file composition

```yaml
imports:
  - dialogue: library.common_memory
    as: memory
```

Imported nodes become namespaced, e.g. `memory.memory_start`, and internal edges are rewritten automatically.

## Session priority

```yaml
flow:
  priority: 20
  interruptible: true
```

A higher-priority dialogue may pause an interruptible active dialogue. The session manager preserves the node, original completion callback, flow stack, audience and session metadata, then resumes it after the interruption.

Lower-priority requests are queued.

## Shared audience

```yaml
session:
  audience-radius: 8
  mirror-audience: true
```

The owner controls choices; nearby participants receive a mirrored transcript.

## Commands

```text
/conversation graph <dialogue-id>
/conversation trace [player]
/conversation session [player]
/conversation queue [player]
/conversation participants [player]
/conversation validate
```
