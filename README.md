# ReadingPal

ReadingPal is a library management system for catalogue discovery, membership management, reservations, borrowing, returns and in-app notifications. A React single-page application communicates with four ASP.NET Core microservices through REST APIs. The services own separate MySQL databases and use Apache Kafka for asynchronous catalogue and lending events.

**Deployment status:** the application was previously deployed to Azure. The Azure infrastructure is currently offline. This README describes the implementation on `develop` and the available local development environment.

## Features

- **Members:** registration, sign-in, profile management, catalogue search and filtering, author pages, curated lists, favourites, reservations, cancellation of pending reservations, borrowing history and unpaid fines.
- **Administrators:** membership approval, rejection and revocation, catalogue and author/genre/list management, reservation approval or rejection, returns and borrowing history.
- **Lending:** 14-day loans, copy availability checks, retry-safe checkout and return operations, and a fine of LKR 10 per overdue calendar day.
- **Notifications:** reservation updates, returns, recorded fines, due-date reminders, relevant catalogue changes, unread counts, read history and individual or bulk read actions for members and administrators.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, React Router, Axios, Lucide |
| Backend | ASP.NET Core Web API (.NET 10), Entity Framework Core, Pomelo MySQL provider, JWT bearer authentication, BCrypt, OpenAPI/Swagger UI |
| Data and messaging | MySQL 8.4, Apache Kafka 4.1.2 (KRaft locally), Confluent.Kafka |
| Delivery | Docker, Docker Compose, GitHub Actions, GitHub Container Registry (GHCR) |
| Previous Azure hosting | App Service, Static Web Apps, Container Instances, Azure Database for MySQL Flexible Server, Application Insights |
| Testing | xUnit, Moq, EF Core InMemory, ASP.NET Core WebApplicationFactory, Selenium WebDriver, JMeter, Stryker.NET (contribution branch) |

## Architecture

```mermaid
flowchart LR
    Browser["Member / administrator"]
    Web["React SPA"]
    Browser --> Web
    Web -->|REST / JWT| User["User Service"]
    Web -->|REST / JWT| Inventory["Inventory Service"]
    Web -->|REST / JWT| Lending["Lending Service"]
    Web -->|REST / JWT| Notification["Notification Service"]

    Lending -->|Membership and user lookup| User
    Lending -->|Availability, checkout, return| Inventory
    Notification -->|Customer name lookup| User
    Notification -->|Book title lookup| Inventory

    subgraph Data["MySQL server - separate databases"]
        UDB[("User DB")]
        IDB[("Inventory DB")]
        LDB[("Lending DB")]
        NDB[("Notification DB")]
    end
    User --> UDB
    Inventory --> IDB
    Lending --> LDB
    Notification --> NDB

    Inventory -. Catalogue events .-> Kafka["Apache Kafka"]
    Lending -. Lending outbox events .-> Kafka
    Kafka -. Consume events .-> Notification
```

Solid arrows represent synchronous calls and database access. Dashed arrows represent asynchronous Kafka messages. The frontend uses four configurable service base URLs in [api.ts](frontend/src/config/api.ts). Each backend validates JWTs and enforces its own role restrictions where required.

### Service responsibilities

| Service | API responsibilities | Default local database | Local HTTP port |
| --- | --- | --- | --- |
| [User](services/user-service/) | Authentication, member profiles, approval and administrative access management | `ReadingPal_auth` | 5000 |
| [Inventory](services/inventory-service/) | Books, genres, authors, curated lists, favourites, search, availability and checkout records | `ReadingPal_inventory` | 5001 |
| [Lending](services/lending-service/) | Reservations, checkout/return coordination, loan history, fines and event outbox | `ReadingPal_lending` | 5148 |
| [Notification](services/notification-service/) | Member/admin notifications, read tracking and projected reservation/book-deletion state | `ReadingPal_notification` | 5003 |

Each service has an EF Core DbContext and migrations. Locally, the root Compose file starts one MySQL container with a persistent volume. The MySQL initializer creates the User database, and `db-init` creates the other service databases and grants the application account access. Azure previously used one MySQL Flexible Server with separate databases configured through each service's connection string.

### Communication and reliability

Lending checks member approval with User Service and reads book availability from Inventory over HTTP. Admin checkout and return requests update Inventory copies using reservation-specific operations. User and book details are resolved through REST when displaying reservations and notifications. Lending fails closed when membership cannot be verified, and Notification falls back to IDs when display-name or title lookups fail.

| Publisher | Kafka topics |
| --- | --- |
| Inventory | `book-created`, `book-updated`, `book-deleted` |
| Lending | `reservation-created`, `reservation-accepted`, `reservation-cancelled`, `book-returned`, `fine-recorded`, `book-due-soon`, `reservation-snapshot` |

The Notification background consumer subscribes to all ten topics. It records notifications and their related state, commits offsets after handling messages and retries storage failures. Event IDs and database constraints help prevent duplicate notifications. Lending persists reservation events in a transactional outbox and a background worker retries unpublished events. Due-date reminders and reservation snapshots are also generated by Lending background workers.

