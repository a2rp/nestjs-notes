# Chapter 001: Introduction to NestJS and Server-Side Apps

## What you will learn

You will learn what a backend does, what NestJS adds to Node.js, and how the main Nest building blocks fit together.

## 1. What is a backend?

A browser or phone app sends a request to a server. The server checks the request, runs application logic, may read or write a database, and sends a response. A backend might handle accounts, orders, permissions, or search. A frontend is not allowed to decide by itself whether it may access private data; the server must enforce that rule.

Node.js lets JavaScript or TypeScript run on the server. NestJS is a framework built on Node.js that gives backend code a consistent structure. It supports TypeScript and JavaScript. Its common pieces include modules, controllers, and providers, plus components for validation, security, testing, and more.

## 2. The basic NestJS pieces

- A **module** groups related features and tells Nest what to create and connect.
- A **controller** receives requests and defines routes.
- A **provider** (often a service) holds reusable logic and can receive dependencies through injection.
- A **decorator** such as `@Controller()` or `@Get()` adds metadata Nest reads at startup.

A request to `GET /hello` can be routed to a controller method, which returns a value that Nest serializes as a response.

```ts
import { Controller, Get, Module } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';

@Controller('hello')
class HelloController {
  @Get()
  sayHello() {
    return { message: 'Hello from NestJS!' };
  }
}

@Module({ controllers: [HelloController] })
class AppModule {}

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
}
bootstrap();
```

This example assumes a Nest project with TypeScript decorators configured. Chapter 002 creates that project for you.

## 3. Why use a framework?

As an app grows, route logic, database calls, validation, and security can become tangled. Nest encourages clear boundaries. It can also make testing easier because dependencies can be replaced with test doubles. A framework does not automatically make an app secure or well-designed: developers still need to validate input, authorize access, handle errors, and choose good data models.

## 4. How to think about a request

A simple path is: request arrives → Nest matches a route → shared request components may run → controller method executes → provider performs application work → response is returned. Later chapters explain pipes, guards, interceptors, middleware, and exception filters in detail.

### Common beginner mistakes

- Putting all logic in a controller. Keep controllers small; move reusable rules into providers.
- Assuming TypeScript types validate network input. Types are removed at runtime, so use runtime validation.
- Treating a returned object as automatically saved to a database. Persistence must be implemented explicitly.

## Exercises

1. What is the main difference between a controller and a provider?
2. Who should decide whether a user may read private data: the browser or the backend?
3. What does a module do in a Nest application?

### Answers

1. A controller handles route/request boundaries; a provider contains reusable logic and dependencies.
2. The backend must enforce authorization. The browser can hide controls for usability, but that is not a security check.
3. It groups and registers related controllers and providers and describes how modules connect.

## Challenge: change the greeting

Modify the example so the controller route is `/welcome` and returns `{ message: 'Welcome, learner!' }`.

### Solution

```ts
@Controller('welcome')
class WelcomeController {
  @Get()
  sayWelcome() {
    return { message: 'Welcome, learner!' };
  }
}
```

With the controller prefix and an empty `@Get()`, the route is `GET /welcome`.

## Key takeaways

- NestJS structures Node.js backend applications.
- Modules group features, controllers handle routes, and providers hold reusable logic.
- Framework features help organize code, but validation and authorization remain application responsibilities.

## Further reading

- [NestJS Documentation](https://docs.nestjs.com/)
- [NestJS First Steps](https://docs.nestjs.com/first-steps)
