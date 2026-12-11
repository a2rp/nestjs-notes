# Chapter 009: Pipes and Custom Validation

## What you will learn

Use built-in pipes to parse route values and write a custom pipe for a focused transformation or validation task.

## 1. What a pipe does

Nest pipes run just before a controller handler receives a parameter. A pipe can transform input (for example, turn a numeric string into a number) or validate it (reject invalid input). If it throws an exception, the handler does not run.

## 2. Built-in parsing pipes

```ts
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.booksService.findOne(id);
}
```

Nest includes pipes such as `ParseIntPipe`, `ParseBoolPipe`, `ParseUUIDPipe`, `ParseEnumPipe`, and `ValidationPipe`. A pipe can be applied to one parameter, a handler, a controller, or globally. Start with built-ins before writing custom logic.

## 3. Default values

Query parameters may be absent. `DefaultValuePipe` can supply a default before parsing:

```ts
@Get()
findAll(
  @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number,
) {
  return this.booksService.findAll({ page });
}
```

Use a maximum page bound too. Parsing only proves a value is an integer; it does not prove the value is within your allowed range.

## 4. A simple custom pipe

```ts
import { ArgumentMetadata, BadRequestException, Injectable, PipeTransform } from '@nestjs/common';

@Injectable()
export class TrimPipe implements PipeTransform {
  transform(value: unknown, _metadata: ArgumentMetadata) {
    if (typeof value !== 'string') throw new BadRequestException('Expected text');
    return value.trim();
  }
}
```

Apply it as `@Body('title', TrimPipe) title: string` or use a DTO transform when validating a complete object. Keep custom pipes predictable and small.

## 5. Validation versus transformation

A pipe can both transform and reject, but document what the handler receives. Avoid silently converting surprising values. For business rules involving database state or a user's permissions, use a service/guard rather than hiding database logic in a general-purpose pipe.

## Exercises

1. When does a pipe run relative to the controller handler?
2. What does `ParseIntPipe` do to a route parameter?
3. Why do we still need bounds after parsing an integer page number?

### Answers

1. Immediately before the handler receives its argument.
2. Parses a string into an integer and rejects values that cannot be parsed.
3. An integer can still be negative or unreasonably large.

## Challenge: page range pipe

Create a pipe that accepts an integer from 1 through 100 and throws `BadRequestException` otherwise.

### Solution

```ts
@Injectable()
export class PagePipe implements PipeTransform<string, number> {
  transform(value: string): number {
    const page = Number(value);
    if (!Number.isInteger(page) || page < 1 || page > 100) {
      throw new BadRequestException('page must be an integer from 1 to 100');
    }
    return page;
  }
}
```

## Key takeaways

- Pipes validate or transform parameters before controller logic runs.
- Prefer built-in pipes and DTO validation where they fit.
- Keep custom pipes narrow; route permissions and business workflows belong elsewhere.

## Further reading

- [NestJS Pipes](https://docs.nestjs.com/pipes)
