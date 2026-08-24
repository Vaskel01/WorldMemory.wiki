# Troubleshooting

## Plugin does not enable

Start with the full startup stack trace. Then verify:

```text
Paper/API version
required integrations
JAR version
Java version
```

Current documented JAR: `0.1.0-alpha.53.1`.

### `VerifyError` in `AnimationTriggerListener.onMove`

The original alpha.53 build had a malformed StackMap frame introduced in an older performance patch. Use alpha.53.1 or newer; the frame-fixed build corrects the branch frame and was audited for missing branch StackMap frames.

## `NoSuchMethodError` from Paper/Bukkit

Older alpha.36 builds had binary mismatches involving:

- `BukkitScheduler.runTaskLater(JavaPlugin, ...)`
- `World.spawn(...) -> Object`
- `BlockDisplay` treated as a class instead of an interface

Those compatibility fixes are incorporated into the current build.

## Animation says path is obstructed

Collision protection is intentionally conservative. The log should include the blocked coordinate/material. Inspect it with:

```text
/wm animation debug <id>
/wm builder look
```

Do not disable collision protection until you understand what physical block is being detected.

## Progress resets after restart

Run:

```text
/wm database
```

If persistence is `MEMORY`, this is expected. Enable PostgreSQL in `database.yml` for persistent progression.

## Content reload fails

Use dry-run tools first:

```text
/wm validate
/wm reload --check
/studio validate
/nguard doctor
```

For narrative content, `/studio reload` routes through guarded reload and can refuse while a narrative session is active.

## Dialogue/cutscene becomes stuck

```text
/narrative status
/conversation session
/scene status
/nguard doctor
```

If state/camera/session cleanup is required:

```text
/nguard repair
```

## Orphaned animation displays after a crash

```text
/wm recovery scan
/wm recovery repair
```

## Co-op session did not resume

Check:

```text
/converge status
/converge rejoin
```

Recovery is bounded by host/guest grace windows in `config.yml`.
