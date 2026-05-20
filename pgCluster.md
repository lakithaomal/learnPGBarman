# PG Cluster

## What is etcd

etcd is a distributed key-value store that keeps a record of the cluster state. It
stores simple but critical facts such as who the current primary is, which nodes are
alive, and any configuration that Patroni needs to share across the cluster.

---

## Why Do We Need etcd

### The split-brain problem

Imagine a cluster without etcd. pg1 is the primary, pg2 is the sync replica, and pg3
is the async replica. For some reason pg2 loses its connection to pg1 and assumes pg1
has crashed — so it promotes itself to primary. Now both pg1 and pg2 believe they are
the primary and both accept writes. The two nodes diverge and data is lost or
corrupted. This is called **split-brain** and it is catastrophic.

### How etcd prevents split-brain

etcd holds a single **leader lock key**. The rules are enforced by etcd itself:

- Only one node can hold the key at a time
- The key has a TTL (time-to-live) of 30 seconds — it expires unless renewed
- The primary must renew it every 10 seconds to prove it is still alive
- If the primary stops renewing (because it crashed or lost connectivity), the key
  expires and a replica claims it and promotes itself

This guarantees there is always exactly one primary. Two nodes cannot hold the same
key simultaneously — etcd's consensus algorithm makes this impossible.

```
Normal operation:
  pg1 (primary) ──► renews leader key every 10s
  pg2 (replica) ──► reads key, sees pg1 is leader, stays as replica
  pg3 (replica) ──► reads key, sees pg1 is leader, stays as replica

pg1 crashes:
  pg1 stops renewing the key
  after 30s the key expires
  pg2 and pg3 both race to claim the key
  etcd guarantees only ONE wins
  winner promotes itself to primary
  loser stays as replica and follows the new primary
```

### Why etcd needs an odd number of nodes

etcd uses the **Raft consensus algorithm** which requires a majority vote to accept
any write. This is why the number of nodes matters:

| etcd Nodes | Majority Needed | Failures Tolerated |
|---|---|---|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

A 4-node cluster tolerates the same number of failures as a 3-node cluster — 1. You
added a node, added cost, and gained nothing. Even numbers are always inefficient
because they raise the majority threshold without raising fault tolerance.

**Always use an odd number.** For a local learning cluster 3 is correct. In production
5 is common when you need to survive 2 simultaneous failures.

If 2 etcd nodes go down and quorum is lost, Patroni deliberately shuts itself down
rather than risk making a split-brain decision with no reliable referee.

---

## What is the Difference Between the Leader, Sync Replica, and Async Replica

Let us trace what happens during a single write to understand each role.

### Write flow

```
Client sends: INSERT INTO orders VALUES (...)

1. pg1 (primary) receives the command
2. pg1 writes the change to its own WAL
3. pg1 streams the WAL to pg2 (sync) and pg3 (async) simultaneously
4. pg2 writes the WAL to disk
5. pg2 sends an acknowledgement back to pg1: "I have it"
6. pg1 tells the client: "committed" ✓

pg3 applies the WAL in the background at its own pace
```

The key distinction is **when the client gets its acknowledgement**:

| Node | Role | Client waits for it? | Data loss on failure? |
|---|---|---|---|
| pg1 | Primary | — | — |
| pg2 | Sync replica | Yes — pg1 waits for pg2's ack before confirming the commit | Zero — pg2 always has every committed transaction |
| pg3 | Async replica | No — pg1 does not wait | Possible — pg3 may be a few transactions behind |

### On failover

If pg1 goes down, Patroni promotes pg2 because it is guaranteed to have every
committed transaction. pg3 then re-connects and starts following pg2 as its new
upstream.

The actual data files on disk are updated by PostgreSQL separately in the background
on all nodes — what replication guarantees is that the WAL (the record of every
change) has been safely received before the client is told the write succeeded.

---

## Why Does pg3 Exist

Good question — pg3 is never the failover target, so why keep it?

### 1. Read scaling

pg3 can serve read-only queries — reports, analytics, dashboards, search — without
touching the primary. This is the most common reason to have an async replica.

```
Application writes  ──► pg1 (primary)
Application reads   ──► pg3 (async replica)  ← offloads the primary
Heavy reports       ──► pg3
```

If a slow analytical query runs on pg3 for 10 minutes, it has zero impact on pg1's
write performance.

### 2. Redundancy beyond the sync replica

With only pg1 and pg2, losing pg2 means you have no replica at all. Patroni degrades
the cluster to async mode (`synchronous_mode_strict: false` in our config) and the
primary carries on — but you are now one failure away from total data loss.

pg3 means you always have a second copy of the data even if pg2 is down for
maintenance or has failed.

```
pg2 goes down for maintenance:
  pg1 still has pg3 as a replica
  cluster still has redundancy
  pg3 cannot be promoted (nosync: true) but it still holds a copy
```

### 3. A safer restore target

If you need to restore from Barman to test a recovery or investigate data, you can
restore into pg3 without touching the live cluster. Bring pg3 out of the cluster,
restore, inspect, then rejoin. This is much safer than restoring onto pg1 or pg2
while production traffic is running.

### Why not make pg3 a second sync replica?

You could — but every sync replica adds a network round-trip to every commit. With
two sync replicas the primary must wait for **both** to acknowledge before confirming
a write, doubling the latency cost. The pattern of one sync (safety) plus one async
(read scale, redundancy) is the standard trade-off for most workloads.
