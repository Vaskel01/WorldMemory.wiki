# Dialogue and Choices

Dialogue files live under:

```text
content/dialogue/
```

## Basic dialogue

```yaml
id: collector.first_meeting
entry: start
nodes:
  start:
    speaker: pale_basin.ash_collector
    text-key: dialogue.collector.first_meeting.start
    choices:
      - id: continue
        text-key: dialogue.common.continue
        end: true
```

Nodes can use direct `text:` or localized `text-key:`.

## Branching

```yaml
choices:
  - id: ask
    text: "What is the Ash?"
    next: explain_ash

  - id: leave
    text: "I should go."
    end: true
```

## Narrative presentation

The alpha.46 adapter supports:

- Paper native Dialog API choice rendering when available
- clickable-chat fallback
- subtitles/title presentation
- choice numbers
- configurable dialog width/columns
- speaker voice cues
- Skip/Close through the safe narrative stop path

Configuration:

```yaml
renderer:
  native-dialogs: true
  subtitles: true
  choice-numbers: true
  dialog-width: 360
  choice-columns: 1
```

## NPC auto-dialogue

NPC definitions can specify:

```yaml
dialogue-entry: collector.first_meeting
```

With `narrative.auto-npc-dialogue: true`, interaction can start the linked dialogue automatically.

## Conditions/actions

Dialogue conditions can use story state, actor state and conversation history. See:

- [Actors and Relationships](Actors-and-Relationships)
- [Conversation Flow and Sessions](Conversation-Flow-and-Sessions)
