# Learning PostgreSQL HA with Patroni, etcd, and pgBarman

A step-by-step tutorial for building a local 3-node PostgreSQL high-availability
cluster on your Mac using Multipass. Written for people new to PostgreSQL HA.

---

## What You Will Build

By the end of this tutorial you will have:

- A **3-node PostgreSQL 18 cluster** that automatically elects a new primary if the
  current one fails
- **One synchronous replica** (zero data loss on failover) and **one asynchronous
  replica** (lower write latency, small data loss risk)
- A **dedicated etcd cluster** providing the distributed coordination the HA system
  needs to make safe decisions
- A **pgBarman backup server** taking continuous backups and enabling point-in-time
  recovery to any moment in the past

All of this runs locally on your Mac inside lightweight Ubuntu VMs.

---

## Table of Contents

1. [Core Concepts](#1-core-concepts)
2. [Prerequisites](#2-prerequisites)
3. [Architecture Deep Dive](#3-architecture-deep-dive)
4. [Create the VMs](#4-create-the-vms)
5. [Build the etcd Cluster](#5-build-the-etcd-cluster)
6. [Install PostgreSQL and Patroni](#6-install-postgresql-and-patroni)
7. [Configure Patroni](#7-configure-patroni)
8. [Start the Cluster and Understand What Happened](#8-start-the-cluster-and-understand-what-happened)
9. [Verify Sync and Async Replication](#9-verify-sync-and-async-replication)
10. [Set Up pgBarman](#10-set-up-pgbarman)
11. [Take Your First Backup](#11-take-your-first-backup)
12. [Test Failover](#12-test-failover)
13. [Test Backup and Recovery](#13-test-backup-and-recovery)
14. [Common Errors and Fixes](#14-common-errors-and-fixes)

---

## 1. Core Concepts

Read this section before touching a terminal. Understanding the "why" makes every
config file make sense.

### 1.1 Why does PostgreSQL need HA at all?

A single PostgreSQL server is a single point of failure. If the server crashes,
goes offline, or runs out of disk, your database is unavailable until you manually
fix it. High availability means the system can detect that failure and automatically
promote a replica to primary — usually in under 30 seconds — with no human
intervention.

### 1.2 What is replication?

PostgreSQL writes every change to a **Write-Ahead Log (WAL)** before applying it to
the actual data files. This is for crash safety — if the server dies mid-write, the
WAL lets it replay incomplete transactions on restart.

Replication works by streaming that same WAL to replica servers. Each replica applies
the WAL it receives, keeping its data in sync with the primary. If the primary dies,
a replica that has received all the WAL can be promoted to become the new primary.

```
Primary ──WAL stream──► Replica 1 (sync)
        ──WAL stream──► Replica 2 (async)
```

### 1.3 Synchronous vs asynchronous replication

This is a trade-off between **data safety** and **write speed**.

**Asynchronous (default):**
The primary writes the WAL and immediately tells the client "committed". The replica
gets the WAL in the background. If the primary dies at the worst moment, the replica
might be a few transactions behind — that data is lost. Writes are fast because the
client doesn't wait.

**Synchronous:**
The primary writes the WAL and waits for the replica to confirm it received and wrote
it before telling the client "committed". No data loss is possible on failover. But
every write now takes at least one network round-trip longer.

In our cluster: **pg2 is synchronous** (data safety), **pg3 is asynchronous**
(read offload without impacting write latency).

### 1.4 What is Patroni?

Patroni is a Python daemon that runs alongside PostgreSQL on every node. It does
three things:

1. **Manages PostgreSQL** — starts it, stops it, and configures it. You never run
   `pg_ctl` directly; you talk to Patroni.
2. **Monitors the cluster** — each Patroni checks etcd (see below) on every loop to
   understand who is the current leader.
3. **Runs elections** — when the primary disappears, the replicas use etcd to safely
   elect a new primary without two nodes both thinking they are primary
   ("split-brain").

### 1.5 What is etcd?

etcd is a distributed key-value store. Patroni uses it as a **Distributed
Configuration Store (DCS)** — a shared source of truth that all nodes can read and
write.

The critical key in etcd is the **leader key**. Only the primary holds it.
The primary must renew it every few seconds (the TTL). If the primary stops renewing
(because it crashed, lost network, etc.), the key expires and a replica can grab it
and promote itself.

This is how Patroni prevents split-brain: two nodes cannot both hold the same etcd
key simultaneously. etcd guarantees this using the **Raft consensus algorithm** across
its own 3-node cluster.

**Why separate etcd nodes?**
If etcd runs on the same VM as PostgreSQL, a kernel panic or OOM on a PG node takes
out both a Postgres instance and an etcd member at once. Separate etcd nodes mean
the coordination layer survives PostgreSQL failures independently.

### 1.6 What is pgBarman?

pgBarman (Backup and Recovery Manager) is a dedicated backup server. It:

- Continuously **streams WAL** from the primary into its own archive
- Periodically takes a **base backup** (a full copy of the data directory)
- Lets you **restore to any point in time** by replaying WAL up to a target
  timestamp or transaction ID

A base backup alone only gets you to the moment the backup finished. WAL archiving
fills the gap between backups, giving you **Point-in-Time Recovery (PITR)**.

```
base backup ──── WAL ──── WAL ──── WAL ──── now
    │                                          │
    └──── can restore to any point in here ───┘
```

### 1.7 How the pieces fit together

```
etcd cluster (3 nodes)
  └── holds the leader key
  └── Patroni on each PG node reads/writes this

Patroni (on each PG node)
  └── manages PostgreSQL start/stop/config
  └── primary: holds etcd leader key, renews it every loop_wait seconds
  └── replica: watches for leader key expiry, ready to promote

PostgreSQL (on each PG node)
  └── primary: accepts reads and writes, streams WAL to replicas
  └── pg2: sync replica, confirms each WAL record before primary commits
  └── pg3: async replica, applies WAL in background

pgBarman (dedicated node)
  └── streams WAL from primary continuously
  └── takes scheduled base backups via pg_basebackup
  └── provides PITR restore capability
```

---

## 2. Prerequisites

### On your Mac

Install Multipass — it creates lightweight Ubuntu VMs:

```bash
brew install --cask multipass
```

Verify it works:

```bash
multipass version
# multipass  1.x.x
```

You need at least **14 GB of free RAM** and **100 GB of free disk** to run all 7 VMs
comfortably. If you're short on RAM, reduce `--memory` on the etcd VMs to `512M`.

### What you should already know

- Basic Linux command line (cd, ls, cat, sudo)
- What a process and a service are
- What an IP address and a port are

You do **not** need to know PostgreSQL internals before starting — this tutorial
explains everything as you go.

---

## 3. Architecture Deep Dive

Here is the full picture of what you're building:

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Your Mac                                  │
│                                                                     │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐                       │
│  │  etcd1   │   │  etcd2   │   │  etcd3   │                       │
│  │:2379/2380│   │:2379/2380│   │:2379/2380│                       │
│  └──────────┘   └──────────┘   └──────────┘                       │
│       │               │               │                            │
│       └───────────────┴───────────────┘                            │
│                     Raft consensus                                  │
│                         │                                           │
│              ┌──────────┴───────────┐                              │
│              │   Patroni reads and  │                              │
│              │   writes leader key  │                              │
│              └──────────────────────┘                              │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │     pg1      │  │     pg2      │  │     pg3      │             │
│  │   PRIMARY    │  │ SYNC REPLICA │  │ ASYNC REPLICA│             │
│  │  Patroni     │  │  Patroni     │  │  Patroni     │             │
│  │  PG 18 :5432 │  │  PG 18 :5432 │  │  PG 18 :5432 │             │
│  │  REST  :8008 │  │  REST  :8008 │  │  REST  :8008 │             │
│  └──────┬───────┘  └──────▲───────┘  └──────▲───────┘             │
│         │                 │                 │                      │
│         │    WAL stream (sync)              │                      │
│         ├─────────────────┘                 │                      │
│         │    WAL stream (async)             │                      │
│         └───────────────────────────────────┘                      │
│                                                                     │
│  ┌──────────────┐                                                   │
│  │    barman    │ ◄── WAL stream from primary                      │
│  │  pgBarman    │ ◄── base backup via pg_basebackup                │
│  └──────────────┘                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

**Port reference:**

| Port | Service | Purpose |
|------|---------|---------|
| 2379 | etcd | Client API (Patroni connects here) |
| 2380 | etcd | Peer communication (etcd nodes talk to each other) |
| 5432 | PostgreSQL | Database connections |
| 8008 | Patroni REST API | Health checks, cluster management |

---

## 4. Create the VMs

Open a terminal on your Mac.

```bash
# etcd nodes — lightweight, 1 CPU, 1 GB RAM is enough
multipass launch --name etcd1  --cpus 1 --memory 1G --disk 5G  24.04
multipass launch --name etcd2  --cpus 1 --memory 1G --disk 5G  24.04
multipass launch --name etcd3  --cpus 1 --memory 1G --disk 5G  24.04

# PostgreSQL nodes — need more resources
multipass launch --name pg1    --cpus 2 --memory 2G --disk 10G 24.04
multipass launch --name pg2    --cpus 2 --memory 2G --disk 10G 24.04
multipass launch --name pg3    --cpus 2 --memory 2G --disk 10G 24.04

# Barman needs generous disk for backups
multipass launch --name barman --cpus 2 --memory 2G --disk 20G 24.04
```

Each launch takes 30–60 seconds. When all are done:

```bash
multipass list
```

You should see output like this (your IPs will differ):

```
Name    State    IPv4            Image
barman  Running  192.168.64.16   Ubuntu 24.04 LTS
etcd1   Running  192.168.64.10   Ubuntu 24.04 LTS
etcd2   Running  192.168.64.11   Ubuntu 24.04 LTS
etcd3   Running  192.168.64.12   Ubuntu 24.04 LTS
pg1     Running  192.168.64.13   Ubuntu 24.04 LTS
pg2     Running  192.168.64.14   Ubuntu 24.04 LTS
pg3     Running  192.168.64.15   Ubuntu 24.04 LTS
```

**Important:** Set these as shell variables now. You will use them throughout the
tutorial. Substitute your actual IPs:

```bash
ETCD1=192.168.64.10
ETCD2=192.168.64.11
ETCD3=192.168.64.12
PG1=192.168.64.13
PG2=192.168.64.14
PG3=192.168.64.15
BARMAN=192.168.64.16
```

> These variables only live in your current terminal session. If you close and reopen
> your terminal, set them again before continuing.

---

## 5. Build the etcd Cluster

### 5.1 What we're doing

We're creating a 3-member etcd cluster where all members know about each other from
the start (`initial-cluster`). etcd uses the Raft algorithm to elect a leader among
itself and keep its data consistent. You need an **odd number** of members so a
majority vote is always possible:
- 3 members → tolerates 1 failure (2 of 3 still form a majority)
- 5 members → tolerates 2 failures

### 5.2 Install etcd on all three etcd nodes

Open three terminals (or use tmux). Shell into each etcd VM and run:

```bash
# Run this on etcd1, etcd2, AND etcd3
sudo apt-get update -qq
sudo apt-get install -y etcd-server etcd-client
```

### 5.3 Configure etcd

Each node needs a config file that tells it:
- Its own name and addresses
- The addresses of all other members
- That this is a brand-new cluster (`initial-cluster-state: new`)

Create `/etc/etcd/etcd.conf.yml` on **etcd1**:

```bash
# On etcd1
sudo mkdir -p /etc/etcd
sudo tee /etc/etcd/etcd.conf.yml > /dev/null << EOF
name: etcd1
data-dir: /var/lib/etcd

listen-peer-urls: http://${ETCD1}:2380
listen-client-urls: http://${ETCD1}:2379,http://127.0.0.1:2379
advertise-client-urls: http://${ETCD1}:2379
initial-advertise-peer-urls: http://${ETCD1}:2380

initial-cluster: etcd1=http://${ETCD1}:2380,etcd2=http://${ETCD2}:2380,etcd3=http://${ETCD3}:2380
initial-cluster-state: new
initial-cluster-token: pg-etcd-cluster-1
EOF
```

Create `/etc/etcd/etcd.conf.yml` on **etcd2**:

```bash
# On etcd2
sudo mkdir -p /etc/etcd
sudo tee /etc/etcd/etcd.conf.yml > /dev/null << EOF
name: etcd2
data-dir: /var/lib/etcd

listen-peer-urls: http://${ETCD2}:2380
listen-client-urls: http://${ETCD2}:2379,http://127.0.0.1:2379
advertise-client-urls: http://${ETCD2}:2379
initial-advertise-peer-urls: http://${ETCD2}:2380

initial-cluster: etcd1=http://${ETCD1}:2380,etcd2=http://${ETCD2}:2380,etcd3=http://${ETCD3}:2380
initial-cluster-state: new
initial-cluster-token: pg-etcd-cluster-1
EOF
```

Create `/etc/etcd/etcd.conf.yml` on **etcd3**:

```bash
# On etcd3
sudo mkdir -p /etc/etcd
sudo tee /etc/etcd/etcd.conf.yml > /dev/null << EOF
name: etcd3
data-dir: /var/lib/etcd

listen-peer-urls: http://${ETCD3}:2380
listen-client-urls: http://${ETCD3}:2379,http://127.0.0.1:2379
advertise-client-urls: http://${ETCD3}:2379
initial-advertise-peer-urls: http://${ETCD3}:2380

initial-cluster: etcd1=http://${ETCD1}:2380,etcd2=http://${ETCD2}:2380,etcd3=http://${ETCD3}:2380
initial-cluster-state: new
initial-cluster-token: pg-etcd-cluster-1
EOF
```

### 5.4 Point the systemd service at the config file

On **all three etcd nodes**, add one line to `/etc/default/etcd`:

```bash
echo 'ETCD_CONFIG_FILE=/etc/etcd/etcd.conf.yml' | sudo tee -a /etc/default/etcd
```

### 5.5 Start etcd

The three members need to start **within a short window of each other** because etcd
waits for the initial quorum before accepting writes. Start them as close to
simultaneously as you can:

```bash
# Run on etcd1, etcd2, etcd3 — do these roughly at the same time
sudo systemctl enable etcd && sudo systemctl start etcd
```

### 5.6 Verify the cluster

Wait about 10 seconds, then run this from **any etcd node**:

```bash
etcdctl --endpoints=http://127.0.0.1:2379 endpoint health
```

Expected output:
```
http://127.0.0.1:2379 is healthy: successfully committed proposal: took = 2.3ms
```

Check all members:
```bash
etcdctl --endpoints=http://127.0.0.1:2379 member list
```

Expected output:
```
abc123, started, etcd1, http://192.168.64.10:2380, http://192.168.64.10:2379, false
def456, started, etcd2, http://192.168.64.11:2380, http://192.168.64.11:2379, false
ghi789, started, etcd3, http://192.168.64.12:2380, http://192.168.64.12:2379, false
```

All three should show `started`. If any show `unstarted`, check `journalctl -u etcd`
on that node for errors.

> **What just happened?** The three etcd nodes discovered each other, ran a Raft
> election to choose an internal leader, and are now ready to store keys. Patroni
> will use this cluster as its coordination layer.

---

## 6. Install PostgreSQL and Patroni

Run the following on **pg1, pg2, and pg3** (all three PG nodes).

### 6.1 Add the official PostgreSQL apt repository

Ubuntu's default repos may not have PostgreSQL 18 yet. The PostgreSQL Global
Development Group (PGDG) provides official packages:

```bash
sudo apt-get install -y curl ca-certificates

# Create the keyring directory
sudo install -d /usr/share/postgresql-common/pgdg

# Download the signing key
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc --fail \
  https://www.postgresql.org/media/keys/ACCC4CF8.asc

# Add the PGDG apt source
sudo sh -c 'echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] \
  https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" \
  > /etc/apt/sources.list.d/pgdg.list'

sudo apt-get update
```

### 6.2 Install packages

```bash
sudo apt-get install -y \
  postgresql-18 \
  postgresql-client-18 \
  patroni \
  python3-etcd3 \
  barman-cli
```

**What each package does:**

| Package | Purpose |
|---------|---------|
| `postgresql-18` | PostgreSQL server binary and data tools |
| `postgresql-client-18` | psql and client utilities |
| `patroni` | The HA daemon that manages PostgreSQL |
| `python3-etcd3` | Python client library Patroni uses to talk to etcd |
| `barman-cli` | Provides `barman-wal-archive`, used by PostgreSQL's `archive_command` |

### 6.3 Disable the default PostgreSQL service

The `postgresql-18` package automatically starts PostgreSQL and creates a default
cluster. We need to stop and disable this because **Patroni will manage PostgreSQL**
from now on. If you leave the default service running, Patroni will conflict with it.

```bash
sudo systemctl stop postgresql
sudo systemctl disable postgresql
```

Also remove the data directory that the default init created — Patroni will create
a fresh one during bootstrap:

```bash
sudo rm -rf /var/lib/postgresql/18/main
```

---

## 7. Configure Patroni

### 7.1 Understanding the Patroni config file

Patroni has one YAML config file per node. It has four main sections:

- **`scope` / `name`** — the cluster name (same on all nodes) and this node's
  unique name
- **`etcd3`** — how to connect to the etcd cluster
- **`bootstrap`** — instructions for initializing a brand-new cluster: what `initdb`
  flags to use, what `pg_hba.conf` entries to add, what users to create, and what
  PostgreSQL parameters to set in etcd (these apply cluster-wide)
- **`postgresql`** — this node's local PostgreSQL settings: data directory, listen
  address, authentication credentials

### 7.2 Create the config on pg1

```bash
# On pg1
sudo mkdir -p /etc/patroni

sudo tee /etc/patroni/config.yml > /dev/null << EOF
scope: pg-ha-cluster
namespace: /db/
name: pg1

restapi:
  listen: ${PG1}:8008
  connect_address: ${PG1}:8008

etcd3:
  hosts:
    - ${ETCD1}:2379
    - ${ETCD2}:2379
    - ${ETCD3}:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 128MB
        max_wal_senders: 10
        max_replication_slots: 10
        archive_mode: "on"
        archive_command: 'barman-wal-archive barman pg-ha-cluster %p'

  initdb:
    - encoding: UTF8
    - data-checksums

  pg_hba:
    - host replication replicator 192.168.64.0/24 md5
    - host all all 192.168.64.0/24 md5
    - host all all 127.0.0.1/32 md5

  users:
    admin:
      password: admin_password
      options:
        - createrole
        - createdb
    replicator:
      password: replicator_password
      options:
        - replication
    barman:
      password: barman_password
      options:
        - superuser

postgresql:
  listen: ${PG1}:5432
  connect_address: ${PG1}:5432
  data_dir: /var/lib/postgresql/18/main
  bin_dir: /usr/lib/postgresql/18/bin
  pgpass: /var/lib/postgresql/.pgpass
  authentication:
    replication:
      username: replicator
      password: replicator_password
    superuser:
      username: postgres
      password: postgres_password
    rewind:
      username: replicator
      password: replicator_password

tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
EOF
```

### 7.3 Create the config on pg2

pg2 is the **sync replica** — it has `nosync: false` in its tags, making it eligible
to be chosen as the synchronous standby:

```bash
# On pg2
sudo mkdir -p /etc/patroni

sudo tee /etc/patroni/config.yml > /dev/null << EOF
scope: pg-ha-cluster
namespace: /db/
name: pg2

restapi:
  listen: ${PG2}:8008
  connect_address: ${PG2}:8008

etcd3:
  hosts:
    - ${ETCD1}:2379
    - ${ETCD2}:2379
    - ${ETCD3}:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 128MB
        max_wal_senders: 10
        max_replication_slots: 10
        archive_mode: "on"
        archive_command: 'barman-wal-archive barman pg-ha-cluster %p'

  initdb:
    - encoding: UTF8
    - data-checksums

  pg_hba:
    - host replication replicator 192.168.64.0/24 md5
    - host all all 192.168.64.0/24 md5
    - host all all 127.0.0.1/32 md5

  users:
    admin:
      password: admin_password
      options:
        - createrole
        - createdb
    replicator:
      password: replicator_password
      options:
        - replication
    barman:
      password: barman_password
      options:
        - superuser

postgresql:
  listen: ${PG2}:5432
  connect_address: ${PG2}:5432
  data_dir: /var/lib/postgresql/18/main
  bin_dir: /usr/lib/postgresql/18/bin
  pgpass: /var/lib/postgresql/.pgpass
  authentication:
    replication:
      username: replicator
      password: replicator_password
    superuser:
      username: postgres
      password: postgres_password
    rewind:
      username: replicator
      password: replicator_password

tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
EOF
```

### 7.4 Create the config on pg3

pg3 is the **async replica** — `nosync: true` permanently excludes it from being
chosen as the synchronous standby:

```bash
# On pg3
sudo mkdir -p /etc/patroni

sudo tee /etc/patroni/config.yml > /dev/null << EOF
scope: pg-ha-cluster
namespace: /db/
name: pg3

restapi:
  listen: ${PG3}:8008
  connect_address: ${PG3}:8008

etcd3:
  hosts:
    - ${ETCD1}:2379
    - ${ETCD2}:2379
    - ${ETCD3}:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 128MB
        max_wal_senders: 10
        max_replication_slots: 10
        archive_mode: "on"
        archive_command: 'barman-wal-archive barman pg-ha-cluster %p'

  initdb:
    - encoding: UTF8
    - data-checksums

  pg_hba:
    - host replication replicator 192.168.64.0/24 md5
    - host all all 192.168.64.0/24 md5
    - host all all 127.0.0.1/32 md5

  users:
    admin:
      password: admin_password
      options:
        - createrole
        - createdb
    replicator:
      password: replicator_password
      options:
        - replication
    barman:
      password: barman_password
      options:
        - superuser

postgresql:
  listen: ${PG3}:5432
  connect_address: ${PG3}:5432
  data_dir: /var/lib/postgresql/18/main
  bin_dir: /usr/lib/postgresql/18/bin
  pgpass: /var/lib/postgresql/.pgpass
  authentication:
    replication:
      username: replicator
      password: replicator_password
    superuser:
      username: postgres
      password: postgres_password
    rewind:
      username: replicator
      password: replicator_password

tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: true
EOF
```

### 7.5 Key settings explained

**DCS settings** (stored in etcd, apply to the whole cluster):

| Setting | Value | Meaning |
|---------|-------|---------|
| `ttl` | 30s | The leader key in etcd expires after 30s of no renewal |
| `loop_wait` | 10s | Patroni checks etcd and runs its health loop every 10s |
| `retry_timeout` | 10s | How long to retry failed etcd/PG operations |
| `maximum_lag_on_failover` | 1MB | A replica more than 1MB behind the primary cannot be promoted (prevents severe data loss) |
| `synchronous_mode` | true | Patroni manages `synchronous_standby_names` automatically |
| `synchronous_mode_strict` | false | If the sync replica goes down, the primary degrades to async rather than refusing writes |
| `use_pg_rewind` | true | Patroni uses `pg_rewind` to re-sync a former primary after failover instead of a full re-clone |
| `data-checksums` | (initdb flag) | Enables block-level checksums — required for `pg_rewind` to work reliably |

**Tags** (per-node, not stored in etcd):

| Tag | Meaning |
|-----|---------|
| `nosync: false` | This node can be promoted to synchronous standby |
| `nosync: true` | This node is always asynchronous |
| `nofailover: true` | Patroni will never promote this node to primary |
| `noloadbalance: true` | HAProxy/load balancers should not route reads to this node |

---

## 8. Start the Cluster and Understand What Happened

### 8.1 Prepare the data directory and systemd unit

Run on **all three PG nodes**:

```bash
# Make sure the data dir is empty — Patroni will initialize it
sudo rm -rf /var/lib/postgresql/18/main
sudo mkdir -p /var/lib/postgresql/18/main /etc/patroni
sudo chown -R postgres:postgres /var/lib/postgresql /etc/patroni

# Create the systemd service unit
sudo tee /etc/systemd/system/patroni.service > /dev/null << 'EOF'
[Unit]
Description=Patroni PostgreSQL HA
After=network.target

[Service]
Type=simple
User=postgres
Group=postgres
ExecStart=/usr/bin/patroni /etc/patroni/config.yml
Restart=on-failure
RestartSec=5s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable patroni
```

> The unit has no `Requires=etcd.service` because etcd is on different machines.
> Patroni will keep retrying its etcd connection until it succeeds.

### 8.2 Start pg1 first

```bash
# On pg1 only
sudo systemctl start patroni
```

Watch what Patroni is doing:

```bash
sudo journalctl -u patroni -f
```

You will see Patroni:
1. Connect to etcd
2. Find no existing cluster key (`/db/pg-ha-cluster/leader`)
3. Run `initdb` to initialize the data directory
4. Start PostgreSQL
5. Write itself as the leader key in etcd

Wait until you see a line like:
```
patroni: pg1 is now the leader
```
or
```
promoted self to leader
```

Then press `Ctrl+C` to stop following the log.

### 8.3 Start pg2 and pg3

Wait about 10 seconds after pg1 is up, then start the replicas:

```bash
# On pg2
sudo systemctl start patroni

# On pg3
sudo systemctl start patroni
```

Watch the replica logs:

```bash
sudo journalctl -u patroni -f
```

You will see Patroni:
1. Connect to etcd
2. Find the existing cluster leader (pg1)
3. Run `pg_basebackup` to clone pg1's data directory
4. Start PostgreSQL in standby mode

This clone step can take 10–30 seconds. When it completes you'll see:
```
replica has joined the cluster
```

### 8.4 Verify the cluster

From any PG node:

```bash
patronictl -c /etc/patroni/config.yml list
```

Expected output:
```
+ Cluster: pg-ha-cluster --------+----+-----------+
| Member | Host              | Role         | State   | TL | Lag in MB |
+--------+-------------------+--------------+---------+----+-----------+
| pg1    | 192.168.64.13:5432| Leader       | running |  1 |           |
| pg2    | 192.168.64.14:5432| Sync Standby | running |  1 |         0 |
| pg3    | 192.168.64.15:5432| Replica      | running |  1 |         0 |
+--------+-------------------+--------------+---------+----+-----------+
```

Notice:
- pg1 is `Leader`
- pg2 is `Sync Standby` — Patroni chose it because it has `nosync: false`
- pg3 is `Replica` — it's async because of `nosync: true`
- `TL` is the **timeline** — it increments with every failover. We're at 1.

> **What just happened?** Patroni stored the cluster topology in etcd. When it saw
> `synchronous_mode: true` and found pg2 eligible (nosync: false), it set
> `synchronous_standby_names = 'pg2'` on the primary. PostgreSQL is now waiting for
> pg2's acknowledgement on every commit.

---

## 9. Verify Sync and Async Replication

### 9.1 Confirm synchronous_standby_names is set

Connect to the primary (pg1) and check:

```bash
# On pg1
sudo -u postgres psql -c "SHOW synchronous_standby_names;"
```

Expected output:
```
 synchronous_standby_names
---------------------------
 pg2
(1 row)
```

### 9.2 Check replication status

```bash
# On pg1
sudo -u postgres psql -c "
SELECT application_name,
       client_addr,
       state,
       sync_state,
       sent_lsn,
       write_lsn,
       flush_lsn,
       replay_lsn
FROM pg_stat_replication;
"
```

Expected output:
```
 application_name |   client_addr   |   state   | sync_state | ...
-----------------+-----------------+-----------+------------+
 pg2             | 192.168.64.14   | streaming | sync       | ...
 pg3             | 192.168.64.15   | streaming | async      | ...
```

`sync_state` confirms: pg2 is `sync`, pg3 is `async`.

### 9.3 Watch replication in action

Open a second terminal and connect to pg2 (the sync replica):

```bash
# On pg2 — watch for incoming WAL
sudo -u postgres psql -c "SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();"
```

Back on pg1, create a table and insert a row:

```bash
# On pg1
sudo -u postgres psql -c "
CREATE TABLE test_replication (id serial, msg text, created_at timestamptz default now());
INSERT INTO test_replication (msg) VALUES ('hello from primary');
"
```

Now check that the row exists on pg2 and pg3:

```bash
# On pg2 and pg3
sudo -u postgres psql -c "SELECT * FROM test_replication;"
```

You should see the row on both replicas. That confirms streaming replication is working.

---

## 10. Set Up pgBarman

### 10.1 What Barman needs

Barman needs two types of access to the primary:

1. **A database connection** (via `conninfo`) — to run `pg_basebackup` and check
   server status
2. **A streaming replication connection** (via `streaming_conninfo`) — to stream WAL
   continuously
3. **SSH access** (postgres user → barman user and back) — for file transport during
   backup and restore

### 10.2 Install Barman

On the **barman** VM:

```bash
sudo apt-get update
sudo apt-get install -y barman barman-cli postgresql-client-18
```

### 10.3 Set up SSH keys

Barman needs passwordless SSH from the `barman` OS user to the `postgres` OS user
on each PG node — and back. This is used for `pg_basebackup` file transfer and for
the `archive_command` to push WAL files.

**Step 1 — Generate Barman's key (on the barman VM, as barman user):**

```bash
sudo -i -u barman
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Copy the output — it will look like:
```
ssh-ed25519 AAAAC3Nz... barman@barman
```

**Step 2 — Add Barman's key to each PG node (on pg1, pg2, pg3 as postgres user):**

```bash
sudo -i -u postgres
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "ssh-ed25519 AAAAC3Nz... barman@barman" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**Step 3 — Generate postgres user's key on each PG node and add to Barman:**

```bash
# On pg1 (and repeat for pg2, pg3) as postgres user
sudo -i -u postgres
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Copy each output and add to the barman user's authorized_keys on the barman VM:

```bash
# On barman VM, as barman user
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "ssh-ed25519 AAAAC3Nz... postgres@pg1" >> ~/.ssh/authorized_keys
echo "ssh-ed25519 AAAAC3Nz... postgres@pg2" >> ~/.ssh/authorized_keys
echo "ssh-ed25519 AAAAC3Nz... postgres@pg3" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**Step 4 — Prime the SSH known_hosts (on barman VM, as barman user):**

```bash
sudo -i -u barman
ssh-keyscan -H ${PG1} >> ~/.ssh/known_hosts
ssh-keyscan -H ${PG2} >> ~/.ssh/known_hosts
ssh-keyscan -H ${PG3} >> ~/.ssh/known_hosts
```

**Step 5 — Test both directions:**

```bash
# From barman → pg1 (should print "1" with no password prompt)
sudo -u barman ssh postgres@${PG1} "psql -c 'SELECT 1'"

# From pg1 → barman (should print the version number)
sudo -u postgres ssh barman@${BARMAN} "barman --version"
```

If either test prompts for a password, recheck that the keys are in the right
`authorized_keys` file under the right user's home directory.

### 10.4 Add the /etc/hosts entry on the barman node

The `archive_command` in Patroni's config calls `barman-wal-archive barman ...` —
the word `barman` here is a hostname. Add it to `/etc/hosts` on every PG node:

```bash
# On pg1, pg2, and pg3
echo "${BARMAN}  barman" | sudo tee -a /etc/hosts
```

### 10.5 Configure Barman

**`/etc/barman.conf`** — global settings:

```bash
sudo tee /etc/barman.conf > /dev/null << 'EOF'
[barman]
barman_user = barman
configuration_files_directory = /etc/barman.d
barman_home = /var/lib/barman
log_file = /var/log/barman/barman.log
log_level = INFO
compression = gzip
EOF
```

**`/etc/barman.d/pg-ha-cluster.conf`** — per-cluster settings:

```bash
sudo tee /etc/barman.d/pg-ha-cluster.conf > /dev/null << EOF
[pg-ha-cluster]
description = "3-node HA Cluster"

; conninfo points at the CURRENT PRIMARY — update after a failover
conninfo = host=${PG1} user=barman dbname=postgres password=barman_password
streaming_conninfo = host=${PG1} user=replicator dbname=replication password=replicator_password

backup_method = postgres
streaming_archiver = on
slot_name = barman_slot
create_slot = auto

path_prefix = /usr/lib/postgresql/18/bin
ssh_command = ssh postgres@${PG1}

; We use streaming_archiver for WAL, not the archive_command path
archiver = off

retention_policy = RECOVERY WINDOW OF 7 DAYS
minimum_redundancy = 1
EOF
```

**What each setting does:**

| Setting | Purpose |
|---------|---------|
| `backup_method = postgres` | Use `pg_basebackup` for base backups |
| `streaming_archiver = on` | Stream WAL from primary into Barman's archive continuously |
| `slot_name` | Create a replication slot on the primary — ensures primary keeps WAL until Barman receives it |
| `create_slot = auto` | Barman creates the slot if it doesn't exist |
| `archiver = off` | Disabling the `archive_command` path — streaming_archiver replaces it |
| `retention_policy` | Keep enough backups to recover to any point in the last 7 days |
| `minimum_redundancy` | Always keep at least 1 full backup on disk |

---

## 11. Take Your First Backup

### 11.1 Check everything is healthy

```bash
sudo -i -u barman
barman check pg-ha-cluster
```

Expected output (all lines must say `OK`):
```
Server pg-ha-cluster:
        PostgreSQL: OK
        superuser or standard user with backup privileges: OK
        PostgreSQL streaming: OK
        wal_level: OK
        replication slot: OK
        directories: OK
        retention policy settings: OK
        backup maximum age: FAILED (no base backup available)
        backup minimum size: OK
        wal maximum age: OK
        wal size: OK
        compression settings: OK
        failed backups: OK (there are 0 failed backups)
        minimum redundancy requirements: FAILED (no base backup available)
        ssh: OK (PostgreSQL server)
        not in recovery: OK
        standby: OK
        archiver errors: OK
```

The two `FAILED` lines about backups are expected — we haven't taken one yet.

If `PostgreSQL streaming` is `FAILED`, run:

```bash
barman receive-wal --create-slot pg-ha-cluster
```

This creates the replication slot on the primary and starts the WAL streamer.

### 11.2 Start the WAL receiver

```bash
barman receive-wal pg-ha-cluster &
```

This process runs in the background, streaming WAL from the primary into
`/var/lib/barman/pg-ha-cluster/streaming/`.

In production this is managed by `barman cron` (run from a crontab every minute).
For now, backgrounding it manually is fine.

### 11.3 Take the first base backup

```bash
barman backup pg-ha-cluster
```

This runs `pg_basebackup` on the primary and copies the entire data directory to
`/var/lib/barman/pg-ha-cluster/base/`. Depending on database size this takes
30 seconds to a few minutes.

When it completes:

```bash
barman list-backups pg-ha-cluster
```

Expected output:
```
pg-ha-cluster 20260520T143000 - Wed May 20 14:30:00 2026 - Size: 45 MiB - WAL Size: 0 B
```

Re-run the check — the backup-related failures should now be `OK`:

```bash
barman check pg-ha-cluster
```

### 11.4 Understand what Barman stored

```bash
barman show-backup pg-ha-cluster latest
```

This shows the backup's start LSN, stop LSN, timeline, and which WAL files are needed
for a recovery. The combination of the base backup plus WAL files between the backup's
stop LSN and now is what enables PITR.

---

## 12. Test Failover

### 12.1 Understanding what happens during failover

When the primary (pg1) disappears:

1. pg1's Patroni stops renewing the leader key in etcd
2. After `ttl` (30 seconds) the leader key expires
3. pg2 and pg3's Patroni daemons both try to grab the leader key — only one succeeds
4. The winner (let's say pg2) calls `pg_ctl promote` on its local PostgreSQL
5. pg2 becomes the new primary on a new timeline (TL 2)
6. pg3 follows pg2 as its new upstream

Patroni prefers to promote the **sync replica** (pg2) because it is guaranteed to
have all committed transactions.

### 12.2 Test a graceful switchover

A switchover is a planned handover — the current leader steps down gracefully. No
data loss, minimal downtime.

```bash
patronictl -c /etc/patroni/config.yml switchover pg-ha-cluster
```

Patroni will ask which node to switch to. Press Enter to accept the default (pg2)
or type a node name.

Watch the cluster change:

```bash
# Run this on a loop to see changes in real time
watch -n2 'patronictl -c /etc/patroni/config.yml list'
```

You'll see:
1. pg1 steps down (`stopping`)
2. pg2 promotes (`promoted`, then `running` as `Leader`)
3. pg1 rejoins as a replica
4. Timeline increments to 2

```
+ Cluster: pg-ha-cluster --------+----+-----------+
| Member | Host              | Role         | State   | TL | Lag in MB |
+--------+-------------------+--------------+---------+----+-----------+
| pg1    | 192.168.64.13:5432| Sync Standby | running |  2 |         0 |
| pg2    | 192.168.64.14:5432| Leader       | running |  2 |           |
| pg3    | 192.168.64.15:5432| Replica      | running |  2 |         0 |
+--------+-------------------+--------------+---------+----+-----------+
```

Notice that pg1 is now the `Sync Standby` because it has `nosync: false`. Patroni
reassigned the sync role automatically.

### 12.3 Test an unplanned failover (simulate a crash)

Switch back to pg1 as leader first:

```bash
patronictl -c /etc/patroni/config.yml switchover pg-ha-cluster --master pg2 --candidate pg1 --force
```

Now simulate pg1 crashing by stopping just the Patroni+PostgreSQL process abruptly:

```bash
# On pg1 — stop patroni without a graceful shutdown
sudo systemctl kill -s SIGKILL patroni
```

Watch the cluster from pg2 or pg3:

```bash
watch -n2 'patronictl -c /etc/patroni/config.yml list'
```

After about 30 seconds (the ttl) you'll see pg2 promote itself:

```
+ Cluster: pg-ha-cluster --------+----+-----------+
| Member | Host              | Role         | State   | TL | Lag in MB |
+--------+-------------------+--------------+---------+----+-----------+
| pg2    | 192.168.64.14:5432| Leader       | running |  3 |           |
| pg3    | 192.168.64.15:5432| Replica      | running |  3 |         0 |
+--------+-------------------+--------------+---------+----+-----------+
```

pg1 disappears from the list because its Patroni is dead.

Restart pg1 and watch it rejoin:

```bash
# On pg1
sudo systemctl start patroni
```

Patroni will detect that it's on an old timeline, run `pg_rewind` to sync it up to
the new primary's state, and rejoin as a replica.

### 12.4 Update Barman after failover

Barman's config still points at pg1 as the primary. Update it to point at the new
primary (pg2):

```bash
# On barman — update conninfo to the new primary
sudo sed -i "s/${PG1}/${PG2}/g" /etc/barman.d/pg-ha-cluster.conf
sudo systemctl reload barman
barman check pg-ha-cluster
```

> In production you would put an HAProxy VIP in front of the PG nodes and point
> Barman at that instead. Patroni exposes a REST endpoint on port 8008 that returns
> HTTP 200 on the primary and HTTP 503 on replicas — HAProxy uses this for health
> checks.

---

## 13. Test Backup and Recovery

### 13.1 Create some test data with timestamps

On the current primary, create a table and insert rows with timestamps so you can
verify PITR:

```bash
sudo -u postgres psql << 'EOF'
CREATE TABLE pitr_test (
  id    serial,
  event text,
  ts    timestamptz default now()
);
INSERT INTO pitr_test (event) VALUES ('before backup');
EOF
```

Take a new backup:

```bash
sudo -u barman barman backup pg-ha-cluster
```

Insert more rows after the backup:

```bash
sudo -u postgres psql << 'EOF'
INSERT INTO pitr_test (event) VALUES ('after backup — row 1');
SELECT pg_sleep(5);
INSERT INTO pitr_test (event) VALUES ('after backup — row 2');
SELECT now() AS recovery_target_time;
SELECT pg_sleep(5);
INSERT INTO pitr_test (event) VALUES ('after backup — row 3 (this will be lost)');
EOF
```

Note the `recovery_target_time` output — you will use it to recover to just before
the last row.

### 13.2 Restore a node to a point in time

```bash
# On pg3 — stop Patroni and wipe the data directory
sudo systemctl stop patroni
sudo rm -rf /var/lib/postgresql/18/main
```

On the barman node:

```bash
sudo -i -u barman

# List available backups
barman list-backups pg-ha-cluster

# Restore to the point between row 2 and row 3
# Replace BACKUP_ID with the ID from list-backups
# Replace the timestamp with your recovery_target_time output
barman recover pg-ha-cluster BACKUP_ID /var/lib/postgresql/18/main \
  --remote-ssh-command "ssh postgres@${PG3}" \
  --target-time "2026-05-20 14:35:00"
```

Barman copies the base backup to pg3, then writes a `recovery_signal` file and a
`postgresql.auto.conf` with the recovery target. When PostgreSQL starts, it replays
WAL up to the target time and stops.

```bash
# On pg3 — start PostgreSQL standalone (not through Patroni, just to verify)
sudo -u postgres /usr/lib/postgresql/18/bin/pg_ctl \
  -D /var/lib/postgresql/18/main start

# Connect and verify — row 3 should be missing
sudo -u postgres psql -c "SELECT * FROM pitr_test;"

# Shut it down again before returning it to Patroni
sudo -u postgres /usr/lib/postgresql/18/bin/pg_ctl \
  -D /var/lib/postgresql/18/main stop
```

To return pg3 to the live cluster, start Patroni — it will wipe the restored data
and re-clone from the current primary (this is correct behavior, the PITR was just
for verification):

```bash
sudo systemctl start patroni
```

---

## 14. Common Errors and Fixes

### etcd won't form quorum on startup

**Symptom:** `etcdctl endpoint health` shows unhealthy or times out.

**Cause:** All 3 nodes did not start within the initial election timeout of each
other when `initial-cluster-state: new`.

**Fix:** Stop etcd on all 3 nodes, delete the data directory, and start them again
simultaneously:
```bash
sudo systemctl stop etcd
sudo rm -rf /var/lib/etcd
sudo systemctl start etcd
```

---

### Patroni can't initialize the data directory

**Symptom:** `journalctl -u patroni` shows permission denied errors.

**Cause:** The data directory is owned by root or the wrong user.

**Fix:**
```bash
sudo chown -R postgres:postgres /var/lib/postgresql
sudo chmod 700 /var/lib/postgresql/18/main
```

---

### pg2 shows as "Replica" not "Sync Standby"

**Symptom:** `patronictl list` shows pg2 as `Replica`, not `Sync Standby`.

**Cause:** Either `synchronous_mode: true` was not applied to the DCS, or pg2 has
`nosync: true` in its tags.

**Check what's in etcd:**
```bash
etcdctl --endpoints=http://${ETCD1}:2379 \
  get /db/pg-ha-cluster/config --print-value-only | python3 -m json.tool
```
Look for `synchronous_mode` in the output.

**Apply the DCS config if missing:**
```bash
patronictl -c /etc/patroni/config.yml edit-config
```
Add `synchronous_mode: true` under the top level and save.

---

### barman check fails on WAL streaming

**Symptom:** `barman check` shows `PostgreSQL streaming: FAILED`.

**Cause:** The replication slot does not exist yet.

**Fix:**
```bash
sudo -u barman barman receive-wal --create-slot pg-ha-cluster
```

---

### archive_command fails with "host key verification failed"

**Symptom:** PostgreSQL logs show `barman-wal-archive` returning exit code 1.

**Cause:** The `postgres` user on the PG node has never SSH'd to the barman host,
so the host key is unknown.

**Fix:** On each PG node as the postgres user:
```bash
sudo -u postgres ssh-keyscan -H ${BARMAN} >> /var/lib/postgresql/.ssh/known_hosts
```

---

### Barman stops receiving WAL after a failover

**Symptom:** `barman check` shows `PostgreSQL streaming: FAILED` after a failover.

**Cause:** `/etc/barman.d/pg-ha-cluster.conf` still points at the old primary's IP.

**Fix:** Update `conninfo`, `streaming_conninfo`, and `ssh_command` to the new
primary's IP, then reload:
```bash
sudo systemctl reload barman
barman switch-wal pg-ha-cluster   # force WAL switch to kick-start streaming
```

---

### pg_rewind fails when a former primary tries to rejoin

**Symptom:** Patroni logs show `pg_rewind: target server needs to use either
data checksums or "wal_log_hints"`.

**Cause:** The cluster was initialized without `data-checksums`.

**Prevention:** The `initdb` section in our Patroni config already includes
`- data-checksums`. This only bites you if the cluster was bootstrapped before
this setting was added.

**Fix for existing clusters:** You would need to rebuild from scratch with checksums
enabled, or enable `wal_log_hints = on` in postgresql.conf and restart.

---

## What's Next

Now that the cluster is running, here are good next topics to explore:

**HAProxy in front of PostgreSQL** — Add a load balancer so application connections
always find the primary automatically. Patroni's REST API on port 8008 returns
`HTTP 200` on the primary and `HTTP 503` on replicas, making HAProxy health checks
trivial.

**TLS for etcd** — Our etcd cluster uses plain HTTP. In any real environment you
would generate TLS certificates and configure etcd peers and clients to use HTTPS.

**Barman cron for continuous WAL archiving** — Add `barman cron` to the barman
user's crontab: `* * * * * /usr/bin/barman cron`. This runs the WAL receiver and
enforces retention policies automatically.

**Exploring `pg_rewind`** — After a failover, watch what Patroni does to bring the
former primary back. Understanding `pg_rewind` helps you diagnose situations where
re-sync fails.

**`synchronous_mode_strict: true`** — Change this setting and observe what happens
when the sync replica (pg2) goes down. The primary will refuse writes rather than
degrading to async — a zero-RPO configuration.
