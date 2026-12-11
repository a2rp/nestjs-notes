# Chapter 023: Prisma and Choosing a Data Access Layer

## What you will learn

Connect Prisma to Nest through an injectable service, and compare common data access options without assuming one is best for every project.

## 1. What Prisma adds

Prisma uses a schema and generated client to query supported databases. A Nest `PrismaService` can encapsulate the client lifecycle and be injected into feature providers. Follow the current Prisma and Nest integration instructions because package setup and generator conventions change over time.

```ts
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() { await this.$connect(); }
  async onModuleDestroy() { await this.$disconnect(); }
}
```

Register it as a provider and export it from a database module if multiple features need it. Avoid creating a new client per request.

## 2. Keep query code in services

```ts
@Injectable()
export class BooksService {
  constructor(private readonly prisma: PrismaService) {}

  findAll() {
    return this.prisma.book.findMany({
      select: { id: true, title: true },
      orderBy: { title: 'asc' },
      take: 50,
    });
  }
}
```

Use `select` to return only fields needed by the endpoint. Validate inputs and enforce ownership in the `where` clause.

## 3. Choose a tool from project needs

- TypeORM: entity/repository patterns across supported SQL databases.
- Prisma: generated, strongly typed client based on a schema.
- Mongoose: ODM for MongoDB document models.
- Direct driver/other ORM: useful when its capabilities or performance fit better.

Compare migrations, transaction support, query patterns, team familiarity, database choice, and type-safety needs. A library does not remove the need to understand SQL or data modeling.

## 4. Test and manage migrations

Keep schema/migration files in source control, test migrations against representative data, and avoid destructive automatic production changes. Use separate test databases and close clients cleanly.

## Exercises

1. Why should a Prisma client not be instantiated per HTTP request?
2. Name two factors for choosing a data layer.
3. Does a generated typed client validate arbitrary HTTP JSON at runtime?

### Answers

1. It can create unnecessary connections and resource usage; reuse an application-scoped service.
2. Database type, migrations, transactions, query style, team skills, or type needs.
3. No. Validate untrusted request data at runtime.

## Challenge: owner-scoped list

Create a service query that returns at most 25 notes for the current user, sorted newest first, selecting only public fields.

### Solution

```ts
return this.prisma.note.findMany({
  where: { ownerId: currentUserId },
  orderBy: [{ createdAt: 'desc' }, { id: 'desc' }],
  take: 25,
  select: { id: true, title: true, createdAt: true },
});
```

Match field names and ordering syntax to your Prisma schema/version.

## Key takeaways

- Wrap the database client in a reusable Nest provider.
- Choose database tooling based on project constraints and team needs.
- Generated types do not replace request validation, authorization, or migration planning.

## Further reading

- [NestJS Database Techniques](https://docs.nestjs.com/techniques/database)
- [Prisma Documentation](https://www.prisma.io/docs)
