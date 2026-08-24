# Instances

The instance subsystem creates and manages per-owner adventure worlds from folder templates.

## Current capabilities

- Owner enters/loads their instance.
- Template folder is prepared and loaded as a Bukkit world.
- Guests can join a host's loaded instance through co-op.
- Membership records include role and effective host.
- Empty instances are scheduled for unload.
- Disconnects are handled by the membership service/co-op reliability layer.
- Database state tracks instance lifecycle.

Instance states in the JAR:

```text
CREATING
INITIALIZING
READY
LOADED
UNLOADING
DORMANT
FAILED
ARCHIVED
```

Roles:

```text
OWNER
GUEST
OBSERVER
ADMIN
```

## Commands

```text
/wm enter
/wm leave
/wm instance info
```

The current admin command explicitly notes that reset/repair is not activated until an authored template migration policy exists.

## Configuration

```yaml
instances:
  lobby-world: "world"
  default-template-id: "route_a"
  default-template-version: 1
  unload-delay-seconds: 90
  template-root: "templates"
  world-prefix: "wm_"
```

The module is **disabled by default** in the packaged development profile.
