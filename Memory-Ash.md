# Memory Ash

Memory Ash is WorldMemory's player resource/economy layer.

## Wallet model

The runtime/database model supports:

- current Ash
- capacity
- saturation
- reserved Ash
- transaction history/idempotency

Packaged defaults:

```yaml
ash:
  starting-ash: 0
  starting-capacity: 100
  death-loss-percent: 25
```

## Commands

```text
/wm ash get [player]
/wm ash add <player> <amount>
/wm ash set <player> <amount>
```

Admin changes are recorded through the audit/transaction path when applicable.

## Recall integration

Ash Anchors can specify:

```yaml
cost:
  ash: 25
  saturation: 4
```

The packaged development config currently has `recall.charge-ash: false`, so you can test Recall without the Ash module.

## Persistence

PostgreSQL tables include `ash_wallets` and `ash_transactions`. In MEMORY mode the wallet is temporary and resets on restart.
