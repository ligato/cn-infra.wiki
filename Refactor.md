This documents contains info related to refactor of cn-infra API.

---

> April 2020

## Motivation

**Main Problems**
- package `config` is hard to use and is missing support for single config file
- API for `datasync` and `db/keyval` are very confusing
- lookup of plugin dependencies is _black magic_ and not very flexible

**Other Issues**
- exec essentially contains two different implementation for process management
- depends on several unnecessary Go modules (uuid, render..)
- package `agent` has unfitting name and mixed responsibilities
- some packages with common generic functionality are part of vpp-agent repo

### Components

#### Infra

- config
- logging
- runtime/app/cli
- plugin/service
- debug/prof
- metrics/stats
- version

#### Plugins

Plugins are components defined by generic API that support pluggable implementations.

* kvstore plugins
  - bolt, etcd, consul, filedb, redis, ..
* sqldb plugins
  - cassandra, sqlite, ..
* datasync plugins
  -  kvstore, rpc, .. ???
* rpc plugins
  - grpc, rest, .. ???
* exec plugins
  - supervisor, .. ???

### Goals

- Reorganize package locations
  - `agent` 		 	=> `infra/app` or `infra/runtime`+`infra/version`?
  - `config`			=> `infra/cfg`?
  - `logging`  		 	=> `infra/log`?
  - `servicelabel`	 	=> `infra/service` or `infra/label`?
  - `health/probe`	 	=> `infra/health`?
  - `health/status`	 	=> `infra/health`?
  - `db/keyval`  	 	=> `kvstore` or `db/kvstore`?
  - `db/cryptodata` 	=> `security/crypto`?
  - `rpc/rest/security` => `security/rest`?
  - `utils/redact` 		=> `security/redact`?
  - `utils/ratelimit` 	=> `security/ratelimit`?
  - `rpc/prometheus` 	=> `telemetry/prometheus`
  - `idxmap`   		 	=> `utils/idxmap`

- Get rid of _magic_ behaviours
  - plugin dependency lookup should have more explicit behaviour

- Redefine complex interfaces into simpler ones
  - `kvstore` package should define cleaner KV store API (no proto or datasync)
  - `datasync` should use single channel for data (instead of change/resync channels)

- Look for ways to avoid forcing cn-infra essentials to users
  - Get rid of plugin overuse

- Decouple packages with mixed responsibilities into smaller pieces
  - `agent` package should be separated into: app/version/runtime/infra/..?

- Remove unused code / parts of repo
  - `docker` directory can be possibly removed
  - `utils/safeclose` should be removed (promotes unidiomatic code)
  - `logging/measure` is not used

- Move common packages from vpp-agent repository
  - `pkg/debug` => `infra/debug`
  - `pkg/version` => `infra/version`
  - `plugins/kvscheduler` => `processor`???


