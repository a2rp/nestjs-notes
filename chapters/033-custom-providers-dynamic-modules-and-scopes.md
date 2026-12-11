# Chapter 033: Custom Providers, Dynamic Modules, and Scopes

## Provider tokens

Nest's dependency injection container can construct classes, but sometimes a dependency is a value, factory result, or implementation selected by configuration. A provider token identifies what a consumer injects.

```ts
export const CLOCK = Symbol('CLOCK');

@Module({
  providers: [
    { provide: CLOCK, useValue: { now: () => new Date() } },
    ReportService,
  ],
  exports: [ReportService],
})
export class ReportsModule {}

@Injectable()
export class ReportService {
  constructor(@Inject(CLOCK) private readonly clock: { now(): Date }) {}
}
```

`useClass` maps a token to a class; `useValue` supplies a value; `useFactory` builds a value from injected dependencies; `useExisting` aliases another provider. Prefer a clear token over magic strings and keep interfaces near their token definitions.

## Factory providers

```ts
{
  provide: 'REPORT_OPTIONS',
  useFactory: (config: ConfigService) => ({
    timezone: config.get<string>('REPORT_TIMEZONE', 'UTC'),
  }),
  inject: [ConfigService],
}
```

Factories can be asynchronous when initialization must await a resource. Be deliberate with expensive startup work and clean up clients through lifecycle hooks. Never place credentials in source code.

## Dynamic modules

A dynamic module accepts options and returns a module definition. This is useful when a reusable package needs a caller's endpoint, feature set, or injection token. Nest modules commonly expose `register()` for local configuration or `forRoot()` / `forRootAsync()` for shared application configuration; follow the API a library provides.

```ts
@Module({})
export class StorageModule {
  static register(options: StorageOptions): DynamicModule {
    return {
      module: StorageModule,
      providers: [{ provide: STORAGE_OPTIONS, useValue: options }, StorageService],
      exports: [StorageService],
    };
  }
}
```

Validate options and avoid exporting internal tokens unless consumers need them. A global module can reduce imports but hides dependency relationships; use it sparingly.

## Provider scopes

Singleton is the default and is appropriate for most services. Request-scoped providers are created per request and can increase overhead or affect the scope of dependent providers. Transient providers create instances when injected. Do not use request scope just to pass a user ID through the app; explicit method parameters or request context patterns may be clearer.

## Exercises and answers

1. **When use `useValue`?** Answer: For a configuration object, constant, or simple mock implementation.
2. **Why is request scope not the default?** Answer: It adds instance creation and can propagate scope through the dependency graph, adding runtime cost and complexity.
3. **What should a configurable library validate?** Answer: Required options, supported values, and meaningful combinations before serving requests.

## Challenge

Create an injectable clock that can be replaced in tests.

### Example solution

Define a `CLOCK` symbol and a small `Clock` interface. Register a production provider with `useValue: { now: () => new Date() }`, inject it with `@Inject(CLOCK)`, and override that token in the test module with a fixed date. Assertions then remain deterministic and need no wall-clock sleeps.

## Key takeaways

- Provider tokens let Nest inject values and alternate implementations.
- Dynamic modules package reusable configuration.
- Keep singleton as the norm and choose other scopes intentionally.

## Further reading

- [NestJS custom providers](https://docs.nestjs.com/fundamentals/custom-providers)
- [NestJS dynamic modules](https://docs.nestjs.com/fundamentals/dynamic-modules)
- [NestJS injection scopes](https://docs.nestjs.com/fundamentals/injection-scopes)
