# Crash Recovery

WorldMemory includes a runtime recovery layer for interrupted world animations.

## Recovery data

Stored under:

```text
plugins/WorldMemory/recovery/
  session.properties
  operations/
  checkpoints/
```

## What is protected

- dirty/unclean shutdown detection
- in-flight animation operation journals
- original source-block snapshots before translation
- startup rollback of interrupted translations
- WorldMemory-owned BlockDisplay tagging
- orphan BlockDisplay cleanup
- stable animation offset checkpoints
- one-shot trigger checkpoint reconciliation
- normal shutdown clean marker

## Commands

```text
/wm recovery status
/wm recovery scan
/wm recovery repair
/wm recovery repair <animation-id>
```

`repair` refuses to run while animations are active.

## Recovery philosophy

WorldMemory does not attempt to persist every animation tick. It journals the operation and stable state so a crash can be repaired to a safe physical-world state instead of resuming an arbitrary 47% animation position.
