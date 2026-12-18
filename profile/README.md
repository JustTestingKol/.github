# JustTestingKol

This organization contains open-source repositories used as controlled test fixtures for StackRails ingestion and knowledge-graph extraction.

The repositories are grouped by the type and scale of ingestion they are intended to exercise.

Original pipelines of each repo are conserved because they can be useful

## General ingestion fixtures

These repositories are useful for baseline ingestion, source indexing, framework detection, and comparing small projects with larger application graphs.

### Small or focused repositories

- [httpx](https://github.com/JustTestingKol/httpx) — compact Python project for focused, small-ingestion tests.
- [werkzeug](https://github.com/JustTestingKol/werkzeug) — focused Python library for module, class, and API extraction.
- [vue-core](https://github.com/JustTestingKol/vue-core) — focused TypeScript/Vue codebase for frontend and package-structure ingestion.

### Larger application repositories

- [flask](https://github.com/JustTestingKol/flask) — larger, established Python project for grouped ingestion and framework-level extraction.
- [pytest](https://github.com/JustTestingKol/pytest) — larger Python project for broad source indexing, test discovery, and dependency-graph exercises.

## ORM ingestion fixtures

These repositories are dedicated to ORM schema extraction, relationship discovery, primary-key detection, migration correlation, and graph reconciliation.

- [spring-petclinic](https://github.com/JustTestingKol/spring-petclinic) — JPA/Hibernate entity ingestion baseline.
- [postmill-app](https://github.com/JustTestingKol/postmill-app) — Prisma schema and PostgreSQL migration ingestion in a monorepo.
- [novu](https://github.com/JustTestingKol/novu) — Mongoose schemas, nested fields, indexes, virtuals, and plugins.
- [typeorm](https://github.com/JustTestingKol/typeorm) — TypeORM decorators, entities, relations, migrations, and parser edge cases.
- [saleor](https://github.com/JustTestingKol/saleor) — large Django model and migration graph for scale and reconciliation testing.

## Testing guidance

Use the general fixtures for ingestion smoke tests and graph-size comparisons. Use the ORM fixtures when validating model discovery, fields, primary keys, relationships, indexes, source locations, idempotency, and stale-entity cleanup.

These repositories are test inputs only. Do not treat them as production application dependencies or as a source of runtime data.
