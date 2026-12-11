# Chapter 006: Providers and Dependency Injection

## What you will learn

Create a provider, inject it into a controller, and understand why dependency injection helps testing and organization.

## 1. A provider contains reusable logic

A service is a common provider. Mark its class with `@Injectable()` and register it in a module:

```ts
import { Injectable, Module } from '@nestjs/common';

@Injectable()
export class BooksService {
  private readonly books = [{ id: 1, title: 'Small Steps' }];

  findAll() {
    return this.books;
  }

  findOne(id: number) {
    return this.books.find((book) => book.id === id);
  }
}
```

```ts
@Module({
  controllers: [BooksController],
  providers: [BooksService],
})
export class BooksModule {}
```

Nest's injector creates registered providers and supplies them where requested.

## 2. Inject a provider into a controller

```ts
@Controller('books')
export class BooksController {
  constructor(private readonly booksService: BooksService) {}

  @Get()
  findAll() {
    return this.booksService.findAll();
  }
}
```

Nest uses the constructor type metadata to find the provider. The module must register `BooksService` in `providers`. If another module needs it, export it from `BooksModule` and import `BooksModule` there.

## 3. Why not construct dependencies manually?

If a controller uses `new BooksService()` itself, it decides how the dependency is created and becomes harder to replace in tests. Injection lets Nest manage object creation and lets tests provide a fake service. This is useful even in small apps because it clarifies ownership.

## 4. Provider tokens

Class providers are the common case. Nest also supports custom tokens for configuration values, interfaces, and alternate implementations. TypeScript interfaces disappear at runtime, so use a string or symbol token when injecting an interface-based dependency.

## Exercises

1. What decorator makes a class injectable?
2. Which module property registers providers?
3. Why can injected dependencies be easier to replace in tests?

### Answers

1. `@Injectable()`.
2. `providers`.
3. The testing module can supply a fake provider instead of the real one.

## Challenge: inject an authors service

Create an `AuthorsService` with `findById(id)` and inject it into `BooksService`. Register both providers in the feature module.

### Solution

```ts
@Injectable()
class AuthorsService {
  findById(id: number) { return { id, name: 'Sam Reader' }; }
}
@Injectable()
class BooksService {
  constructor(private readonly authors: AuthorsService) {}
  findAuthorForBook(authorId: number) { return this.authors.findById(authorId); }
}
@Module({ providers: [AuthorsService, BooksService], exports: [BooksService] })
class BooksModule {}
```

## Key takeaways

- Providers hold reusable application logic.
- Modules register providers; constructor injection asks Nest to supply them.
- Explicit injection makes dependencies and tests easier to manage.

## Further reading

- [NestJS Providers](https://docs.nestjs.com/providers)
- [NestJS Custom Providers](https://docs.nestjs.com/fundamentals/custom-providers)
