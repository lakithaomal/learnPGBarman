# pgBarman

## Why Do We Need Backups

Backups are needed to safeguard critical data. Backups also need to be continually
tested so that we know the restore procedure actually works before something goes wrong.

### DB Failure Reasons

- DB server crash
- Batch process incorrectly modifies data
- Human error
- Corrupted files
- Testing failures
- Storage array failure

---

## Requirements for Recovery

Three key metrics are typically defined:

- **RPO (Recovery Point Objective):** How far back do we recover to — the maximum
  acceptable data loss.
- **RTO (Recovery Time Objective):** How fast do we need to be back online.
- **Backup Retention:** How far back we need to be able to restore to if needed.

---

## Types of Backups

- Physical backups
- Logical backups

---

## Physical Backups

These are actual folder copies or snapshots of data — the entire data directory is
included. Physical backups can be taken while the database is live or offline.
They are generally faster than logical backups and allow point-in-time recovery since
we take snapshots at given intervals. Backups can be taken incrementally or all at once.

Physical backups lack flexibility however — it is all or nothing. We cannot restore
specific tables in isolation.

---

### Offline Physical Backups

#### Steps

1. Shut down the database
2. Copy the data directory
3. Start the database

We do not need WAL for offline backups since we have a complete, consistent snapshot
of storage at one moment. Because we cannot afford offline databases in most real
environments, offline backups are rare in practice.

---

### Online Physical Backups

Since we need not shut down the database, online backups are the standard approach.
For online backups WAL must be involved — the database continues writing during the
backup, so WAL is needed to bring the backup to a consistent state on restore.

---

## WAL (Write-Ahead Log)

WAL is PostgreSQL's change journal — every modification to data is written here first,
before touching the actual data files. The `wal_level` setting controls how much
information PostgreSQL writes into that journal.

### WAL Levels

#### `minimal`

The bare minimum needed for crash recovery. PostgreSQL writes just enough to undo an
incomplete transaction after a crash. Replication is impossible at this level because
replicas do not have enough information to reconstruct what happened.

#### `replica` (what we use)

Everything in `minimal`, plus enough detail for streaming replication and base backups.
Replica servers can replay this WAL and stay in sync with the primary. This is the
default in modern PostgreSQL and is what you need for Patroni and pgBarman.

#### `logical`

Everything in `replica`, plus extra metadata needed for logical replication —
replicating individual tables to different databases, or tools like Debezium that
decode WAL into a stream of change events. More data is written per transaction, so
there is slightly more overhead.

In our Patroni config we explicitly set:

```yaml
parameters:
  wal_level: replica
```

---

### WAL Segments

PostgreSQL writes WAL in **segments** — 16MB files by default. Once a segment is full
and its data has been safely flushed to disk, PostgreSQL **recycles** it (overwrites it
with new WAL). This is fine for crash recovery, but it means older WAL is gone forever.

For point-in-time recovery you need to keep WAL indefinitely (or at least as far back
as your oldest backup). `archive_mode` and `archive_command` are how PostgreSQL hands
those segments off before recycling them.

---

### `archive_mode = on`

A simple switch that tells PostgreSQL: "before you recycle a WAL segment, call the
archive command on it." It does not define where WAL goes — that is the archive
command's job.

```
WAL segment fills up
       │
       ▼
archive_mode = on?
       │ yes
       ▼
run archive_command on this file
       │ success (exit 0)
       ▼
PostgreSQL recycles the segment
```

If `archive_command` returns a non-zero exit code, PostgreSQL **does not recycle the
segment** and retries later. WAL is never discarded until it has been successfully
archived.

---

### `archive_command`

A shell command PostgreSQL runs for each completed WAL segment. PostgreSQL substitutes
two placeholders:

| Placeholder | Expands to |
|---|---|
| `%p` | Full path to the WAL file on disk |
| `%f` | Just the filename |

In our Patroni config:

```
archive_command: 'barman-wal-archive barman pg-ha-cluster %p'
```

| Part | Meaning |
|---|---|
| `barman-wal-archive` | CLI tool from the `barman-cli` package, installed on PG nodes |
| `barman` | Hostname of the barman server (added to `/etc/hosts`) |
| `pg-ha-cluster` | The cluster name in Barman's config |
| `%p` | PostgreSQL fills this in with the WAL file path |

So for every completed WAL segment, PostgreSQL runs something like:

```bash
barman-wal-archive barman pg-ha-cluster /var/lib/postgresql/18/main/pg_wal/000000010000000000000001
```

