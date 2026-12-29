# Vet API

REST API for a veterinary clinic system, originally built as a final undergraduate project (TCC) and now containerized with Docker.

The API manages clients, animals, veterinarians, appointments, treatments and medications.

## Tech stack

- Java 8
- Spring Boot 2.0.3 (Spring Web, Spring Data JPA)
- PostgreSQL 16
- Maven
- Docker and Docker Compose

## Running with Docker Compose

Requirements: Docker Desktop (or Docker Engine with the Compose plugin).

```bash
docker compose up --build
```

This builds the application image with a multi-stage Dockerfile (Maven build stage, slim JRE runtime running as a non-root user), starts PostgreSQL as a separate service with a healthcheck and a persistent volume, and exposes the API at:

```text
http://localhost:8080
```

Example:

```bash
curl http://localhost:8080/clientes
```

To stop everything:

```bash
docker compose down
```

Database credentials default to local development values and can be overridden with the `POSTGRES_DB`, `POSTGRES_USER` and `POSTGRES_PASSWORD` environment variables. The datasource is injected into the application through environment variables, so no credentials live in the source code.

## Main endpoints

| Resource | Base path |
| --- | --- |
| Clients | `/clientes` |
| Animals | `/animais` |
| Veterinarians | `/veterinarios` |
| Appointments | `/consultas` |
| Treatments | `/tratamentos` |
| Medications | `/medicacoes` |
| Medicines | `/medicamentos` |
| Species | `/especies` |
| Subspecies | `/subespecies` |

Each resource supports the standard CRUD operations (`GET`, `POST`, `PUT`, `DELETE`), and clients can also be looked up by CPF (`/clientes/cpf/{cpf}`) or by name (`/clientes/nome/{nome}`).

## Related projects

- [vet-app-java](https://github.com/renanzinth1/vet-app-java) — Android client (Java)
- [vet-app-kotlin](https://github.com/renanzinth1/vet-app-kotlin) — Android client (Kotlin)

## Roadmap

- [x] Containerize the API and database with Docker Compose
- [ ] Upgrade Java 8 to 17 and Spring Boot 2.0 to the 3.x line
- [ ] Add automated tests and CI with GitHub Actions
- [ ] Deploy to AWS
