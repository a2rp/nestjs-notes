# Chapter 022: MongoDB and Mongoose

## What you will learn

Connect a Nest feature to MongoDB using the official Nest Mongoose integration, define a schema/model, and inject the model into a service.

## 1. Install the integration

Install `@nestjs/mongoose`, `mongoose`, and the matching versions supported by your Nest project. Put the MongoDB URI in a secret/environment variable; do not commit it.

```ts
@Module({
  imports: [
    MongooseModule.forRoot(process.env.MONGODB_URI!),
    BooksModule,
  ],
})
export class AppModule {}
```

Validate `MONGODB_URI` at startup rather than relying on a non-null assertion in a production application.

## 2. Define a schema

```ts
@Schema({ timestamps: true })
export class Book {
  @Prop({ required: true, trim: true, maxlength: 120 })
  title: string;

  @Prop({ min: 1 })
  pages?: number;
}
export const BookSchema = SchemaFactory.createForClass(Book);
```

Register it in a feature module:

```ts
@Module({
  imports: [MongooseModule.forFeature([{ name: Book.name, schema: BookSchema }])],
  providers: [BooksService],
})
export class BooksModule {}
```

## 3. Inject the model

```ts
@Injectable()
export class BooksService {
  constructor(@InjectModel(Book.name) private readonly bookModel: Model<Book>) {}

  create(title: string) { return this.bookModel.create({ title }); }
  findAll() { return this.bookModel.find().select('title pages').lean().exec(); }
}
```

Use DTOs and authorization in the controller/service boundary. A schema is not an authorization system, and MongoDB may contain data written by other clients that do not use this schema.

## 4. Be deliberate with populate and indexes

Use references/populate when the related collection has an independent lifecycle; embed bounded data commonly read with the parent. Add indexes from real query patterns. A unique index enforces uniqueness in MongoDB; `unique: true` is not a normal Mongoose validator.

## Exercises

1. What does `MongooseModule.forFeature()` register?
2. Does defining a Nest/Mongoose schema prove every document in MongoDB follows it?
3. What should you use instead of passing an unvalidated request object to `create()`?

### Answers

1. Model/schema providers for the feature module.
2. No; other clients can write data outside this Mongoose schema.
3. A validated DTO and an explicit allowlist of properties.

## Challenge: create an article model

Create an `Article` schema with required trimmed title, optional body defaulting to empty text, and timestamps. Register and inject it, then write a service method to list the latest 10 articles.

### Solution

```ts
@Schema({ timestamps: true })
class Article {
  @Prop({ required: true, trim: true }) title: string;
  @Prop({ default: '' }) body: string;
}
const ArticleSchema = SchemaFactory.createForClass(Article);
```

Register it using `MongooseModule.forFeature()`. In the service, query `.find().sort({ createdAt: -1, _id: -1 }).limit(10).lean().exec()`.

## Key takeaways

- The Nest Mongoose package provides module registration and model injection.
- Keep credentials out of code and validate inputs with DTOs.
- Choose embedding/references and indexes based on access patterns.

## Further reading

- [NestJS MongoDB/Mongoose](https://docs.nestjs.com/techniques/mongodb)
- [Mongoose Guides](https://mongoosejs.com/docs/guides.html)
