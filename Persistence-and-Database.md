# Persistence and Database

WorldMemory supports PostgreSQL with a temporary in-memory fallback.

## Development mode

Packaged `database.yml`:

```yaml
enabled: false
required: true
host: "127.0.0.1"
port: 5432
database: "worldmemory"
username: "worldmemory"
password: "change-me"
sslmode: "prefer"
max-pool-size: 8
connection-timeout-ms: 5000
```

With `enabled: false`, progress resets on restart.

## Current active persistence areas

The current runtime concretely uses persistence for areas including:

- players/profile data
- instances/memberships
- Ash wallets/transactions
- anchor state
- remnants
- co-op session/member data
- quests/objectives
- audit/recovery data

Narrative V1 also stores several author/runtime states as atomic files under `plugins/WorldMemory/narrative/`, including story saves, actor state/history, flow state and editor markers.

## Schema foundation

The base migration also defines tables for future/extended systems such as:

- `world_mutations`
- `zone_states`
- `zone_connections`
- `npc_states`
- `npc_relationships`
- `faction_states`
- `memory_actions`
- `memory_scores`
- `memory_flags`
- `reaction_history`
- `encounter_sessions`
- `boss_outcomes`
- `custom_items`
- `collective_metrics`
- `phantom_recordings`

These tables demonstrate planned/foundation data modeling. Their presence **does not mean alpha.53.1 exposes a complete player-facing faction/boss/custom-item/phantom system**.

## Migrations

Bundled migration:

```text
db/migration/V001__worldmemory_base.sql
```

The PostgreSQL driver is declared as a plugin library dependency.
