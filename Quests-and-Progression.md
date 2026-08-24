# Quests and Progression

Quest definitions live under:

```text
content/quests/
```

## Example

```yaml
id: route_a.first_procession
scope: owner
route: route_a
stages:
  meet_collector:
    objectives:
      - id: talk_collector
        type: talk_to_npc
        target: pale_basin.ash_collector
    next-stage: cross_bridge

  cross_bridge:
    objectives:
      - id: activate_bridge
        type: activate_anchor
        target: pale_basin.procession_bridge
      - id: reach_road
        type: enter_zone
        target: pale_basin.meridian_road
```

## Current automatic objective signals

- `talk_to_npc`
- `activate_anchor`
- `enter_zone` through WorldGuard region checks

Narrative events can also be forwarded into the quest signal system by the actor/narrative layer.

## Owner scope

`scope: owner` makes co-op progression resolve to the effective host/owner when the current instance membership is known.

## Persistence

PostgreSQL uses:

- `quests`
- `quest_objectives`

MEMORY mode works for testing but resets on restart.

## Commands

```text
/wm quest status
/wm quest list
/wm quest validate
/wm quest reload
/wm quest start <quest-id> [player]
/wm quest reset <quest-id> [player]
/wm quest signal <type> <target> [player]
/wm quest complete <objective-id> [player]
```
