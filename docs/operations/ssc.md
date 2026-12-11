# Command-Line Client (ssc)

`ssc` is the ShannonStore command-line client. It works against a cluster from any machine that can reach its S3 endpoint and its Admin endpoint: you copy, list and remove objects, mirror directories, create presigned links, and call the administration API without opening the Admin UI.

It is a different tool from `shannonstore-cli.sh`. That script talks to one API Server through a local Unix socket and exists for recovery (for example [resetting the admin password](../features/admin-password-recovery.md)). `ssc` is the everyday client.

## Requirements and location

- `ssc` ships in the ShannonStore tarball as **`bin/ssc`**. Copy the extracted tarball to the machine you work from, or run it on a cluster node.
- It needs **Java 17 or later**, found through `JAVA_HOME` or on `PATH`. It runs on the same JDK as the servers but does not need the servers' JDK version.
- `ssc` never changes directory, so relative local paths mean what you typed. You can symlink it into your `PATH`:

```bash
ln -s /opt/shannonstore/bin/ssc /usr/local/bin/ssc
ssc version
```

## Aliases

An alias names a cluster: its S3 URL, an access key, and optionally its Admin URL.

```bash
# keys as arguments
ssc alias set prod https://s3.example.com AKIAEXAMPLE wJalrEXAMPLEKEY

# keys from the terminal (the secret is not echoed), or from SSC_ACCESS_KEY / SSC_SECRET_KEY
ssc alias set prod https://s3.example.com

ssc alias ls
ssc alias rm prod
```

| Option | Meaning |
|---|---|
| `--admin-url URL` | Admin REST base URL. Leave it out when a proxy serves `/admin` on the same address as S3 (the [recommended nginx setup](nginx-proxy.md)). Give it when you reach the Admin port directly, for example `http://api-1:8888`. |
| `--region R` | Signing region. Default `us-east-1`. |
| `--virtual-host` | Use virtual-host addressing (`bucket.host`) instead of path-style. |

Aliases are stored in `~/.ssc/config.json`. The file holds secret keys and admin session tokens, so `ssc` creates the directory with mode `700` and the file with mode `600`. `ssc alias ls` prints the access key and never the secret. Set `SSC_CONFIG_DIR` to keep the file somewhere else.

!!! note
    Keys given as arguments end up in your shell history and are visible in the process list while the command runs. On a shared machine, prefer the prompt or the environment variables.

## Paths

A remote path is `ALIAS/BUCKET/KEY`. A path is remote when its first segment is the name of an alias; everything else is a local path. If a local directory has the same name as an alias, write it as `./name/...`.

## Object commands

| Command | What it does |
|---|---|
| `ssc ls [-r] ALIAS[/BUCKET[/PREFIX]]` | List buckets, or the objects and folders under a prefix. `-r` lists every object below it. |
| `ssc mb [--ignore-existing] ALIAS/BUCKET` | Make a bucket. Fails (exit status 1) if the bucket already exists; with `--ignore-existing` an existing bucket is left as it is and the command succeeds. |
| `ssc rb [--force] ALIAS/BUCKET` | Remove a bucket. A bucket that still has objects is refused unless `--force`, which removes the objects first. |
| `ssc cp [-r] SOURCE... TARGET` | Copy local to remote, remote to local, or remote to remote. |
| `ssc mv [-r] SOURCE... TARGET` | Copy, then remove each source once its copy succeeded. |
| `ssc rm ALIAS/BUCKET/KEY` | Remove one object. A missing object is an error. |
| `ssc rm -r --force ALIAS/BUCKET/PREFIX` | Remove everything under a prefix. `-r` without `--force` is refused. |
| `ssc cat ALIAS/BUCKET/KEY` | Write an object to standard output. |
| `ssc stat ALIAS/BUCKET[/KEY]` | Size, date, ETag, content type and metadata of an object; or check that a bucket exists. |
| `ssc du ALIAS/BUCKET[/PREFIX]` | Total size and number of objects. |
| `ssc mirror [--remove] [--dry-run] SOURCE TARGET` | Make the target match the source. |
| `ssc share [--expire 1h] ALIAS/BUCKET/KEY` | Print a presigned download URL. |

### Copying

```bash
ssc cp report.pdf prod/docs/                 # -> docs/report.pdf
ssc cp report.pdf prod/docs/2026/q4.pdf      # -> docs/2026/q4.pdf
ssc cp prod/docs/report.pdf .                # download
ssc cp -r ./site prod/web/                   # -> web/site/index.html, ...
ssc cp -r ./site/ prod/web/                  # -> web/index.html, ...   (contents only)
ssc cp -r prod/web/site ./backup/            # -> backup/site/...
ssc cp prod/docs/a.pdf prod/archive/a.pdf    # same cluster: copied by the server
ssc cp prod/docs/a.pdf dr/docs/a.pdf         # two clusters: streamed through ssc
```

