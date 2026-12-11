# Chapter 012: Middleware and Request Logging

## What you will learn

Write function or class middleware, register it for routes, and avoid leaving requests hanging.

## 1. What middleware can do

Nest middleware runs before the route handler. It receives the request, response, and a `next()` function (for Express-style middleware). It can run code, attach a request property, or end the response. If it does not finish the response, it must call `next()` or the request may hang.

```ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { NextFunction, Request, Response } from 'express';

@Injectable()
export class RequestLogMiddleware implements NestMiddleware {
  use(req: Request, _res: Response, next: NextFunction) {
    console.log(`${req.method} ${req.path}`);
    next();
  }
}
```

Use an appropriate adapter-specific request type if the application uses Fastify.

## 2. Register middleware in a module

```ts
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(RequestLogMiddleware).forRoutes(BooksController);
  }
}
```

A middleware class can use providers available in its module. Global `app.use()` middleware is simple but is outside the module dependency-injection context; choose module-bound middleware when it needs injected dependencies.

## 3. Limit the scope

Apply middleware only to relevant routes and methods where possible. A logger may apply to all routes; a cookie parser or feature-specific middleware might not. Use exclusions deliberately and test route matching with the HTTP adapter in use.

## 4. Keep logs safe

Do not log authorization headers, cookies, passwords, full request bodies, or secret query parameters. Prefer a request ID, method, path template, status, and duration. Redact user identifiers where policy requires.

## 5. Middleware versus guards

Middleware runs before Nest chooses handler-specific metadata, so it is good for generic request tasks. Guards know which controller/handler is about to run and are better for route-aware authorization.

## Exercises

1. What must middleware call if it has not ended the response?
2. Why might class middleware be preferable to `app.use()` middleware?
3. Should an access token be written to logs?

### Answers

1. `next()`.
2. It can participate in module dependency injection and be scoped through module configuration.
3. No. Tokens are secrets and must be redacted/omitted.

## Challenge: add request timing middleware

Write middleware that records a start time, then logs method/path when the response finishes. Do not log request body or headers.

### Solution

```ts
use(req: Request, res: Response, next: NextFunction) {
  const started = Date.now();
  res.on('finish', () => {
    console.log({ method: req.method, path: req.path, status: res.statusCode, ms: Date.now() - started });
  });
  next();
}
```

In production use a structured logger and ensure the path does not include sensitive query values.

## Key takeaways

- Middleware runs before route handlers and must continue or end the response.
- Register it with the module when it needs dependency injection.
- Keep request logging structured and free of secrets.

## Further reading

- [NestJS Middleware](https://docs.nestjs.com/middleware)
