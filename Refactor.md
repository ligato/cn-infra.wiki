This documents contains info related to refactor of cn-infra API.

## Components

* **Core** (essentials)
  - agent
  - config
  - infra
  - logging
    - logmanager
    - logrus
    - measure

* **KV store** (db/keyval)
  - bolt
  - consul
  - etcd
  - filedb
  - kvproto
  - redis

* **Datasync**
  - grpcsync
  - kvdbsync
  - kvdbsync/local
  - msgsync
  - restsync
  - syncbase
  - syncbase/msg

* **Security**
  - auth (rest/security)
  - cryptodata (db/cryptodata)

* **SQL database**
  - cassandra

* **Execution**
  - processmanager
  - supervisor

* **Health**
  - probe
  - statuscheck

* **RPC**
  - grpc
  - rest

* **Utils**
  - addrs
  - clienttls
  - once
  - ratelimit
  - redact
  - runtimeutils
  - safeclose
  - structs
