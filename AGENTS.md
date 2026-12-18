# AGENTS.md

Instructions for AI coding agents that work in this repository. `CLAUDE.md` imports
this file. Put all rules here, not in `CLAUDE.md`.

## What this repository is

`dotnet-api-test-kit` is an open-source .NET framework for integration tests of
ASP.NET Core backends through their HTTP API against real infrastructure (Docker,
SQL Server, PostgreSQL). [PRODUCT.md](PRODUCT.md) has the goal, the scope and the
roadmap. Read it before you plan a feature.

Status: no code yet. The first feature is v0.1 (P0) of the roadmap.

## Workflow

This repository uses the SDD harness of
[ai-workflow](https://github.com/YuraBerez/ai-workflow): the `sdd-orchestrator` skill
and its agents.

- Feature specs and plans: `docs/features/<feature-slug>/` (see
  [docs/features/README.md](docs/features/README.md)).
- Architecture, public API, configuration: `docs/tech/`.
- Decisions that are hard to reverse: ADRs in `docs/tech/adr/`.
- Runbooks for repeated failures: `docs/tech/runbooks/`.

## Stack

- .NET 10, C#, nullable reference types on, warnings as errors.
- xUnit is the test runner. Do not write a custom runner.
- Use existing libraries before new code: Testcontainers, Respawn, FluentAssertions-style
  assertions only if the license allows it (examine the license of each dependency;
  the project is MIT).

## Quality gate

Run before each commit and each PR. Examine the exit code of each command.

```sh
dotnet build -warnaserror
dotnet test
dotnet format --verify-no-changes
```

Integration tests of the kit itself need Docker. If Docker is not available, say so in
the PR; do not skip the tests silently.

Until the first `.sln` exists, the gate is empty.

## Rules

- The public API of the kit is a contract. A change to a public type is a breaking
  change: record it in `CHANGELOG.md` and in `docs/tech/api.md`.
- The tests of the kit run against a sample ASP.NET Core API in `samples/`, not
  against mocks.
- Each test run has its own data context. Parallel tests must not share data.
- Pin each GitHub Action to a commit hash with the version in a comment.
- Do not commit secrets or connection strings with real passwords. Test credentials
  for local containers are allowed in `docker-compose.test.yml` and samples only.
