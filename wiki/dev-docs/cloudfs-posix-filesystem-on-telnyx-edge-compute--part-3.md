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

*Part 3 of 3 — see also: [Part 1](cloudfs-posix-filesystem-on-telnyx-edge-compute--part-1.md), [Part 2](cloudfs-posix-filesystem-on-telnyx-edge-compute--part-2.md)*

CloudFS is a POSIX filesystem you mount on any host or container, backed by Telnyx Cloud Storage and powered by the open-source JuiceFS Community Edition client. There is no CloudFS server: each client runs the JuiceFS rich client, which talks directly to a per-filesystem metadata database (in us-east-1 over TLS, authenticated with a managed meta_token) and to a per-filesystem Cloud Storage bucket (using your Telnyx API key as the S3 access key). The result is a shared, persistent filesystem for fleets of AI agents — create once, mount many, and files, repos, and checkpoints persist across mounts from anywhere.

## Serving Without FUSE (WebDAV)

A WebDAV-served filesystem is **not** full POSIX. Good for reading/writing files, `ls`/`cd`/`cp`/`mv`/`mkdir`, browsing in Finder, and apps that speak WebDAV. **No good for** `git init` (fails writing `.git/config`), executing binaries in place (`noexec`), or coordinating writers with file locks (`flock` is local-only). For those, use a [FUSE mount](#mounting-with-the-juicefs-client).

Not every host has FUSE — a managed Mac whose MDM blocks macFUSE, a container you can't run `--device /dev/fuse`, or a host where you aren't root. The JuiceFS client can **serve** instead: `juicefs webdav` is a user-space process on a TCP port holding the same two backend connections, exposing the filesystem over HTTP — no kernel support needed. It coexists with every other client of the filesystem with the same close-to-open consistency.

```bash
juicefs webdav --no-usage-report --background --log /tmp/juicefs-webdav.log "$META_URL" 127.0.0.1:9007
echo "hello over webdav" | curl -s -T - http://127.0.0.1:9007/hello.txt   # -> Created
curl -s http://127.0.0.1:9007/hello.txt                                   # -> hello over webdav
```

By default the endpoint is **unauthenticated**, so bind to `127.0.0.1` unless you need more. To serve beyond localhost, set `WEBDAV_USER`/`WEBDAV_PASSWORD` (server returns `401` otherwise); since Basic auth over plain `http://` exposes the password and files on the wire, pair it with TLS (`--cert-file`/`--key-file`) or keep the port reachable only over a private network or SSH tunnel. Under a supervisor (systemd, container entrypoint), drop `--background` and run in the foreground so the supervisor owns restarts.

**Mount the endpoint in Finder (macOS)** — macOS ships its own WebDAV client (what **Go → Connect to Server** uses), so an MDM policy blocking third-party system extensions doesn't apply:

```bash
mkdir -p ~/CloudFS
mount_webdav -v CloudFS http://127.0.0.1:9007/ ~/CloudFS   # Finder equivalent: Cmd+K → http://127.0.0.1:9007
```

If Finder prompts for credentials against an anonymous server, connect as **Registered User** with any username and an empty password — the **Guest** option is rejected. Unmount with `umount ~/CloudFS`. Contents appear owned by your local user with `-rwx------` modes; the volume mounts `nodev,noexec,nosuid` (read/write binaries but can't execute them — copy out first), and listings lag a few seconds.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `static credentials are empty` at mount | `AWS_SECRET_ACCESS_KEY` is empty | Set it to any non-empty placeholder — the signature is ignored, but the value can't be blank |
| Mount succeeds, writes hang ~5 min then fail (`flush … timeout`, `PutObject … exceeded maximum number of attempts`), leaving 0-byte files | `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` missing or misnamed | Export both, exact names, in the mount process's environment and remount |
| `database is not formatted` at mount | Filesystem `status` is `needs_format` | Run `juicefs format` once, then mount |
| `cannot update volume name` | Ran `juicefs format` against a `ready` filesystem | Don't — use `mount`; format is only for `needs_format` |
| `The service is not ready in 10 seconds` (WebDAV) | Launcher waits only 10s; a slow first metadata connection can exceed that | Check the port (`nc -z 127.0.0.1 9007`) before assuming failure, or run in the foreground |
| `open log file …: no such file or directory` (WebDAV) | `--log` directory or `~/.juicefs` doesn't exist | `mkdir -p` the log directory first |
| Every WebDAV request returns `401` | Server started with `WEBDAV_USER`/`WEBDAV_PASSWORD` set | Send Basic credentials (`curl -u`, or Finder username/password prompt) |

## Further Reading

- [JuiceFS](https://github.com/juicedata/juicefs) — the open-source filesystem CloudFS is built on: [architecture](https://juicefs.com/docs/community/architecture) and [how JuiceFS stores files](https://juicefs.com/docs/community/architecture#how-juicefs-store-files).
- [*Operating Systems: Three Easy Pieces*](https://pages.cs.wisc.edu/~remzi/OSTEP/) — the foundations CloudFS reuses: [Files and Directories](https://pages.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf), [File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf), [Log-structured File Systems](https://pages.cs.wisc.edu/~remzi/OSTEP/file-lfs.pdf), and [Crash Consistency: FSCK and Journaling](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf).
- [Cloud Storage authentication](/docs/cloud-storage/authentication) — how the API key is used as the S3 access key, and why the secret is ignored.
- [Telnyx Cloud Storage overview](/docs/cloud-storage/overview) — the S3-compatible storage CloudFS is backed by.
