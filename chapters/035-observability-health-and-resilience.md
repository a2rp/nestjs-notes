# Chapter 035: Observability, Health Checks, and Resilience

## Observe the service

Observability helps explain system behavior from its outputs. The common signals are logs (discrete events), metrics (aggregated numeric measurements), and traces (the path of a request across components). Add useful context such as request ID, route template, status code, and duration. Avoid high-cardinality metric labels such as raw user IDs or full URLs; they can create expensive metric series.

Nest can integrate with OpenTelemetry and other instrumentation libraries. Instrument the HTTP server, database, queue, and outbound calls consistently. Keep credentials and sensitive request bodies out of traces.

## Health endpoints

A health endpoint is useful to an orchestrator or load balancer. Separate liveness from readiness:

- **Liveness:** process is alive and not irrecoverably stuck.
- **Readiness:** instance has initialized and can accept the traffic it is responsible for.

Nest's Terminus package offers health indicators and checks. Configure checks for dependencies that are necessary to serve traffic, with strict timeouts. A deep check on every liveness probe can amplify a dependency outage into a restart storm.

## Resilience patterns

Use timeouts for every network boundary. Retry only transient errors, with a maximum attempt count and jittered backoff. Use circuit breakers or load shedding when a dependency is persistently failing. Bound queue length and request body sizes. Return a useful degraded response only when the product supports it; do not silently return misleading stale data.

```ts
// Conceptual timeout at an outbound boundary
const response = await fetch(url, { signal: AbortSignal.timeout(3000) });
```

Check Node.js version support and library behavior before using a specific API. A timeout on the caller does not always cancel work in a downstream system, so use idempotency and cancellation support where available.

## Service level thinking

Define what matters to users: availability, latency, and correctness. Monitor request rate, error rate, and latency percentiles. Alert on actionable symptoms rather than every transient error. Include a correlation ID in error reports so responders can find protected logs and traces.

## Exercises and answers

1. **Why avoid user ID as a metric label?** Answer: It creates a potentially unbounded number of time series and may expose personal data.
2. **Should readiness fail if an optional analytics provider is down?** Answer: Usually no; readiness should reflect whether the service can perform its core responsibility.
3. **Why use jitter in retries?** Answer: It spreads retry attempts over time so many clients do not hit a recovering service simultaneously.

## Challenge

Plan monitoring for an API that creates tasks and sends notifications asynchronously.

### Example solution

Measure HTTP request rate, error rate, and latency by route template; queue depth and oldest-job age; worker success/failure counts; database connection and latency; and notification provider failures. Create readiness checks for database connectivity and app initialization, while keeping optional notification-provider health from marking the whole API unready. Use traces with a request/job correlation ID and omit message contents and credentials.

## Key takeaways

- Logs, metrics, and traces answer different operational questions.
- Liveness and readiness have different purposes.
- Timeouts, bounded retries, and load shedding prevent failures from spreading.

## Further reading

- [NestJS Terminus health checks](https://docs.nestjs.com/recipes/terminus)
- [NestJS OpenTelemetry](https://docs.nestjs.com/recipes/opentelemetry)
