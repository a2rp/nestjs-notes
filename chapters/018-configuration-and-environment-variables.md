# Chapter 018: Configuration and Environment Variables

## What you will learn

Load environment configuration, validate required settings, and keep credentials out of source control.

## 1. Environment variables separate configuration from code

A database URL, signing key, and port vary by environment. Do not hard-code secrets in source files or commit `.env` files containing credentials. Use the hosting platform's secret manager in deployed environments.

```text
# .env.example — safe placeholder only
PORT=3000
DATABASE_URL=postgres://user:password@localhost:5432/app
```

`.env.example` documents variable names; it must not contain real production credentials. Add `.env` to `.gitignore`.

## 2. Use Nest ConfigModule

Install the config package used by Nest:

```bash
npm install @nestjs/config
```

Register it in the root module:

```ts
@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })],
})
export class AppModule {}
```

Inject `ConfigService` where needed:

```ts
@Injectable()
export class DatabaseService {
  constructor(private readonly config: ConfigService) {}

  getDatabaseUrl() {
    return this.config.getOrThrow<string>('DATABASE_URL');
  }
}
```

Use a schema/validation function to fail startup when required variables are missing or malformed. Do not scatter unchecked `process.env` reads throughout business logic.

## 3. Configuration is not a secret store by itself

Environment variables are a way to provide settings. Protect how they are stored, injected, accessed, and logged. Do not print secret config in startup logs. Keep development, test, and production values distinct.

## 4. Set safe defaults only for non-secrets

A default port can be reasonable; a default JWT secret is not. Missing critical secrets should cause startup failure rather than silently using a weak fallback.

## Exercises

1. Should `.env` with database credentials be committed?
2. Why validate configuration at startup?
3. Is `ConfigService` itself a secret manager?

### Answers

1. No; exclude it and use environment/secret management.
2. To detect bad settings before requests are served.
3. No. It reads configuration; secure storage and access are the platform/operator's responsibility.

## Challenge: validate startup configuration

Require `DATABASE_URL` and a numeric `PORT` from 1 to 65535. Fail during startup if either is invalid, and never log the database URL.

### Solution outline

Configure `ConfigModule.forRoot({ validate: (env) => { /* validate and return env */ } })` using a runtime validation library or explicit checks. Convert `PORT` to a number after validating its range; throw a clear message naming the missing key without printing secret values.

## Key takeaways

- Separate environment settings from source code.
- Validate required configuration at startup.
- Treat environment variables as sensitive inputs; do not log secrets.

## Further reading

- [NestJS Configuration](https://docs.nestjs.com/techniques/configuration)
