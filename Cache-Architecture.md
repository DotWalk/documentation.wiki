## Storage

The cache interfaces with the `GlideCacheManager` API for physical storage. Cache storage is allocated per cache per node, however, the contents of the cache storage may be different on each node, as cache loading is often a function of access patterns. Cache storage size management and synchronization across the cluster are facilitated by the invalidation strategies described later in this documentation. 

## Invalidation

There are several invalidation strategies implemented by this Cache: 
* Size Invalidation
* Timed Invalidation
* Table-write Invalidation
* Cluster Invalidation

Some of these invalidation strategies are configurable via API options.

### Size Invalidation

Every cache is stored in a LRU, with a maximum entry count. Maximum entry count is static, and set to 100.

Purpose: size management

Invalidation Events:
* On put; the least recently used entry is marked stale if the entry count of the cache would exceed the maximum
* Scheduled pruning; every 5 minutes a scheduled worker thread will prune every cache of stale entries

### Timed Invalidation

Every cache entry is stored with a timestamp that is later referenced to determine if the entry should be marked as stale. Expiration time is static, and is set to 5 minutes.

Purpose: sanity, size management

Invalidation Events:
* On get; if the requested entry has expired, it will be marked stale
* Scheduled pruning; every 5 minutes a scheduled worker thread will prune every cache of stale entries

### Table-write Invalidation (Optional)

Every cache can be invalidated when a table (or multiple) changes. This is configurable through the cache builder APIs. When the table is subject to a write operation, the entire dependent cache is invalidated.

Purpose: sanity

Invalidation Events:
* Scheduled pruning; every 1 minute a scheduled worker thread will prune stale caches invalidated by a table write operation

### Cluster Invalidation

In order to synchronize cache storage across the cluster, cache invalidation events are propagated to the cluster. Cluster invalidation is an implementation detail more than an API, and therefore invalidation events are propagated implicitly.

Purpose: sanity

Invalidation Events:
* On remove; when an entry is removed from a cache, that removal event is propagated to the cluster so each node can invalidate their corresponding entry
* On invalidate; when a cache is invalidated, that invalidation is propagated to the cluster as well