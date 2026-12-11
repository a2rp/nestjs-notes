# Chapter 038: Capstone — Build a Task Management API

## Goal

Build a small API where users create projects and tasks, assign tasks, change status, and list work with pagination. The capstone combines modules, DTO validation, database access, authentication, authorization, tests, documentation, and deployment practices. Use your earlier chapter examples as building blocks rather than copying framework code without understanding it.

## Suggested data model

- `User`: ID, email, password hash, created timestamp.
- `Project`: ID, name, owner ID, created timestamp.
- `ProjectMember`: project ID, user ID, role.
- `Task`: ID, project ID, title, description, status, optional assignee ID, due date, timestamps.

Use foreign keys and indexes that match common queries. A project membership table makes shared access explicit. Never store a plaintext password.

## Build in stages

1. **Bootstrap:** create an app and configure environment validation, global prefix, and a health endpoint.
2. **Modules:** create `AuthModule`, `UsersModule`, `ProjectsModule`, and `TasksModule`; keep controllers thin and put rules in services.
3. **Validation:** define DTOs for signup, login, project creation, task creation, update, and list filters. Reject unknown or invalid fields according to the API policy.
4. **Persistence:** add migrations and repositories. Do not rely on automatic schema synchronization in production.
5. **Authentication:** hash passwords with an appropriate password hashing algorithm and issue short-lived access credentials. Keep secrets out of source control.
6. **Authorization:** every project and task query must enforce membership/ownership. Test access with a second user.
7. **API:** add create/list/get/update/delete routes, pagination, stable error responses, and versioning if needed.
8. **Tests:** cover service rules, validation, authorization, and important HTTP flows using isolated test data.
9. **Operations:** add structured logs, metrics, readiness/liveness, request limits, and a production build/container plan.

## Example service rule

```ts
async updateTask(userId: string, taskId: string, input: UpdateTaskDto) {
  const task = await this.tasksRepository.findVisibleToUser(taskId, userId);
  if (!task) throw new NotFoundException();

  Object.assign(task, input);
  return this.tasksRepository.save(task);
}
```

`findVisibleToUser` should apply project membership in the database query. Returning `404` for inaccessible and missing tasks can avoid revealing record existence; choose a consistent policy. Validate allowed status transitions and whether the user may change assignment.

## Example endpoint contract

```http
POST /api/v1/projects/p1/tasks
Authorization: Bearer <access-token>
Content-Type: application/json

{ "title": "Write the project outline", "status": "todo" }
```

Example successful response: `201 Created` with a task representation. A malformed title receives `400`; an unauthenticated caller receives `401`; an authenticated non-member receives the chosen safe denial response. Document the contract in OpenAPI.

## Exercises and answers

1. **Where should the membership check happen?** Answer: In the application/service or repository path that loads and mutates the resource, so all entry points enforce it.
2. **Why use database migrations?** Answer: They make schema changes reviewable, ordered, repeatable, and safer to deploy than implicit production synchronization.
3. **What should be tested for task updates?** Answer: Valid owner/member update, unauthorized user, nonexistent task, invalid status/transition, and invalid DTO.

## Challenge

Add pagination to `GET /projects/:projectId/tasks` without exposing another project's records.

### Example solution

Validate bounded `limit` and cursor values, verify the caller's project membership, and query tasks with both `projectId` and cursor conditions in the same repository query. Use a stable order such as `(createdAt, id)` and return `items` plus an opaque `nextCursor`. Test that a member sees only that project, a non-member cannot enumerate it, and repeated pages have no duplicates under the chosen consistency model.

## Completion checklist

- A fresh clone can install, configure, migrate, test, and run the project from documented commands.
- Secrets and local databases are excluded from Git.
- Inputs and authorization are enforced on every route.
- Tests cover success and failure cases; no production database is used by tests.
- API docs, health checks, logs, and recovery instructions are clear.

## Key takeaways

- A real application depends on consistent boundaries and access rules, not only controllers.
- Test unauthorized paths as carefully as successful paths.
- Operational documentation is part of a complete backend project.
