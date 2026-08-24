# Content File Reference

## Current packaged tree

```text
content/
├─ anchors/
├─ animations/
├─ cutscenes/
├─ dialogue/
├─ gates/
├─ localization/
├─ narrative/
│  ├─ actors/
│  ├─ scenes/
│  └─ speakers/
├─ npcs/
├─ quests/
├─ reactions/
└─ zones/
```

## Zones

Example:

```yaml
id: pale_basin
name-key: zone.pale_basin
worldguard-regions: [wm_pale_basin]
ambience: pale_basin_stable
remnant-pool: pale_basin_general
connections: [sanctuary_to_borough, basin_to_archive]
state-default: stable
allowed-routes: [route_a, route_c, final]
```

The current runtime uses zones/content registration and WorldGuard region matching; some authored fields are foundation for richer world-state systems.

## NPCs

```yaml
id: pale_basin.ash_collector
scope: instance
platform:
  citizens-type: PLAYER
  skin-key: ash_collector
spawn:
  zone: pale_basin
  location-id: collector_default
state-default: alive
faction: sanctuary
reaction-profile: remnant_researcher
dialogue-entry: collector.first_meeting
```

`dialogue-entry` is active for narrative auto-dialogue. Other metadata such as faction/reaction-profile is useful authoring/foundation data but is not a complete standalone faction/reaction runtime in this build.

## Anchors

See [Recall and Ash Anchors](Recall-and-Ash-Anchors).

## Animations

See [Animation Core](Animation-Core).

## Legacy gates

See [Legacy Gates](Legacy-Gates).

## Quests

See [Quests and Progression](Quests-and-Progression).

## Dialogue

See [Dialogue and Choices](Dialogue-and-Choices), [Actors and Relationships](Actors-and-Relationships), and [Conversation Flow and Sessions](Conversation-Flow-and-Sessions).

## Narrative stories

Stored directly under `content/narrative/*.yml` (alongside presentation/conversation config) and use scene/step structure documented in [Narrative Core](Narrative-Core).

## Actors

`content/narrative/actors/*.yml` — relationships, flags/default state, cues, ambient barks.

## Speakers

`content/narrative/speakers/*.yml` — display name/subtitle/voice presentation metadata.

## Directed scenes

`content/narrative/scenes/*.yml` — cast, audience and staged steps.

## Cutscenes

`content/cutscenes/*.yml` — cinematic sequences.

## Reactions

A sample reaction YAML exists, but no dedicated reaction runtime is present in the audited JAR. Treat this directory as foundation/authored content for now.
