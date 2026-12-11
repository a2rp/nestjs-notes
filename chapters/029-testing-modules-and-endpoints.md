# Chapter 029: Testing Modules, Providers, and Endpoints

## Why test at different levels?

Unit tests check a class in isolation; integration tests check that related providers work together; end-to-end (e2e) tests exercise the running Nest application through HTTP. Each level catches different defects. A unit test is fast but cannot prove routing works; an e2e test is realistic but usually slower.

Nest projects commonly use Jest and `@nestjs/testing`. The generated starter often includes examples and an e2e setup. Check the project's configured test scripts rather than assuming every repository uses the same runner.

## Test a provider with a mock dependency

```ts
describe('TasksService', () => {
  let service: TasksService;
  const repository = { findAll: jest.fn(), create: jest.fn() };

  beforeEach(async () => {
    repository.findAll.mockReset();
    const moduleRef = await Test.createTestingModule({
      providers: [TasksService, { provide: TasksRepository, useValue: repository }],
    }).compile();
    service = moduleRef.get(TasksService);
  });

  it('returns tasks from the repository', async () => {
    const expected = [{ id: 't1', title: 'Learn Nest' }];
    repository.findAll.mockResolvedValue(expected);
    await expect(service.findAll()).resolves.toEqual(expected);
    expect(repository.findAll).toHaveBeenCalledTimes(1);
  });
});
```

Mock external boundaries such as email, payment, and remote APIs. Keep important business rules real in unit tests; mocking every internal method can make a test pass while the application is broken.

## End-to-end HTTP test

```ts
describe('Tasks API (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleRef.createNestApplication();
    await app.init();
  });

  afterAll(async () => app.close());

  it('rejects a task with a blank title', () =>
    request(app.getHttpServer())
      .post('/tasks')
      .send({ title: '' })
      .expect(400));
});
```

Use a test database or a controlled test module. Never point tests at production data. Reset state between tests so order does not affect results. If tests exercise database behavior, use the same database engine or a compatible test environment rather than relying on a mock for constraints and queries.

## What to assert

Assert observable behavior: status code, response shape, side effects, and authorization. Test both success and failure paths. For an owner-only route, test owner allowed, different user denied, and unauthenticated caller rejected. Avoid brittle assertions on private implementation details or exact framework-generated stack traces.

## Exercises and answers

1. **Which test type is best for a pure formatting helper?** Answer: A unit test.
2. **Why reset mocks between tests?** Answer: Call history and configured responses otherwise leak between cases and make results order-dependent.
3. **A unit test passes but route returns 404. Why?** Answer: The service test did not exercise module registration, controller routing, or HTTP setup; add an integration or e2e test.

## Challenge

Test a `POST /tasks` endpoint that validates a title and returns `201` for valid input.

### Example solution

Create an e2e test module with a test database or a test provider for persistence. Send `{ "title": "Read docs" }`, assert `201`, and check the returned record has an ID and title. Send `{ "title": " " }`, assert `400`, and verify no task was stored. Add an authorization test if creation requires a signed-in user.

## Key takeaways

- Use unit, integration, and e2e tests for different boundaries.
- Test outcomes and failure cases, not private implementation details.
- Isolate test data and external services.

## Further reading

- [NestJS testing](https://docs.nestjs.com/fundamentals/testing)
