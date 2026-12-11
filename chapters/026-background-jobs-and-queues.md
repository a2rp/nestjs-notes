# Chapter 026: Background Jobs and Queues

## Why move work to a queue?

An HTTP request should usually finish quickly. Sending a welcome email, resizing a video, generating a report, or retrying a payment provider can take longer or fail temporarily. A queue lets the API save a job and return a response while a worker processes the job separately.

Nest supports queue integrations such as BullMQ. A queue generally has a producer (adds jobs), a Redis-backed queue (stores pending work), and one or more workers (process jobs). A queue is not a promise that a job will succeed: workers need retries, monitoring, idempotency, and failure handling.

## Install and register BullMQ

Install compatible versions of `@nestjs/bullmq` and `bullmq`, and run Redis locally or use a managed Redis service. Follow the official Nest and BullMQ docs for the versions you install.

```ts
// app.module.ts
import { BullModule } from '@nestjs/bullmq';

@Module({
  imports: [
    BullModule.forRoot({
      connection: { host: 'localhost', port: 6379 },
    }),
    BullModule.registerQueue({ name: 'mail' }),
    MailModule,
  ],
})
export class AppModule {}
```

Keep Redis credentials in validated environment configuration in real deployments. Never commit secrets.

## Add a job and process it

```ts
// mail.service.ts
@Injectable()
export class MailService {
  constructor(@InjectQueue('mail') private readonly mailQueue: Queue) {}

  async enqueueWelcome(userId: string) {
    return this.mailQueue.add(
      'welcome',
      { userId },
      { attempts: 5, backoff: { type: 'exponential', delay: 1000 } },
    );
  }
}
```

```ts
// mail.processor.ts
@Processor('mail')
export class MailProcessor extends WorkerHost {
  async process(job: Job<{ userId: string }>) {
    if (job.name !== 'welcome') throw new Error(`Unknown job: ${job.name}`);
    // Load the user and call the mail provider here.
    console.log(`Send welcome email to user ${job.data.userId}`);
  }
}
```

Register the processor as a provider in its module. The queue payload should contain small, serializable identifiers rather than entire entities or secrets. The worker can load current data by ID.

## Reliable job design

- Make handlers idempotent: processing the same job twice should not create duplicate charges or emails. Use a stable job ID or a database operation with a unique key where appropriate.
- Retry transient failures, not permanent validation errors. Use bounded attempts and backoff; endless retries can overload a failing dependency.
- Track job state and expose safe operational metrics. Do not return Redis internals to public clients.
- Acknowledge that a request was accepted only after the queue has accepted it. Return `202 Accepted` with a status URL when useful.
- Protect queues with access controls and network boundaries. Queue payloads can contain sensitive data.

## API example

```ts
@Post(':id/welcome-email')
@HttpCode(202)
async sendWelcome(@Param('id') id: string) {
  const job = await this.mailService.enqueueWelcome(id);
  return { accepted: true, jobId: job.id };
}
```

Before queuing, confirm that the requested user exists and that the caller may trigger this action. Consider a rate limit so one account cannot flood the worker.

## Exercises and answers

1. **Why use a queue for PDF generation?** Answer: It can take time and consume CPU; the request can return quickly while a worker reports completion later.
2. **What belongs in a job payload?** Answer: Small serializable values, commonly a record ID and a correlation ID. Avoid full database objects and credentials.
3. **A provider times out. Should the worker retry?** Answer: Usually yes, with a finite exponential backoff, provided repeating the operation is safe or idempotent.

## Challenge

Design a report-generation flow: validate the request, enqueue a job, return `202` and a job identifier, process it, and let the user check status.

### Example solution

Store a report row with `status: 'queued'`, enqueue its ID, and return `{ reportId, status: 'queued' }`. The worker loads the row, generates the report to private storage, and updates it to `complete` with a safe download reference. On permanent failure, update it to `failed` and log a correlation ID. Protect the status endpoint with authorization and expire old files.

## Key takeaways

- Queues separate slow work from request handling.
- Workers must tolerate duplicates and temporary failures.
- Keep payloads small, retry deliberately, and monitor processing.

## Further reading

- [NestJS queues](https://docs.nestjs.com/techniques/queues)
- [BullMQ documentation](https://docs.bullmq.io/)
