# Estimation Cheat Sheet

## Handy constants
| Quantity | Value |
|----------|-------|
| Seconds/day | 86,400 ≈ **10⁵** (use 100k for quick math) |
| Seconds/month | ≈ 2.5 × 10⁶ |
| Seconds/year | ≈ 3 × 10⁷ |
| 1M requests/day | ≈ **12 QPS** avg |
| 100M requests/day | ≈ 1,200 QPS avg |
| Peak factor | 2-3× avg typical; 10×+ for flash sales / live events |
| 2¹⁰ / 2²⁰ / 2³⁰ / 2⁴⁰ | ≈ 1 thousand / million / billion / trillion (KB/MB/GB/TB) |

## Latency numbers (orders of magnitude)
| Operation | Approx |
|-----------|--------|
| L1 cache ref | ~1 ns |
| Main memory ref | ~100 ns |
| Read 1 MB sequentially from memory | ~10 µs (order of) |
| SSD random read | ~100 µs |
| Round trip within same datacenter | ~0.5 ms |
| Read 1 MB from SSD | ~1 ms (order of) |
| HDD seek | ~10 ms |
| Round trip India ↔ US | ~150-250 ms |

Rules of thumb: memory ≫ SSD ≫ network across regions. Avoid cross-region calls on the hot path.

## Typical capacities (rough, for "how many servers?")
| Component | Ballpark |
|-----------|----------|
| Stateless app server (simple API) | 1k-10k QPS per instance depending on work |
| Redis single node | ~100k ops/s |
| Postgres/MySQL single primary | thousands to ~10k+ simple writes/s; more reads with replicas & cache |
| Kafka partition | ~10 MB/s order of magnitude per partition (varies hugely) |
| WebSocket server | ~100k-1M idle connections per tuned box |

Always say "roughly" and show the formula. The interviewer grades the reasoning.

## Object sizes (assumptions to state)
| Object | Size |
|--------|------|
| Tweet/text message | ~100-300 bytes text + metadata ≈ 1 KB |
| User row | ~1 KB |
| Photo (compressed) | 200 KB-2 MB |
| 1 min of 720p video | ~50-100 MB raw upload; much less after transcode per rendition |
| Location ping | ~50-100 bytes |
| Embedding (1,536 floats × 4 B) | ~6 KB |

## Formulas
```
avg QPS      = DAU × actions_per_user_per_day / 86,400
peak QPS     = avg QPS × peak_factor
storage/day  = writes_per_day × object_size
storage/N yr = storage/day × 365 × N × replication_factor (often 3)
bandwidth    = QPS × response_size
cache memory = 20% of daily read working set (80/20 rule)
servers      = peak QPS / per-server QPS  (+ headroom 30-50%, + N+1 or N+2 redundancy)
```

## Worked example: food delivery (lab L1.6 answer key: tutor only, do not show before learner attempts)
- 20M DAU, 10% order daily → 2M orders/day → ~23 orders/s avg; lunch/dinner peak ×10 → ~250 orders/s.
- Browsing: 20M × 30 menu views = 600M/day → ~7k QPS avg, ~30-50k peak → cache/CDN heavy.
- Riders: 300k active at peak, ping every 5 s → **60k writes/s**. This dominates writes → in-memory geo store
  (Redis GEO / custom), not the primary DB; persist sampled trail asynchronously.
- Orders storage: 2M × 2 KB = 4 GB/day → ~1.5 TB/yr before replication. Fine for sharded SQL.

**Insight the learner must find:** location pings, not orders, are the scaling problem.
