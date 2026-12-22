# Hermes

[![Hermes CI](https://github.com/mtomas03/Hermes/actions/workflows/hermes-ci.yml/badge.svg)](https://github.com/mtomas03/Hermes/actions/workflows/hermes-ci.yml)

**Hermes** is a distributed, one-to-one text messaging application developed as a project for the Distributed Systems course. It combines a Java desktop client with an event-driven backend to support authenticated conversations, real-time message exchange, offline recovery and persistent conversation history.

The project focuses on distributed-systems concerns such as asynchronous processing, replication, fault recovery, message ordering, idempotency and eventual consistency. It is an academic prototype and is **not hardened for production use**.

## Features

- **Registration and authentication** with username/password credentials and signed JWT access tokens.
- **User discovery** by username and private one-to-one conversations.
- **Real-time messaging** over STOMP on top of WebSocket while users are connected.
- **Offline message recovery**: messages sent to an offline recipient are stored and retrieved during the next synchronisation.
- **Local history and outbox** backed by SQLite. Pending messages are retained on the sender's device and can be submitted again after connectivity is restored.
- **Conversation ordering** based on per-conversation Lamport logical clocks, with the message identifier as a deterministic tie-breaker.
- **Duplicate-tolerant processing**: backend event processing is at-least-once, while conditional writes and identifier-based merges make message persistence idempotent.
- **Replicated application services**: Gateway and Worker instances can run in parallel; the message store is replicated across Cassandra nodes.

## Architecture

Hermes follows a client-server architecture. The desktop client communicates with the Gateway through HTTP/REST for request-response operations and STOMP over WebSocket for real-time communication. Inside the backend, Kafka decouples message acceptance from persistence and delivery.

```mermaid
flowchart LR
    subgraph Device["User device"]
        Client["Desktop client<br/>Swing + SQLite"]
    end

    Ingress["NGINX Ingress"]
    Gateway["Gateway replicas<br/>REST + STOMP/WebSocket"]
    Kafka[("Apache Kafka")]
    Worker["Worker replicas"]
    Postgres[("PostgreSQL<br/>accounts")]
    Redis[("Redis<br/>presence and routing")]
    Cassandra[("Apache Cassandra<br/>messages and conversations")]

    Client -->|HTTP / REST| Ingress
    Client <-->|STOMP over WebSocket| Ingress
    Ingress --> Gateway
    Gateway -->|Account operations| Postgres
    Gateway <-->|Presence and routing| Redis
    Gateway -->|Message and acknowledgement events| Kafka
    Kafka --> Worker
    Worker -->|Persist and update message state| Cassandra
    Worker <-->|Recipient and sender presence| Redis
    Worker -->|Delivery events| Kafka
    Kafka -->|Delivery events| Gateway
    Gateway -->|Real-time message push| Client
    Gateway -.->|Direct persistence fallback| Cassandra
```

### Backend components

| Component | Responsibility | Main technologies |
|---|---|---|
| **Client** | Desktop user interface, authentication flow, local conversations, message outbox, synchronisation and WebSocket session management. | Java 21, Swing, Spring Context, WebClient, Reactor Netty, Tyrus, SQLite |
| **Gateway** | Single backend entry point; REST API, authentication and authorisation, STOMP sessions, presence registration, message validation and event publishing. | Spring Boot, Spring Security, Spring Web, Spring WebSocket, Kafka, PostgreSQL, Cassandra, Redis |
| **Worker** | Asynchronous event consumption, idempotent message persistence, delivery routing and acknowledgement processing. | Spring Boot, Spring for Apache Kafka, Cassandra, Redis |
| **Infrastructure** | Event transport, account storage, replicated message storage, transient presence and external traffic routing. | Kafka, PostgreSQL, Cassandra, Redis, Kubernetes, NGINX Ingress |

The Gateway and Worker use a Ports-and-Adapters style separation between application/domain logic and infrastructure adapters. The desktop client follows an MVC structure.

### Message processing and consistency

1. The client creates a message, assigns its identifier and logical timestamp, and stores it locally as pending.
2. The Gateway validates the request and publishes a `message-created` event to Kafka. If Kafka is unavailable but Cassandra is reachable, the Gateway can persist the message directly as a fallback.
3. A Worker consumes the event, stores the message and conversation membership in Cassandra, checks the recipient's presence in Redis and publishes a delivery event when the recipient is online.
4. The recipient's Gateway pushes the message to the active client session. The recipient acknowledges the message after its local SQLite write succeeds.
5. The acknowledgement is processed asynchronously and updates the persisted delivery state. Offline recipients recover stored messages through conversation synchronisation.

The system uses **at-least-once event processing**, not exactly-once delivery. Duplicate events and retries are handled through conditional inserts, forward-only state transitions and client-side de-duplication by message identifier. Message histories converge through synchronisation; message ordering is based on Lamport timestamps rather than wall-clock time.

## Technology stack

- **Language and build:** Java 21, Gradle (Kotlin DSL).
- **Desktop application:** Java Swing, Spring Context, Spring WebFlux `WebClient`, Reactor Netty, Spring WebSocket, Tyrus and SQLite JDBC.
- **Backend services:** Spring Boot 3.2.5, Spring Security, Spring Web, Spring Data JPA, Spring Data Cassandra and Spring Data Redis.
- **Messaging:** Apache Kafka and Spring for Apache Kafka.
- **Databases:** PostgreSQL for accounts, Apache Cassandra for messages and conversation membership, Redis for transient presence/routing, SQLite for client-side data.
- **Deployment:** Docker, Kubernetes, Minikube, Kustomize and NGINX Ingress.
- **Testing:** JUnit 5, Mockito, Spring Boot Test, Reactor Test and JaCoCo.

## Repository layout

```text
.
├── client/                 # Desktop client (Swing + SQLite)
├── server/
│   ├── gateway/            # REST and WebSocket entry point
│   ├── worker/             # Asynchronous event processing
│   └── db/schema.cql       # Cassandra keyspace and table definitions
├── e2e/                    # End-to-end tests for a running deployment
├── k8s/                    # Kubernetes manifests and deployment scripts
├── docs/
│   ├── report/             # Project report (PDF and LaTeX source)
│   └── slides.pdf          # Project presentation
├── build.gradle.kts        # Root Gradle configuration
└── settings.gradle.kts     # Gradle multi-project configuration
```

## Requirements

For building and running the unit tests:

- JDK 21
- Bash-compatible shell

For the local Kubernetes deployment and end-to-end tests:

- Docker
- Minikube
- `kubectl`
- JDK 21
- Bash-compatible shell

The deployment script starts Minikube with 4 CPUs and 10 GB of memory when it needs to create the cluster. Adjust the script or start Minikube with suitable resources before deployment if your machine cannot provide them.

## Build and run

### Run unit tests

From the repository root:

```bash
./gradlew test
```

The root Gradle configuration also generates JaCoCo reports for the test tasks. HTML reports are written under each module's `build/reports/jacoco/` directory.

### Deploy the backend locally

The repository provides a Minikube deployment workflow that builds the Gateway and Worker images, applies the Kubernetes manifests and initialises the Cassandra schema.

```bash
./k8s/scripts/deploy.sh
```

The script enables the NGINX Ingress addon and prints the Minikube IP at the end. Add that address to your operating system's hosts file:

```text
<MINIKUBE_IP> hermes.local
```

For example, on Linux or macOS edit `/etc/hosts`; on Windows edit `C:\Windows\System32\drivers\etc\hosts`. The deployment's default client endpoints are:

- HTTP: `http://hermes.local/`
- WebSocket: `ws://hermes.local/ws`

On environments where the Ingress endpoint requires a tunnel, run `minikube tunnel` in a separate terminal and follow the address instructions for your Minikube driver.

Useful deployment commands:

```bash
./k8s/scripts/status.sh       # inspect Hermes resources
./k8s/scripts/undeploy.sh     # remove the deployed resources
```

### Run the desktop client

After the backend is deployed and `hermes.local` resolves to the Minikube Ingress, start the desktop application:

```bash
./gradlew :client:bootRun
```

The client endpoint and local database settings can be changed in `client/src/main/resources/application.properties`.

### Run end-to-end tests

The `e2eTest` task targets a running Kubernetes deployment. Deploy Hermes first and make sure `hermes.local` resolves correctly, then run:

```bash
./gradlew e2eTest
```

The default test endpoints are `http://hermes.local` and `ws://hermes.local/ws`, with namespace `hermes-namespace`. They can be overridden with Gradle system properties:

```bash
./gradlew e2eTest \
  -Dhermes.e2e.baseUrl=http://hermes.local \
  -Dhermes.e2e.wsUrl=ws://hermes.local/ws \
  -Dhermes.e2e.namespace=hermes-namespace \
  -Dhermes.e2e.timeoutSeconds=60
```

The end-to-end suite exercises normal messaging workflows, authentication and conversation authorisation, ordering and idempotency, multi-replica behaviour, and recovery from selected infrastructure failures.

## API overview

The Gateway exposes the following HTTP endpoints:

| Method | Path | Authentication | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Public | Register an account. |
| `POST` | `/api/v1/auth/login` | Public | Authenticate and obtain a JWT. |
| `GET` | `/api/v1/users/search?username={username}` | Required | Search a registered user by username. |
| `GET` | `/api/v1/conversations` | Required | List the authenticated user's conversations. |
| `GET` | `/api/v1/sync/{conversationId}` | Required | Retrieve the full history of a conversation the user participates in. |

The real-time STOMP endpoint is `/ws`.

| Direction | Destination | Description |
|---|---|---|
| Client → Gateway | `/app/chat.sendMessage` | Submit a message. |
| Client → Gateway | `/app/chat.ack` | Acknowledge a message after local persistence. |
| Gateway → Client | `/user/queue/messages` | Push an incoming message. |
| Gateway → Client | `/user/queue/acks` | Notify the sender that the backend accepted the submitted message. |
| Gateway → Client | `/user/queue/errors` | Report a command or validation error. |
| Gateway → Client | `/user/queue/system` | Send a system control notification, including a reconnect/synchronise request. |

All HTTP bodies, STOMP payloads and Kafka event values use JSON.

## Configuration

The client defaults are defined in `client/src/main/resources/application.properties`. In particular, `hermes.server.base-url` and `hermes.server.ws-url` select the Gateway endpoints, while `hermes.client.db-path` selects the local SQLite database file.

The Gateway and Worker read infrastructure settings from environment variables. The main variables include:

- **PostgreSQL:** `POSTGRES_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.
- **Cassandra:** `CASSANDRA_HOST`, `CASSANDRA_PORT`, `CASSANDRA_DC`.
- **Redis:** `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`.
- **Kafka:** `KAFKA_SERVERS`, `KAFKA_TOPIC_CREATED`, `KAFKA_TOPIC_ACK`, `KAFKA_TOPIC_DELIVERY`.
- **Gateway/JWT:** `JWT_SECRET`, `JWT_EXPIRATION_MS`, `GATEWAY_ID`, `HB_CHECK_MS`, `PRESENCE_TTL`.

Kubernetes values are supplied through the ConfigMap and Secret manifests under `k8s/`. The checked-in Secret contains development values: replace them with securely managed values before using any environment beyond a local demonstration, and do not commit real credentials or signing keys.

## CI

The GitHub Actions workflow in `.github/workflows/hermes-ci.yml` runs on pushes and pull requests targeting `main` or `develop`, and can also be started manually. It executes unit tests first and, if they pass, provisions Minikube, deploys Hermes and runs the end-to-end suite.

## Known limitations and security notes

Hermes is a distributed-systems prototype. The current implementation has important limitations:

- **No end-to-end encryption or TLS.** Message payloads and network traffic are not encrypted by the application. Do not use real credentials or sensitive conversations.
- **Not every infrastructure component is replicated.** Cassandra is configured with three nodes and quorum consistency, but Kafka, PostgreSQL and Redis are single instances in the supplied deployment. The local Minikube cluster also runs on one machine, so it does not protect against host failure.
- **No immediate sender notification for recipient acknowledgement.** The recipient's acknowledgement updates the backend state, but the sender learns the acknowledged state on a subsequent synchronisation rather than through a dedicated live status event.
- **WebSocket connection-establishment recovery is incomplete.** Failures during the initial WebSocket connection do not always enter the client's automatic reconnection flow.
- **Development credentials are present in the Kubernetes Secret manifest.** They must not be reused for a public or production deployment.

The project therefore demonstrates selected replication, recovery and consistency techniques, but it does not provide production-grade security or high availability across independent hosts.

## Documentation

- [Project report (PDF)](docs/report/hermes-report.pdf)
- [Project report source (LaTeX)](docs/report/hermes-report.tex)
- [Project presentation](docs/slides.pdf)
- [Kubernetes deployment notes](k8s/README.md)

## License

This project is distributed under the [MIT License](LICENSE).
