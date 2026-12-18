# dotnet-api-test-kit

Integration testing for ASP.NET Core backends: call the real HTTP API, against real
infrastructure in Docker, and assert the response *and* the database state — with
one `dotnet test`.

> Status: idea / design. No package is published yet. See [PRODUCT.md](PRODUCT.md)
> for the goal, the scope and the roadmap.

## Concept

```csharp
var customer = await Fixtures.Create<Customer>();

var response = await Api.Post("/api/orders")
    .WithAuth(customer)
    .WithJson(new { CustomerId = customer.Id, Amount = 150 })
    .Send();

response.ShouldHaveStatusCode(201).ShouldMatchSchema("orders/create.json");

await Database.Table("Orders")
    .ShouldContain(x => x.CustomerId == customer.Id && x.Amount == 150);
```

## Docs

- [PRODUCT.md](PRODUCT.md) — goal, users, scope, roadmap
- [docs/tech/](docs/tech/README.md) — architecture, API, configuration, ADRs
- [docs/features/](docs/features/README.md) — feature specs and plans

## License

[MIT](LICENSE)
