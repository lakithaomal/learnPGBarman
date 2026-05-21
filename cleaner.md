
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