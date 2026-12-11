# Chapter 007: Route Parameters, Query Values, and Request Bodies

## What you will learn

Read URL path parameters, query strings, and JSON bodies using Nest decorators.

## 1. Path parameters identify a resource

```ts
@Get(':id')
findOne(@Param('id') id: string) {
  return { requestedId: id };
}
```

For `GET /books/42`, `id` is the string `'42'`. URLs are text, so convert and validate values before using them as numbers or database IDs. Chapter 009 covers built-in pipes.

## 2. Query parameters filter or control a list

```ts
@Get()
findAll(@Query('genre') genre?: string, @Query('page') page = '1') {
  return { genre, page };
}
```

For `/books?genre=history&page=2`, both values arrive as strings. Validate page bounds and allowed genre values; do not trust user-provided query values.

## 3. Request bodies carry submitted data

```ts
@Post()
create(@Body() body: { title: string }) {
  return { title: body.title };
}
```

Use a DTO class instead of an inline type as the endpoint grows. Nest can validate DTO instances with runtime decorators; a TypeScript interface alone cannot be inspected at runtime.

## 4. Avoid mass assignment

Do not blindly spread the body into a database entity:

```ts
// Risky: the client could supply fields such as ownerId or isAdmin.
return this.booksService.create({ ...body });
```

Construct input from fields the endpoint allows and derive identity/permissions from trusted authentication context, not from body fields.

## 5. Validate route IDs

At minimum, ensure an ID has the expected format before database access. For integer IDs, Nest provides `ParseIntPipe`:

```ts
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.booksService.findOne(id);
}
```

For MongoDB ObjectIds, use a proper parse/validation pipe or a library-backed check suited to your application.

## Exercises

1. What type does `@Param('id')` normally receive from a URL?
2. Where does `?page=3` arrive?
3. Why shouldn't a client choose `ownerId` in an untrusted request body?

### Answers

1. A string.
2. In the query string, read with `@Query()`.
3. A user could claim another identity; derive ownership from authenticated server context.

## Challenge: list books by genre

Create `GET /books?genre=history&page=2`, read both query fields, transform page to a number, reject page values below 1, and return the normalized values.

### Solution

```ts
@Get()
findAll(
  @Query('genre') genre = 'all',
  @Query('page', ParseIntPipe) page: number,
) {
  if (page < 1) throw new BadRequestException('page must be at least 1');
  return this.booksService.findAll({ genre, page });
}
```

Add a default-value pipe or DTO if `page` is optional.

## Key takeaways

- Path params, query strings, and request bodies serve different API purposes.
- URLs provide strings; transform and validate them.
- Allowlist writable fields and never trust client-supplied ownership.

## Further reading

- [NestJS Controllers](https://docs.nestjs.com/controllers)
- [NestJS Pipes](https://docs.nestjs.com/pipes)
