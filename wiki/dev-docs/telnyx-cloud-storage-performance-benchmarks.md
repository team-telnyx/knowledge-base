---
title: Telnyx Cloud Storage Performance Benchmarks
summary: Performance benchmark results for Telnyx Cloud Storage, summarizing aggregate
  PutObject and GetObject throughput achieved using s3-benchmark against regional
  endpoints. Results, environment details, and benchmark methodology are documented
  for reference.
sources:
- url: https://developers.telnyx.com/docs/cloud-storage/performance-benchmarks
updated_at: 2026-12-15T16:40:22Z
---

# Telnyx Cloud Storage Performance Benchmarks

Performance benchmark results for Telnyx Cloud Storage, summarizing aggregate PutObject and GetObject throughput achieved using s3-benchmark against regional endpoints. Results, environment details, and benchmark methodology are documented for reference.

## Storage Benchmark Summary

Benchmark tests produced the following aggregate throughput results:

- PutObject Aggregate: 2.029 GiB/s
- GetObject Aggregate: 2.714 GiB/s

## Disclaimers

The following disclaimers apply to the reported results:

- The configuration used was not exhaustively tuned for maximum throughput.
- Results are indicative and specific to the testbed hardware and arrangement.
- Test clients were not subject to the limits described in prior sections.
- Results will be updated as new sites are launched.

## Benchmark Environment

### Client Hardware

Eight bare metal machines located off-network with 100 Gbps uplinks to the public internet served as clients:

- Type 1 (4 nodes): 64 vCPUs, 2 TiB memory, 4 x 6.4TiB NVMe storage, 100 Gbps network
- Type 2 (4 nodes): 32 vCPUs, 2 TiB memory, 1 x 960GiB NVMe storage, 100 Gbps network

No special OS-level optimizations were applied on the clients.

### Benchmark Software

Testing utilized the open-source s3-benchmark tool available at [https://github.com/wasabi-tech/s3-benchmark](https://github.com/wasabi-tech/s3-benchmark).

### Client Setup

Each client bare metal instance read and wrote to its own individual bucket.

### Results

![Put Object Aggregate Throughput](/assets/images/storage-PutObjectThroughput.png "Put Throughput")

![Get Object Aggregate Throughput](/assets/images/storage-GetObjectThroughput.png "Get Throughput")

For exhaustive details, refer to the source document: [Telnyx Cloud Storage Performance Benchmarks](https://developers.telnyx.com/docs/cloud-storage/performance-benchmarks).
