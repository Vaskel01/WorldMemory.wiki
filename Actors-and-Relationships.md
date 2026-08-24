# Actors and Relationships

Actors are persistent narrative identities layered over NPC/entity presentation.

Actor files:

```text
content/narrative/actors/
```

## Profile example

```yaml
id: pale_basin.ash_collector
display-name: "Ash Collector"
aliases: ["Ash Collector", "ash_collector"]
relationships:
  trust: 0
  respect: 0
  fear: 0
  affinity: 0
state:
  default-emotion: neutral
  default-pose: standing
presentation:
  look-at-player: true
```

Relationship axes are extensible; the engine stores named numeric values per player/actor.

## Conditional choice

```yaml
when:
  actor-condition:
    actor: pale_basin.ash_collector
    relationship: trust
    minimum: 2
```

## Choice effects

```yaml
relationship:
  add:
    trust: 1
    affinity: 0.5
actor-flags:
  reassured: true
emotion: relieved
```

## Actor state

Current actor layer supports:

- relationships
- boolean flags
- persistent emotion
- persistent pose
- best-effort look-at/pose/emotion cues on a matching nearby entity
- narrative event emission
- conversation history
- actor interpolation tokens

Examples:

```text
%actor:pale_basin.ash_collector:trust%
%actor:pale_basin.ash_collector:emotion%
%actor:pale_basin.ash_collector:flag.reassured%
```

## Commands

Use `/actor help`; full list is in [Command Reference](Command-Reference).
