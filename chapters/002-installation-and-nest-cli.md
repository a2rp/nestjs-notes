# Chapter 002: Install Node.js and the Nest CLI

## What you will learn

Check your tools, scaffold a Nest application, run it locally, and understand the generated scripts.

## 1. Install and check Node.js

Nest runs on Node.js. Install a Node.js release supported by the Nest version you plan to use. Then open a terminal and check:

```bash
node --version
npm --version
```

If either command is not found, install Node.js and reopen the terminal so its executable path is refreshed. `npm` installs the project packages declared in `package.json`.

## 2. Create a project with the Nest CLI

The Nest CLI scaffolds the starter files and offers generators for common pieces.

```bash
npm install --global @nestjs/cli
nest --version
nest new hello-nest
cd hello-nest
```

The CLI asks which package manager to use. Choose one installed on your machine, such as npm. For a team project, use one package manager consistently and commit its lockfile. Avoid installing a global tool if your organization prefers `npx`/package-managed tooling; follow your project's conventions.

## 3. Start the app

```bash
npm run start
```

For development with file watching, the generated project commonly provides:

```bash
npm run start:dev
```

Open the local URL printed by the app, usually `http://localhost:3000/`. Stop the process with Ctrl+C. If the port is already in use, stop the other process or configure a different port.

## 4. Know the generated files

- `src/main.ts`: application entry point; creates and starts the Nest application.
- `src/app.module.ts`: root module.
- `src/app.controller.ts`: starter HTTP routes.
- `src/app.service.ts`: starter provider logic.
- `package.json`: scripts and dependency declarations.
- `tsconfig.json`: TypeScript compiler settings.

Read the files instead of deleting them immediately. The starter is a working example of how pieces connect.

## 5. Use CLI generators

From inside the project, try:

```bash
nest generate module books
nest generate controller books
nest generate service books
```

The short form `nest g service books` is also common. Generators can create files and update module registrations. Review the changes before relying on them, especially in a custom project structure.

## Exercises

1. Which file typically starts a Nest app?
2. What is the role of `package.json`?
3. What command runs the starter app in development mode in the generated project?

### Answers

1. `src/main.ts`.
2. It records project metadata, dependency declarations, and scripts.
3. Typically `npm run start:dev`; check the generated scripts because templates can change.

## Challenge: scaffold a catalog service

Create a project named `book-catalog`, run it, and generate a `books` module, controller, and service. List the generated files and identify which one handles HTTP routes.

### Example answer

Commands: `nest new book-catalog`, `cd book-catalog`, `npm run start:dev`, then `nest g module books`, `nest g controller books`, `nest g service books`. The generated `books.controller.ts` contains routes; the service provides reusable logic.

## Key takeaways

- Check Node.js and npm before scaffolding.
- The Nest CLI generates a runnable structure and useful components.
- Review scripts and generated files; use the package manager and versions your project supports.

## Further reading

- [NestJS First Steps](https://docs.nestjs.com/first-steps)
- [Nest CLI](https://docs.nestjs.com/cli/overview)
- [Node.js downloads](https://nodejs.org/en/download)
