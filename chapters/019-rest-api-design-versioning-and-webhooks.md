# Chapter 019: REST API Design, Versioning, and Webhooks

## What you will learn

Design predictable resource routes, choose HTTP status codes, version APIs deliberately, and receive webhooks safely.

## 1. Model routes around resources

Use nouns for resources and HTTP methods for operations:

```text
GET    /api/books         list books
GET    /api/books/:id     read one book
POST   /api/books         create a book
PATCH  /api/books/:id     update selected fields
DELETE /api/books/:id     delete a book
```

Choose response status codes intentionally: 200 for a successful read/update, 201 for creation, 204 for successful no-content deletion, 400 for invalid input, 401/403 for access problems, and 404 for a missing resource.

## 2. Keep response contracts consistent

Return a stable JSON shape and document whether list routes paginate. Do not reveal internal database errors. Use DTOs to validate input and map response fields. Decide whether absent optional fields are omitted or returned as null.

## 3. Version only when needed

API versioning can help support incompatible changes while clients migrate. It adds maintenance cost, so avoid creating versions for every small addition. Nest supports URI, header, media type, or custom versioning modes; choose one and document the contract.

```ts
app.enableVersioning({ type: VersioningType.URI });
```

A controller/method can then declare its version as configured in the application. Check the official docs and starter settings for exact behavior.

## 4. Webhooks are untrusted requests

Webhook endpoints must verify the provider's signature against the correct raw request bytes and a secret. Add replay protection when supported, validate timestamps, and make processing idempotent. A webhook retry should not duplicate a payment or order. Do not trust a payload just because it has JSON fields that look valid.

## 5. Keep changes backward compatible when possible

Adding an optional response field is often easier for clients than renaming/removing a field. Communicate deprecation timelines, monitor old-version use, and keep generated API docs current.

## Exercises

1. Which method is commonly used for a partial update?
2. What does API versioning help manage?
3. Why should webhook handlers be idempotent?

### Answers

1. `PATCH`.
2. Incompatible contract changes while clients migrate.
3. Providers retry deliveries; processing a duplicate must not repeat the business effect.

## Challenge: design a webhook endpoint

Plan `POST /webhooks/payments`. List the checks before fulfilling an order.

### Solution

Read the raw body as required by the provider, verify the signature and timestamp, reject invalid/replayed deliveries, validate event type and required fields, persist an idempotency/event key, then update the order once. Return the provider's expected status and log a request/event ID without leaking secrets.

## Key takeaways

- Predictable resource routes and status codes make APIs easier to use.
- Version breaking changes deliberately.
- Verify and deduplicate webhooks before applying business effects.

## Further reading

- [NestJS Versioning](https://docs.nestjs.com/techniques/versioning)
- [NestJS HTTP Module and Webhooks](https://docs.nestjs.com/techniques)
- [OWASP Webhook Security](https://cheatsheetseries.owasp.org/)
