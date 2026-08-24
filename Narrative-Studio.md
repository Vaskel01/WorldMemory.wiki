# Narrative Studio

`/studio` is the unified authoring workspace added after the individual narrative editors were already functional.

## Create starter files

```text
/studio new dialogue <id>
/studio new story <id>
/studio new cutscene <id>
/studio new scene <id>
/studio new actor <id>
/studio new speaker <id>
/studio new quest <id>
```

## Duplicate

```text
/studio duplicate <type> <source-id> <new-id>
```

Useful when creating variants without manually copying files and forgetting to change IDs.

## Discover/navigation

```text
/studio where <id>
/studio refs <id>
/studio find <text>
/studio outline <id>
/studio recent [count]
/studio index
```

`refs` is especially useful before renaming/deleting content because it scans authored narrative content for references.

## Unified preview routing

```text
/studio play <id>
/studio inspect <id>
/studio timeline <id>
/studio graph <dialogue-id>
```

Studio figures out the content type and delegates to the appropriate runtime/editor.

## Validation/reload

```text
/studio validate
/studio reload
/studio backup
```

In alpha.53+, Studio reload routes through the Narrative Guard safe reload rather than blindly replacing live definitions.

## Recommended authoring loop

```text
/studio new ...
→ edit YAML
→ /studio refs <id>
→ /studio validate
→ /nguard doctor
→ /studio reload
→ /studio play <id>
→ iterate
```
