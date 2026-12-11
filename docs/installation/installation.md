# Download &amp; Install

This page walks through downloading the ShannonStore distribution and bringing up an evaluation cluster on a single machine. For a guided first-object workflow with the AWS CLI, continue to [Getting Started](getting-started.md). For ongoing operations of an existing cluster, see [Cluster Operations](../operations/operations.md).

## Prerequisites

- **Java 25 (recommended) or Java 17** — ShannonStore is written in Java and ships as a tarball. 1.1.0 is verified on Java 25 and also runs on Java 17 with the same tarball; the JDK must be on `PATH` **or** pointed to by `JAVA_HOME`. On Java 24 and later the start scripts add the JVM options that allow the native libraries (RocksDB, the native crypto provider) and Netty's off-heap memory, so nothing has to be added to `conf/jvm.conf`. Every script in `bin/` (servers, ZooKeeper, `shannonstore-cli.sh`) uses `$JAVA_HOME/bin/java` when `JAVA_HOME` is set, and `java` from `PATH` otherwise. A `JAVA_HOME` that does not contain an executable `bin/java` stops the script with exit 1 and names the directory; no Java at all stops it with *Java not found. Install Java 17 or later, or set JAVA_HOME to its directory.*
- **A strong master key (32+ characters recommended)** — used to derive the cluster's root encryption key. Set as the environment variable `SHANNONSTORE_MASTER_KEY` before starting any node. The only thing the process actually enforces at startup is that the variable is set and non-blank (`ClusterKmsProvider` fails closed with a `SecurityException` otherwise) — there is no minimum-length check in code, so the 32-character guidance is an operational recommendation, not an enforced requirement.
- **macOS or Linux** — the supplied start scripts are bash and assume a POSIX shell.

## Download the Release Archive

```agsl
curl -L -O https://github.com/cloudcheflabs/shannonstore-pack/releases/download/shannonstore-archive/shannonstore-1.0.0.tar.gz
```

Extract the archive and change into the resulting directory:

```agsl
tar zxvf shannonstore-1.0.0.tar.gz
cd shannonstore-1.0.0
```

The archive ships with the layout below:

| Path | Contents |
|---|---|
| `bin/` | Start/stop scripts for ZooKeeper, API Servers, and Data Nodes |
| `lib/` | All JARs needed to run the API Server and Data Node main classes |
| `conf/` | `shannonstore.properties` defaults and `logback.xml` |
| `admin-ui/` | Built admin SPA, served by the API Server's admin port |
| `data/` | Default data directory used by Data Nodes (`data/node1-disk-a`, etc.) |
| `logs/` | Default log destination |

## Start an Evaluation Cluster

The bundled helper script brings up an embedded ZooKeeper, three Data Nodes, and one API Server in a single command — useful for kicking the tires on a laptop:

```agsl
export SHANNONSTORE_MASTER_KEY="ShannonStoreMasterKey1200303003abc"
bin/start-example-servers.sh
```

> A 32+ character master key is recommended (not enforced by the process — only presence is checked). The same value must be supplied to **every** ShannonStore process (API or Data) in a real deployment — losing it means losing access to all encrypted data.

After a few seconds the cluster is ready. The API Server listens on:

| Port | Purpose |
|---|---|
| `8080` | S3 API — point S3 clients here |
| `8888` | Admin UI and admin API (browse `/admin`) |
| `9000` | Internal cluster communication |

Data Nodes use ports `9001`, `9002`, `9003`, each with two storage directories on local disk.

To stop the example cluster:

```agsl
bin/stop-example-servers.sh
```

## Running Individual Roles

For a real deployment you start each role separately and point them at an external ZooKeeper. Each script reads `conf/shannonstore.properties` and accepts `-D` overrides on the command line.

### ZooKeeper

```agsl
bin/start-zk.sh
```

Production deployments usually point at a separately-managed ensemble. Set the connect string via `shannonstore.zk.connect` in the properties file or the environment variable `SHANNONSTORE_ZK_CONNECT`.

### API Server

