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

*Part 1 of 3 — see also: [Part 2](cloudfs-posix-filesystem-on-telnyx-edge-compute--part-2.md), [Part 3](cloudfs-posix-filesystem-on-telnyx-edge-compute--part-3.md)*

CloudFS is a POSIX filesystem you mount on any host or container, backed by Telnyx Cloud Storage and powered by the open-source JuiceFS Community Edition client. There is no CloudFS server: each client runs the JuiceFS rich client, which talks directly to a per-filesystem metadata database (in us-east-1 over TLS, authenticated with a managed meta_token) and to a per-filesystem Cloud Storage bucket (using your Telnyx API key as the S3 access key). The result is a shared, persistent filesystem for fleets of AI agents — create once, mount many, and files, repos, and checkpoints persist across mounts from anywhere.

## Overview

CloudFS is a POSIX filesystem you mount on any host or container. Once mounted it behaves like a local directory — `read`, `write`, `mkdir`, `rename`, `git init` — but every byte is stored durably in Telnyx Cloud Storage, and the same filesystem can be mounted by many clients at once — a fleet of agents reading and writing it concurrently.

You mount it with the open-source [JuiceFS Community Edition](https://github.com/juicedata/juicefs) client (Apache-2.0), which you run yourself — Telnyx does not host or bundle it. JuiceFS has **no server process**: the client does all the filesystem work and talks directly to a metadata database and to object storage, so **no JuiceFS component runs on the Telnyx side**. Telnyx provides and authenticates the two managed backends — the metadata database and object storage — and hands you a ready-to-mount filesystem.

The target use case is a **shared, persistent filesystem for AI agents**: provision one CloudFS, mount it once, and every file, repo, and checkpoint an agent produces is there — and still there on the next mount, from anywhere.

**Do not touch the `cloudfs-fs-*` bucket directly.** A CloudFS filesystem's data lives in a bucket named `cloudfs-fs-<hex>` inside your own Telnyx Cloud Storage account. Its objects are **opaque JuiceFS blocks** (`chunks/…` plus internal bookkeeping), not your files. Deleting, renaming, or editing objects in that bucket out of band **corrupts the filesystem** — a missing block is unrecoverable and there is no repair path. Manage a CloudFS filesystem only through the API and a JuiceFS mount; treat its bucket as internal, hands-off storage.

## How CloudFS Works

A filesystem is, at its base, a metadata index (names → inodes → byte locations) over a pile of data blocks — two kinds of state with very different access patterns: metadata is small, hot, and demands consistency; data is large and wants throughput. Network filesystems that bolt a network onto a single disk-owning server (NFS, AFS) are brittle over the WAN — NFS hangs on partitions and serves stale cached attributes, while AFS's whole-file callback bookkeeping struggles with ephemeral clients.

The fix, proven by Google File System, HDFS, and MooseFS, splits metadata from data onto separate paths — and CloudFS realizes that split with cloud primitives via JuiceFS:

- **Metadata index → transactional database.** Strong consistency for the small, correctness-critical half, with one atomic transaction per change (write-ahead log, commit, replay) — no `fsck` scan. This directly answers NFS's stale-attribute cache and AFS's callback bookkeeping.
- **Data blocks → object storage (Telnyx Cloud Storage).** JuiceFS splits every file into a chunk→slice→block hierarchy and writes 4 MiB blocks under `chunks/…`. Object storage supplies durability and throughput; JuiceFS is [log-structured](https://pages.cs.wisc.edu/~remzi/OSTEP/file-lfs.pdf) — each write becomes a new slice, never an overwrite, and background compaction merges overlapping slices and reclaims garbage.

There is **no CloudFS server in the data path**. JuiceFS is a "rich client" that runs all filesystem logic (directory tree, inode allocation, block splitting, caching) in the mounting process and talks directly to the metadata database and object storage. Telnyx runs and authenticates both backends; CloudFS is the community client plus managed backends and a control-plane API, not a proprietary server tier.

### The Two Lanes

| | Metadata lane | Data lane |
|---|---|---|
| Stores | Directory tree, filenames, inodes, chunk/slice index | File contents, 4 MiB block objects |
| Backend | Per-filesystem metadata database, behind a managed endpoint | Per-filesystem bucket on Telnyx Cloud Storage |
| Endpoint | `us-east-1.telnyxcloudfs.com:5432` (TLS, `sslmode=require`) | `https://<region>.telnyxcloudstorage.com` |
| Location | Always **us-east-1** | The **data region** chosen at create time |
| Credential | `meta_token` (the connection password) | Your `TELNYX_API_KEY` as the S3 access-key |

Metadata is centralized in us-east-1 for every filesystem, no matter which data region you pick. A client mounting from another region pays a network round-trip on every metadata operation, so metadata-heavy work (listing large trees, many small files) is slower the farther you mount from us-east-1. Data throughput is unaffected.

## Credentials

A mounted client holds exactly what it needs and nothing more:

| Credential | Reaches | Where you get it |
|---|---|---|
| `TELNYX_API_KEY` | The data lane (S3 access-key) | You already have it |
| `META_URL` + `meta_token` | The metadata lane | Returned by create and rotate only |

The split means **the client never holds a raw database credential**: it talks to the metadata endpoint with a managed `meta_token` that Telnyx can rotate independently, and your API key only ever reaches object storage. `GET` detail returns `meta_url` **without** the token, and list returns neither — `create` and `rotate` are the only responses that return the `meta_token`. Store the token when you create the filesystem; there is no way to read it back.

## Creating a Filesystem

Create via `POST /v2/storage/cloudfs`. The `Idempotency-Key` header is **required** (omitted → `400`), and so is `region` (`us-central-1`, `us-east-1`, or `us-west-1`; no default):

```bash
curl -X POST https://api.telnyx.com/v2/storage/cloudfs \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"name": "agent-fs", "region": "us-east-1"}'
```

Replaying the same `Idempotency-Key` returns the same filesystem instead of creating a second one. The `201` response returns, among others, `id`, `status`, `meta_url` (token inline), `meta_token`, `s3_endpoint`, `s3_bucket`, and `region`. **This is the only time you see the token** — store it securely and keep `id` for later API calls. The `s3_bucket` (`cloudfs-fs-<hex>`) lives in your Cloud Storage account but holds CloudFS's internal blocks, not your files — never modify it directly.
