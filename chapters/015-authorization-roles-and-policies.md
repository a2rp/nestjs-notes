# Chapter 015: Authorization, Roles, and Policies

## What you will learn

Use route metadata and guards for role checks, and enforce ownership rules for individual resources.

## 1. Roles are one authorization model

A role is a named set of permissions, such as `reader`, `editor`, or `admin`. Some apps need finer-grained policies such as “may edit this record if they own it.” Roles and resource policies can be combined.

## 2. Add role metadata

```ts
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

@Roles('admin', 'editor')
@Patch(':id')
updateBook() { /* ... */ }
```

A guard can read the metadata using Nest's `Reflector`, inspect the verified user from the request, and decide whether to proceed. Treat the role from a trusted server-side identity source, not a body field supplied by the client.

## 3. Check resource ownership

A route-level role does not necessarily prove a user owns a specific row/document. Scope reads and writes by both resource ID and owner ID:

```ts
const note = await this.notesRepository.findOne({
  where: { id: noteId, ownerId: currentUser.id },
});
if (!note) throw new NotFoundException();
```

Depending on your policy, return 404 for both nonexistent and inaccessible resources to avoid revealing their existence.

## 4. Default-deny protected actions

Define which routes are public and protect the rest consistently. Avoid a guard that accidentally allows access when metadata is missing unless that is the intended public-by-default policy. Write authorization tests for both allowed and denied cases.

## 5. Keep permissions maintainable

For larger systems, centralize policy checks or define permission abilities rather than scattering role string comparisons. Keep user identity, roles, and resource ownership decisions auditable.

## Exercises

1. Can a client safely set their own role during profile update?
2. Does an `editor` role automatically mean the user owns every book?
3. Why test both allowed and denied authorization cases?

### Answers

1. No. Role assignment is privileged server-side behavior.
2. No. Role and resource ownership are different checks.
3. To verify legitimate access works and unauthorized access is blocked.

## Challenge: owner-or-admin policy

Write a service rule that allows editing a note if the user is an admin or the note's owner. Query the note with an owner filter for ordinary users.

### Solution

```ts
async function findEditableNote(noteId: string, user: UserContext) {
  const filter = user.role === 'admin'
    ? { id: noteId }
    : { id: noteId, ownerId: user.id };
  const note = await repository.findOne({ where: filter });
  if (!note) throw new NotFoundException();
  return note;
}
```

The repository API may differ; the important property is that ownership is part of the query for non-admin users.

## Key takeaways

- Roles describe broad permissions; ownership checks apply to particular resources.
- Use trusted identity and default-deny for protected actions.
- Test authorization behavior at both route and data-access boundaries.

## Further reading

- [NestJS Authorization](https://docs.nestjs.com/security/authorization)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
