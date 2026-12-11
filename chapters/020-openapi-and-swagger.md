# Chapter 020: OpenAPI and Swagger Documentation

## What you will learn

Generate an OpenAPI document for a Nest API, describe DTOs and routes, and make docs useful without leaking private details.

## 1. What OpenAPI provides

OpenAPI is a machine-readable description of HTTP endpoints, inputs, outputs, and security schemes. A UI such as Swagger UI can render that document for developers. Accurate API docs reduce guesswork for frontend developers and external clients.

## 2. Install and set up the Nest integration

Install `@nestjs/swagger` and its supported peer dependencies according to the current Nest documentation. Then create the document during bootstrap:

```ts
const config = new DocumentBuilder()
  .setTitle('Books API')
  .setDescription('Create and browse books')
  .setVersion('1.0')
  .build();
const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('docs', app, document);
```

Open the configured `/docs` path in development. Do not expose an internal API schema publicly unless that is intended.

## 3. Describe routes and DTOs

Use decorators such as `@ApiTags()`, `@ApiOperation()`, `@ApiResponse()`, `@ApiProperty()`, and `@ApiBearerAuth()` to improve descriptions. DTO classes are useful because they have runtime metadata; TypeScript interfaces are erased. The Swagger plugin may infer some information, but review the generated schema.

## 4. Keep docs in sync

When route behavior, validation, or response fields change, update the DTO/decorators and inspect the generated OpenAPI document. Add a CI check or snapshot test if your API contract is important. A generated document is only as accurate as its source metadata.

## 5. Do not publish secrets in the spec

Document authentication requirements without embedding real tokens. Avoid internal hostnames, sensitive examples, and private schema fields. Serve the UI behind suitable access controls if the API is internal.

## Exercises

1. What problem does an OpenAPI document solve?
2. Why are DTO classes useful to Nest Swagger tooling?
3. Should a sample bearer token in documentation be a real credential?

### Answers

1. It describes the API contract in a machine-readable format and can power client tools/UI.
2. They provide runtime metadata that can be inspected.
3. No. Use a clearly fake placeholder.

## Challenge: document create-book endpoint

Add OpenAPI tags and operation summary to `POST /books`, document 201 and 400 responses, and describe the request DTO.

### Solution

```ts
@ApiTags('books')
@Controller('books')
export class BooksController {
  @Post()
  @ApiOperation({ summary: 'Create a book' })
  @ApiResponse({ status: 201, description: 'Book created' })
  @ApiResponse({ status: 400, description: 'Invalid request' })
  create(@Body() dto: CreateBookDto) { return this.booksService.create(dto); }
}
```

Add `@ApiProperty()` metadata to DTO fields if inference does not describe them accurately.

## Key takeaways

- OpenAPI documents endpoint contracts and enables interactive docs/tooling.
- DTOs and decorators supply metadata; review generated output.
- Do not expose real secrets or internal-only details in public docs.

## Further reading

- [NestJS OpenAPI](https://docs.nestjs.com/openapi/introduction)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
