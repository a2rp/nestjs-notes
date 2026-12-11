# Chapter 034: Lifecycle Hooks, Logging, and Graceful Shutdown

## Application lifecycle

Nest modules, providers, and the application have lifecycle hooks for initialization and shutdown. Typical interfaces include `OnModuleInit`, `OnApplicationBootstrap`, `OnModuleDestroy`, and `OnApplicationShutdown`. Use initialization hooks for setup that depends on constructed providers; avoid slow or unreliable remote work that can prevent the app from starting without clear timeouts and diagnostics.

```ts
@Injectable()
export class SearchClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.connect();
  }

  async onModuleDestroy() {
    await this.close();
  }
}
```

Enable shutdown hooks if the application should react to operating-system termination signals:

```ts
const app = await NestFactory.create(AppModule);
app.enableShutdownHooks();
await app.listen(process.env.PORT ?? 3000);
```

The exact signal behavior depends on the runtime and deployment platform. A graceful shutdown stops accepting new work, allows in-flight requests to finish within a deadline, closes database and queue connections, and then exits. Set a termination grace period in orchestration longer than the application's drain period.

## Logging

Nest provides a built-in logger and supports custom logger implementations. Use structured fields such as level, timestamp, service name, request ID, and message. Pass a correlation ID through HTTP and message handling so one request can be traced across services.

Do not log passwords, tokens, session cookies, full payment details, or unnecessary personal information. Sanitize user-controlled strings to reduce log injection. Keep error details in protected logs and return safe messages to clients. Choose retention and access controls appropriate to the data.

```ts
this.logger.log({ message: 'Task created', taskId, requestId });
```

Confirm the chosen logger actually serializes objects as intended; some APIs expect a message and context string. Set log levels by environment and keep production logs useful without being noisy.

## Startup and shutdown reliability

Use readiness checks to report whether the service can accept traffic and liveness checks to indicate whether the process is alive. Do not make liveness depend on every downstream service; otherwise a temporary dependency outage can trigger restart loops. Close timers, queue workers, database pools, and custom sockets explicitly. Make shutdown idempotent and bounded.

## Exercises and answers

1. **Why close a database pool on shutdown?** Answer: It releases connections cleanly and reduces the chance of interrupted writes or leaked resources.
2. **Should passwords appear in debug logs?** Answer: No. Logs are often widely accessible and retained; never record credentials.
3. **What is the difference between readiness and liveness?** Answer: Readiness asks whether this instance should receive traffic; liveness asks whether the process is functioning or should be restarted.

## Challenge

Prepare a Nest API for container termination during a deployment.

### Example solution

Enable signal hooks, stop accepting new traffic when shutdown begins, let active requests drain for a bounded interval, stop queue consumers from taking new jobs, finish or safely release in-progress jobs, then close Redis and database connections. Emit a structured shutdown log without secrets. Set the container's termination grace period above this bounded drain duration and test the behavior.

## Key takeaways

- Lifecycle hooks manage resources at startup and shutdown.
- Graceful shutdown needs coordinated timeouts across the app and platform.
- Structured logs help operations, but must exclude secrets and sensitive data.

## Further reading

- [NestJS lifecycle events](https://docs.nestjs.com/fundamentals/lifecycle-events)
- [NestJS logger](https://docs.nestjs.com/techniques/logger)