`barman-wal-archive` SSH's into the barman server as the `postgres` user and copies
that file into Barman's WAL archive directory.

---

### How archive_mode and archive_command Fit Into pgBarman

Barman has two separate ways to receive WAL from the primary. They are complementary,
not alternatives:

```
┌──────────────────────────────────────────────────────────┐
│                      PRIMARY                             │
│                                                          │
│  WAL segment fills (16MB) ──► archive_command ──────────┼──► Barman WAL archive
│                                                          │    (file copy over SSH)
│  WAL bytes written ─────────► streaming replication ────┼──► Barman streaming WAL
│                                (continuous, real-time)  │    receiver
└──────────────────────────────────────────────────────────┘
```

**`archive_command` (file-based archiving):**
- Ships completed 16MB WAL segments after they fill up
- There is always a gap between the last archive and now — up to 16MB of unarchived WAL
- Reliable — PostgreSQL retries until it succeeds
- In our config: `archiver = off` in Barman means we are not using this as the primary WAL source

**Streaming WAL receiver (what we use):**
- Barman opens a replication connection to the primary, just like a replica does
- WAL bytes arrive at Barman in real time, not in 16MB chunks
- The gap between Barman's archive and now is milliseconds, not megabytes
- Configured in Barman with `streaming_archiver = on`

In our setup:

```ini
streaming_archiver = on    # Barman gets WAL via streaming replication (real-time)
archiver = off             # Barman does NOT wait for archive_command file drops
```

**Then why do we still set `archive_command` in Patroni?**

1. **Safety net.** If the streaming connection drops and Barman misses some WAL, the
   `archive_command` is a fallback that ensures those segments eventually arrive.
2. **Required for `archive_mode = on` to be meaningful.** PostgreSQL requires a valid
   `archive_command` when `archive_mode` is on — if it is left empty or set to `true`
   (a common test stub), archiving silently does nothing.

```
Normal operation:
  streaming receiver → Barman gets WAL in real time ✓
  archive_command    → also runs, Barman deduplicates ✓

Streaming drops temporarily:
  streaming receiver → gap in coverage
  archive_command    → fills the gap when segments complete ✓

Both together → no WAL is ever lost
```

---

### Physical Backup with Continuous Archiving and PITR

Setting `streaming_archiver = on` in Barman continuously archives WAL in real time.
This means we can recover to any given point in time — PITR is possible.

The combination of a base backup plus a continuous WAL archive is what makes this work:

```
base backup          WAL              WAL              WAL
(full copy)     (16MB segment)  (16MB segment)   (partial, streaming)
     │               │               │                  │
     └───────────────┴───────────────┴──────────────────┘
                   can recover to any point in here
```

Without `archive_mode` and the WAL archive, you could only restore to the exact moment
a base backup finished — not to any arbitrary point in between.

---

## Logical Backups

For logical backups the underlying data structure is understood. We can think of this
as an organized sequence of SQL commands, which means we can filter commands that are
relevant to a specific object. Recovery works by replaying those commands, so PITR
is not possible.

That said, logical backups have two key advantages:

- **Cross-version compatible** — a dump from PostgreSQL 16 can be restored into PostgreSQL 18
- **Individual object restore** — a single table or schema can be restored without touching the rest of the database

The main downside is recovery time — replaying SQL commands is significantly slower
than copying data files, especially for large databases.

---

## Backup Comparison

| Backup Type | PITR | Availability During Backup | Individual Object Restore |
|---|---|---|---|
| **Offline Physical Backup** | No — restores to the single moment the backup was taken, no WAL to replay forward | None — database must be shut down for a consistent filesystem copy | No — entire cluster is restored, individual tables cannot be selectively extracted |
| **Online Physical Backup** | No — backup is consistent but without archived WAL you cannot replay forward to an arbitrary point | Full — database stays live; PostgreSQL's backup API creates a consistent snapshot while accepting connections | No — still a raw filesystem copy, individual objects cannot be selectively extracted |
| **Physical Backup + Continuous Archiving** | Yes — replay WAL to any point in time between the backup and now, down to the second or transaction ID | Full — base backup runs online and WAL streams continuously without interrupting the database | No — must restore the whole cluster to a recovery target, extract the object with `pg_dump`, then import it into the live cluster |
| **Logical Backup** | No — replays SQL commands, can only restore to the state at dump time | Full — `pg_dump` reads a consistent snapshot without locking the database | Yes — individual tables, schemas, or databases can be selectively restored |
