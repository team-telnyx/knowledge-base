---
title: CloudFS POSIX Filesystem on Telnyx Edge Compute
summary: 'CloudFS is a POSIX filesystem you mount on any host or container, backed
  by Telnyx Cloud Storage and powered by the open-source JuiceFS Community Edition
  client. There is no CloudFS server: each client runs the JuiceFS rich client, which
  talks directly to a per-filesystem metadata database (in us-east-1 over TLS, authenticated
  with a managed meta_token) and to a per-filesystem Cloud Storage bucket (using your
  Telnyx API key as the S3 access key). The result is a shared, persistent filesystem
  for fleets of AI agents — create once, mount many, and files, repos, and checkpoints
  persist across mounts from anywhere.'
sources:
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/concepts/filesystems-from-first-principles
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/concepts/how-cloudfs-works
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/concepts/network-filesystems
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/concurrent-access
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/mount
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/quickstart
- url: https://developers.telnyx.com/docs/edge-compute/cloudfs/serve
updated_at: 2026-12-15T16:45:02Z
---

# CloudFS POSIX Filesystem on Telnyx Edge Compute

*Part 2 of 3 — see also: [Part 1](cloudfs-posix-filesystem-on-telnyx-edge-compute--part-1.md), [Part 3](cloudfs-posix-filesystem-on-telnyx-edge-compute--part-3.md)*

CloudFS is a POSIX filesystem you mount on any host or container, backed by Telnyx Cloud Storage and powered by the open-source JuiceFS Community Edition client. There is no CloudFS server: each client runs the JuiceFS rich client, which talks directly to a per-filesystem metadata database (in us-east-1 over TLS, authenticated with a managed meta_token) and to a per-filesystem Cloud Storage bucket (using your Telnyx API key as the S3 access key). The result is a shared, persistent filesystem for fleets of AI agents — create once, mount many, and files, repos, and checkpoints persist across mounts from anywhere.

## Mounting with the JuiceFS Client

CloudFS **pre-formats** the volume during provisioning — the bucket already contains a `juicefs_uuid` object and a fixed volume name. **Do not run `juicefs format` against a `ready` filesystem** (it fails with `cannot update volume name`); go straight to `juicefs mount`. The one exception is a filesystem whose status is `needs_format`.

### Environment

```bash
export TELNYX_API_KEY="KEY..."
export META_URL="postgres://fs_<hex>:cloudfs_tok_...@us-east-1.telnyxcloudfs.com:5432/fs_<hex>?sslmode=require"
export AWS_ACCESS_KEY_ID="$TELNYX_API_KEY"    # S3 access key = your API key
export AWS_SECRET_ACCESS_KEY="placeholder"    # non-empty; SigV4 signature is ignored
```

Telnyx Cloud Storage authenticates on the access key alone and ignores the SigV4 signature, so the secret can be any non-empty string — but it can't be blank, because JuiceFS's AWS SDK rejects empty credentials with `static credentials are empty`. The `meta_url` from a `GET` lacks the token; splice your stored `meta_token` in as the password if needed.

### Mount (FUSE)

