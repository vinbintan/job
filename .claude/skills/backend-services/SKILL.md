---
name: backend-services
description: "Серверная часть сервисов: API, Node.js, Postgres/Supabase, миграции, обработка ошибок, деплой. Брать, когда проекту нужен бэкенд или база."
---

# Backend services

Read only the files that match the task. The rest cost context and add nothing.
Check the stack in the project first (package.json, pubspec.yaml, Xcode project).

| Task | File |
| --- | --- |
| REST endpoints, status codes, pagination | [api-design](references/api-design.md) |
| Node.js, Express, Next.js API routes | [backend-patterns](references/backend-patterns.md) |
| Postgres or Supabase schema, indexes, RLS | [postgres-patterns](references/postgres-patterns.md) |
| Changing an existing database schema | [database-migrations](references/database-migrations.md) |
| Error types, retries, user-facing messages | [error-handling](references/error-handling.md) |
| Docker, CI/CD, health checks, rollback | [deployment-patterns](references/deployment-patterns.md) |
