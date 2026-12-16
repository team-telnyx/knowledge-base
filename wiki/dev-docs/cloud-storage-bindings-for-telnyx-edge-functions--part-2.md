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

*Part 2 of 2 — see also: [Part 1](cloud-storage-bindings-for-telnyx-edge-functions--part-1.md)*

A Cloud Storage binding gives a Telnyx Edge Function a pre-authenticated handle to one of your existing buckets. Declared in func.toml under [storage.cloudstorage.<name>], the runtime injects the credential so no access key or secret key appears in your code, bundle, or logs. The TypeScript-only handle (CloudStorageBucket from @telnyx/edge-runtime >= 0.5.0) exposes get, put, head, delete, list, and multipart upload methods that operate on the same buckets as the S3-compatible API. This page covers declaring and using a binding end to end, plus the full method and object reference.

## `list(options?)`

Enumerate objects (metadata only — `list` does not return bodies).

```ts
interface CloudStorageListOptions {
  prefix?: string;
  limit?: number;
  cursor?: string;    // from a previous result's `cursor`
  delimiter?: string; // roll up keys sharing a prefix into `delimitedPrefixes`
  include?: Array<"httpMetadata" | "customMetadata">;
}

interface CloudStorageListResult {
  objects: CloudStorageObject[];
  delimitedPrefixes: string[];
  truncated: boolean;
  cursor?: string;           // present when truncated is true
}

let cursor: string | undefined;
do {
  const page = await env.MY_BUCKET.list({ prefix: "uploads/", limit: 100, cursor });
  for (const obj of page.objects) {
    // obj.key, obj.size, obj.etag
  }
  cursor = page.truncated ? page.cursor : undefined;
} while (cursor);
```

By default a `list` entry carries only `key`, `size`, `etag`, and `uploaded`. Pass `include` to also populate `httpMetadata` and/or `customMetadata` on each returned object — a heavier listing, so ask for it only when you need it.

### Hierarchical ("folder") listing

Set `delimiter` to `/` to browse one level of a key hierarchy: keys below the current level collapse into `delimitedPrefixes`, and only keys directly at the level appear in `objects`.

```ts
const page = await env.MY_BUCKET.list({ prefix: "uploads/", delimiter: "/" });
page.delimitedPrefixes;  // e.g. ["uploads/2026/", "uploads/logos/"] — the "subfolders"
page.objects;            // keys that live directly under "uploads/"
```

## Multipart upload

Upload a large object in parts from inside a function — for objects past the Edge Compute request/response size cap, or for parallel/resumable uploads. Available on US, APAC, and CA region buckets. Requires `@telnyx/edge-runtime` **>= 0.5.0**.

```ts
const upload = await env.MY_BUCKET.createMultipartUpload("videos/large.mp4", {
  httpMetadata: { contentType: "video/mp4" },
});

const parts: CloudStorageUploadedPart[] = [];
parts.push(await upload.uploadPart(1, firstChunk));   // every part except the last must be >= 5 MiB
parts.push(await upload.uploadPart(2, lastChunk));

const object = await upload.complete(parts);          // returns the assembled CloudStorageObject
// object.etag is the multipart form "<md5>-<partCount>", e.g. "…8a0-2"

// Resume an upload started elsewhere, then finish it
const resumed = env.MY_BUCKET.resumeMultipartUpload("videos/large.mp4", uploadId);
parts.push(await resumed.uploadPart(3, moreBytes));
await resumed.complete(parts);

// Discard an in-progress upload and its parts
await upload.abort();
```

- **`createMultipartUpload(key, options?)`** — starts the upload and returns a handle. `options` takes the same `httpMetadata` / `customMetadata` / `ssecKey` as `put`.
- **`uploadPart(partNumber, body, options?)`** — uploads one part and returns its `{ partNumber, etag }`. Parts are numbered from 1; every part except the last must be at least 5 MiB.
- **`complete(parts)`** — assembles the object. Parts may be passed in any order — they are sorted by `partNumber`.
- **`abort()`** — discards an in-progress upload and its parts.
- **`resumeMultipartUpload(key, uploadId, options?)`** — rebuilds a handle for an existing `uploadId` (no server round-trip) so you can upload more parts or `complete()`/`abort()` from a later invocation.

## Server-side encryption (SSE-C)

Pass `ssecKey` on `get`, `put`, and multipart calls to encrypt with a customer-provided key. The key is a 256-bit (32-byte) AES key, given as an `ArrayBuffer` or a 64-character hex `string`. Supply the **same key** on read that you used on write; the object exposes `ssecKeyMd5` (hex) so you can identify which key encrypted it. SSE-C applies to US, APAC, and CA region buckets.

```ts
const key = crypto.getRandomValues(new Uint8Array(32)).buffer;

await env.MY_BUCKET.put("secret.bin", bytes, { ssecKey: key });
const obj = await env.MY_BUCKET.get("secret.bin", { ssecKey: key });
// obj?.ssecKeyMd5 identifies the key; reading without the matching key fails
```

## Object types

```ts
interface CloudStorageObject {
  key: string;
  size?: number;
  etag?: string;
  httpEtag?: string;
  uploaded?: Date;
  version?: string;
  httpMetadata?: CloudStorageHTTPMetadata;
  customMetadata?: Record<string, string>;
  ssecKeyMd5?: string;
  range?: CloudStorageRange;
  writeHttpMetadata(headers: Headers): void;
}

interface CloudStorageObjectBody extends CloudStorageObject {
  body: ReadableStream;
  bodyUsed: boolean;
  arrayBuffer(): Promise<ArrayBuffer>;
  text(): Promise<string>;
  json(): Promise<unknown>;
  blob(): Promise<Blob>;
}

interface CloudStorageHTTPMetadata {
  contentType?: string;
  cacheControl?: string;
  contentLanguage?: string;
  contentDisposition?: string;
  contentEncoding?: string;
  cacheExpiry?: Date;
}

interface CloudStorageMultipartUpload {
  key: string;
  uploadId: string;
  uploadPart(partNumber: number, body: CloudStoragePutBody, options?: CloudStoragePutOptions): Promise<CloudStorageUploadedPart>;
  complete(parts: CloudStorageUploadedPart[]): Promise<CloudStorageObject>;
  abort(): Promise<void>;
}

interface CloudStorageUploadedPart {
  partNumber: number;
  etag: string;
}
```

- `head` and each `list` entry populate `size` and `uploaded`; `put`'s result does not.
- The body readers on `CloudStorageObjectBody` consume the stream once — call a single one per `get`, and `bodyUsed` flips to `true` once you do.
- `writeHttpMetadata` copies the stored Content-Type / Cache-Control / … onto a `Headers` object — handy for serving an object straight back out of a function.

```ts
const obj = await env.MY_BUCKET.get("uploads/logo.png");
if (obj && "body" in obj) {
  const headers = new Headers();
  obj.writeHttpMetadata(headers);
  return new Response(obj.body, { headers });
}
```

## Versioning

These advanced features need `@telnyx/edge-runtime` **>= 0.4.0** (except multipart uploads, which need **>= 0.5.0**): ranged and conditional reads, batch delete, hierarchical listing, SSE-C, and the `version` / `writeHttpMetadata` object fields.

## Related

- Edge Function Binding — declare the binding and build a complete function end to end
- Telnyx Edge Compute Bindings — how bindings work across Telnyx API, Secrets, KV, and Cloud Storage
- [S3-compatible API reference](/docs/cloud-storage/api-endpoints) — the same buckets over HTTP
- [S3-compatible quick start](/docs/cloud-storage/quick-start) — create buckets and access them over HTTP
