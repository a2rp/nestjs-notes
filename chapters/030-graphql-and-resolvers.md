# Chapter 030: GraphQL and Resolvers

## GraphQL in a Nest application

GraphQL exposes a typed schema and lets a client request fields it needs. A query reads data, a mutation changes data, and a subscription streams updates. Nest can build a schema from TypeScript decorators (code-first) or from schema definition language files (schema-first). Use one style consistently for a service.

Install the Nest GraphQL integration, GraphQL driver, and a compatible GraphQL server package according to the current Nest documentation. The exact driver configuration depends on the chosen adapter and package versions.

## Code-first example

```ts
@ObjectType()
export class Task {
  @Field(() => ID) id: string;
  @Field() title: string;
  @Field() completed: boolean;
}

@InputType()
export class CreateTaskInput {
  @Field() title: string;
}
```

```ts
@Resolver(() => Task)
export class TasksResolver {
  constructor(private readonly tasks: TasksService) {}

  @Query(() => [Task])
  tasksList() {
    return this.tasks.findAll();
  }

  @Mutation(() => Task)
  createTask(@Args('input') input: CreateTaskInput) {
    return this.tasks.create(input);
  }
}
```

Register the resolver and service in a module, then configure `GraphQLModule` with the chosen driver. Resolver methods call application services just like REST controllers. Do not put all database and authorization logic directly into resolvers.

## Schema and API design

GraphQL's schema is the public contract. Declare nullable versus required fields deliberately. Use input object types for mutation input and validate them; schema types alone do not guarantee business rules. Add pagination for collections and limit query depth or complexity to reduce expensive requests. Apply authentication and resource-level authorization to resolvers or shared service methods.

GraphQL clients can request nested fields, which can cause the N+1 problem: one query loads a list and then one database call per item. Use batching/caching tools such as DataLoader when appropriate. Be careful to scope loaders per request when cached values depend on the current user.

Errors can reveal internal details. Return stable, safe error information and log the detailed failure on the server with a correlation ID. Decide how mutations handle partial success and retries.

## Query example

```graphql
query {
  tasksList {
    id
    title
    completed
  }
}
```

Clients choose fields, but server authorization still decides which records and fields the caller may access. Never assume that hiding a field in the frontend secures it.

## Exercises and answers

1. **What is the difference between a query and a mutation?** Answer: A query is for reading; a mutation represents a requested state change.
2. **What causes the N+1 problem?** Answer: A resolver makes an additional backend call for each parent result instead of batching or joining the needed data.
3. **Does GraphQL input typing replace validation?** Answer: No. Validate constraints such as title length, ownership, and business rules.

## Challenge

Design a mutation to mark a task complete, ensuring only its owner can update it.

### Example solution

Define a `completeTask(id: ID!): Task!` mutation and a resolver that passes the authenticated principal and ID to a service. The service loads the task, checks owner ID, updates it, and returns the result. Test missing ID, missing task, unauthorized owner, and successful update. Avoid fetching arbitrary user-owned records without that ownership condition in the query/update path.

## Key takeaways

- GraphQL defines a typed schema and field resolvers.
- Keep authorization and business rules in reusable application services.
- Plan validation, pagination, query cost, batching, and safe errors.

## Further reading

- [NestJS GraphQL](https://docs.nestjs.com/graphql/quick-start)
