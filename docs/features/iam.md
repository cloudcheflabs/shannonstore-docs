# Identity & Access Management (IAM)

ShannonStore ships with an AWS IAM-shaped access control system that gates every S3 and Admin REST request before the storage layer sees it. The model — users, groups, policies, access keys, STS temporary credentials — is intentionally familiar to anyone who's read an AWS IAM document, and the JSON policy schema is the AWS one.

A single `AuthManager` instance is the source of truth for the cluster:

```text
              ┌───────────────────────────────────────────┐
              │            AuthManager (per API)          │
              │                                           │
   usersById ─┤  user → User { groups[], credentials[] }  │
   groupsByName─►  group → IamGroup { policyNames[] }     │
   policiesByName ►  name → IamPolicy { Statement[] }     │
   userPolicies ─►  user → Set<policyName> (direct attach)│
   accessKeyIndex ►  AKID → User + AccessKeyRecord        │
   temporaryCredentials ►  AKID(ASIA) → STS creds         │
   refreshTokens ─►  refreshToken → SessionInfo           │
   revokedAccessTokens ─►  jti → expiry (logout tombstone)│
              │                                           │
              │  saveToLocalDb() ──► RocksDB (KMS-encrypted) │
              │  updateListener  ──► sync to peer API nodes  │
              └───────────────────────────────────────────┘
```

The full state is serialized as a single blob on every mutation, KMS-encrypted at rest in RocksDB at `data/s3-metadata/iam/` (the default for `shannonstore.api.iam.rocksdb.dir`), and broadcast to peers through the existing IAM sync channel so multi-API-node clusters converge without leader/follower divergence.

## Entities

### User

```java
class User {
    String userId;                       // unique id, doubles as the login name
    String password;                     // stored/compared as plaintext, see below
    boolean requirePasswordChange;        // default-credential gate
    List<String> groups;                  // group names this user belongs to
    List<AccessKeyRecord> credentials;     // permanent + STS-minted keys
}
```

- `userId` is the natural identifier — group membership and access keys reference it.
- `password` is **not** hashed — `AuthManager.login()`/`changePassword()`/`adminResetPassword()` store and compare it as a raw `String` (`u.getPassword().equals(p)`). There is no PBKDF2/bcrypt/salt on the login password (this is unrelated to the PBKDF2 stretching used for the KMS master key — see [Encryption & Key Management](kms.md)). Its only protection is that the whole `AuthManager` IAM blob is KMS-encrypted at rest in RocksDB; anyone with the cluster master key, or anyone who can read the decrypted state in a running process, sees the raw password.
- `requirePasswordChange = true` blocks the user from issuing new tokens until they call the change-password endpoint with the real current password. The default `admin/admin` user is bootstrapped with this flag set, gating every privileged operation until it's cleared.

### Group

```java
class IamGroup {
    String groupName;
    List<String> policyNames;
}
```

Groups are pure policy attachment vehicles — they have no permissions of their own. A user inherits every policy on every group they belong to. The default install ships an `admin-group` carrying the `AdministratorAccess` policy and the `admin` user pre-joined to it.

### Policy

