---
title: Cloud Storage Bindings for Telnyx Edge Functions
summary: A Cloud Storage binding gives a Telnyx Edge Function a pre-authenticated
  handle to one of your existing buckets. Declared in func.toml under [storage.cloudstorage.<name>],
  the runtime injects the credential so no access key or secret key appears in your
  code, bundle, or logs. The TypeScript-only handle (CloudStorageBucket from @telnyx/edge-runtime
  >= 0.5.0) exposes get, put, head, delete, list, and multipart upload methods that
  operate on the same buckets as the S3-compatible API. This page covers declaring
  and using a binding end to end, plus the full method and object reference.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/bindings
- url: https://developers.telnyx.com/docs/cloud-storage/bindings/reference
updated_at: 2026-12-15T16:40:12Z
---

# Cloud Storage Bindings for Telnyx Edge Functions

*Part 1 of 2 — see also: [Part 2](cloud-storage-bindings-for-telnyx-edge-functions--part-2.md)*

A Cloud Storage binding gives a Telnyx Edge Function a pre-authenticated handle to one of your existing buckets. Declared in func.toml under [storage.cloudstorage.<name>], the runtime injects the credential so no access key or secret key appears in your code, bundle, or logs. The TypeScript-only handle (CloudStorageBucket from @telnyx/edge-runtime >= 0.5.0) exposes get, put, head, delete, list, and multipart upload methods that operate on the same buckets as the S3-compatible API. This page covers declaring and using a binding end to end, plus the full method and object reference.

## Declaring a Cloud Storage binding

A Cloud Storage binding is a pre-authenticated handle to an **existing** bucket, surfaced as `env.<BINDING>` inside a Telnyx Edge Function. Declare it with a `[storage.cloudstorage.<name>]` block in `func.toml` — the block key you choose becomes the property on `env`. The runtime injects the credential, so your code holds no access key or secret key.

```toml
[storage.cloudstorage.ASSETS]
bucket_name = "my-assets"
region      = "us-east-1"
```

This example binding is reached as `env.ASSETS`. Add more `[storage.cloudstorage.<name>]` blocks to bind additional buckets, each becoming `env.<name>`.

