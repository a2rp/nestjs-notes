# Chapter 021: Database Fundamentals and TypeORM

## What you will learn

Connect a Nest feature to a SQL database with TypeORM, define an entity, and use an injected repository for data access.

## 1. Keep database work out of the controller

A controller should handle HTTP input and call a provider. The provider can use a repository to query data. This separation makes route behavior and data behavior easier to test.

## 2. Install and configure TypeORM

Install `@nestjs/typeorm`, `typeorm`, and the database driver for your chosen database. Register configuration in a module; use environment variables rather than committing credentials.

```ts
@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'postgres',
      url: process.env.DATABASE_URL,
      autoLoadEntities: true,
      synchronize: false,
    }),
    BooksModule,
  ],
})
export class AppModule {}
```

For production, do not casually enable schema synchronization. Use reviewed migrations so schema changes are controlled and repeatable.

## 3. Define an entity and repository

```ts
@Entity()
export class Book {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ length: 120 })
  title: string;
}
```

Register the entity in its feature module:

```ts
@Module({
  imports: [TypeOrmModule.forFeature([Book])],
  providers: [BooksService],
})
export class BooksModule {}
```

Inject the repository:

```ts
@Injectable()
export class BooksService {
  constructor(@InjectRepository(Book) private readonly books: Repository<Book>) {}
  findAll() { return this.books.find(); }
  findOne(id: string) { return this.books.findOneBy({ id }); }
}
```

Exact APIs can differ across TypeORM versions; use the documentation matching your installed release.

## 4. Validate and map writes

Do not accept entity fields blindly from a request. Validate a DTO, construct allowed fields, and use transactions when a multi-step operation must be atomic. Keep database error mapping out of route response details.

## Exercises

1. Why should production migrations be preferred over blind schema synchronization?
2. Which Nest integration registers repositories for a feature module?
3. Should an API pass the entire request body into `repository.save()`?

### Answers

1. Migrations make schema changes reviewed and repeatable across environments.
2. `TypeOrmModule.forFeature([...])`.
3. No. Validate and map only allowed fields to avoid mass assignment.

## Challenge: find books by title

Add a provider method that searches a repository for a title and a controller route that returns the results. Validate query length before searching.

### Solution outline

Use a service method with the injected `Repository<Book>`, build a query using TypeORM's query builder with a bound parameter (not a raw string concatenated into SQL), and call it from a controller after checking the input. Return only safe response fields.

## Key takeaways

- Register database providers through feature modules.
- Keep controllers thin and inject repositories through providers.
- Use DTO validation and migrations; never trust a request body as an entity.

## Further reading

- [NestJS Database Integration](https://docs.nestjs.com/techniques/database)
- [TypeORM Documentation](https://typeorm.io/)