Needs a usable `/dev/fuse` (Linux) or [macFUSE](https://macfuse.github.io/) (macOS):

```bash
mkdir -p /mnt/agentfs
juicefs mount --no-usage-report --background --log /tmp/juicefs.log "$META_URL" /mnt/agentfs
df -h /mnt/agentfs   # shows a large logical capacity (~1.0 PB)
```

`--background --log` keeps the mount off your terminal; the filesystem is live at the mountpoint on success. `--no-usage-report` opts out of JuiceFS's [anonymous usage reporting](https://github.com/juicedata/juicefs#usage-tracking).

**Container recipe (portable, no host FUSE):**

```bash
docker run --rm -it --privileged --device /dev/fuse \
  -e TELNYX_API_KEY -e META_URL ubuntu:24.04 bash
# inside:
apt-get update && apt-get install -y curl fuse
curl -sSL https://d.juicefs.com/install | sh -   # JuiceFS CE; verified 1.4.0
export AWS_ACCESS_KEY_ID="$TELNYX_API_KEY"
export AWS_SECRET_ACCESS_KEY="placeholder"
juicefs mount --no-usage-report --background --log /tmp/juicefs.log "$META_URL" /mnt/agentfs
```

On a managed Mac where MDM blocks macFUSE, use the [WebDAV serve path](#serving-without-fuse-webdav) instead.

### Verify and unmount

```bash
mountpoint /mnt/agentfs
echo "hello cloudfs" > /mnt/agentfs/hello.txt && cat /mnt/agentfs/hello.txt
git init -q -C /mnt/agentfs && git -C /mnt/agentfs commit -q -m first   # POSIX + git work
juicefs umount /mnt/agentfs   # local FUSE teardown only; bucket & DB untouched
```

Data written lands as 4 MiB block objects in the filesystem's bucket and persists across unmount/remount — remounting the same `meta_url` brings all files back.

### Formatting a `needs_format` filesystem

For a filesystem whose `status` is `needs_format`, run `juicefs format` once, then mount as normal:

```bash
juicefs format --storage s3 --bucket "<s3_endpoint>/<s3_bucket>" "$META_URL" <s3_bucket>
```

`<s3_endpoint>` and `<s3_bucket>` come from the filesystem detail; the JuiceFS volume name **must** be the `s3_bucket` value (`cloudfs-fs-<hex>`) — any other name is rejected. Keep `AWS_*` exported (format probes the bucket over S3) and leave `--access-key`/`--secret-key` unset so the stored config carries no credentials, matching a factory-formatted filesystem.

## Concurrent Access

CloudFS is **shared** by design: mount the same filesystem on many clients at once — a fleet of agents, a set of containers, several hosts — all reading and writing concurrently. Because the metadata index lives in one consistent store every client reads and writes directly, all mounts converge on the same directory tree.

Every client mounts with the **same** `META_URL` (token included) and the **same** `TELNYX_API_KEY`; there is nothing per-client to set up — a mount holds no server-side state — so you can add or remove clients at any time:

```bash
# on every client — same META_URL + API key, any mountpoint
export AWS_ACCESS_KEY_ID="$TELNYX_API_KEY"
export AWS_SECRET_ACCESS_KEY="placeholder"
juicefs mount --no-usage-report --background --log /tmp/juicefs.log "$META_URL" /mnt/shared
```

Rotate the token safely: already-mounted clients keep working on their existing connection; only **new** mounts (or reconnects) need the new `meta_url`.

CloudFS gives **close-to-open** consistency: when a client writes a file and closes it, other clients see the new contents the next time they open it. Directory operations commit immediately and become visible within about a second (the lifetime of a client's kernel metadata cache). Concurrent writes to **different** files are independent and conflict-free.

Two clients writing the **same** file (or byte range) simultaneously is the one case needing coordination — uncoordinated overlapping writes resolve last-writer-wins. Use file locks: CloudFS supports **BSD locks** (`flock`) and **POSIX record locks** (`fcntl`), and JuiceFS coordinates them **across clients** through the shared metadata — a lock held on one host blocks a conflicting lock on another:

```bash
flock -x /mnt/shared/worklog.lock -c 'echo "$(date -u) A: built module X" >> /mnt/shared/worklog'
flock -x -w 5 /mnt/shared/worklog.lock -c 'echo "$(date -u) B: ran tests" >> /mnt/shared/worklog'   # waits up to 5s
```

A fleet can serialize access to a shared resource (worklog, build output directory, leader-election file) without any external coordinator — if a client can't acquire the lock in time, `flock` exits non-zero and the command doesn't run.

**Caveats:** same-file uncoordinated concurrent writes are last-writer-wins; every metadata operation is a round-trip to us-east-1, so coordination-heavy or many-small-file workloads run faster the closer clients mount to us-east-1; all clients within a filesystem share one credential set — there is no per-client scoping inside a filesystem.

## Filesystem Status & Lifecycle

Each filesystem carries a `status`:

| `status` | Meaning |
|---|---|
| `provisioning` | Create in progress. Create is synchronous (up to a 300s timeout) and normally returns `ready` directly; mostly visible when listing during a create. |
| `ready` | Fully provisioned and mountable. |
| `needs_format` | Bucket and metadata database exist but the volume was never formatted. Mount fails (`database is not formatted, …`); run `juicefs format` once first. |
| `deleting` | Delete in progress. |
| `failed` | Last lifecycle action failed; the detail response carries an `error` string. |
| `deleted` | Returned only by the delete response; terminal and permanent. No soft-delete or trash lifecycle. |

The steady states are `ready`, `needs_format`, and `failed`; `provisioning` and `deleting` are transitional.

## Rotating the Metadata Token

Rotation is a control-plane action that touches **only the token** — the metadata database and the S3 bucket are unchanged, so no data moves and no files are re-encrypted or re-keyed. `POST /v2/storage/cloudfs/{id}/actions/rotate-meta-token` (Idempotency-Key required) issues a new `meta_token` and returns a new token-bearing `meta_url`. The cutover is connection-scoped and safe against a live filesystem:

- The **old token stops authenticating on the next metadata connection** — any *new* `juicefs mount` (or reconnect) must use the new `meta_url`.
- An **already-mounted client is unaffected** on its existing connection; it keeps working until its next reconnect.

Operational rule: rotate, then update wherever the old `meta_url` is stored (secrets, deploy config) before mounts next reconnect.
