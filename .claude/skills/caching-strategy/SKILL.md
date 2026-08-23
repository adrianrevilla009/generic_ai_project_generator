---
description: Redis caching conventions for {{PRODUCT_NAME}} — cache-aside pattern, key namespacing, TTLs, and event-driven invalidation. Use whenever adding a cache to any read path.
---

# Caching Strategy — {{PRODUCT_NAME}} Conventions

Full rationale in CLAUDE.md section 2.7.

## Pattern
Cache-aside by default: on read, check Redis first; on a miss, read from the
source of truth, populate the cache, then return. Write-through (updating the
cache synchronously on write) is reserved for cases where any staleness is
unacceptable — document that choice explicitly where used.

## Key Namespacing
`{service}:{entity}:{identifier}[:{sub-resource}]`, e.g.:
- `logging:daily-summary:{user_id}:{date}`
- `catalog:item:{item_id}`
- `computed:current-target:{user_id}`

## TTLs (defaults — override per key namespace with justification)
| Namespace                          | TTL        | Rationale                                  |
|--------------------------------------|------------|-----------------------------------------------|
| `logging:daily-summary:*`            | 5 minutes  | Frequently updated intra-day, short staleness ok |
| `catalog:item:*`                | 24 hours   | Reference data changes infrequently             |
| `computed:current-target:*`         | 1 hour     | Changes only on profile/goal updates            |
| `catalog:search-results:*`           | 15 minutes | Balance freshness vs. scrape load               |

## Event-Driven Invalidation
Prefer invalidating a cache key in response to the domain event that makes it
stale, rather than relying solely on TTL expiry:
- `{{EntityAction}}` -> invalidate `core:daily-summary:{user_id}:{date}`.
- `{{ReferenceItemUpdated}}` -> invalidate `catalog:item:{item_id}`.
- `{{ComputedTargetUpdated}}` -> invalidate `computed:current-target:{user_id}`.

TTL remains as a safety net in case an invalidation is ever missed, but should
not be the primary invalidation mechanism for data with a clear triggering
event.

## Rules
- Never cache personal data with a TTL longer than necessary for its use case;
  cached data is still subject to the deletion requirements in
  `docs/security-and-compliance.md` — a user data deletion request must also
  purge relevant cache entries, not just the source-of-truth database.
- Never use the cache as the source of truth for anything — it must always be
  safe to flush the entire cache and rebuild it from source without data loss.

## Testing Requirements
- Unit/integration tests cover: cache hit path, cache miss path (falls
  through to source and populates cache), and invalidation on the relevant
  domain event.