Directories follow `cp(1)`: a source without a trailing slash is copied as a directory, a source with a trailing slash contributes only its contents. The target is treated as a directory when it ends in `/`, when there are several sources, with `-r`, or when it is an existing local directory or a bare bucket.

Downloads are written beside the destination under a temporary name and renamed when complete, so an interrupted download never leaves a truncated file under the real name. A key that would resolve outside the target directory (for example one containing `..`) is refused.

Uploads of 128 MiB or more are sent as a multipart upload in 64 MiB parts; smaller files go in one request. A failed multipart upload is aborted so that it leaves no parts behind.

### Mirroring

```bash
ssc mirror ./site prod/web/site                # upload what is new or changed
ssc mirror --remove ./site prod/web/site       # ...and delete what is no longer in ./site
ssc mirror --remove --dry-run ./site prod/web/site
ssc mirror prod/web/site ./site-copy           # the other direction
```

A file is copied when the target does not have it, when the sizes differ, or when the source is newer. `--remove` deletes target entries that the source does not have. `--dry-run` prints what would happen and changes nothing.

### Presigned links

```bash
ssc share --expire 15m prod/docs/report.pdf
```

Anyone with the URL can download the object until it expires, without credentials. `--expire` accepts `30s`, `15m`, `12h`, `7d` or plain seconds; the default is `1h` and the limit is `7d`.

## Administration commands

`ssc admin` calls the Admin REST API, the same API the [Admin UI](admin-ui.md) uses. Log in once per alias:

```bash
ssc admin login prod                 # asks for user and password
ssc admin login prod --user admin --password -   < password.txt
ssc admin logout prod
```

`login` stores a session token in the config file. It is renewed automatically until the refresh token expires; after that the command tells you to log in again.

| Command | Shows or does |
|---|---|
| `ssc admin info ALIAS` | Health, cluster statistics, API Servers and Data Nodes. |
| `ssc admin nodes ALIAS` | API Servers and Data Nodes. |
| `ssc admin repair status\|scan\|trigger ALIAS` | [Disk repair](../features/disk-repair.md): state, what needs repair, start a cycle. |
| `ssc admin scrubber status\|enable\|disable\|trigger ALIAS` | [Bitrot scrubber](../features/data-integrity.md). |
| `ssc admin rebalance status\|enable\|disable\|run ALIAS` | Shard rebalancing. |
| `ssc admin user ls ALIAS`, `group ls`, `policy ls` | [IAM](../features/iam.md) users, groups and policies. |
| `ssc admin key create ALIAS --user USER` | Issue an access key. The secret is printed once. |
| `ssc admin license ALIAS` | License status: evaluation, licensed or expired, and days left. See [License](../features/license.md). |
| `ssc admin license set ALIAS FILE\|-` | Enter a license key, read from a file or stdin (never from the command line, where it would stay in the shell history). |
| `ssc admin get ALIAS /admin/PATH` | Any GET endpoint of the [Admin REST API](admin-rest-api.md). |
| `ssc admin post ALIAS /admin/PATH [JSON]` | Any POST endpoint. |
| `ssc admin delete ALIAS /admin/PATH` | Any DELETE endpoint. |

Administration commands print JSON, so they can be piped to `jq`:

```bash
ssc admin nodes prod | jq '.dataNodes | length'
```

## Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `SSC_CONFIG_DIR` | `~/.ssc` | Directory of `config.json`. |
| `SSC_ACCESS_KEY`, `SSC_SECRET_KEY` | — | Keys for `alias set` when they are not given as arguments. |
| `SSC_MULTIPART_THRESHOLD_MIB` | `128` | Files of this size or larger are uploaded as multipart. |
| `SSC_PART_SIZE_MIB` | `64` | Multipart part size. It grows automatically when a file would need more than 10,000 parts. |
| `SSC_ADMIN_TIMEOUT_SECONDS` | `60` | Timeout of one administration call. |
| `SSC_JAVA_OPTS` | — | Extra JVM options, appended to the defaults (`-Xmx512m`, serial GC). |

Library logging goes to standard error at `WARN`; change the level in `conf/ssc-logback.xml` to trace requests.

## Exit status

| Status | Meaning |
|---|---|
| `0` | Success. |
| `1` | The command failed: a missing object, a refused request, an unreachable endpoint. |
| `2` | Wrong usage: unknown command or option, missing argument. |
