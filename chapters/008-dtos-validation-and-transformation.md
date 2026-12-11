# Chapter 008: DTOs, Validation, and Transformation

## What you will learn

Define a DTO class, validate incoming request bodies at runtime, and reject fields your API does not accept.

## 1. A DTO describes an input shape

DTO means Data Transfer Object. It represents data crossing a boundary, such as a create-book request. Install the common validation packages in the Nest project:

```bash
npm install class-validator class-transformer
```

Create a class with validation decorators:

```ts
import { IsInt, IsOptional, IsString, MaxLength, Min } from 'class-validator';

export class CreateBookDto {
  @IsString()
  @MaxLength(120)
  title: string;

  @IsOptional()
  @IsInt()
  @Min(1)
  pages?: number;
}
```

Decorators execute at runtime. An interface does not carry that metadata and cannot be used the same way for class-validator.

## 2. Turn on a ValidationPipe

In `main.ts`:

```ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true,
  transform: true,
}));
```

`whitelist` strips properties without validation decorators. `forbidNonWhitelisted` rejects them instead. `transform` allows Nest to transform payloads into DTO instances and applies supported conversions. Choose behavior deliberately; rejecting unknown properties helps catch client mistakes and reduces mass assignment risk.

## 3. Use the DTO at the route

```ts
@Post()
create(@Body() dto: CreateBookDto) {
  return this.booksService.create(dto);
}
```

If `title` is missing or `pages` is below 1, the validation pipe rejects the request before the controller runs. Return clear errors without exposing internal stack traces.

## 4. Separate create and update inputs

Creation may require fields that updates make optional. Define separate DTOs or use Nest mapped types when appropriate. Be careful with partial-update types: a field becoming optional does not mean every value is valid, and application authorization is still required.

## 5. Nested validation

Nested objects need runtime type metadata and nested validation decorators such as `@ValidateNested()` and `@Type(() => ChildDto)`. Arrays also need per-item validation. Test nested payloads so invalid children are not silently accepted.

## Exercises

1. Why must a DTO with class-validator decorators be a class rather than only an interface?
2. What does `forbidNonWhitelisted` do?
3. Does DTO validation check whether a user is allowed to create a book?

### Answers

1. The validation library needs runtime decorator metadata; TypeScript interfaces are erased.
2. It rejects properties that are not declared/validated by the DTO instead of silently accepting them.
3. No. Authorization is separate and is handled by authenticated application logic/guards.

## Challenge: create a user DTO

Define `CreateUserDto` with a valid email, a display name between 2 and 60 characters, and an optional integer age of at least 13. Enable a global validation pipe that rejects unknown fields.

### Solution

```ts
export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(2)
  @MaxLength(60)
  displayName: string;

  @IsOptional()
  @IsInt()
  @Min(13)
  age?: number;
}
```

Configure `new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })` in `main.ts`.

## Key takeaways

- DTO classes describe runtime request validation rules.
- A global ValidationPipe can transform and reject unwanted fields.
- Validation is not authentication or authorization.

## Further reading

- [NestJS Validation](https://docs.nestjs.com/techniques/validation)
- [class-validator](https://github.com/typestack/class-validator)
