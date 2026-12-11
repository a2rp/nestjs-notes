# Chapter 039: Troubleshooting and Common Mistakes

## Start with a reproducible symptom

Write down the exact command or request, observed result, expected result, runtime and package versions, and the smallest reproduction. Read the full error and stack trace, but remove secrets before sharing logs. Change one thing at a time and verify with a test or request.

## Common NestJS problems

### `Nest can't resolve dependencies`

Check that the provider is listed in the module, the module is imported, and the dependency's module exports the provider. Verify injection tokens match exactly, especially for interfaces, symbols, and string tokens. A TypeScript interface is erased at runtime, so it cannot serve as a runtime token by itself.

### Route returns 404

Check the controller's `@Controller()` prefix, method decorator, global prefix, URI versioning, HTTP method, and module registration. Verify the running process loaded the code you edited. Use an HTTP client and inspect the exact URL.

### Validation appears to do nothing

Confirm the DTO is a class with runtime metadata, validation decorators are present, and a `ValidationPipe` is enabled. A plain interface is erased and cannot provide runtime validation. Confirm the installed `class-validator` and `class-transformer` packages and the actual incoming JSON.

### Database values are missing or stale

Check migrations, database connection, transaction boundaries, query filters, and serialization. Do not assume TypeScript types guarantee database columns or HTTP JSON shape. Confirm you are querying the same database environment that the app writes to.

### Tests pass alone but fail together

Look for shared state, mocks not reset, open handles, race conditions, or tests that depend on order. Isolate database records and close the Nest app, database pool, and worker after each suite.

## Debugging workflow

1. Reproduce locally with minimal inputs.
2. Locate the boundary: HTTP parsing, guard, pipe, controller, service, database, external API, or serialization.
3. Add a focused test or safe structured log at that boundary.
4. Check config and versions; avoid blindly reinstalling everything.
5. Fix the cause, run the relevant test, then run the full suite and build.
6. Remove temporary logs and record the lasting prevention as a test or documentation update.

## Exercises and answers

1. **A provider is implemented but cannot be injected. First checks?** Answer: Confirm it is registered in the module provider list and visible through the module import/export graph; check the token.
2. **DTO has TypeScript properties but invalid input passes. Why?** Answer: Types are erased at runtime; runtime decorators and an active validation pipe are required.
3. **A test suite hangs after assertions. Likely cause?** Answer: An open timer, connection, server, or worker was not closed; inspect open handles and add teardown.

## Challenge

An endpoint works locally but returns 401 in staging. Make a systematic checklist.

### Example solution

Compare the actual authorization header/cookie in staging without exposing its value; confirm issuer, audience, signing key configuration, token expiration, clock skew, HTTPS proxy behavior, and guard registration. Check that secrets are mounted under expected names and that the app restarted after secret rotation. Add a safe log for failure category and correlation ID, never log the token. Reproduce with an authorized test token and verify the staging identity provider configuration.

## Key takeaways

- Diagnose by boundary and reproduce the smallest failure.
- Check runtime metadata, module wiring, configuration, and versions.
- Convert fixed defects into regression tests.
