# dotnet-api-test-kit

> A .NET framework that tests a running ASP.NET Core backend through its HTTP API against
> real infrastructure, for .NET backend developers and QA automation engineers.

**Status:** idea · **Updated:** 2026-12-18

## Goal

A developer writes a test that tells *what* to examine: the HTTP call, the response and
the state of the database. The framework does the technical work: it starts the
environment, waits until the API is ready, makes the test data, cleans up and reports.
One command (`dotnet test`) runs the full cycle locally and in CI.

## Problem

API integration tests find defects that unit tests do not find: DI configuration,
middleware and authorization, EF Core and SQL queries, transactions, API contract
mismatches and integration between services. But for each project a team must again
assemble Docker Compose, HTTP clients, fixtures, database checks, authentication and
cleanup. This work is slow, the result is different in each project, and the tests are
often flaky because the environment is not ready or the data is not isolated.

The tools exist (`WebApplicationFactory`, Testcontainers, Respawn, xUnit), but nothing
joins them into one developer experience for the test of a *deployed* backend.

## Users

| Group | Need | Main platform |
|-------|------|---------------|
| .NET backend developer | Make sure that an endpoint works with the real database before merge | local machine, IDE |
| QA automation engineer | Write API and DB scenarios without infrastructure code | local machine, CI |
| Team lead / DevOps | One command that runs the integration contour on each PR | GitHub Actions |

## Value

- The test describes the scenario, not the setup of HTTP, SQL, Docker and data.
- Real infrastructure: no mocks of the database.
- Business-level assertions: examine related entities, balances, statuses and
  invariants after an operation, not only `HTTP 201`.
- Built on xUnit and existing tools, so it is easy to adopt in a current test project.

## Concept of the test API

```csharp
public class OrderTests : BackendTest
{
    [Fact]
    public async Task CreateOrder_ShouldPersistOrder()
    {
        var customer = await Fixtures.Create<Customer>();

        var response = await Api
            .Post("/api/orders")
            .WithAuth(customer)
            .WithJson(new { CustomerId = customer.Id, Amount = 150 })
            .Send();

        response
            .ShouldHaveStatusCode(201)
            .ShouldMatchSchema("orders/create.json");

        await Database
            .Table("Orders")
            .ShouldContain(x => x.CustomerId == customer.Id && x.Amount == 150);
    }
}
```

This is a concept, not a final contract. The architect makes the real contract in the
plan of each feature.

## Modules

| Module | Responsibility |
|--------|----------------|
| Test Orchestrator | Docker Compose / Testcontainers, backend start, health check and readiness, migrations, shutdown |
| HTTP Testing Engine | Fluent requests, headers, auth, status, JSON Schema and business assertions |
| Fixture Engine | Data fixtures with dependencies, setup and teardown, seed data, data isolation |
| Database Assertions | SQL Server and PostgreSQL: records, relations, transaction state, cleanup |
| Reporting & Diagnostics | HTTP request/response logs, SQL diagnostics, container logs, timeline, HTML report |

## Test lifecycle

1. Build the backend image.
2. Start the database and the other dependencies.
3. Run the migrations and the base data.
4. Start the backend and wait for a successful health check.
5. Make the fixtures (through the API where possible; SQL to examine the state).
6. Run the tests: status, schema, business result, database state.
7. Clean up the data or remove the test database.
8. Write the report and stop the environment.

## Success metrics

| Metric | Formula | Target | Data source |
|--------|---------|--------|-------------|
| Time to first test | minutes from `dotnet add package` to a green test against a sample API | ≤ 15 min | onboarding test with the sample project |
| Flakiness | failed runs without code change / all runs | < 1 % | CI of the sample project |
| Adoption | NuGet downloads per month | to be set after v1 | nuget.org |

## Scope

**In scope:**
- ASP.NET Core backends tested through HTTP against real infrastructure.
- xUnit as the test runner.
- SQL Server first, PostgreSQL next.

**Out of scope:**
- A custom test runner (use xUnit).
- UI / browser E2E tests (see `playwright-e2e-kit`).
- Load and performance testing.
- Replacement of unit tests: do not test each branch of business logic through HTTP.

## Roadmap

| Version | Goal | Main features | Status |
|---------|------|---------------|--------|
| v0.1 (P0) | First green test against a real backend | Fluent HTTP client and assertions, Docker Compose orchestration, health checks, fixtures and lifecycle, SQL Server | planned |
| v0.2 (P1) | Contract and data confidence | JSON Schema validation, database assertions, auth helpers, HTML report | planned |
| v0.3 (P2) | Scale | Parallel execution and data isolation per worker, PostgreSQL, Redis and message brokers | planned |

## Principles

- Do not build what exists: compose xUnit, Testcontainers, Respawn, AJV-like schema
  validation, not replace them.
- Make fixtures through the API, examine the result in SQL.
- Each test run has its own data context. Parallel runs must not conflict.
- No mocks of the database in integration tests.
- One command for the full cycle, locally and in CI.

## Constraints

- **Platforms:** .NET 10 (current LTS), Docker on macOS, Linux and GitHub Actions runners.
- **Markets and languages:** open source, English docs.
- **Legal:** MIT license. Examine the licenses of the dependencies.
- **Budget and dates:** personal project, no budget.

## Open questions

| # | Question | Who decides | Date |
|---|----------|-------------|------|
| Q1 | Docker Compose, Testcontainers, or both as the orchestration backend for v0.1? | architect + owner | — |
| Q2 | Also support in-process mode (`WebApplicationFactory`) or only deployed backend? | owner | — |
| Q3 | Final package name (`DotnetApiTestKit` or other) — check NuGet availability | owner | — |
| Q4 | How do smart fixtures (`Create<Order>()` makes `Customer`, `Product`) find the dependency graph: attributes, conventions or a builder? | architect | — |

## Links

- Technical docs: [docs/tech/](docs/tech/README.md)
- Features: [docs/features/](docs/features/README.md)
