# Spring Web Services - REST API Comparison Project

A comprehensive Spring Boot project that demonstrates and benchmarks three different approaches to building REST web services:

1. **JAX-RS (Jersey)** - Standard Jakarta EE REST API implementation.
2. **Spring @RestController** - Native Spring MVC REST controllers.
3. **Spring Data REST** - Automatic REST API generation from repositories .

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Architecture Overview](#architecture-overview)
- [Quick Start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [Get the Source](#get-the-source)
  - [Database Setup](#database-setup)
  - [Generate Test Data](#generate-test-data)
  - [Build the Project](#build-the-project)
  - [Run the Application](#run-the-application)
  - [Monitoring Stack](#monitoring-stack)
- [API Endpoints](#api-endpoints)
  - [JAX-RS (Jersey)](#jax-rs-jersey)
  - [Spring @RestController](#spring-restcontroller)
  - [Spring Data REST](#spring-data-rest)
  - [Example Requests](#example-requests)
- [Configuration](#configuration)
- [Performance Benchmarks](#performance-benchmarks)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Recommendations](#recommendations)
- [Documentation & Resources](#documentation--resources)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Overview

The project runs three API implementations side by side against the same PostgreSQL database and provides tooling (load tests, monitoring dashboards, extensive reports) to compare their behaviour. It targets teams that want to evaluate the costs and benefits of each approach before committing to an implementation strategy.

## Features

- Three REST API stacks exposed simultaneously (`/api`, `/api-rest`, `/api-data-rest`).
- Full CRUD for `Item` and `Category` entities with relationships.
- SQL script to generate realistic datasets (2,000 categories and 100,000 items).
- JMeter scenarios for read-heavy, write-heavy, mixed, and large payload workloads.
- Monitoring stack based on Prometheus and Grafana with a prebuilt dashboard.
- 2,000+ line comparison report with architecture notes, benchmarks, and recommendations.

## Architecture Overview

### API Implementations

| Approach | Base Path | Configuration | Approx. Lines |
|----------|-----------|---------------|---------------|
| **JAX-RS (Jersey)** | `/api/*` | `spring.jersey.application-path=/api` | ~83 |
| **Spring @RestController** | `/api-rest/*` | Auto discovery | ~55 |
| **Spring Data REST** | `/api-data-rest/*` | `spring.data.rest.base-path=/api-data-rest` | ~6 |

### Platform Components

- Spring Boot application listening on port `8087`.
- PostgreSQL database (default port `5454` locally or `5455` via Docker Compose).
- Spring Data JPA and Hibernate for persistence.
- Prometheus (9090) and Grafana (3000) for metrics visualisation.

## Quick Start

### Prerequisites

- Java 17 or newer (tested with JDK 21).
- Maven 3.6 or newer.
- PostgreSQL 15 (local installation or Docker).
- Docker & Docker Compose (required for the monitoring stack).
- Apache JMeter (optional, for running the provided load tests).

### Get the Source

Download the project archive (for example via "Download ZIP"), extract it, and open a terminal inside the `spring-webservices` directory.

### Database Setup

#### Option A - Local PostgreSQL

1. Install PostgreSQL 15+.
2. Create the database and user:
   ```sql
   CREATE DATABASE jaxrs;
   CREATE USER postgres WITH PASSWORD '0000';
   GRANT ALL PRIVILEGES ON DATABASE jaxrs TO postgres;
   ```
3. Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5454/jaxrs
   ```

#### Option B - Docker PostgreSQL

1. Start the container:
   ```bash
   docker-compose up -d postgres
   ```
2. Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5455/jaxrs
   ```

### Generate Test Data

Populate the database with the provided dataset:

```bash
psql -h localhost -p 5454 -U postgres -d jaxrs -f data/generate-test-data.sql
```

Use port `5455` in the command if you rely on the Docker container.

This script creates 2,000 categories (CAT-00001 to CAT-02000) and 100,000 items (about 50 items per category).

### Build the Project

```bash
mvn clean install
```

### Run the Application

Start directly from Maven:

```bash
mvn spring-boot:run
```

Or run the packaged JAR:

```bash
mvn clean package
java -jar target/Jaxrs-0.0.1-SNAPSHOT.jar
```

Verify the application:

- Health check: <http://localhost:8087/actuator/health>
- Metrics: <http://localhost:8087/actuator/metrics>
- Prometheus scrape: <http://localhost:8087/actuator/prometheus>

Quick smoke tests:

```bash
curl http://localhost:8087/api/items?page=0&size=5
curl http://localhost:8087/api-rest/items?page=0&size=5
curl http://localhost:8087/api-data-rest/items?page=0&size=5
```

### Monitoring Stack

```bash
docker-compose up -d
```

This brings up PostgreSQL (5455), Prometheus (9090), and Grafana (3000).

- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000> (credentials `admin` / `admin`)
- Dashboard JSON: `data/grafana/dashboard/spring-boot-statistics.json`

Import the dashboard in Grafana via **Dashboards -> Import** and select Prometheus as the data source.

## API Endpoints

### JAX-RS (Jersey)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/items` | Paginated item list |
| GET | `/api/items?categoryId={id}` | Items filtered by category |
| GET | `/api/items/{id}` | Item by identifier |
| POST | `/api/items` | Create item (JSON or XML) |
| PUT | `/api/items/{id}` | Update item |
| DELETE | `/api/items/{id}` | Delete item |
| GET | `/api/categories` | Paginated category list |
| GET | `/api/categories/{id}` | Category by identifier |
| GET | `/api/categories/{id}/items` | Items in a category |
| POST | `/api/categories` | Create category |
| PUT | `/api/categories/{id}` | Update category |
| DELETE | `/api/categories/{id}` | Delete category |

Highlights: dual JSON and XML support, standard JAX-RS annotations, integration with Jersey filters.

### Spring @RestController

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api-rest/items` | Paginated item list |
| GET | `/api-rest/items?categoryId={id}` | Items filtered by category |
| GET | `/api-rest/items/{id}` | Item by identifier |
| POST | `/api-rest/items` | Create item |
| PUT | `/api-rest/items/{id}` | Update item |
| DELETE | `/api-rest/items/{id}` | Delete item |
| GET | `/api-rest/categories` | Paginated category list |
| GET | `/api-rest/categories/{id}` | Category by identifier |
| GET | `/api-rest/categories/{id}/items` | Items in a category |
| POST | `/api-rest/categories` | Create category |
| PUT | `/api-rest/categories/{id}` | Update category |
| DELETE | `/api-rest/categories/{id}` | Delete category |

Highlights: native Spring MVC pipeline, validation with `@Valid`, flexible exception handling with `@ControllerAdvice`.

### Spring Data REST

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api-data-rest/items` | Item collection (HAL) |
| GET | `/api-data-rest/items?page=0&size=10` | Pagination support |
| GET | `/api-data-rest/items?sort=price,asc` | Sorting |
| GET | `/api-data-rest/items/search/byCategory?categoryId={id}` | Derived finder |
| GET | `/api-data-rest/items/{id}` | Item resource (HAL) |
| POST | `/api-data-rest/items` | Create item |
| PUT | `/api-data-rest/items/{id}` | Replace item |
| PATCH | `/api-data-rest/items/{id}` | Partial update |
| DELETE | `/api-data-rest/items/{id}` | Delete item |
| GET | `/api-data-rest/categories` | Category collection |
| GET | `/api-data-rest/profile/items` | Repository metadata |

Highlights: HAL and HATEOAS responses, automatic paging, sorting, search, and projections.

### Example Requests

Create an item via JAX-RS:

```bash
curl -X POST http://localhost:8087/api/items \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "sku": "SKU-TEST-001",
    "name": "Test Item",
    "price": 99.99,
    "stock": 100,
    "category": {"id": 1}
  }'
```

Fetch paginated results through the REST controller:

```bash
curl http://localhost:8087/api-rest/items?page=0&size=20
```

Retrieve HAL output from Spring Data REST:

```bash
curl http://localhost:8087/api-data-rest/items?page=0&size=5
```

## Configuration

Edit `src/main/resources/application.properties` to suit your environment:

```properties
# Database configuration
spring.datasource.url=jdbc:postgresql://localhost:5454/jaxrs
spring.datasource.username=postgres
spring.datasource.password=0000

# Server
server.port=8087

# JAX-RS
spring.jersey.application-path=/api

# Spring Data REST
spring.data.rest.base-path=/api-data-rest
spring.data.rest.default-page-size=20
spring.data.rest.max-page-size=100

# Actuator / Prometheus
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.prometheus.enabled=true
```

Toggle implementations by commenting out the relevant section:

- Disable JAX-RS: `spring.jersey.application-path=/api`
- Disable Spring Data REST: `spring.data.rest.base-path=/api-data-rest` and related paging properties

## Performance Benchmarks

The project ships with four JMeter scenarios: heavy payload (HEAVY-body), join-filter, mixed CRUD, and read-heavy workloads. Each scenario was executed against the three API styles with metrics captured by Prometheus and Grafana.

Key takeaways:

- Spring @RestController offers the lowest latency and zero error rate in most scenarios.
- JAX-RS (Jersey) achieves the best throughput on mixed workloads and supports XML out of the box.
- Spring Data REST accelerates CRUD scaffolding but suffers under heavy relational operations.

For complete numbers, charts, and methodology see `RAPPORT_COMPARAISON_WEB_SERVICES.md` (performance tables have been moved there to keep this README concise).

## Project Structure

- `src/main/java/com/example/jaxrs` - Application sources for JAX-RS, REST controllers, entities, and repositories.
- `src/main/resources` - Configuration files including `application.properties`.
- `data/` - SQL scripts and Grafana dashboards.
- `jmeter/` - Load testing plans covering each scenario.
- `docker-compose.yaml` - Services for PostgreSQL, Prometheus, and Grafana.
- `DASHBOARD_NOTES.md` - Notes about Grafana panels and Prometheus queries.
- `RAPPORT_COMPARAISON_WEB_SERVICES.md` - In-depth comparison report.

## Technology Stack

**Core Frameworks**
- Spring Boot 3.5.7
- Spring Data JPA
- Spring MVC
- Spring Data REST

**REST and Serialization**
- Jersey (JAX-RS 3.1.1)
- Jakarta XML Binding (JAXB 4.0)

**Database**
- PostgreSQL 15
- HikariCP connection pool

**Monitoring**
- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana

**Testing and Tooling**
- Apache JMeter
- JUnit
- Maven
- Lombok

## Recommendations

### Spring @RestController - Best Overall Choice

Use when you need full control over endpoints, native Spring integration, and consistent performance. Offers the lowest CPU usage (5-11%), best latency, and zero errors in the measured scenarios.

### JAX-RS (Jersey) - Excellent Alternative

Choose when Jakarta EE compliance, native XML support, or deployment portability are priorities. Delivered the highest throughput in the mixed workload (317.8 RPS) and reliable PUT/DELETE semantics.

### Spring Data REST - Purpose-Built

Ideal for rapid CRUD exposure, HAL/HATEOAS requirements, or administrative APIs. Expect higher latency and elevated error rates under complex relational workloads; consider disabling for high-performance use cases.

## Documentation & Resources

- `RAPPORT_COMPARAISON_WEB_SERVICES.md` - Detailed architecture analysis, benchmark data, and migration guidance.
- `DASHBOARD_NOTES.md` - Grafana configuration notes and Prometheus query tips.
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- Jersey User Guide (available through the Eclipse EE4J documentation portal)
- [Spring Data REST Reference](https://docs.spring.io/spring-data/rest/docs/current/reference/html/)
- [Jakarta RESTful Web Services Specification](https://jakarta.ee/specifications/restful-ws/)

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

## License

This project is provided for educational and comparison purposes.

## Author

Name : LAARICHI SOHAIB

---

**Last Updated**: 2025  
**Version**: 1.0  
**Spring Boot Version**: 3.5.7  
**Java Version**: 17+