### Current limitations

- The frontend connects directly to the services. There is no API gateway or centralized rate limiter.
- Inventory persists catalogue changes before publishing to Kafka. A broker failure can leave a saved change without its corresponding event. Lending's outbox provides retryable event delivery for its own operations. Inventory copy updates use REST.
- Local Kafka uses a single broker, replication factor one, plaintext connections and disabled automatic topic creation. The previous Azure broker also used a public plaintext listener without SASL authentication and lacked persistent broker storage. These configurations have limited security and availability.
- Each service exposes `/health`, which returns a simple application response. It does not verify MySQL or Kafka readiness. Swagger UI is available at `/swagger`.
- Loan renewals and fine payment are outside the implemented lending workflow. Development configuration includes demo credentials and must be overridden for other environments.

## Local development

Prerequisites: Docker Desktop or Docker Engine with Compose and Linux containers, Node.js 22 (a Vite-compatible recent 22.x release), npm and .NET SDK 10 for host-side backend development/tests. Run the following PowerShell commands from the repository root.

1. Prepare local configuration.

   ```powershell
   if (!(Test-Path .env)) { Copy-Item .env.example .env }
   if (!(Test-Path frontend/.env)) { Copy-Item frontend/.env.example frontend/.env }
   ```

   Set local-only database credentials and a shared JWT signing key of at least 32 bytes in the root `.env` (`JWT_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE`). Keep `MYSQL_DATABASE` and `USER_DB_NAME` aligned. Configure a synthetic development administrator using the User Service's `AdminCredentials` settings or local Compose environment overrides. Use the four local service URLs in `frontend/.env`, adjusting them if ports change. The frontend has historical remote URL defaults for User and Inventory, so explicit local configuration is important while Azure is offline.

2. Start Kafka before the application stack. The separate Compose project creates the external `readingpal-events` network and initializes all ten topics.

   ```powershell
   docker compose -f infrastructure/kafka/docker-compose.yml up -d
   docker compose -f infrastructure/kafka/docker-compose.yml wait kafka-init
   docker compose up -d --build
   docker compose ps
   ```

   Kafka is reachable from containers at `kafka:19092` and from the host at `localhost:9092`. Add `--profile tools` to the Kafka Compose command to include the optional Kafka UI at `http://localhost:8085`. The root Compose stack contains all four APIs, MySQL and database initialization. Each service runs its migrations at startup.

3. Start the frontend.

   ```powershell
   cd frontend
   npm ci
   npm run dev
   ```

   Open `http://localhost:5173`. Check each service's `/swagger` and container logs if startup fails. Register a synthetic member and approve that account with the configured local administrator before exercising reservations.

4. Stop the stacks from the repository root when finished.

   ```powershell
   docker compose down
   docker compose -f infrastructure/kafka/docker-compose.yml --profile tools down
   ```

   Named volumes preserve local databases and Kafka data between runs. Use disposable test data and keep environment files out of version control.

## CI/CD and previous Azure deployment

The four backend Dockerfiles use multi-stage .NET SDK and ASP.NET runtime builds. User and Inventory build from the repository root, while Lending and Notification use their service directories. Each service publishes container port 8080.

| Workflow | Configured behaviour |
| --- | --- |
| [CI](.github/workflows/ci.yml) | Compose validation, .NET build/tests, frontend lint/build, User image build and Selenium job. |
| [Inventory CI](.github/workflows/ci_inventry.yml), [Lending CI](.github/workflows/ci_lending.yml), [Notification CI](.github/workflows/ci_notification.yml) | Service-specific builds, xUnit tests and Docker image builds. CI builds do not publish images. |
| [ASE testing](.github/workflows/ase-testing.yml) | Discovers assignment suite adapters, runs connected suites and uploads available test artifacts. |
| [User CD](.github/workflows/cd.yml), [Inventory CD](.github/workflows/cd_inventry.yml), [Lending CD](.github/workflows/cd_lending.yml), [Notification CD](.github/workflows/cd_notification.yml) | Configured to run after successful CI for pushes to `main`, build and publish commit-tagged images to GHCR, then deploy to Azure App Service using publish profiles. Inventory, Lending and Notification also allow manual dispatch. |
| [Static Web Apps CI/CD](.github/workflows/azure-static-web-apps-polite-water-0c0e68a00.yml) | Configured to build/deploy the React frontend on main pushes and handle pull-request deployments. |

```mermaid
flowchart TD
    Change["Push / pull request to develop or main"] --> CI["General and service CI"]
    Change --> ASE["ASE suite discovery and tests"]
    CI --> Checks["Build, lint, tests and local image builds"]
    ASE --> Results["Test reports and artifacts"]
    Checks --> Main{"Successful CI on main push?"}
    Main -->|Yes| CD["Backend CD configuration"]
    CD --> GHCR["Commit-tagged images in GHCR"]
    GHCR --> App["Azure App Service (previous deployment)"]
    Change -->|Main push or PR| SWA["Static Web Apps workflow"]
    SWA --> Site["Azure Static Web Apps (previous deployment)"]
```

