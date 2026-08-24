# Co-op / Convergence

Convergence is WorldMemory's host/guest co-op layer.

## Current features

- host invitations
- invite timeout
- capacity revalidation on acceptance
- prevention of pending-invite overwrite/spam
- owner/effective-host tracking
- guests join the host instance
- safe guest return location
- host disconnect grace
- guest reconnect grace
- automatic host session resume
- guest auto-rejoin when the host session remains valid
- safe host leave/disband
- kick individual guests
- party/session status diagnostics

## Commands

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

## Configuration

```yaml
coop:
  invite-timeout-seconds: 60
  host-disconnect-grace-seconds: 30
  guest-reconnect-grace-seconds: 60
  max-party-size: 4
```

The module is disabled in the packaged development profile.

## Reliability behavior

If the host disconnects, WorldMemory keeps the session alive during the configured grace window. If the host returns, ownership is restored. If not, guests are returned safely and the instance unload check runs again.

If the host manually leaves while guests remain, guests are returned first to avoid a hostless live party.