Policies are AWS-IAM-format JSON documents persisted by name:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyLake",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::lake/*", "arn:aws:s3:::lake"]
    },
    {
      "Sid": "DenyPii",
      "Effect": "Deny",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::lake/pii/*"
    }
  ]
}
```

- `Action` and `Resource` accept a string or a list — wildcards `*` (zero-or-more) and `?` (one-char) are supported and compiled into bounded-cache Java `Pattern`s, so a complex policy reuses the same compiled regex across requests.
- `Effect` is `Allow` or `Deny`. Explicit `Deny` wins immediately — the evaluator short-circuits.
- `Sid` is optional, used purely for human auditability in admin tooling.
- `Version` is informational — only `Statement` is evaluated.

### Access keys (`AKIA…`)

Long-lived credentials for programmatic access, AWS-format access-key id (16 chars uppercase hex) + secret access key (32 chars hex):

```java
class AccessKeyRecord {
    String accessKey;     // AKID — used as the canonical lookup key
    String secretKey;     // shared secret for SigV4 / SigV2 signing
    long   createdAt;
    Long   expiresAt;     // null = no expiry
    String status;        // "Active" / "Inactive"
}
```

- Stored on the owning user; indexed in `accessKeyIndex` for O(1) S3 request validation.
- Inactive or expired keys fail `validateAccessKey()` and produce `401 InvalidAccessKeyId`.
- One user may carry several keys (typical operator pattern: hot key for the running workload, cold replacement minted ahead of rotation).

### STS temporary credentials (`ASIA…`)

Short-lived credentials minted by `AssumeRole`-style STS flow. Distinct prefix (`ASIA`) so the dispatch path treats them differently:

- Each temp credential is bound to a parent (long-lived) access key — the parent's authorizations are inherited, and narrowed by the [session policy](auth-authz.md#session-policies-credential-vending) when `AssumeRole` was called with one.
- The S3 dispatch requires the matching `x-amz-security-token` on every request; missing or wrong token → 401.
- Lifetime is bounded by `shannonstore.api.sts.default.session.duration.seconds` (default per `ApiConfig`); the cleanup thread evicts expired entries every `cleanupIntervalMs`.
- Temp creds are excluded from on-disk persistence by default but are included in the sync snapshot so an STS session minted on one API node can authenticate on another (subject to clock-skew tolerance).

## Policy evaluation

The evaluator (`PolicyEvaluator`) walks the union of policies attached directly to the user and those attached to any of their groups. For each statement it tests `(Action, Resource)` against the requested pair using wildcard match.

```
            for each policy in (user_policies ∪ group_policies):
              for each Statement stmt:
                if matchAction(stmt.Action, requested) AND
                   matchResource(stmt.Resource, requestedArn):
                  if stmt.Effect == "Deny":  return DENY  ← short-circuit
                  if stmt.Effect == "Allow": allowed = true
            return ALLOW if allowed else ABSTAIN
```

Decision rules:

- `DENY` → `403 AccessDenied`, returned immediately even if other policies allow.
- `ALLOW` → request continues to the handler.
- `ABSTAIN` (no policy matched) → also denied, returned as `403 AccessDenied`. ShannonStore is deny-by-default per AWS spec.

Wildcard matching is **case-sensitive** — `s3:getobject` is not `s3:GetObject`. Match the SDK-emitted action verbs verbatim.

A bounded `PATTERN_CACHE` keeps compiled regexes around (default 10 000 entries, override via `shannonstore.api.iam.policy.pattern.cache.size`). On overflow the cache clears entirely rather than evicting LRU — cheaper, and the recompile happens at the rate of unique-pattern introduction, not per request.

## Action verbs

S3 actions follow standard AWS naming, derived from the HTTP verb × subresource combination at dispatch time. This is not the complete catalog — Object Lock and lifecycle verbs are covered separately in [Object Lock (WORM)](worm.md#iam-action-verbs) (`s3:GetBucketObjectLockConfiguration`, `s3:GetObjectRetention`, `s3:GetObjectLegalHold`, `s3:GetLifecycleConfiguration`, `s3:PutBucketObjectLockConfiguration`, `s3:PutObjectRetention`, `s3:PutObjectLegalHold`, `s3:PutLifecycleConfiguration`, `s3:BypassGovernanceRetention`). The remaining core verbs in active use:

| Verb | Used by |
| --- | --- |
| `s3:ListAllMyBuckets` | `GET /` |
| `s3:ListBucket` | `GET /<bucket>` (object listing) |
| `s3:ListBucketVersions` | `GET /<bucket>?versions` |
| `s3:ListBucketMultipartUploads` | `GET /<bucket>?uploads` |
| `s3:ListMultipartUploadParts` | `GET /<bucket>/<key>?uploadId=…` |
| `s3:GetBucketLocation` | `GET /<bucket>?location` |
| `s3:GetBucketAcl` / `s3:GetObjectAcl` | `GET …?acl` |
| `s3:GetBucketVersioning` | `GET /<bucket>?versioning` |
| `s3:GetObject` | `GET /<bucket>/<key>` (also `HEAD`) |
| `s3:PutBucketVersioning` | `PUT /<bucket>?versioning` |
| `s3:PutBucketAcl` / `s3:PutObjectAcl` | `PUT …?acl` |
| `s3:PutObject` | `PUT /<bucket>/<key>`, CopyObject, multipart write paths |
| `s3:CreateBucket` | `PUT /<bucket>` |
| `s3:DeleteObject` | `DELETE /<bucket>/<key>`, `POST ?delete` (bulk) |
| `s3:DeleteBucket` | `DELETE /<bucket>` |
| `s3:AbortMultipartUpload` | `DELETE /<bucket>/<key>?uploadId=…` |

Build policies that reference real dispatched verbs (the ones above, plus the Object Lock/lifecycle verbs linked above) — actions you invent will silently fail the wildcard match and surface as `403 AccessDenied`.

## Resource ARNs

ARNs follow AWS S3 layout:

- Bucket: `arn:aws:s3:::<bucket>`
- Object: `arn:aws:s3:::<bucket>/<key>` (key path included literally — partition encodings stay encoded)

Wildcards work the way SDK authors expect: `arn:aws:s3:::*` matches every bucket and every key under them; `arn:aws:s3:::lake/etl/*` restricts to the `etl/` prefix on the `lake` bucket.

## Default install

The first start materializes a baseline so the cluster is usable immediately:

```text
policies:
  AdministratorAccess
    { Effect: Allow, Action: "*", Resource: "*" }

groups:
  admin-group
    policies: [AdministratorAccess]

users:
  admin / admin
    groups: [admin-group]
    requirePasswordChange: true        ← gate
```

Every privileged Admin REST and S3 path is blocked until the `admin` user changes the default password. See [Admin Password Recovery](admin-password-recovery.md) if the new password is lost.

## At-rest encryption + cluster sync

`AuthManager.saveToLocalDb()` writes a single blob under the key `iam_state` to the RocksDB directory configured by `shannonstore.api.iam.rocksdb.dir` (default `./data/s3-metadata/iam`). The blob is encrypted by the same `KmsProvider` that protects object data — losing the data-encryption key permanently locks the IAM state too.

On a successful write, the `updateListener` callback receives the encrypted snapshot and broadcasts it to peer API nodes through the standard IAM sync channel. Followers receive the bytes, decrypt locally, swap their in-memory maps under a write lock, and persist back to their own RocksDB. Loops are avoided because the listener guards on the local node's leadership state.

An admin change is made, and persisted, on the leader before it is pushed. When an API node does not acknowledge the push (frozen, partitioned, restarting), the request still answers `200`, with the nodes that have not confirmed the change named in the answer:

```json
{
  "status" : "ok",
  "replication" : "pending",
  "unconfirmedNodes" : [ "5d0c2c1e-…" ],
  "replicationMessage" : "Applied on the leader. 1 api node(s) have not confirmed the change yet [5d0c2c1e-…]; they pick it up from the periodic sync or when they rejoin the cluster."
}
```

Those nodes get the change from the leader's periodic push (`shannonstore.api.iam.sync.interval.seconds`, 60 s by default) or from their own catch-up when they rejoin the cluster after a ZooKeeper session loss. Earlier releases answered `500 Cluster-wide IAM sync failed` here although the change had been made, so a retry changed it a second time. The same holds for bucket-config changes made through the S3 API: they succeed once the leader has them.

A legacy plaintext-blob path is kept for one upgrade window: if KMS-decrypt fails on load, the loader falls back to plaintext, re-encrypts, and writes back. The `Legacy plaintext IAM detected on disk — re-saving as KMS-encrypted` log line tells you the upgrade has just happened.

## Management surfaces

The admin API validates what it stores: user, group and policy names are 1–64 characters of letters,
digits and `. _ @ + -`; new passwords need at least 8 characters; a policy must be JSON with a
`Statement`. Creating a user or group that already exists answers `409` (it no longer replaces the
existing one), and naming an unknown user, group or policy answers `404`. Revoking an STS session takes
effect on every API node: the revocation travels with the IAM snapshot, so the additive merge of
temporary credentials between nodes cannot bring it back.

Day-to-day administration goes through the Admin UI (visual policy editor, user/group browser, access-key issuance) backed by the Admin REST endpoints on port `:8888`. The same REST endpoints are what cross-product tooling (chango, ontul, kiok, neorunbase) drives for automated provisioning.

Local recovery — when the `admin` user is locked out — uses a Unix domain socket on the API node, never an HTTP path. See [Admin Password Recovery](admin-password-recovery.md).

## See also

- [Authentication & Authorization](auth-authz.md) — token lifecycle, SigV4 internals, STS flow.
- [S3-Compatible API](s3-compatible-api.md) — full action × resource mapping for the dispatch table.
- [Encryption & Key Management](kms.md) — how the at-rest encryption that protects the IAM blob works.
- [Admin Password Recovery](admin-password-recovery.md) — the only path to reset the admin password when locked out.
