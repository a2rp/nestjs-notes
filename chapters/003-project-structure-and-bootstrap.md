# Chapter 003: Project Structure and Application Bootstrap

## What you will learn

Read the starter layout, understand how `main.ts` creates the app, set a global API prefix, and start listening only after setup succeeds.

## 1. A common folder layout

```text
src/
  main.ts
  app.module.ts
  books/
    books.module.ts
    books.controller.ts
    books.service.ts
```

The root module imports feature modules. A feature module owns closely related controllers and providers. As the application grows, group code by feature (books, users, orders) rather than putting every controller in one folder.

## 2. Bootstrap the application

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.setGlobalPrefix('api');
  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

`NestFactory.create()` builds the dependency graph from the root module. `listen()` starts the HTTP server. With the global prefix, a controller route such as `@Controller('books')` is served under `/api/books`.

## 3. Await startup and report failures

Database/configuration setup may be asynchronous. Finish required setup before accepting requests. Make bootstrap failures visible:

```ts
bootstrap().catch((error) => {
  console.error('Application startup failed:', error);
  process.exitCode = 1;
});
```

In production, use structured logging and avoid printing secrets. Set `process.exitCode` when the process should terminate after startup failure; design shutdown behavior in a later chapter.

## 4. Adapter and HTTP server

Nest commonly runs on Express and can also use Fastify through its adapter package. Most controllers and providers are framework-level, but low-level request/response behavior can depend on the adapter. Learn the framework APIs first; when using adapter-specific features, document that choice.

## Exercises

1. What does the root module tell Nest?
2. With global prefix `api` and `@Controller('books')`, what is the route prefix?
3. Why should required asynchronous setup finish before `listen()`?

### Answers

1. Which controllers, providers, and imported modules form the application graph.
2. `/api/books`.
3. So requests do not reach an app whose required configuration or database connection is not ready.

## Challenge: add a status route prefix

Set a global prefix of `api/v1`, create a controller with prefix `status`, and add a `GET` route that returns `{ ok: true }`.

### Solution

```ts
app.setGlobalPrefix('api/v1');

@Controller('status')
class StatusController {
  @Get()
  check() {
    return { ok: true };
  }
}
```

The endpoint is `GET /api/v1/status`.

## Key takeaways

- `main.ts` bootstraps the app; the root module defines the starting dependency graph.
- Feature folders keep related behavior together.
- Configure prefixes and required services before the HTTP server starts.

## Further reading

- [NestJS First Steps](https://docs.nestjs.com/first-steps)
- [NestJS HTTP Adapter](https://docs.nestjs.com/faq/http-adapter)