The previously deployed Azure architecture hosted the four containerized APIs on App Service, the SPA on Static Web Apps, Kafka in Azure Container Instances and service databases on Azure Database for MySQL Flexible Server. All four APIs include Application Insights integration, enabled when telemetry configuration is supplied. Azure resources are offline. Repository workflows retain deployment triggers and configuration, so avoid triggering deployment or manually dispatching CD while offline. The repository does not establish a dedicated staging environment.

## Testing

| Test suite | Scope and status |
| --- | --- |
| Service xUnit projects | `tests/*Service.Tests` covers User, Inventory, Lending and Notification logic. |
| Lending integration | `tests/LendingService.IntegrationTests` exercises the real HTTP/JWT pipeline using an in-memory database and fake service/Kafka boundaries. |
| Selenium | User, Inventory and Lending browser test projects are in `tests/`. The broader four-service E2E suite and its results are on `E2E-Testing-ASE`. |
| ASE unit testing | Four xUnit/Moq projects in `tests/ASE Assignment/Unit Testing (xUnit-Moq)/`; connected to shared CI. |
| JMeter | Lending load plan and retained report, plus the four-service local load suite in `tests/ASE Assignment/Load Testing (Jmeter)/`. |
| Mutation testing | Stryker.NET configuration, reports and runner on `Mutation-Testing-ASE`; integration into shared CI is pending. |

Run existing unit/integration tests locally with `dotnet test <project-path>`. For the four assignment unit-test projects, use PowerShell 7:

```powershell
pwsh -NoProfile -File "tests/ASE Assignment/scripts/Invoke-AseTests.ps1" -Suite Unit
```

See the [ASE testing guide](tests/ASE%20Assignment/README.md) for setup, team contributions and commands. Selenium and JMeter require a running local application and synthetic fixtures. The shared workflow reports missing suite adapters as pending. In this checkout only the ASE unit suite is connected, even though the local JMeter implementation is present. General CI also has a non-blocking Selenium step and shell-based project discovery that needs to account for paths containing spaces.

### Recorded results

Local verification on 22 December 2026 at develop commit `6ecfba8` using .NET SDK 10.0.401 (Release): all 120 ASE xUnit/Moq cases passed (User 20, Inventory 23, Lending 38, Notification 39), with zero failures or skipped tests. Restore/build reported NuGet vulnerability advisories and EF Core assembly-version conflicts. The Docker Compose configurations were checked without launching the stack.

The following historical results are retained in the repository or contribution branches. They describe those test runs. Selenium, mutation and load tests were not rerun for this README update.

| Suite | Recorded results |
| --- | --- |
| Four-service Selenium (18 Oct 2026, `E2E-Testing-ASE`) | Initial run: 197 passed, 1 failed. Rerun after the member-revocation URL fix: 198 passed. |
| Stryker.NET (18 Oct 2026, `Mutation-Testing-ASE`) | User 49.06%, Inventory 62.34%, Lending 51.82%, Notification 57.25% mutation scores. |
| Lending JMeter (29–30 Sep 2026 snapshot) | 502 requests, 0 errors, mean response time 88 ms. |

Sources: [ASE unit results](tests/ASE%20Assignment/Unit%20Testing%20%28xUnit-Moq%29/README.md), the contribution branches' recorded reports, and [Lending QA results](docs/testing/lending-test-results.md) / [JMeter report](tests/jmeter-results/report/index.html). Load test metrics describe the recorded test scenario, and mutation scores measure detected mutations.

## Repository structure

```text
ReadingPal/
├── .github/workflows/       CI, CD and ASE testing
├── services/
│   ├── user-service/
│   ├── inventory-service/
│   ├── lending-service/
│   └── notification-service/
├── frontend/               React and TypeScript SPA
├── infrastructure/
│   ├── kafka/              KRaft Compose and topic initialization
│   └── mysql/              Database initialization
├── tests/                  Service tests, Selenium, JMeter and ASE suites
├── docs/                   Developer guides and historical QA/deployment records
├── deploy/                 Deployment notes
├── docker-compose.yml      Local APIs and MySQL
└── .env.example            Local environment template
```

Development integrates through `develop` and uses reviewed pull requests into `main`. Feature branches normally start from `develop` and use Jira issue keys where applicable (for example, `feature/YRP-199-reserve-a-book`).

Additional reference material: [Lending developer guide](docs/lending-service.md), [local Kafka configuration](infrastructure/kafka/README.md), [deployment history](docs/deployment.md), [ASE load testing guide](tests/ASE%20Assignment/Load%20Testing%20%28Jmeter%29/README.md). Older deployment and Kafka documents contain historical infrastructure status and setup details.
