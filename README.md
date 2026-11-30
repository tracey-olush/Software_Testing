# Dispatch Manifest Hub


## Project Overview
Dispatch Manifest Hub is a REST API developed using Spring Boot for managing dispatch shipments. It provides 
functionality to register new shipments, retrieve individual shipment details, list shipments and delete existing shipments.


The application uses AWS S3 to archive raw shipment manifests and Amazon DynamoDB to store shipment metadata. It also 
integrates with an external tariff service to retrieve parcel pricing information during shipment registration.

## Tools
1. Java 21 
2. Spring Boot 
3. Maven 
4. AWS S3 
5. Amazon DynamoDB 
6. JUnit 5 
7. Mockito 
8. JaCoCo 
9. PIT (Pitest)
10. GitHub Actions 

Provided so you can develop and run locally without AWS: `SimulationTariffClient`,
`InMemoryManifestArchive`, `InMemoryShipmentRepository`, `ManifestReader` (parses and validates the
raw body), `ProblemReportAdvice`, `config/`, `dto/`, `model/`, `exception/`, the repository and client
interfaces, `application.yml`, `Dockerfile`, `docker-compose.yml` and
`http/dispatch-manifest-hub.http`.

## Run modes

- **Local, no Docker:** run with the `inmemory` profile and simulated tariffs —
  `./mvnw spring-boot:run -Dspring-boot.run.profiles=inmemory -Dspring-boot.run.arguments=--tariff-service.mode=simulation`.
  S3 and DynamoDB are replaced by in-memory maps.
- **Cloud (default, and what the marker uses):** any other profile — the real S3/DynamoDB repositories
  and the REST tariff client run against LocalStack and the reference tariff service
  (`docker compose up -d localstack aws-init tariff-service`). The bucket, the table and the tariff
  service are **pre-created** by the environment; your code never provisions them.

## Build, run, test

```bash
./mvnw clean package          # build + run tests

# Docker delivery format (single image — see the spec)
docker build -t ilp:cw2 .
docker save ilp:cw2 -o ilp_submission_image.tar
```

Run the API checks in `http/dispatch-manifest-hub.http` (IntelliJ HTTP Client) against the
running app.


How to read the output:

- **OK** — the step behaved exactly as the marker expects.
- **WARN** — the request worked, but a value differs from the spec sample; the line
  says what was missing. Understand every warning before you upload.
- **FAIL** — the marker's run would fail at this step; the script stops and prints
  the last container log lines.
- **`RESULT: PASSED`** — the `ilp_submission_image.tar` the script just wrote is
  marker-ready; that exact tar is the one that goes into your submission zip.

Notes:

- Run it from the project root (`pom.xml`, `Dockerfile`, `docker-compose.yml`); it
  needs Docker (with Compose v2), Maven (it uses `./mvnw` if present) and `curl` —
  on Windows use Git Bash or WSL.
- Host ports **4566** (LocalStack) and **8082** (tariff service) must be free;
  your own container gets a dynamic port, so 8080 may stay busy.
- The teardown runs `docker compose down` — it also stops a dev stack you had
  running in this project. Restart it afterwards with `docker compose up -d`.
- Safe to re-run any time: the container (`ilp-marker-test`) and the environment
  are removed on every exit. After `--keep`, stop them with
  `docker rm -f ilp-marker-test && docker compose down`.
- If the health step times out, look at `docker logs ilp-marker-test` — typical
  causes are LocalStack not reachable or the tariff service still starting.
