# Chapter 010: Exceptions and Error Responses

## What you will learn

Throw built-in HTTP exceptions, distinguish expected errors from unexpected failures, and build consistent error responses.

## 1. Use Nest HTTP exceptions

Nest provides exceptions such as `NotFoundException`, `BadRequestException`, `UnauthorizedException`, and `ForbiddenException`:

```ts
@Get(':id')
async findOne(@Param('id') id: string) {
  const book = await this.booksService.findOne(id);
  if (!book) throw new NotFoundException('Book not found');
  return book;
}
```

Nest's exception layer converts these into HTTP responses. The status should match the condition: invalid input is commonly 400, unauthenticated access 401, forbidden access 403, and a missing resource 404.

## 2. Do not leak internal errors

Avoid returning stack traces, SQL statements, database URIs, or raw internal error objects to clients. Log diagnostic context privately with secrets redacted and return a stable public message. Do not catch an error only to hide it and return a successful response.

## 3. Centralize expected domain errors

A provider can throw a domain-specific error, and a controller/filter can map it to an HTTP response. Keep this mapping consistent. For small apps, Nest built-in HTTP exceptions are often enough. For a large API, a global exception filter can standardize the response envelope and logging.

## 4. Exception filters

Filters can catch and shape unhandled exceptions for a particular route, controller, or the whole app. Use them for cross-cutting response formatting or adapter integration, not to swallow errors indiscriminately. A caught exception will not reach another filter unless rethrown.

## 5. Asynchronous errors

Await provider/database calls and let failures propagate to Nest's exception layer or a deliberate handler. Fire-and-forget promises can fail after the HTTP response has already been sent.

## Exercises

1. Which status is commonly used when a resource is missing?
2. Should a production API return a stack trace to the caller?
3. What is a useful purpose for a global exception filter?

### Answers

1. 404 Not Found.
2. No; expose a safe message and keep diagnostic detail in protected logs.
3. To apply a consistent error response format or logging policy across routes.

## Challenge: return a not-found response

Add a service lookup that returns `undefined` when a book is absent. In the controller, throw `NotFoundException` for absence and return the book otherwise.

### Solution

```ts
@Get(':id')
async findOne(@Param('id') id: string) {
  const book = await this.booksService.findOne(id);
  if (!book) throw new NotFoundException({ message: 'Book not found', code: 'BOOK_NOT_FOUND' });
  return book;
}
```

## Key takeaways

- Use an HTTP exception whose status matches the client-visible condition.
- Keep unexpected internals out of public responses.
- Filters are useful for consistent cross-cutting handling, not for hiding failures.

## Further reading

- [NestJS Exception Filters](https://docs.nestjs.com/exception-filters)