- Bindings are **TypeScript-only**; the typed `env` handle (`CloudStorageBucket`) comes from `@telnyx/edge-runtime` (**>= 0.5.0**).
- The bucket must already exist — create it first via the [Mission Control portal](https://portal.telnyx.com/#/storage/buckets), the [AWS CLI, or an S3 SDK](/docs/cloud-storage/quick-start).
- Region options: `us-central-1`, `us-east-1`, `us-west-1`, `eu-central-1`, `ap-southeast-1`, `ca-central-1`.

```bash
telnyx-edge new-func --language ts --name file-api
cd file-api
```

Install dependencies and generate the typed `env`:

```bash
npm install
telnyx-edge types   # writes telnyx-env.d.ts typing env.ASSETS as CloudStorageBucket
```

## Using the binding

Every bucket operation flows through `env.<BINDING>` — `get`, `put`, `head`, `delete`, `list`, and multipart uploads. No credentials appear in code.

```ts
import { env } from "@telnyx/edge-runtime";
const bucket = env.ASSETS;

await bucket.put("notes/today.txt", "hello world", {
  httpMetadata: { contentType: "text/plain", cacheControl: "max-age=3600" },
  customMetadata: { uploadedby: "alice" },
});

const obj = await bucket.get("notes/today.txt");
if (obj === null) {
  // not found
} else {
  const bytes = await obj.arrayBuffer();
}

await bucket.delete("notes/today.txt");        // idempotent — resolves normally for missing keys
await bucket.delete(["a.png", "b.png"]);        // batch — up to 1000 keys per call
```

A complete file API example (`PUT`/`GET`/`DELETE` by key, plus list by prefix) is in the [guide](/docs/cloud-storage/bindings).

### Key behaviors

- **Missing keys read as `null`** — `get` and `head` resolve to `null` for a nonexistent key, not an error.
- **Failed conditional reads return a body-less object** — when an `onlyIf` precondition isn't met, `get` resolves to a plain `CloudStorageObject` (metadata only, no `body` and no readers) so you can reuse your cached copy. Check for a `body` before reading it.
- **`delete` is idempotent** — deleting a missing key (single or batch) succeeds and resolves to `void`.
- **`put` returns partial metadata** — the resolved object carries `key`, `etag`, `httpEtag`, `version`, and any metadata you set, but **not** `size` or `uploaded`. Use `head` to read those after a write.
- **Custom metadata keys are lower-cased on read** — `x-amz-meta-*` header names are stored lower-cased, so `customMetadata` keys come back lower-cased (`uploadedBy` → `uploadedby`).
- **SSE-C applies to US, APAC, and CA region buckets** — `ssecKey` is honored for buckets in `ap-southeast-1`, `ca-central-1`, and US/APAC regions. See Configuring the S3-compatible API for region details.

## `get(key, options?)`

Read an object and its body. Returns `null` if the key does not exist. A successful read returns a `CloudStorageObjectBody` — a `CloudStorageObject` plus the `body` stream and one-shot readers (`arrayBuffer()`, `text()`, `json()`, `blob()`).

```ts
type CloudStorageGetOptions = CloudStorageOnlyIf & {
  range?: CloudStorageRange;
  ssecKey?: ArrayBuffer | string;
};

interface CloudStorageRange {
  offset?: number;   // start byte
  length?: number;   // number of bytes from offset
  suffix?: number;   // final N bytes (mutually exclusive with offset/length)
}

const head = await env.MY_BUCKET.get("videos/clip.mp4", { range: { offset: 0, length: 1024 } });
const tail = await env.MY_BUCKET.get("videos/clip.mp4", { range: { suffix: 512 } });
```

### Conditional reads

Pass `onlyIf` to read only when a precondition holds — cache revalidation and "only fetch if changed." A `CloudStorageConditional` maps to `If-Match` / `If-None-Match` / `If-Unmodified-Since` / `If-Modified-Since`; you can also pass a `Headers` object directly.

```ts
interface CloudStorageConditional {
  etagMatches?: string;        // If-Match
  etagDoesNotMatch?: string;   // If-None-Match
  uploadedBefore?: Date;       // If-Unmodified-Since
  uploadedAfter?: Date;        // If-Modified-Since
}

interface CloudStorageOnlyIf {
  onlyIf?: CloudStorageConditional | Headers;
}

const obj = await env.MY_BUCKET.get("data.json", { onlyIf: { etagDoesNotMatch: cachedEtag } });
if (obj !== null && !("body" in obj)) {
  // precondition failed → not modified; keep using the cached copy
}
```

Conditional **writes** are not supported — `onlyIf` applies to `get`/`head` only.

## `put(key, body, options?)`

Write an object. Resolves to a `CloudStorageObject` describing the write.

```ts
type CloudStoragePutBody = ReadableStream | ArrayBuffer | ArrayBufferView | Blob | string;

interface CloudStoragePutOptions {
  httpMetadata?: CloudStorageHTTPMetadata;
  customMetadata?: Record<string, string>;
  ssecKey?: ArrayBuffer | string;
}

await env.MY_BUCKET.put("uploads/logo.png", bytes, {
  httpMetadata: { contentType: "image/png", cacheControl: "max-age=3600" },
  customMetadata: { uploadedby: "alice" },
});

// Strings, ArrayBuffers, typed arrays, Blobs, and streams all work
await env.MY_BUCKET.put("notes/today.txt", "hello world");
```

The resolved object carries `key`, `etag` (unquoted MD5 for a single-part write), `httpEtag` (the quoted, header-ready form), `version` (when bucket versioning is enabled), and the metadata you set. `size` and `uploaded` are **not** populated on the `put` result — read them back with `head` if you need them.

## `head(key, options?)`

Read an object's metadata without its body. Returns `null` if the key does not exist. Accepts the same `onlyIf` preconditions as `get`.

```ts
const meta = await env.MY_BUCKET.head("uploads/logo.png");
// meta?.size, meta?.uploaded (Date), meta?.version, meta?.httpMetadata, meta?.customMetadata
```

Unlike `put`, `head` returns the full `CloudStorageObject` including `size` and `uploaded`.

## `delete(key | keys)`

Remove one object, or many in a single call. Idempotent — deleting a missing key resolves normally. Passing an array maps to a single S3 batch delete; more than 1000 keys splits into 1000-key batches automatically.

```ts
await env.MY_BUCKET.delete("uploads/logo.png");
await env.MY_BUCKET.delete(["uploads/a.png", "uploads/b.png", "uploads/c.png"]);
```