```agsl
bin/start-api-server.sh \
  -Dshannonstore.api.s3.port=8080 \
  -Dshannonstore.api.admin.port=8888 \
  -Dshannonstore.nio.port=9000
```

Repeat with different port triples on each host (or container) to scale the API tier horizontally. The cluster automatically elects exactly one API Server as leader.

### Data Node

```agsl
bin/start-data-node.sh \
  -Dshannonstore.nio.port=9001 \
  -Dshannonstore.data.storage.dirs=/var/lib/shannonstore/disk-a,/var/lib/shannonstore/disk-b
```

Each Data Node can pack chunks across multiple storage directories — typically one per disk — to balance load and tolerate single-disk failures. See [Multi-Disk Storage](../features/multi-disk-storage.md) for details.

### JVM memory and native libraries

Set an explicit heap for every role. JVM options go in `conf/jvm.conf` (one per line), or as
`-X...` arguments to the start script, for example:

```agsl
bin/start-api-server.sh -Xmx4g -XX:MaxDirectMemorySize=2g -Dshannonstore.api.s3.port=8080 ...
bin/start-data-node.sh  -Xmx2g -Dshannonstore.nio.port=9001 ...
```

Without `-Xmx`, every JVM may grow its heap to 25% of the host's memory. Several roles on one host
(or one container VM) can then exceed it, and the kernel's OOM killer stops one under load. Also set
a memory limit on containers.

On Linux (x86_64 and aarch64), the start scripts put the bundled native crypto provider
(`lib/native/<os-arch>/`, Amazon Corretto Crypto Provider) on the classpath. Object encryption at
rest (AES-GCM) then runs natively, about 50x faster than the JDK's implementation on some CPUs. The
startup log says which provider is in use:

```text
Native crypto provider installed: AES/GCM/NoPadding via AmazonCorrettoCryptoProvider version 2.5
```

On other platforms, or with `shannonstore.crypto.native.provider.enabled=false`, the JDK providers
are used. Data is readable either way.

### Stopping individual roles

Each `start-*.sh` writes a PID file under `bin/`, and a matching `stop-*.sh` reads it to shut the process down gracefully. Use these in your service manager (systemd, k8s lifecycle hooks, etc.) instead of sending raw signals.

## Node-to-node authentication

API nodes and data nodes talk to each other on internal ports (the API node's internal port and
the data node port). A connection on those ports has to prove that it holds the cluster's master
key before the node accepts any message from it — both sides prove it to each other, with an
HMAC challenge-response whose key is derived from `SHANNONSTORE_MASTER_KEY`. A connection that
has not done so is closed on its first message, so reaching the port is not enough to change
metadata, delete data or read credentials.

- **Every node must be started with the same `SHANNONSTORE_MASTER_KEY`.** A node with a different
  key is refused by the others; its log says
  `failed node-to-node authentication (it holds a different master key)`.
- This authenticates connections; it does not encrypt them. Keep the internal ports on a private
  network (`shannonstore.network.bind.address`, firewall) as before.
- The mode is `shannonstore.network.auth.mode`, `required` by default.

**Upgrading a cluster from a release that does not have this** (1.0.0): nodes of the old release
do not take part in the handshake, so a `required` node would refuse them.

1. Set `shannonstore.network.auth.mode=permissive` in the configuration of every node.
2. Upgrade and restart the nodes one at a time. While the cluster is mixed, a new connection to a
   node of the old release waits out the handshake timeout once (10 seconds by default).
3. When every node runs the new release, set the mode back to `required` and restart the nodes
   one at a time.

## Verifying the Cluster

Once nodes are up, the admin port exposes a health endpoint:

```agsl
curl http://localhost:8888/admin/health
```

While the cluster is still starting up, this endpoint reports the node as not ready. Once every API Server has synchronised state from the leader and at least one Data Node is registered, the endpoint reports the node as ready and the S3 port begins accepting client requests.

For the next step — creating a bucket, an access key, and uploading an object — continue to [Getting Started](getting-started.md).
