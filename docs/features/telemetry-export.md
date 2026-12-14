# OpenTelemetry Export

ShannonStore can send its own logs, traces and metrics to any receiver that speaks **OpenTelemetry (OTLP over HTTP)**: Ontul
Telemetry, an OpenTelemetry Collector, or another product. It is **off by default**.

## Turning it on

Open **Maintenance > OpenTelemetry Export** in the admin console as an administrator.

| Field | |
|---|---|
| **Endpoint** | Base address of the receiver, such as `http://ontul.example:4318`. `/v1/logs`, `/v1/traces` and `/v1/metrics` are added |
| **Token** | Sent as `Authorization: Token …`. A value with a space is sent as it is (`Bearer …`). Stored encrypted and never shown again; enter it anew when the endpoint changes |
| **Logs**, **Traces**, **Metrics** | What to send |
| **Least severe log level** | What is below is not sent. The log files do not change |
| **Share of traces** | Share of traces sent, 0 to 1 |
| **Metrics every (seconds)** | Seconds between two sends |

**Send a test line** sends one log line with what is on the screen and shows the receiver's answer. **Save** applies to every
node without a restart, and the table below shows for each node what was sent, what was dropped and the last error.

For Ontul Telemetry, use the token of an Ontul access key whose user is allowed `telemetry:Write` on
`telemetry:signal:*`.

## What is sent

- **Traces**: S3 requests (operation, bucket, status, bytes; never the object key) and background jobs. A request that comes with a `traceparent` header goes on with its caller's trace, and replication, backup and tiering pass theirs on.
- **Metrics**: number and duration of S3 requests and jobs, and request bytes.
- **Logs**: the log lines of the API and data nodes. They can contain object keys, as the log files do.

## When the receiver keeps its data in this store

Every batch sent would then cause S3 requests here, and those the next batch, without end. Enter what the receiver uses
under **Requests to leave out** on the same screen:

- **Access key IDs** of the receiver. The surest way: every request of that client is left out, also with temporary
  credentials made from the key.
- **Buckets and prefixes** where it keeps its data, such as `telemetry-wal, lakehouse/otel/`. This also covers the
  background jobs on those objects.

For Ontul Telemetry, enter both the access key of its S3 connection and the prefixes of its exchange and of the `otel`
tables.

## When the receiver is slow or down

ShannonStore never waits for it. Data is queued in memory up to a fixed size and tried again for a while; what does not fit is
dropped and counted on the screen. The local log files stay complete.

## Settings

The keys `shannonstore.otel.export.*` in `shannonstore.properties` are the defaults until something is saved on the console.

| Key | Default |
|---|---|
| `shannonstore.otel.export.enabled` | `false` |
| `shannonstore.otel.export.endpoint`, `shannonstore.otel.export.token` | empty |
| `shannonstore.otel.export.logs`, `shannonstore.otel.export.traces`, `shannonstore.otel.export.metrics` | `true` |
| `shannonstore.otel.export.logLevel` | `INFO` |
| `shannonstore.otel.export.sampleRatio` | `1` |
| `shannonstore.otel.export.metricsIntervalSeconds` | `60` |
