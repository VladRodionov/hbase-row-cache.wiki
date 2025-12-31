## Why Row-Level Caching Matters for HBase in the Cloud Era

Modern HBase deployments increasingly run on disaggregated storage: HDFS backed by remote disks, or directly on **cloud object stores** such as S3-compatible systems. In these environments, storage latency is remote and variable, and the traditional HBase block cache becomes both essential and expensive.

At the same time, HBase is used more and more as an online serving store—not only for AI/ML, but also for classic operational workloads where predictable latency and infrastructure efficiency are critical.

A **row cache** does not replace the block cache. Instead, it addresses a different and increasingly dominant cost center: **redundant memory usage and repeated read-path work**, especially painful in cloud and object-store-backed systems.

---

## Clarifying the Architecture: Multi-Level Row Cache with Carrot Cache

HBase Row Cache built on [Carrot Cache](https://github.com/carrotdata/carrot-cache) uses a **multi-level caching design**:

- **L1 on-heap cache** implemented via the Java **Caffeine** library
- **L2 mostly off-heap cache** backed by Carrot Cache’s custom memory management
- **L3 (NVMe SSD, optional)**

This design provides:

- Extremely fast access for the hottest rows (L1)
- Large cache capacity without GC pressure (L2/L3)
- Predictable latency under skewed or bursty access patterns

As a good bonus you get the most advanced data compression (`zstd` with dictionary) for free :)

It is important to be precise about semantics:

- Row reconstruction is not completely eliminated (if fetched from L2/L3)
- For some access patterns, lightweight reconstruction or projection is unavoidable
- The key benefit is that **expensive and repetitive work is amortized**, not repeated from scratch

On row-cache hits, the system avoids:
- Remote block reads from object storage
- Repeated decompression of HFile blocks
- Re-decoding and merging of unchanged cell data

---

## Disaggregated Storage Changes the Economics of Caching

In HDFS-on-remote-disk and object-store-backed HBase:

- Block reads are remote
- Cache misses are far more expensive
- Large block caches are required just to stay competitive

### The Hidden Cost of Block Cache in the Cloud

Block cache optimizes **I/O locality**, not **semantic locality**.

Key inefficiencies:
- Blocks contain data for many rows that may never be accessed
- Hot rows often span multiple blocks
- A single hot row may pin several blocks in memory
- Significant cache memory is consumed by unused data

In object-store-backed systems, this leads to:

- Over-provisioned RegionServer memory
- Lower effective cache hit ratio per GB
- Higher infrastructure cost

---

## Why Row Cache Is More Memory-Efficient Than Block Cache

A row cache stores **exactly what applications request**—no more, no less.

| Aspect | Block Cache | Row Cache |
|------|------------|-----------|
| Cached unit | HFile blocks | Fully or partially materialized rows |
| Unused data cached | High | Minimal |
| Memory efficiency for hot keys | Low | High |
| Remote I/O avoided | Partial | Complete (on hit) |
| CPU savings | Limited | Significant |

For `Get`-dominated workloads, row cache delivers **higher effective hit rates per GB of memory** than block cache alone—especially critical when memory is expensive and storage is remote.

---

## AI and ML Workloads Where Row Cache usage may be advantageous 

### 1) ML Feature Stores (Online Inference)

**Pattern:** High-QPS point lookups on entity keys with strong temporal locality.

**Row cache advantage:**
- One cached row replaces multiple cached blocks
- L1 on-heap cache handles ultra-hot entities
- L2 off-heap cache supports large working sets efficiently

---

### 2) Retrieval-Augmented Generation (RAG) Metadata

**Pattern:** Repeated reads of document metadata, ACLs, routing state.

**Row cache advantage:**
- Near-perfect memory utilization
- Stable P99 latency during traffic bursts

---

### 3) Embedding and Entity State Lookups

**Pattern:** Hot entity keys reused across inference requests.

**Row cache advantage:**
- Avoids redundant block residency
- Reduces CPU spent on decoding the same cells

---

### 4) Streaming + ML Feature Enrichment

**Pattern:** Streaming jobs repeatedly enrich events with entity features.

**Row cache advantage:**
- Higher effective hit ratio per GB
- Lower remote read amplification

---

### 5) Online Learning, Experimentation, and Personalization

**Pattern:** Hot cohort and configuration state.

**Row cache advantage:**
- Minimal memory footprint per row
- Predictable latency under skew

---

### 6) LLM Safety, Policy, and Routing Lookups

**Pattern:** Synchronous policy checks in the request path.

**Row cache advantage:**
- Low-latency access with minimal memory overhead

---

## Additional Non-AI Workloads That Benefit Strongly

### 7) User Profiles, Accounts, and Session State

**Pattern:** Read-heavy, low write frequency, high locality.

**Row cache advantage:**
- Excellent fit for L1/L2 caching
- Reduced RegionServer CPU load

---

### 8) Configuration, Metadata, and Control-Plane Tables

**Examples:**
- Service configuration
- Routing tables
- Feature flags

**Row cache advantage:**
- Extremely high hit rates
- Small memory footprint with outsized performance impact

---

### 9) Secondary Index and Lookup Tables

**Pattern:** Small rows used to resolve primary data access.

**Row cache advantage:**
- Avoids caching large numbers of irrelevant blocks
- Improves end-to-end query latency

---

### 10) OLTP-Style Workloads on HBase

**Examples:**
- Order state
- Inventory metadata
- Transaction lookups

**Row cache advantage:**
- Lower latency and better tail behavior than block cache alone

---

### 11) Hot-Spot and Skewed Access Patterns

**Pattern:** A small subset of keys dominates traffic.

**Row cache advantage:**
- Absorbs skew efficiently
- Prevents block-cache thrashing

---

### 12) Wide Rows and Multi-Family Schemas

**Pattern:** Entity-centric schemas with many columns.

**Row cache advantage:**
- Amortizes expensive row assembly
- Reduces CPU and memory churn

---

## Row Cache + Block Cache: Complementary, Not Competing

In disaggregated storage systems Block cache remains mandatory to mitigate remote I/O but Row cache dramatically reduces how much block cache is actually required.

The combination yields:
- Smaller block caches
- Higher effective memory utilization
- More predictable performance

From a platform perspective, row-level caching enables:

- Higher RegionServer efficiency on cloud storage
- Lower memory footprint per workload
- Better handling of skewed access patterns
- Reduced infrastructure cost

As Bigtable’s evolution suggests, the industry trend is clear:

> In disaggregated storage systems, **memory efficiency—not raw cache size—defines performance**.

Row-level caching is a direct response to this reality.

---

## Summary

For read-heavy workloads on object-store-backed HBase—AI-driven or otherwise—row-level caching with a multi-level (on-heap + off-heap + NVMe) design delivers higher effective cache hit rates per GB of memory than block caching alone, reducing remote I/O, CPU overhead, and infrastructure cost while preserving predictable latency.

