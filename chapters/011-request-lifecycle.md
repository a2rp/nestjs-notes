# Chapter 011: The NestJS Request Lifecycle

## What you will learn

Follow an HTTP request through Nest's major components so you can place logic in the right layer.

## 1. A request travels through layers

A simplified HTTP request sequence is:

1. Middleware runs before route-specific Nest components.
2. Guards decide whether the handler may run.
3. Interceptors run before the handler.
4. Pipes transform or validate handler arguments.
5. The controller method runs and often calls a provider.
6. Interceptors process the result on the way out.
7. An exception filter handles an uncaught error.
8. Nest sends the HTTP response.

The exact order has details for global, controller, route, and parameter scopes. For example, interceptors wrap execution and their response-side behavior unwinds. Consult the official lifecycle guide when debugging a complex combination.

## 2. Put each job in its matching layer

- Middleware: request-wide tasks that do not need route-handler metadata, such as basic request logging.
- Guard: route access decisions, such as requiring a user or role.
- Interceptor: work around handler execution, such as timing or response mapping.
- Pipe: transform/validate an incoming handler argument.
- Exception filter: format or log uncaught exceptions.
- Controller/provider: route and application behavior.

Choosing the right layer keeps code predictable. For example, input conversion belongs in a pipe, while permission to edit a record belongs in a guard or service authorization rule.

## 3. Scope and ordering

A component can be registered globally, for a controller, or for a handler. More specific levels let one route opt into behavior, while global registration applies broadly. Global components should be reviewed carefully because they affect every route and may change error or authentication behavior.

## 4. Debug a missing handler call

If a handler does not run, check: route path/method; middleware calling `next()`; guards returning true; pipes not throwing; and whether an exception interrupted the request. Add temporary safe logs at boundaries, then remove noisy logs after diagnosis.

## Exercises

1. Which component decides whether a request may access a route?
2. Which component transforms `"23"` into a number before the handler?
3. Where does an uncaught exception go?

### Answers

1. A guard.
2. A pipe.
3. Nest's exception handling layer and any applicable exception filter.

## Challenge: place five tasks

Choose the right Nest layer for request timing, role checks, integer conversion, common request logging, and a shared error response envelope.

### Solution

Timing: interceptor. Role check: guard. Integer conversion: pipe. Common pre-route request logging: middleware. Consistent error envelope: exception filter.

## Key takeaways

- Nest has distinct layers around the controller handler.
- Place each responsibility in the component designed for it.
- Scope and order matter; consult the lifecycle guide for complex registrations.

## Further reading

- [NestJS Request Lifecycle](https://docs.nestjs.com/faq/request-lifecycle)
- [NestJS Fundamentals](https://docs.nestjs.com/fundamentals)
