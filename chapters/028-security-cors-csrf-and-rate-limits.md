# Chapter 028: Security, CORS, CSRF, and Rate Limits

## Security starts with boundaries

Security is a set of layers: validate inputs, authenticate callers, authorize each action, protect secrets, limit resource use, update dependencies, and log events safely. A guard that checks a token does not prove the caller may edit every record; authorization must also check ownership or policy.

## CORS

Cross-Origin Resource Sharing (CORS) is a browser rule governing whether JavaScript from one origin may read responses from another. It is not authentication and does not stop curl, mobile apps, or malicious servers from making requests.

```ts
const app = await NestFactory.create(AppModule);
app.enableCors({
  origin: ['https://app.example.com'],
  methods: ['GET', 'POST', 'PATCH', 'DELETE'],
  credentials: true,
});
```

When cookies are sent with `credentials: true`, configure explicit trusted origins; wildcard origin `*` cannot be combined with credentialed browser requests. Avoid reflecting arbitrary origins. Set CORS based on deployment configuration.

## CSRF and cookies

Cross-Site Request Forgery (CSRF) is relevant when browsers automatically attach credentials such as cookies. Use `Secure`, `HttpOnly`, and suitable `SameSite` cookie attributes, and apply a CSRF token or another framework-appropriate defense for state-changing requests. CORS alone is not a CSRF defense. Bearer tokens explicitly attached by application code have a different CSRF exposure, but can create XSS risks if stored carelessly.

## Validation, headers, and rate limits

Use DTO validation for external input, parameterized database queries, and output encoding appropriate to the context. Configure security headers with a maintained package compatible with the selected HTTP adapter. Rate-limit login, password reset, and expensive operations; consider limits by user and IP, behind correctly configured trusted proxies. A distributed service should use a shared rate-limit store rather than process-local counters.

```ts
// Example shape; install and configure the matching Nest throttler version.
@Throttle({ default: { limit: 10, ttl: 60_000 } })
@Post('login')
login(@Body() dto: LoginDto) {
  return this.authService.login(dto);
}
```

Read the installed throttler version's documentation: decorator shapes and TTL units can vary by major release. Return generic authentication errors where detailed messages would reveal account existence. Add lockout or progressive delays carefully to avoid denial-of-service against legitimate users.

## Secrets and production checks

Do not commit `.env` secrets or print tokens/passwords in logs. Rotate leaked credentials, use a secret manager in deployed environments, and grant each service only needed permissions. Use HTTPS, set request/body limits, disable verbose stack traces in production, and patch dependencies. Security-sensitive actions should be auditable without recording the secret itself.

## Exercises and answers

1. **Does CORS stop a command-line attacker?** Answer: No. CORS is enforced by browsers; APIs still need authentication, authorization, and validation.
2. **Why is `origin: '*'` unsafe with cookies?** Answer: Credentialed browser CORS requires an explicit allowed origin. Wildcard access also grants any website read access to public responses.
3. **A route checks for a valid JWT. Is that enough to edit `/users/123`?** Answer: No. Check whether the authenticated principal may modify user 123.

## Challenge

Propose protections for a login endpoint that uses an HttpOnly cookie.

### Example solution

Require HTTPS; set `Secure`, `HttpOnly`, and an appropriate `SameSite` value; use an explicit CORS allowlist; apply CSRF protection if the cookie is sent cross-site or the application flow needs it; rate-limit by IP and account key; validate input; avoid account-enumeration messages; and never log passwords or cookie values. Test browser behavior and reverse-proxy configuration.

## Key takeaways

- CORS is not access control.
- Cookie-based authentication needs CSRF-aware design.
- Validate, authorize, rate-limit, protect secrets, and configure production boundaries.

## Further reading

- [NestJS security](https://docs.nestjs.com/security/authentication)
- [NestJS rate limiting](https://docs.nestjs.com/security/rate-limiting)
- [NestJS CORS](https://docs.nestjs.com/security/cors)
