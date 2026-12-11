# Chapter 004: Modules and Feature Organization

## What you will learn

Create feature modules, register controllers/providers, and share a provider through module exports.

## 1. A module describes a feature boundary

Nest modules use the `@Module()` decorator. The four common properties are:

- `controllers`: classes that handle incoming routes.
- `providers`: services and other injectable objects created by Nest.
- `imports`: other modules whose exported providers this feature needs.
- `exports`: providers this module makes available to importing modules.

```ts
import { Module } from '@nestjs/common';
import { BooksController } from './books.controller';
import { BooksService } from './books.service';

@Module({
  controllers: [BooksController],
  providers: [BooksService],
  exports: [BooksService],
})
export class BooksModule {}
```

The root module imports `BooksModule` so Nest discovers the feature.

```ts
@Module({ imports: [BooksModule] })
export class AppModule {}
```

## 2. Provider visibility

A provider is private to its module unless exported. Another module imports the first module to use an exported provider:

```ts
@Module({ imports: [BooksModule], providers: [ReportsService] })
export class ReportsModule {}
```

Now `ReportsService` can inject `BooksService` because `BooksModule` exports it. This explicit boundary makes it easier to understand which features depend on each other.

## 3. Avoid putting everything in a global module

Global modules reduce import lines but hide dependencies. Prefer explicit module imports for ordinary features. Use global modules sparingly for truly shared infrastructure and make that choice clear.

## 4. Organize by feature

A `books/` feature can contain its module, controller, service, DTOs, and tests. Keep shared utilities in a `common/` or `shared/` area only when multiple features actually reuse them. Avoid circular module dependencies; they often indicate that responsibilities need clearer boundaries.

## Exercises

1. Which module property lists the module's controllers?
2. How can another module inject `BooksService`?
3. Why can excessive global modules make a codebase harder to maintain?

### Answers

1. `controllers`.
2. Export `BooksService` from `BooksModule`, then import `BooksModule` in the consumer module.
3. They hide dependencies and make it unclear which feature needs which provider.

## Challenge: add a publishers feature

Create `PublishersModule` with `PublishersController` and `PublishersService`. Export the service and import `PublishersModule` into `BooksModule` so `BooksService` can use it.

### Solution outline

```ts
@Module({
  controllers: [PublishersController],
  providers: [PublishersService],
  exports: [PublishersService],
})
export class PublishersModule {}

@Module({
  imports: [PublishersModule],
  controllers: [BooksController],
  providers: [BooksService],
})
export class BooksModule {}
```

Inject `PublishersService` into `BooksService` through its constructor in Chapter 006.

## Key takeaways

- Modules organize the app and control provider visibility.
- Export only providers that another module needs.
- Explicit imports make feature dependencies easier to see.

## Further reading

- [NestJS Modules](https://docs.nestjs.com/modules)
