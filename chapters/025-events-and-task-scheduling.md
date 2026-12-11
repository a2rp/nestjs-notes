# Chapter 025: Events and Task Scheduling

## What you will learn

Publish in-process events for decoupled work and schedule recurring tasks without blocking request handlers.

## 1. In-process events

An event lets one part of the app announce something that happened, such as `order.created`, while another provider responds. Nest's event-emitter integration can help separate concerns.

```ts
this.eventEmitter.emit('book.created', { bookId: book.id });
```

A listener can react:

```ts
@OnEvent('book.created')
handleBookCreated(event: { bookId: string }) {
  this.logger.log(`Book created: ${event.bookId}`);
}
```

An in-process event is not automatically durable. If the application stops before a listener finishes, the event may be lost. Use a persistent queue or outbox pattern for critical work.

## 2. Scheduled jobs

Nest's schedule integration provides cron/interval/timeout decorators. Use schedules for periodic cleanup, summaries, or polling tasks. Keep jobs idempotent, bounded, and observable so reruns do not cause duplicate effects.

```ts
@Cron(CronExpression.EVERY_DAY_AT_MIDNIGHT)
async refreshDailySummary() {
  await this.summaryService.refresh();
}
```

Avoid expensive work that blocks the event loop; use a queue/worker for heavier tasks.

## 3. Register the modules

Install and register the event emitter or schedule module according to the official docs. For multiple server instances, each instance may run the same scheduled task unless you coordinate a distributed lock or designate one worker.

## 4. Handle failures and duplicate execution

Log failures and ensure retry behavior is explicit. Events may be emitted more than once; scheduled work may overlap; deployments can restart jobs. Use idempotency keys, unique constraints, or a job lock where correctness requires it.

## Exercises

1. Is an in-memory event durable across a process crash?
2. What risk appears if every application instance runs the same cron job?
3. What does idempotent job behavior mean?

### Answers

1. No, not by itself.
2. The task may run multiple times concurrently.
3. Repeating the job yields the intended result without duplicate harm.

## Challenge: nightly inactive-book report

Design a nightly task that computes a report. Explain how to avoid duplicate reports and how errors are observable.

### Solution

Use a scheduled provider that computes a fixed date window, writes results with a unique key such as `(reportDate, reportType)`, and uses an upsert/unique index so reruns are safe. Log start, end, counts, and failure context without sensitive data. For multiple instances, use a distributed job lock or external scheduler.

## Key takeaways

- Events decouple in-process reactions but are not automatically durable.
- Scheduled jobs need idempotency and coordination in multi-instance deployments.
- Move long-running work to a queue and monitor failures.

## Further reading

- [NestJS Events](https://docs.nestjs.com/techniques/events)
- [NestJS Task Scheduling](https://docs.nestjs.com/techniques/task-scheduling)
