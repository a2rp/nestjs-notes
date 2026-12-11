# Chapter 036: Performance and Production Deployment

## Measure before optimizing

Performance work begins with a repeatable measurement. Record baseline latency, throughput, and resource use under representative load. Profile before changing code; optimizing an unimportant function can add complexity without helping users. Check database query plans, indexes, N+1 access patterns, payload sizes, and external service latency.

## Application practices

- Use pagination for potentially large collections.
- Select only necessary database columns and use indexes that match real filters.
- Avoid blocking the Node.js event loop with expensive synchronous CPU work. Move heavy jobs to a worker or separate service.
- Cache only when the invalidation and staleness rules are clear.
- Set bounds and timeouts on requests, queues, and outbound calls.

Measure memory and event-loop delay as well as average response time. Percentiles such as p95 and p99 show slow experiences hidden by an average.

## Production configuration

Build a reproducible artifact, pin supported runtime and dependency versions, and inject secrets through a secret manager or deployment configuration. Validate configuration at startup. Run as a non-root user where possible, use HTTPS at the edge, and expose only needed ports. Keep development tooling and debug endpoints out of production.

For containers, use a small maintained base image, install only production dependencies, run health checks, and handle termination signals. Do not bake `.env` credentials into image layers. A multi-stage build keeps compiler and test tooling out of the runtime image.

## Deploy safely

Use migrations with a rollback plan, backups, and compatibility-aware schema changes. A common sequence is expand, deploy code that supports old and new shape, backfill, then contract in a later release. For risky changes, use a canary or gradual rollout and monitor error and latency signals. A database migration may not be safely reversible after new writes occur; test restoration and forward-fix plans.

## Example environment check

```ts
const port = Number(process.env.PORT ?? 3000);
if (!Number.isInteger(port) || port < 1 || port > 65535) {
  throw new Error('PORT must be a valid TCP port');
}
```

Use a schema-based configuration validator in a real application and fail fast with a clear, non-secret error. Never print the full environment to logs.

## Exercises and answers

1. **p95 latency rises but average stays flat. What might that mean?** Answer: A smaller fraction of requests became much slower; investigate tail latency and specific routes/dependencies.
2. **Why use expand-and-contract migrations?** Answer: Old and new application versions can coexist during a rolling deploy without requiring an unsafe all-at-once schema switch.
3. **What is a container health check for?** Answer: It lets orchestration observe process/application health, but readiness and liveness behavior should still be designed deliberately.

## Challenge

Prepare a rolling deploy for adding a required `timezone` field to user profiles.

### Example solution

First add a nullable column and deploy code that reads nullable values and writes the new field. Backfill existing rows with an explicit product-approved default. Verify coverage, then deploy code that requires and writes a value. Add a database constraint in a later migration after all writers are upgraded. Back up data and define monitoring and forward recovery before release.

## Key takeaways

- Measure representative workloads and focus on bottlenecks.
- Treat configuration, secrets, migrations, and shutdown as production concerns.
- Design deployments for mixed versions and recovery.

## Further reading

- [NestJS deployment](https://docs.nestjs.com/deployment)
- [NestJS performance techniques](https://docs.nestjs.com/techniques/performance)
