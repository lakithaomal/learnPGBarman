
name: etcd1
data-dir: /var/lib/etcd

listen-peer-urls: http://192.168.2.51:2380
listen-client-urls: http://192.168.2.51:2379,http://127.0.0.1:2379
advertise-client-urls: http://192.168.2.51:2379
initial-advertise-peer-urls: http://192.168.2.51:2380

initial-cluster: etcd1=http://192.168.2.51:2380,etcd2=http://192.168.2.52:2380,etcd3=http://192.168.2.53:2380
initial-cluster-state: new
initial-cluster-token: pg-etcd-cluster-1



name: etcd2
data-dir: /var/lib/etcd

listen-peer-urls: http://192.168.2.52:2380
listen-client-urls: http://192.168.2.52:2379,http://127.0.0.1:2379
advertise-client-urls: http://192.168.2.52:2379
initial-advertise-peer-urls: http://192.168.2.52:2380

initial-cluster: etcd1=http://192.168.2.51:2380,etcd2=http://192.168.2.52:2380,etcd3=http://192.168.2.53:2380
initial-cluster-state: new
initial-cluster-token: pg-etcd-cluster-1


name: etcd3
data-dir: /var/lib/etcd

listen-peer-urls: http://192.168.2.53:2380
listen-client-urls: http://192.168.2.53:2379,http://127.0.0.1:2379
advertise-client-urls: http://192.168.2.53:2379
initial-advertise-peer-urls: http://192.168.2.53:2380

initial-cluster: etcd1=http://192.168.2.51:2380,etcd2=http://192.168.2.52:2380,etcd3=http://192.168.2.53:2380
initial-cluster-state: new
initial-cluster-token: pg-etcd-cluster-1


sudo sh -c 'echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'



sudo apt-get install -y curl ca-certificates

sudo install -d /usr/share/postgresql-common/pgdg

sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc

sudo sh -c 'echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

sudo apt-get update

sudo apt-get install -y postgresql-18 postgresql-client-18 patroni python3-etcd3 barman-cli


sudo mkdir -p /etc/patroni


sudo tee /etc/patroni/config.yml > /dev/null << 'EOF'
scope: pg-ha-cluster
namespace: /db/
name: pg1

restapi:
listen: 192.168.2.54:8008
connect_address: 192.168.2.54:8008

etcd3:
hosts:
    - 192.168.2.51:2379
    - 192.168.2.52:2379
    - 192.168.2.53:2379

bootstrap:
dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    synchronous_node_count: 1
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
    - host replication replicator 192.168.2.0/24 md5
    - host all all 192.168.2.0/24 md5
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
listen: 192.168.2.54:5432
connect_address: 192.168.2.54:5432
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
EOF


sudo tee /etc/patroni/config.yml > /dev/null << 'EOF'
scope: pg-ha-cluster
namespace: /db/
name: pg2

restapi:
listen: 192.168.2.55:8008
connect_address: 192.168.2.55:8008

etcd3:
hosts:
    - 192.168.2.51:2379
    - 192.168.2.52:2379
    - 192.168.2.53:2379

bootstrap:
dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    synchronous_node_count: 1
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
    - host replication replicator 192.168.2.0/24 md5
    - host all all 192.168.2.0/24 md5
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
listen: 192.168.2.55:5432
connect_address: 192.168.2.55:5432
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
EOF


sudo tee /etc/patroni/config.yml > /dev/null << 'EOF'
scope: pg-ha-cluster
namespace: /db/
name: pg3

restapi:
listen: 192.168.2.56:8008
connect_address: 192.168.2.56:8008

etcd3:
hosts:
    - 192.168.2.51:2379
    - 192.168.2.52:2379
    - 192.168.2.53:2379

bootstrap:
dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    synchronous_node_count: 1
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
    - host replication replicator 192.168.2.0/24 md5
    - host all all 192.168.2.0/24 md5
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
listen: 192.168.2.56:5432
connect_address: 192.168.2.56:5432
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
EOF