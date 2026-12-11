# Chapter 040: Glossary and Further Learning

## Glossary

- **Adapter:** Integration that connects Nest to a server or transport implementation, such as an HTTP platform adapter.
- **Authentication:** Establishing who a caller is.
- **Authorization:** Deciding what an authenticated caller may do.
- **Controller:** Nest class that maps incoming requests or messages to application behavior.
- **DTO (Data Transfer Object):** Runtime class or data shape used to describe input or output at an application boundary.
- **Dependency injection:** Supplying a class's dependencies through a container rather than constructing them ad hoc.
- **Dynamic module:** Module definition created from runtime options, often for reusable configured integrations.
- **Guard:** Nest component that decides whether a request can proceed, often for authentication or coarse access checks.
- **Interceptor:** Component that can transform or observe execution before and after a handler, commonly for serialization, timing, or response mapping.
- **Middleware:** Function or class that runs in the HTTP request pipeline before the route handler.
- **Module:** Nest unit that groups providers, controllers, and imports/exports.
- **Pipe:** Component that transforms or validates handler arguments.
- **Provider:** Injectable value or class managed by Nest's dependency injection system.
- **Resolver:** GraphQL component that returns a field, query, mutation, or subscription value.
- **Transporter:** Mechanism for communicating between microservices, such as a message broker or TCP.
- **Validation:** Checking runtime input against syntax and business constraints.
- **Worker:** Process or handler that consumes jobs from a queue.

## A learning path after the course

1. Rebuild a small REST API from memory and add tests before extra features.
2. Choose one persistence library and study transactions, indexes, migrations, and query plans.
3. Add authentication, ownership checks, and a documented threat model.
4. Build a queue-backed task and add idempotency and failure handling.
5. Deploy a small service, observe it under load, and practice backup and recovery.
6. Read official documentation for the exact NestJS, Node.js, TypeScript, and adapter versions in your project.

## Final exercises and answers

1. **Explain DI in one sentence.** Answer: The framework creates and supplies a class's dependencies so the class focuses on its job and dependencies can be replaced in tests.
2. **Which protects a route from a user who owns no resource: authentication or authorization?** Answer: Authorization; authentication alone only identifies the caller.
3. **Where should you validate request input?** Answer: At the boundary before business logic acts on it, commonly with DTOs and pipes, followed by domain/business rule checks in the service.

## Final challenge

Pick one earlier chapter and explain its main idea to a beginner without reading it, then implement a small working example and write one test for an expected failure.

### Example answer

For dependency injection, create a service that receives a `Clock` token in its constructor. Provide a real clock in the application and a fixed clock in the test. Assert that the service builds the expected date-dependent message. The test demonstrates both behavior and how a dependency can be replaced without waiting for real time.

## Course completion checklist

- Can explain the module, controller, provider, DTO, pipe, guard, and interceptor roles.
- Can build and test a small API with runtime validation and authorization.
- Can choose a data access strategy and handle schema changes deliberately.
- Can reason about background work, network failures, logs, health checks, and deployment.
- Knows to verify version-specific details in official docs rather than relying on copied snippets.

## Further learning

- [NestJS documentation](https://docs.nestjs.com/)
- [NestJS GitHub repository](https://github.com/nestjs/nest)
- [Node.js documentation](https://nodejs.org/docs/latest/api/)
- [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
