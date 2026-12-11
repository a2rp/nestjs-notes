# Chapter 005: Controllers and HTTP Routes

## What you will learn

Define routes with controllers, use HTTP method decorators, and return simple responses.

## 1. Controller prefixes and routes

A controller groups related routes. `@Controller('books')` defines a prefix. Method decorators such as `@Get()` and `@Post()` define the HTTP method and optional path.

```ts
import { Body, Controller, Get, Param, Post } from '@nestjs/common';

@Controller('books')
export class BooksController {
  @Get()
  findAll() {
    return [{ id: 'b1', title: 'Learning Nest' }];
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return { id, title: 'Learning Nest' };
  }

  @Post()
  create(@Body() body: { title: string }) {
    return { id: 'new-book', title: body.title };
  }
}
```

The controller defines `GET /books`, `GET /books/:id`, and `POST /books`. This sample uses an in-memory object; it does not persist anything.

## 2. Keep controllers focused

A controller should translate HTTP input into an application call and return an appropriate result. As logic grows, delegate work to an injected provider. This keeps routes easier to test and keeps business rules out of transport-specific code.

## 3. Responses and status codes

Nest serializes returned objects as JSON. By default, a `POST` route commonly responds with 201, while `GET` responds with 200. Use `@HttpCode()` when the intended status differs. Use Nest exceptions such as `NotFoundException` for errors in later chapters.

```ts
@Post()
@HttpCode(202)
submitJob() {
  return { accepted: true };
}
```

The correct status depends on what the endpoint did. Do not use 200 for every outcome.

## 4. Route names and semantics

Use nouns for resources (`/books`) and choose methods by action: GET reads, POST creates, PATCH partially updates, DELETE removes. These are common REST conventions, not an absolute requirement for every API.

## Exercises

1. What route does `@Controller('books')` with `@Get(':id')` define?
2. Does returning an object from a controller automatically save it to a database?
3. Which HTTP method is commonly used to create a resource?

### Answers

1. `GET /books/:id`.
2. No. It only forms the HTTP response unless the method also calls a persistence provider.
3. `POST`.

## Challenge: add a search route

Add `GET /books/search` that returns `{ query: '...' }` using `@Query('q')`. Make sure the route is declared before `@Get(':id')` if your adapter's route matching could treat `search` as an ID.

### Solution

```ts
@Get('search')
search(@Query('q') query = '') {
  return { query };
}
```

Import `Query` from `@nestjs/common`. The full route is `GET /books/search?q=nest`.

## Key takeaways

- Controllers map HTTP routes to methods.
- Route and parameter decorators describe how input reaches a handler.
- Keep business rules and persistence in providers, not as controller-only logic.

## Further reading

- [NestJS Controllers](https://docs.nestjs.com/controllers)
