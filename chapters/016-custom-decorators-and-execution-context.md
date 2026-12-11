# Chapter 016: Custom Decorators and Execution Context

## What you will learn

Create a parameter decorator for the authenticated user and understand how Nest exposes request context.

## 1. Why use custom decorators?

Nest already provides decorators such as `@Param()`, `@Query()`, and `@Body()`. A custom decorator can remove repeated request plumbing from controllers. For example, if many routes need the verified user, a `@CurrentUser()` decorator is clearer than accessing the request in every handler.

## 2. Create a parameter decorator

```ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentUser = createParamDecorator(
  (_data: unknown, context: ExecutionContext) => {
    const request = context.switchToHttp().getRequest();
    return request.user;
  },
);
```

Use it in a controller:

```ts
@Get('me')
getProfile(@CurrentUser() user: AuthenticatedUser) {
  return { id: user.id, email: user.email };
}
```

This expects an authentication strategy/guard to attach a verified user first. The decorator does not authenticate by itself.

## 3. Pass a selection argument

A decorator can accept data:

```ts
export const CurrentUser = createParamDecorator((field: string | undefined, context: ExecutionContext) => {
  const request = context.switchToHttp().getRequest();
  return field ? request.user?.[field] : request.user;
});
```

Use narrow, typed accessors carefully. Avoid returning the entire user object to a handler if only an ID is needed.

## 4. ExecutionContext works across transports

`ExecutionContext` provides the current handler, controller class, and transport-specific context. HTTP code uses `switchToHttp()`. WebSockets and microservices have different context accessors. A custom decorator that assumes HTTP should be documented as HTTP-only or be designed for multiple transports.

## 5. Decorators do not replace validation

A custom parameter decorator can extract values, but validate the values before business logic. Keep authentication, authorization, and DTO validation in the appropriate guards/pipes.

## Exercises

1. Does `@CurrentUser()` verify a token?
2. What object provides access to the active handler/controller context?
3. Why might returning only a user ID be safer than returning the full user object?

### Answers

1. No. A trusted auth layer must verify the token and attach the user.
2. `ExecutionContext`.
3. It reduces accidental access to or exposure of unrelated personal fields.

## Challenge: current user ID decorator

Create `@CurrentUserId()` that reads `request.user.id`, then use it in a controller method that returns `{ ownerId }`.

### Solution

```ts
export const CurrentUserId = createParamDecorator((_data: unknown, context: ExecutionContext) => {
  const request = context.switchToHttp().getRequest();
  return request.user?.id;
});

@Get('owned')
listMine(@CurrentUserId() ownerId: string) {
  return this.notesService.findByOwner(ownerId);
}
```

Ensure a guard has already authenticated the request and type the request user consistently.

## Key takeaways

- Custom decorators can make repetitive parameter extraction clearer.
- `ExecutionContext` exposes route and transport context.
- Extraction is not authentication or validation.

## Further reading

- [NestJS Custom Decorators](https://docs.nestjs.com/custom-decorators)
- [NestJS Execution Context](https://docs.nestjs.com/fundamentals/execution-context)
