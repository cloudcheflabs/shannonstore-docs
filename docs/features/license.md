# License

ShannonStore checks its own license. Nothing outside the cluster is contacted.

## Evaluation

A cluster with no license key runs a **30-day evaluation** with every feature, counted from its
first start. The start is recorded in the cluster's configuration, which every API node keeps
(encrypted with the cluster KMS), so restarting nodes, replacing a node or reinstalling one does
not start a new evaluation. The cluster also remembers the latest time it has seen: setting a
clock back does not bring an ended evaluation back.

## License key

A license key is issued by Cloud Chef Labs for ShannonStore. It names the customer and either an
expiry date or none (perpetual). A key is refused, with the reason, when it was issued for another
product, its signature does not match (altered or not issued by Cloud Chef Labs), or it has already
expired.

Enter it in either of two ways:

- **Admin console** — **License** in the sidebar (administrators), paste the key, **Apply license key**.
  It takes effect at once on every API node, without a restart.
- **At install time** — `shannonstore.license.key` in `shannonstore.properties` (or `-D`) on the
  API nodes. It is applied at startup when it is newer than the key the cluster already holds, so a
  key entered in the console later is not undone by a restart.

- **From the command line** — `ssc admin license set ALIAS FILE` (or `-` for stdin), see [ssc](../operations/ssc.md).

The key is not shown back by the console or the status API.

## When the evaluation or a key runs out

Writes and new work are refused; everything needed to take the data out keeps working.

| Refused (`403`, reason "license expired") | Keeps working |
|---|---|
| S3 `PUT` (objects, multipart parts, copies, bucket creation and settings) | `GET`, `HEAD`, listings |
| S3 `POST` (multipart start and completion, form uploads, restore of archived objects) | `DELETE` and `DeleteObjects` (`POST ?delete`) — space can be freed |
| Console: upload, new bucket, new folder | STS (`AssumeRole…`), `SelectObjectContent` |
| Restore from backup, chunk rebalance runs | Backups, disk repair, IAM, settings, the whole console |

S3 clients receive error code `LicenseExpired` with a message saying since when and what to do.
Entering a valid key lifts the block at once on every API node.

## Warnings

From 30 days before the end (and for the whole evaluation) the console shows a banner on every
page, `GET /admin/license` reports `warning: true`, and the API nodes log a warning once a day.

## Status API

`GET /admin/license` (any signed-in user):

```json
{
  "state": "LICENSED",
  "type": "full",
  "customer": "Example Co",
  "expiresAt": 0,
  "daysLeft": -1,
  "writesBlocked": false,
  "warning": false,
  "message": "Licensed to Example Co. The license does not expire.",
  "evaluationDays": 30
}
```

`state` is `EVALUATION`, `LICENSED` or `EXPIRED`. `expiresAt` is epoch milliseconds, `0` for a
perpetual key; `daysLeft` is `-1` for a perpetual key.

`POST /admin/license` with `{"key": "<license key>"}` (administrators) installs a key and returns the
new status, or `400` with the reason the key was refused.
