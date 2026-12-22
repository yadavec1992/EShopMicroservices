# EShop Microservices

An e-commerce microservices platform built with ASP.NET Core and PostgreSQL. The project currently contains a catalog service and shared building blocks for CQRS, validation, logging, and exception handling.

## Features

- Catalog product management through REST endpoints
- Create, read, update, and delete operations for products
- CQRS with MediatR
- FluentValidation request validation
- Structured logging and centralized exception handling
- PostgreSQL persistence with Marten
- Seed catalog data for development
- Docker Compose support

## Architecture

```text
eshop-microservices
├── src
│   ├── BuildingBlocks
│   │   └── BuildingBlocks
│   │       ├── CQRS
│   │       ├── Behaviors
│   │       └── Exceptions
│   └── Services
│       └── Catalog
│           └── Catalog.API
└── docker-compose.yml
```

## Technology Stack

- .NET 10
- ASP.NET Core Minimal APIs
- Carter
- MediatR
- FluentValidation
- Mapster
- Marten
- PostgreSQL
- Docker and Docker Compose

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) or Docker Engine with Compose

## Getting Started with Docker

From the repository root, start the catalog API and PostgreSQL:

```bash
docker compose up --build
```

The services are available at:

| Service | Address |
| --- | --- |
| Catalog API | http://localhost:8080 |
| PostgreSQL | localhost:5432 |

Stop the containers:

```bash
docker compose down
```

Remove the PostgreSQL volume as well:

```bash
docker compose down -v
```

## Run Locally

1. Start PostgreSQL and create a database named `catalogDb`.

2. Update `ConnectionStrings:Database` in `src/Services/Catalog/CatalogAPI/appsettings.json`, or provide it through an environment variable:

   ```bash
   export ConnectionStrings__Database="Host=localhost;Port=5432;Database=catalogDb;Username=postgres;Password=postgres"
   ```

3. Run the Catalog API:

   ```bash
   dotnet run --project src/Services/Catalog/CatalogAPI/Catalog.API.csproj
   ```

   The local HTTP launch profile uses `http://localhost:5000`.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/products` | Get all products |
| `GET` | `/products/{id}` | Get a product by ID |
| `GET` | `/products/category/{category}` | Get products by category |
| `POST` | `/products` | Create a product |
| `PUT` | `/products` | Update a product |
| `DELETE` | `/products/{id}` | Delete a product |

Example create request:

```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless Mouse",
    "category": ["Accessories", "Computers"],
    "description": "A compact wireless mouse.",
    "imageFile": "wireless-mouse.png",
    "price": 29.99
  }'
```

## Product Model

```json
{
  "id": "8f8c7f3b-7f6d-4c0a-9e4f-1c2a8b6d5e10",
  "name": "Wireless Noise-Cancelling Headphones",
  "category": ["Audio", "Electronics"],
  "description": "Over-ear wireless headphones.",
  "imageFile": "headphones.png",
  "price": 129.99
}
```

## Development Data

When the application runs with the `Development` environment, Marten initializes the catalog database with five sample products if the product collection is empty.

## Build and Test

Build the solution:

```bash
dotnet build eshop-microservices.slnx
```

Run the Catalog API:

```bash
dotnet run --project src/Services/Catalog/CatalogAPI/Catalog.API.csproj
```

## License

This project is licensed under the [MIT License](LICENSE).
