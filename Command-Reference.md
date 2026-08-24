# Command Reference

This page lists the command surface present in `0.1.0-alpha.53.1`.

## `/wm` / `/worldmemory`

### Core

```text
/wm help
/wm status
/wm doctor
/wm modules
/wm integrations
/wm profile
/wm database
```

### Instances

```text
/wm enter
/wm leave
/wm instance info
```

### Memory Ash

```text
/wm ash get [player]
/wm ash add <player> <amount>
/wm ash set <player> <amount>
```

### Recall / Anchors

```text
/wm anchor inspect <anchor-id>
/wm anchor activate <anchor-id>
```

### Remnants

```text
/wm remnant
```

Displays the player's stored remnant information/count through the current repository.

### Animation Core

```text
/wm animation list
/wm animation status <definition-id>
/wm animation play <definition-id> <timeline>
/wm animation materials <definition-id> <target-id>
/wm animation reset <definition-id>
/wm animation reload
/wm animation debug <definition-id>
```

`/wm animate ...` is accepted as an animation alias in the command implementation.

### Content integrity

```text
/wm validate
/wm reload [scope] [--check]
/wm inspect <content-id>

/wm content report
/wm content validate
/wm content reload [scope] [--check]
```

Supported safe reload scopes include:

```text
all
content
animations
zones
anchors
gates
quests
<zone-id>
```

### Recovery

```text
/wm recovery status
/wm recovery scan
/wm recovery repair [animation-id]
```

### Performance

```text
/wm perf
/wm perf status
/wm perf reset
```

### Quests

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

### Builder

```text
/wm builder here
/wm builder look [distance]
/wm builder nearby [radius]
/wm builder regions
/wm builder pos1 [here|look]
/wm builder pos2 [here|look]
/wm builder selection
/wm builder clear
/wm builder goto <content-id>
/wm builder target-template <target-id>
/wm builder trigger-template <trigger-id> [timeline]
/wm builder anchor-template <anchor-id> [zone]
```

## `/converge`

```text
/converge help
/converge invite <player>
/converge accept <host>
/converge decline
/converge leave
/converge party
/converge status
/converge kick <player>
/converge disband
/converge rejoin
```

## `/narrative` (`/story`, `/wmn`)

```text
/narrative help
/narrative status [player]
/narrative choose <number>
/narrative resume [player]
/narrative stop [player]
/narrative vars [player]
/narrative list [all|dialogues|stories|cutscenes|npcs]
/narrative inspect <id>
/narrative validate
/narrative reload
/narrative play dialogue <id> [player]
/narrative play story <id> [player]
/narrative play cutscene <id> [player]
/narrative camera here [duration-ticks]
/narrative template dialogue|story|cutscene <id>
```

## `/cinematic` (`/cine`, `/cutscene`)

```text
/cinematic help
/cinematic list
/cinematic validate
/cinematic timeline <cutscene-id>
/cinematic play <cutscene-id> [step]
/cinematic stop

/cinematic mark <name>
/cinematic marks
/cinematic unmark <name>
/cinematic camera <marker> [duration-ticks] [easing]
/cinematic lookat <camera-marker> <target-marker> [duration-ticks] [easing]

/cinematic record start <id>
/cinematic record add <type> ...
/cinematic record show
/cinematic record undo
/cinematic record export [force]
/cinematic record cancel
```

Recorder step types include camera, wait, dialogue, animation, sound, title, player-move, npc-move, and npc-look.

## `/actor` (`/wmactor`, `/character`)

```text
/actor help
/actor list
/actor inspect <actor-id>
/actor status <actor-id> [player]
/actor history [actor-id] [player]
/actor validate
/actor reload

/actor set <actor> <relationship> <value> [player]
/actor add <actor> <relationship> <value> [player]
/actor flag <actor> <flag> <true|false> [player]
/actor emotion <actor> <value> [player]
/actor pose <actor> <value> [player]
/actor reset <actor> [player]
```

## `/conversation` (`/convo`, `/wmconversation`)

```text
/conversation help
/conversation list
/conversation graph <dialogue-id>
/conversation trace [player]
/conversation validate
/conversation reload
/conversation bark <actor-id> [player]
/conversation reset [player]

/conversation session [player]
/conversation queue [player]
/conversation participants [player]
/conversation clear [player]
```

## `/scene` (`/stage`, `/wmscene`)

```text
/scene help
/scene list
/scene inspect <id>
/scene timeline <id>
/scene play <id> [player]
/scene stop [player]
/scene status [player]
/scene participants [player]
/scene validate
/scene reload
```

## `/studio` (`/wmstudio`, `/storystudio`)

```text
/studio help
/studio status
/studio index
/studio tools

/studio new <dialogue|story|cutscene|scene|actor|speaker|quest> <id>
/studio duplicate <type> <source-id> <new-id>
/studio where <id>
/studio refs <id>
/studio find <text>
/studio outline <id>
/studio recent [count]

/studio play <id>
/studio inspect <id>
/studio timeline <id>
/studio graph <dialogue-id>

/studio validate
/studio reload
/studio backup
```

## `/narrativeguard` (`/nguard`, `/storyguard`)

```text
/nguard help
/nguard status
/nguard doctor
/nguard reload
/nguard repair
/nguard backup
```
