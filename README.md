1. Check whether etcd clustering is valid.
  ```
  $ limactl shell postgresql-1
  $ sudo su -
  # etcdctl member list -w table
  ┌──────────────────┬─────────┬───────────────────┬─────────────────────────────┬─────────────────────────────┬────────────┐
  │        ID        │ STATUS  │       NAME        │         PEER ADDRS          │        CLIENT ADDRS         │ IS LEARNER │
  ├──────────────────┼─────────┼───────────────────┼─────────────────────────────┼─────────────────────────────┼────────────┤
  │ 372e384bd7a52b1c │ started │ lima-postgresql-1 │ http://192.168.105.100:2380 │ http://192.168.105.100:2379 │      false │
  │ d166e2dd5da14023 │ started │ lima-postgresql-2 │ http://192.168.105.101:2380 │ http://192.168.105.101:2379 │      false │
  │ d8ff5a8e1b95d15d │ started │ lima-postgresql-3 │ http://192.168.105.102:2380 │ http://192.168.105.102:2379 │      false │
  └──────────────────┴─────────┴───────────────────┴─────────────────────────────┴─────────────────────────────┴────────────┘
  ```
2. Check whether postgresql clustering is valid
  ```
  $ limactl shell postgresql-1
  $ sudo su -
  # patronictl -c /etc/patroni/patroni.yml list
  + Cluster: postgres-cluster (7672206665503605613) ----------+----+-------------+-----+------------+-----+
  | Member            | Host            | Role    | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
  +-------------------+-----------------+---------+-----------+----+-------------+-----+------------+-----+
  | lima-postgresql-1 | 192.168.105.100 | Leader  | running   |  1 |             |     |            |     |
  | lima-postgresql-2 | 192.168.105.101 | Replica | streaming |  1 |   0/4000060 |   0 |  0/4000060 |   0 |
  | lima-postgresql-3 | 192.168.105.102 | Replica | streaming |  1 |   0/4000060 |   0 |  0/4000060 |   0 |
  +-------------------+-----------------+---------+-----------+----+-------------+-----+------------+-----+
  ```
