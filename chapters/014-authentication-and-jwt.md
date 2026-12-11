# Chapter 014: Authentication and JWT

## What you will learn

Understand authentication versus authorization, protect credentials, and outline a bearer-token flow in NestJS.

## 1. Authentication proves identity

Authentication answers “who is making this request?” Authorization answers “what may this identity do?” A login route verifies a username/password, then issues a signed credential. Protected requests present that credential, commonly as `Authorization: Bearer <token>`.

Nest can integrate with Passport strategies and JWT libraries. Install and configure packages that match your Nest version. Never invent your own cryptographic token format.

## 2. Validate a login safely

- Find the account by a normalized identifier.
- Compare the password with a secure password hash using a dedicated password-hashing library.
- Return a generic failure message so attackers cannot easily enumerate accounts.
- Never store or log plaintext passwords.

A Nest controller should delegate the check to an authentication provider and return only safe fields plus the token response.

## 3. JWTs are signed, not automatically encrypted

A JSON Web Token is typically signed so the server can detect tampering. Its payload may be readable by anyone holding it. Do not place secrets or sensitive personal data in a token. Keep expiration short enough for your use case, use secure signing keys from a secret manager, and plan key rotation and revocation.

## 4. Guard a protected route

A JWT strategy verifies signature and claims, then attaches a trusted user context. An auth guard ensures the strategy ran before the controller.

```ts
@UseGuards(AuthGuard('jwt'))
@Get('me')
getProfile(@Req() request: AuthenticatedRequest) {
  return { id: request.user.id, email: request.user.email };
}
```

The exact Passport setup is package-specific. The example omits secrets/configuration on purpose. Validate issuer, audience, expiry, and algorithm according to your security design.

## 5. Token storage and transport

Use HTTPS in deployed environments. Browser storage choices have tradeoffs: cookies need correct `HttpOnly`, `Secure`, and `SameSite` settings and CSRF consideration; JavaScript-readable storage can be exposed by XSS. Choose based on client architecture and threat model.

## Exercises

1. Does a typical signed JWT hide its payload from the token holder?
2. What is the difference between 401 and 403?
3. Name one reason to avoid putting a secret in a token payload.

### Answers

1. No. Signing protects integrity, not confidentiality.
2. 401 means valid authentication is missing/failed; 403 means identity is known but permission is insufficient.
3. Anyone who obtains the token can generally decode its payload.

## Challenge: sketch a login flow

Write steps for registration, login, and a protected `GET /profile` route. Include password hashing, token verification, and safe response fields.

### Solution

Registration validates input, hashes the password, stores the hash, and returns safe profile fields. Login verifies the password against the hash, issues a short-lived signed token, and returns it according to the chosen client strategy. A JWT guard verifies token signature/claims, attaches a user ID, and the route returns only approved profile fields.

## Key takeaways

- Authentication verifies identity; authorization determines permissions.
- Signed tokens are not necessarily encrypted.
- Protect passwords, signing keys, token transport, and token payload contents.

## Further reading

- [NestJS Authentication](https://docs.nestjs.com/security/authentication)
- [NestJS Authorization](https://docs.nestjs.com/security/authorization)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
