# Chapter 037: HTTP Client, Email, and Internationalization

## Calling another HTTP service

Nest's `HttpModule` wraps Axios and exposes an injectable `HttpService`. Configure a base URL and timeouts centrally, validate remote responses at runtime, and handle errors at the integration boundary. A remote service's JSON is not trustworthy just because TypeScript has an interface for it.

```ts
@Module({
  imports: [HttpModule.register({
    baseURL: 'https://api.example.test',
    timeout: 3000,
  })],
  providers: [CatalogClient],
})
export class CatalogModule {}
```

```ts
@Injectable()
export class CatalogClient {
  constructor(private readonly http: HttpService) {}

  async findItem(id: string) {
    const response = await firstValueFrom(this.http.get(`/items/${encodeURIComponent(id)}`));
    return parseCatalogItem(response.data); // validate the remote shape
  }
}
```

Do not build URLs from untrusted input without validation; this can create server-side request forgery (SSRF). Use an allowlisted host, set timeouts, and avoid forwarding user-supplied headers automatically.

## Email delivery

Email delivery is often asynchronous. Queue a notification job, use a provider adapter, and store delivery status if the product needs it. Do not block a signup request on an email vendor unless immediate delivery is an explicit requirement. Use verified sender domains, templates with escaped user content, and unsubscribe/consent rules that match the application's purpose and applicable law.

Keep provider credentials in secret configuration. Avoid logging complete message bodies or recipient lists unnecessarily. Treat delivery as best effort unless the product has a retry and support workflow.

## Internationalization

Separate user-facing strings from business logic. Store timestamps as UTC instants and format them using the user's locale and time zone at the presentation boundary. Avoid assuming that dates, decimal separators, plural rules, or text direction are the same worldwide. Use a maintained i18n library if the app needs translated message catalogs; version and test those catalogs.

## Failure strategy

Map remote timeouts and 5xx responses into safe application errors, while preserving a correlation ID for diagnosis. Retry only suitable idempotent requests and only a bounded number of times. Distinguish a provider outage from a user validation error. Do not retry a payment creation request without an idempotency key.

## Exercises and answers

1. **Why validate an HTTP response at runtime?** Answer: The remote contract can drift, fail, or return unexpected data; TypeScript types disappear at runtime.
2. **Why queue a welcome email?** Answer: It avoids coupling signup latency and availability to the email provider.
3. **What is wrong with retrying every failed POST?** Answer: The first request may have succeeded while its response was lost, so repeating it can duplicate effects. Use idempotency where supported.

## Challenge

Build a client for a remote shipping estimate endpoint.

### Example solution

Configure a fixed allowlisted base URL and a short timeout, accept only validated destination fields, encode path values, validate the response schema, and convert remote timeouts into a safe retryable application error. Cache only if estimates can be stale and the policy is clear. Add a test for a valid response, malformed response, timeout, and remote 5xx. Never accept an arbitrary URL from the request body.

## Key takeaways

- External systems need timeouts, runtime validation, and failure handling.
- Email is usually a queued side effect.
- Format dates and strings for locale at the user-facing boundary.

## Further reading

- [NestJS HTTP module](https://docs.nestjs.com/techniques/http-module)
- [NestJS internationalization](https://docs.nestjs.com/techniques/i18n)
