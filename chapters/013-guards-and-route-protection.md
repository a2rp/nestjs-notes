# Chapter 013: Guards and Route Protection

## What you will learn

Create a guard, use execution context to inspect a request, and protect a route with declarative metadata.

## 1. A guard decides whether a handler can run

A guard implements `CanActivate`. Its `canActivate()` method may return a boolean, promise, or observable. Nest runs guards after middleware and before interceptors/pipes.

```ts
@Injectable()
export class SignedInGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    return Boolean(request.user);
  }
}
```

This assumes another trusted authentication layer attached a verified user to the request. Checking only whether a client supplied an arbitrary object is not authentication; verify credentials first.

## 2. Apply a guard

```ts
@Controller('profile')
@UseGuards(SignedInGuard)
export class ProfileController {
  @Get()
  getProfile(@Req() request: Request) {
    return request.user;
  }
}
```

Apply a guard to one method, a controller, or globally. To use dependency injection in a global guard, register it through the module using the `APP_GUARD` provider token rather than constructing it outside the DI system.

## 3. Guards can read route metadata

A guard can inspect the current handler and class through `ExecutionContext`. This lets it enforce route-specific policies, often using metadata set by a custom decorator. The next chapter builds authentication and later authorization examples.

## 4. Return false or throw?

Returning `false` normally means access is denied. Throwing a specific `UnauthorizedException` or `ForbiddenException` can communicate the reason and status more clearly. Do not expose sensitive authorization details to anonymous callers.

## 5. Keep authorization close to sensitive data

A guard can decide whether a user may enter a route, but ownership may depend on the particular database record. Check that in the provider/service query too, such as loading `{ id, ownerId: currentUser.id }`. This prevents insecure direct object reference bugs if a route-level check is too broad.

## Exercises

1. Which method must a guard implement?
2. What is available from `ExecutionContext`?
3. Is a route guard always enough to prove the user owns a particular record?

### Answers

1. `canActivate()` from `CanActivate`.
2. Information about the current handler/class and the active transport request/context.
3. No. Record ownership often must be checked in the query/service using the authenticated user ID.

## Challenge: protect an admin route

Write an `AdminGuard` that expects a verified `request.user` with `role === 'admin'` and denies all other requests.

### Solution

```ts
@Injectable()
export class AdminGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    if (!request.user) throw new UnauthorizedException();
    if (request.user.role !== 'admin') throw new ForbiddenException();
    return true;
  }
}
```

The authentication system must verify the user first, and request types should be extended safely for the `user` property.

## Key takeaways

- Guards control whether a handler proceeds.
- `ExecutionContext` lets guards inspect route and transport context.
- Authentication verifies identity; authorization and resource ownership still need explicit checks.

## Further reading

- [NestJS Guards](https://docs.nestjs.com/guards)
- [NestJS Request Lifecycle](https://docs.nestjs.com/faq/request-lifecycle)
