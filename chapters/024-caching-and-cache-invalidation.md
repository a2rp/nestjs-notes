# Chapter 024: Caching and Cache Invalidation

## What you will learn

Use Nest caching for suitable read paths and understand expiration, invalidation, and sensitive-data risks.

## 1. Why cache?

A cache stores a result temporarily so repeated reads can avoid expensive work. Caching may lower latency and database load, but adds another copy of data that can become stale. First measure the endpoint and choose a clear freshness requirement.

## 2. Configure a cache

Nest provides cache-manager integration through `@nestjs/cache-manager`. Configure a cache module with a bounded TTL appropriate to the installed package version. A local in-memory cache is per process; multiple app instances do not automatically share it. A remote store may be needed for distributed deployments.

A controller can use `CacheInterceptor` for appropriate GET routes, or a provider can explicitly read/write cache entries. Avoid caching personalized responses globally unless the cache key includes the user/tenant and authorization boundaries are safe.

## 3. Cache keys and expiration

Keys should include the parameters that affect the result, such as resource ID, locale, or filter. Set TTLs deliberately. Never use raw untrusted values to create unbounded keys without validation.

## 4. Invalidation strategies

Common strategies include short TTLs, deleting affected keys after a successful update, or versioned keys. Cache invalidation is a design problem: if one record appears in many list caches, deleting all related keys may be difficult. Start with short TTLs or targeted caching before complex invalidation.

## 5. Cache is not the source of truth

Design behavior for cache misses and cache outages. Do not store secrets in a shared cache without appropriate access controls and expiration. A cache outage should not expose data across tenants.

## Exercises

1. What is the main cost of caching?
2. Why is a process-local cache not shared across multiple server instances?
3. What must a personalized cache key consider?

### Answers

1. Cached data can become stale and needs invalidation/consistency handling.
2. Each process has its own memory.
3. User or tenant identity and all inputs that change the response.

## Challenge: cache a public book detail

Plan a cache key and TTL for `GET /books/:id`. On an edit, describe how to prevent stale detail data from persisting too long.

### Solution

Use a key like `book:<id>` after validating the ID, with a short documented TTL. After a successful update, delete that key, or accept the bounded stale window. For distributed instances, use a shared store and ensure invalidation reaches all instances.

## Key takeaways

- Cache only after measuring and defining freshness expectations.
- Design keys, TTLs, and invalidation explicitly.
- Keep user/tenant boundaries safe and tolerate cache misses.

## Further reading

- [NestJS Caching](https://docs.nestjs.com/techniques/caching)
