# Chapter 017: Interceptors and Response Serialization

## What you will learn

Use an interceptor to wrap handler execution, record timing, and understand how to avoid leaking private response fields.

## 1. Interceptors wrap a handler

An interceptor implements `NestInterceptor` and receives an `ExecutionContext` plus a `CallHandler`. It can run work before the handler and transform the returned Observable. Interceptors are useful for timing, caching patterns, response mapping, or serialization.

```ts
@Injectable()
export class TimingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const started = Date.now();
    const request = context.switchToHttp().getRequest();
    return next.handle().pipe(
      tap(() => console.log(`${request.method} completed in ${Date.now() - started}ms`)),
    );
  }
}
```

The example uses RxJS `tap()` for a side effect. Avoid logging secrets, full payloads, or sensitive query strings.

## 2. Transform a response carefully

An interceptor can map a response into an envelope, but apply it consistently and document the API contract. A response mapper should not accidentally hide meaningful status headers or binary/stream responses.

## 3. Serialization and exposed fields

Nest's `ClassSerializerInterceptor` can work with class-transformer decorators such as `@Exclude()`. This is helpful when returning class instances, but be explicit about what is returned. Plain objects and different adapters/transformations can behave differently. For sensitive APIs, map an explicit response DTO that contains only allowed fields.

```ts
export class UserResponseDto {
  id: string;
  displayName: string;
  // No passwordHash field exists in the response type.
}
```

Do not rely on serialization settings as the only security control.

## 4. Scope and ordering

Interceptors can be global, controller-scoped, or route-scoped. They run around the handler; response-side observable operators execute as the result comes back. Use dependency injection for global interceptors by registering them as `APP_INTERCEPTOR` providers in a module.

## 5. When not to use an interceptor

Do not hide core business rules or authorization decisions in an interceptor. A service or guard makes those responsibilities more visible. Keep an interceptor focused on cross-cutting behavior.

## Exercises

1. What does `next.handle()` represent?
2. Give one good interceptor use case.
3. Why should an API map response fields explicitly when they are sensitive?

### Answers

1. The observable representing the route handler's execution/result.
2. Timing or response serialization.
3. It prevents accidental exposure of fields such as password hashes.

## Challenge: response envelope

Write an interceptor that wraps ordinary handler results as `{ data: result }`, while noting a case where the wrapper should be disabled.

### Solution

```ts
intercept(_context: ExecutionContext, next: CallHandler): Observable<unknown> {
  return next.handle().pipe(map((data) => ({ data })));
}
```

Do not apply this blindly to streaming/file routes or APIs whose response contract differs. Add tests that verify the expected response format.

## Key takeaways

- Interceptors wrap handler execution and can transform Observable results.
- Use them for cross-cutting behavior, not hidden business rules.
- Explicit response DTOs help prevent sensitive-field leaks.

## Further reading

- [NestJS Interceptors](https://docs.nestjs.com/interceptors)
- [NestJS Serialization](https://docs.nestjs.com/techniques/serialization)
