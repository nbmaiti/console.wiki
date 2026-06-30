## Introduction

Console is the v3 successor to MPS (Management Presence Server) and RPS (Remote Provisioning Server) for the Intel® Device Management Toolkit. It consolidates both services into a single Go binary that handles device activation **and** post-activation management (power control, KVM, SOL, IDE-R, audit/event logs, certificates, profiles, CIRA configuration, etc.).

### 🏗️ Architecture: Physical Device vs Cloud/Console

**CRITICAL DISTINCTION:** The Console architecture spans **two physically separate locations**:

- **🖥️ Physical AMT Device** (Customer Site):
  - Intel vPro-enabled hardware with AMT firmware
  - Located at customer premises (may be behind firewall/NAT)
  - **Initiates outbound connections TO Console** (device always initiates)
  - Executes management commands locally on the device
  - Stores local device state (power state, BIOS settings, certificates)

- **☁️ Console Server** (Cloud/Data Center):
  - Go application (this codebase) running in cloud or data center
  - Hosts REST APIs, CIRA server, database, and business logic
  - **Receives device connections FROM physical AMT devices** (Console listens/accepts)
  - Issues management commands TO physical devices via WSMAN
  - Processes all orchestration, configuration storage, and user authentication
  - Stores device inventory, profiles, credentials (encrypted), audit logs

**Connection Direction:** `Physical AMT Device (initiator) → Console Server (listener)`  
**Command Direction:** `Console Server (sender) → Physical AMT Device (executor)`

### Key Features

- **Unified Service**: Combines device activation (RPS) and management (MPS) into one application
- **Multiple Deployment Shapes**:
  - **Local/Enterprise**: Single instance with embedded SQLite, optional system-tray launcher
  - **Cloud/Multi-tenant**: Postgres or MongoDB backend, headless (`noui`) build, Vault-backed secrets
- **API Compatibility**: `/api/v1/*` maintains 1:1 compatibility with legacy MPS+RPS REST contracts
- **CIRA Support**: Built-in Client Initiated Remote Access server for AMT device management
- **Multiple Database Backends**: Supports PostgreSQL, SQLite, and MongoDB
- **Secure by Default**: Encryption for device credentials, Vault integration, OS keyring support

## Module Organization

The following block diagram illustrates the major components and their relationships in the DMT Console.

```mermaid
flowchart TD
    A[cmd/app/main.go] --> B[config]
    A --> C[internal/app]

    subgraph internal_controller[internal/controller]
        direction TB
        H[httpapi/v1 & v2]
        I[openapi]
        J[ws/v1]
        K[tcp/cira]
    end

    subgraph internal_usecase[internal/usecase]
        direction TB
        E1[devices]
        E2[domains]
        E3[profiles]
        E4[ciraconfigs]
        E5[wificonfigs]
        E6[ieee8021xconfigs]
        E7[amtexplorer]
        E8[devices/wsman]
        E9[sqldb]
        E10[nosqldb/mongo]
    end

    C --> internal_controller
    internal_controller --> internal_usecase

    internal_usecase --> F[internal/entity]
    F --> L[internal/entity/dto/v1 & v2]
    F --> M[internal/entity/github]

    internal_usecase --> G[pkg/db]
    G --> N[pkg/consoleerrors]
    G --> O[pkg/logger]
    G --> P[pkg/httpserver]
    G --> Q[pkg/secrets/vault]
    G --> R[pkg/tray]

    C --> S[internal/app/migrations]
    C --> T[internal/repoerrors]
    C --> U[internal/mocks]
    C --> V[internal/certificates]

    classDef main fill:#fffbe6,stroke:#333,stroke-width:2px
    classDef config fill:#e6f7ff,stroke:#333,stroke-width:1px
    classDef controller fill:#f0e6ff,stroke:#333,stroke-width:1px
    classDef usecase fill:#ffe6f7,stroke:#333,stroke-width:1px
    classDef entity fill:#f7ffe6,stroke:#333,stroke-width:1px
    classDef pkg fill:#e6e6ff,stroke:#333,stroke-width:1px

    class A main
    class B config
    class C,S,T,U,V app
    class H,I,J,K controller
    class E1,E2,E3,E4,E5,E6,E7,E8,E9,E10 usecase
    class F,L,M entity
    class G,N,O,P,Q,R pkg

```

### Components

#### Entry Point & Application Layer
- **cmd/app/main.go**: Application entry point - composition root that initializes config, secrets, certificates, encryption keys, and delegates to internal/app
- **config**: Configuration management using cleanenv - layers `config.yml` → environment variables, handles defaults and required values
- **internal/app**: Application wiring layer
  - `app.go`: Orchestrates startup - builds repos, wires use cases, starts HTTP + CIRA servers, handles graceful shutdown
  - `repos.go`: Database provider selection (Postgres/SQLite/MongoDB) and repository construction
  - `migrations/`: Database migration scripts for SQL backends

#### Controller Layer (Delivery) — ☁️ Console Server Components
- **internal/controller/httpapi**: REST API handlers running on **Console server**
  - `v1/`: Legacy MPS+RPS compatible endpoints - maintains 1:1 API contract for existing integrators
  - `v2/`: New API endpoints with enhanced features and different response shapes
  - `ui/`: Embedded web UI assets (populated during release builds)
- **internal/controller/openapi**: OpenAPI/Swagger specification generation using Fuego adapter (runs on **Console**)
- **internal/controller/ws/v1**: WebSocket handlers for `/relay/webrelay.ashx` - KVM/SOL/IDER real-time communication between browser (via **Console**) and **physical AMT device**
- **internal/controller/tcp/cira**: CIRA (Client Initiated Remote Access) server - listens on `:4433` on **Console server**, terminates TLS, handles APF protocol for connections **from physical AMT devices**

#### Use Case Layer (Business Logic) — ☁️ Console Server Components
- **internal/usecase**: Core business logic running on **Console server** - feature implementations that orchestrate repos and communicate with **physical AMT devices**
  - `devices/`: Device management feature - sends commands to **physical AMT devices** for power control, hardware info retrieval, audit logs, network settings
  - `devices/wsman/`: WSMAN client wrapper - uses go-wsman-messages library to communicate with **physical AMT devices**, manages client lifecycle and caching on **Console**
  - `domains/`: Domain management - certificate handling, Vault integration (stored on **Console**)
  - `profiles/`: Activation profiles - combines wireless configs, 802.1x, CIRA settings (stored on **Console**, pushed to **AMT devices**)
  - `ciraconfigs/`: CIRA configuration management (defines how **AMT devices** connect to **Console**)
  - `wificonfigs/`: Wireless profile management (stored on **Console**, provisioned to **AMT devices**)
  - `ieee8021xconfigs/`: 802.1x authentication configuration (stored on **Console**, applied to **AMT devices**)
  - `amtexplorer/`: AMT device exploration and discovery (scans for **physical AMT devices** on network)
  - `export/`: Data export functionality (exports data from **Console database**)
  - `sqldb/`: SQL repository implementations (shared by Postgres and SQLite on **Console**)
  - `nosqldb/mongo/`: MongoDB repository implementations (on **Console**)

#### Entity Layer (Domain Models)
- **internal/entity**: Core domain entities (Device, Domain, Profile, etc.)
- **internal/entity/dto**: Data Transfer Objects
  - `v1/`: DTOs for v1 API endpoints
  - `v2/`: DTOs for v2 API endpoints
- **internal/entity/github**: GitHub-specific domain models

#### Supporting Packages
- **pkg/db**: Database connection pool management, migrations, SQL utilities
- **pkg/consoleerrors**: Custom error types and error wrapping utilities
- **pkg/logger**: Structured logging using zerolog, Gin integration
- **pkg/httpserver**: HTTP server configuration, middleware, TLS support
- **pkg/secrets/vault**: HashiCorp Vault client for encryption keys and certificates
- **pkg/tray**: System tray integration (platform-specific, requires CGO)

#### Testing & Infrastructure
- **internal/mocks**: Auto-generated mock implementations via mockgen - used for unit testing with gomock
- **internal/repoerrors**: Typed repository errors (NotFound, NotUnique, Database) that map cleanly to HTTP responses
- **internal/certificates**: Certificate generation utilities for CIRA
- **integration-test**: End-to-end test suite with Postman collections
- **tmp**: Temporary files and build artifacts

## CIRA and Device Management Flow

The CIRA (Client Initiated Remote Access) server is a critical component that enables persistent connections **FROM physical AMT devices TO the Console server**. This allows the Console to manage devices behind firewalls or NAT.

**🔑 KEY CONCEPT:** CIRA connections are **always initiated by the physical AMT device** (outbound from customer site), never by the Console. The Console server listens and accepts these incoming connections.

```mermaid
sequenceDiagram
    participant AMT as 🖥️ AMT Device<br/>(Physical Hardware)
    participant CIRA as CIRA Server :4433<br/>(Console)
    participant APF as APF Protocol Handler<br/>(Console)
    participant UseCase as devices.Feature<br/>(Console)
    participant WSMAN as WSMAN Client<br/>(Console)
    participant Repo as Device Repository<br/>(Console Database)

    Note over AMT: Physical Intel vPro Device
    Note over CIRA,Repo: Console Cloud/Server Infrastructure

    AMT->>CIRA: TLS Connection
    CIRA->>APF: Establish APF Session
    APF->>Repo: Verify Device Credentials
    Repo-->>APF: Encrypted MPSPassword
    APF->>AMT: USERAUTH_REQUEST
    AMT-->>APF: USERAUTH_SUCCESS

    APF->>UseCase: UpdateConnectionStatus(true)
    UseCase->>Repo: Mark device connected

    Note over AMT,CIRA: Long-lived persistent connection

    APF->>AMT: Open Channel (port 16992 for WSMAN)
    AMT-->>APF: Channel Confirmation

    UseCase->>WSMAN: Send WSMAN Command
    WSMAN->>APF: Route via Channel
    APF->>AMT: Forwarded Command
    AMT-->>APF: Response
    APF-->>WSMAN: Response Data
    WSMAN-->>UseCase: Parsed Result

    Note over AMT: KVM/SOL/IDER use ports 16994/16995
    Note over CIRA,UseCase: Console processes commands

    AMT->>APF: Keepalive
    APF->>UseCase: UpdateLastSeen
```

### CIRA Architecture Details

The CIRA implementation uses a layered protocol stack connecting physical AMT devices to Console:

```mermaid
flowchart LR
    subgraph Physical[🖥️ Physical Location - Customer Site]
        AMT_HW[Intel vPro Device<br/>AMT Firmware<br/>Behind Firewall/NAT]
    end

    subgraph Network[Network Connection]
        TLS_CONN[TLS Connection<br/>Port 4433<br/>Outbound from Device]
    end

    subgraph Console[☁️ Console Infrastructure - Cloud/Data Center]
        CIRA_SRV[CIRA Server<br/>tcp/cira/tunnel.go]
        APF_PROTO[APF Protocol Handler<br/>Channel Multiplexer]
        CHANNELS[Channels:<br/>16992 WSMAN<br/>16994 KVM<br/>16995 SOL/IDER]
        DB[Device Database<br/>Connection Tracking]
    end

    AMT_HW -->|Initiates Connection| TLS_CONN
    TLS_CONN --> CIRA_SRV
    CIRA_SRV --> APF_PROTO
    APF_PROTO --> CHANNELS
    APF_PROTO --> DB

    classDef physicalstyle fill:#ffcccc,stroke:#cc0000,stroke-width:3px
    classDef networkstyle fill:#ffffcc,stroke:#cccc00,stroke-width:2px
    classDef consolestyle fill:#ccccff,stroke:#0000cc,stroke-width:3px

    class AMT_HW physicalstyle
    class TLS_CONN networkstyle
    class CIRA_SRV,APF_PROTO,CHANNELS,DB consolestyle
```

**Layer Details**:

1. **TLS Layer** (`tcp/cira/tunnel.go`): Accepts incoming TLS connections on port 4433
   - Location: **Console Server** (Cloud/Data Center)
   - Uses RSA cipher suites for AMT device compatibility
   - Certificate management via `internal/certificates`

2. **APF Protocol** (from `go-wsman-messages/pkg/apf`): Intel's SSH-variant channel multiplexer
   - Location: **Console Server** (processes running in cloud/data center)
   - Handles authentication using device GUID and encrypted MPSPassword
   - Manages multiple channels per connection
   - Implements keepalive mechanism

3. **Channel Routing**: Maps APF channels to specific services
   - Port 16992: WSMAN-over-HTTP (digest auth) for management commands
   - Port 16994/16995: Raw byte forwarding to browser WebSocket for KVM/SOL/IDER
   - All channels maintained on **Console Server**

4. **Connection Tracking**: In-process connection state management on **Console**
   - `UpdateConnectionStatus`: Marks device as connected/disconnected
   - `UpdateLastSeen`: Updates timestamp for keepalive monitoring
   - `MPSInstance` field: Identifies which Console instance owns the socket (critical for multi-instance deployments)

**Physical vs Logical Separation**:
- 🖥️ **AMT Device**: Physical hardware at customer site (may be behind firewall)
- ☁️ **Console**: Cloud/server infrastructure (accessible endpoint)
- Connection is **always initiated by AMT device** (outbound), not by Console

## Database, Secrets, Authentication Flow — ☁️ Console Server Architecture

The diagram below details how configuration, secrets, authentication, and network endpoints interact in the **Console application running on the cloud/data center server**. 

**Note:** All database, configuration, and secrets management components run on the **Console server**, not on physical AMT devices.

```mermaid
flowchart TD
    classDef netio stroke:#0074D9,stroke-width:3px
    classDef noteedge stroke:#666,stroke-width:2px,stroke-dasharray:5 5

    subgraph ConfigSources[Configuration Sources]
        ENV[.env / Environment Variables]
        YAML[config.yml]
    end

    subgraph SecretsSources[Secrets Sources]
        ENVKEY[APP_ENCRYPTION_KEY env]
        KEYRING[System Keyring D-Bus]
    end

    DECIDE[Choose Key Source]

    subgraph TLSAuth[HTTPS Authentication]
        TLSCFG[TLS Config]
        CERTS[Certificates / Keys]
        JWT[JWT/Auth authentication]
    end

    subgraph HTTPRoutes[HTTP/HTTPS Routing]
        HTTP[HTTP Route]
        HTTPS[HTTPS Route]
        CTRL[Controller internal/controller/http]
        WSMAN[WSMAN internal/controller/ws]
    end

    EXT_HTTP[External HTTP/HTTPS Endpoint curl/web UI/frontend]
    EXT_WSMAN[External WSMAN Endpoint device only]
    APP[cmd/app/main.go]
    CFG[config.NewConfig]
    DBMGR[pkg/db]
    SEC[security.Storage]
    SQLITE[SQLite DB]

    note1[APP reads DB path from config/env, passes to DB manager]
    note2[APP reads encryption key from env or keyring via security.Storage mutually exclusive]
    note3[DB manager handles migrations, errors, logging]
    note4[security.Storage abstracts secrets backend env or keyring]
    note5[TLS config and certs loaded from config/env, used for HTTPS authentication]
    note6[External clients interact via HTTP/HTTPS/WSMAN endpoints; HTTP/HTTPS routes handled by controller, HTTPS uses TLS config/certs; WSMAN handles device management via WS protocols]

    ENV --> CFG
    YAML --> CFG
    CFG --> APP
    APP --> DBMGR
    DBMGR --> SQLITE
    DECIDE --> ENVKEY
    DECIDE --> KEYRING
    ENVKEY --> SEC
    KEYRING --> SEC
    SEC --> APP
    CFG --> TLSCFG
    TLSCFG --> CERTS
    TLSCFG --> JWT
    JWT --> CTRL
    TLSCFG --> APP
    APP --> HTTP
    APP --> HTTPS
    EXT_HTTP <--> CTRL
    EXT_WSMAN <--> WSMAN
    HTTP --> CTRL
    HTTPS --> CTRL
    CTRL --> WSMAN
    TLSCFG --> HTTPS
        APP -..- note1
        SEC -..- note2
        DBMGR -..- note3
        SEC -..- note4
        TLSCFG -..- note5
        CTRL -..- note6

    class EXT_HTTP,EXT_WSMAN,HTTP,HTTPS,WSMAN netio
    class note1,note2,note3,note4,note5,note6 noteedge
```


## Components explanations

### `cmd/app/main.go`

Configuration and logger initialization. Then the main function "continues" in
`internal/app/app.go`.

### `config`

Configuration. First, `config.yml` is read, then environment variables overwrite the yaml config if they match.
The config structure is in the `config.go`.
The `env-required: true` tag obliges you to specify a value (either in yaml, or in environment variables).

For configuration, we chose the [cleanenv](https://github.com/ilyakaznacheev/cleanenv) library.
It does not have many stars on GitHub, but is simple and meets all the requirements.

Reading the config from yaml contradicts the ideology of 12 factors, but in practice, it is more convenient than
reading the entire config from ENV.
It is assumed that default values are in yaml, and security-sensitive variables are defined in ENV.

### `docs`

Swagger documentation. Auto-generated by [swag](https://github.com/swaggo/swag) library.
You don't need to correct anything by yourself.

### `integration-test`

Integration tests.
They are launched as a separate container, next to the application container.
It is convenient to test the Rest API using [go-hit](https://github.com/Eun/go-hit).

### `internal/app`

There is always one _Run_ function in the `app.go` file, which "continues" the _main_ function.

This is where all the main objects are created.
Dependency injection occurs through the "New ..." constructors (see Dependency Injection).
This technique allows us to layer the application using the [Dependency Injection](#dependency-injection) principle.
This makes the business logic independent from other layers.

Next, we start the server and wait for signals in _select_ for graceful completion.
If `app.go` starts to grow, you can split it into multiple files.

For a large number of injections, [wire](https://github.com/google/wire) can be used.

The `migrate.go` file is used for database auto migrations.
It is included if an argument with the _migrate_ tag is specified.
For example:

```sh
$ go run -tags migrate ./cmd/app
```

### `internal/controller`

Server handler layer (MVC controllers). The template shows 2 servers:

- REST http (Gin framework)

Server routers are written in the same style:

- Handlers are grouped by area of application (by a common basis)
- For each group, its own router structure is created, the methods of which process paths
- The structure of the business logic is injected into the router structure, which will be called by the handlers

#### `internal/controller/http`

Simple REST versioning.
For v2, we will need to add the `http/v2` folder with the same content.
And in the file `internal/app` add the line:

```go
handler := gin.New()
v1.NewRouter(handler, t)
v2.NewRouter(handler, t)
```

In `v1/router.go` and above the handler methods, there are comments for generating swagger documentation using [swag](https://github.com/swaggo/swag).

### `internal/entity`

Entities of business logic (models) can be used in any layer.
There can also be methods, for example, for validation.

### `internal/usecase`

Business logic.

- Methods are grouped by area of application (on a common basis)
- Each group has its own structure
- One file - one structure

Repositories, webapi, rpc, and other business logic structures are injected into business logic structures
(see [Dependency Injection](#dependency-injection)).

#### `internal/usecase/repo`

A repository is an abstract storage (database) that business logic works with.

#### `internal/usecase/webapi`

It is an abstract web API that business logic works with.
For example, it could be another microservice that business logic accesses via the REST API.
The package name changes depending on the purpose.

## REST API Architecture — ☁️ Console Server Endpoints

The **Console server** exposes a comprehensive REST API with two versioned surfaces. These APIs are accessed by external clients (web UI, scripts, partner tools) and send commands to **physical AMT devices** when needed:

### API Versioning Strategy

```mermaid
flowchart LR
    subgraph External[External Clients]
        UI[Sample Web UI]
        TOOLS[Partner Tools]
        SCRIPTS[Existing Scripts]
        NEW[New Integrations]
    end

    subgraph V1["/api/v1/... - Legacy Compatible"]
        AUTH1["/authorize - JWT"]
        DEV1["/devices"]
        AMT1["/amt/... - Power, KVM, etc"]
        ADMIN1["/admin/... - Domains, Profiles"]
        CIRA1["/ciracert"]
    end

    subgraph V2["/api/v2/... - Enhanced"]
        AMT2["/amt/version"]
        FEAT2["/amt/features"]
    end

    subgraph OPS[Operational Endpoints]
        HEALTH[/healthz]
        METRICS[/metrics - Prometheus]
        VER[/version]
        SPEC[/api/openapi.json]
    end

    subgraph WS[WebSocket]
        RELAY[/relay/webrelay.ashx]
    end

    UI --> V1
    UI --> V2
    TOOLS --> V1
    SCRIPTS --> V1
    NEW --> V2
    UI --> WS

    V1 -.->|1:1 MPS+RPS contract| TOOLS
    V2 -.->|New shapes| NEW

    classDef v1style fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef v2style fill:#e6f7e6,stroke:#333,stroke-width:2px
    classDef opsstyle fill:#e6f2ff,stroke:#333,stroke-width:1px

    class V1,AUTH1,DEV1,AMT1,ADMIN1,CIRA1 v1style
    class V2,AMT2,FEAT2 v2style
    class OPS,HEALTH,METRICS,VER,SPEC opsstyle
```

### API Contract Principles

1. **`/api/v1/*` - Backwards Compatibility**
   - Maintains 1:1 parity with legacy MPS+RPS REST contracts
   - Field names, status codes, query parameters remain stable
   - Existing integrators migrate by changing base URL only
   - **Never break v1 endpoints** - this is a hard requirement

2. **`/api/v2/*` - Enhanced Features**
   - New behavior that doesn't fit legacy shape
   - Richer response structures
   - Additional fields and capabilities
   - Forward-looking API design

3. **Authentication & Authorization**
   - JWT-based authentication via `/api/v1/authorize`
   - HS256 signing with configurable expiration (default 24h)
   - Can be disabled for local/single-user deployments via `Auth.Disabled`
   - WebSocket authentication via `Sec-Websocket-Protocol` header (matches MPS contract)

### OpenAPI Documentation

Console provides dual-path OpenAPI documentation:

1. **Route Definitions** (`internal/controller/httpapi/v1/*.go`, `v2/*.go`)
   - Actual Gin handlers that serve traffic
   - Implement business logic via use case calls

2. **OpenAPI Specs** (`internal/controller/openapi/*.go`)
   - Fuego adapter declarations with full request/response schemas
   - Generated into `doc/openapi.json` via `go run ./cmd/openapi-gen`
   - Published to SwaggerHub via CI

**Critical**: When adding/changing routes, update both files and regenerate the spec.

### Key Endpoint Groups

#### Device Management (`/api/v1/devices`, `/api/v1/amt/*`)
- Device CRUD operations (stored in **Console database**)
- Power control and boot configuration (commands sent to **physical AMT devices**)
- Hardware information retrieval (queried from **physical AMT devices**)
- KVM, SOL, IDER access (real-time connection between browser and **physical AMT device** via **Console**)
- Audit and event log retrieval (fetched from **physical AMT devices**)
- Network settings (wired and wireless) (configured on **physical AMT devices**)
- Certificate management (certificates stored on **Console**, applied to **physical AMT devices**)
- User consent handling (consent state on **physical AMT devices**)

#### Configuration Management (`/api/v1/admin/*`)
- Domains (certificate storage on **Console server**)
- CIRA configurations (defines how **physical AMT devices** connect to **Console**)
- Activation profiles (templates stored on **Console**, applied to **physical AMT devices**)
- Wireless configurations (stored on **Console**, pushed to **physical AMT devices**)
- IEEE 802.1x profiles (stored on **Console**, provisioned to **physical AMT devices**)

#### WebSocket Relay (`/relay/webrelay.ashx`)
- Real-time KVM (keyboard-video-mouse) control of **physical AMT device** via **Console relay**
- Serial-over-LAN (SOL) console access to **physical AMT device** via **Console relay**
- IDE Redirection (IDER) for remote media to **physical AMT device** via **Console relay**
- Bidirectional binary stream over WebSocket: Browser ↔ **Console server** ↔ **Physical AMT device**

## Database Architecture and Multi-Backend Support — ☁️ Console Server Storage

The **Console server** supports three database backends with a pluggable repository architecture. These databases run on the **Console infrastructure** (cloud/data center), not on physical AMT devices:

```mermaid
flowchart TD
    subgraph Config[Configuration]
        PROVIDER[DB_PROVIDER env var]
        SQLITE_CFG[Provider: sqlite or empty]
        POSTGRES_CFG[Provider: postgres + DB_URL]
        MONGO_CFG[Provider: mongo + DB_URL]
    end

    subgraph App[internal/app/repos.go]
        BUILD[buildRepos]
    end

    subgraph SQL[SQL Backend]
        SQLREPO[internal/usecase/sqldb]
        PGPOOL[PostgreSQL Connection Pool]
        SQLITEPOOL[SQLite Connection Pool]
    end

    subgraph NoSQL[NoSQL Backend]
        MONGOREPO[internal/usecase/nosqldb/mongo]
        MONGOCLIENT[MongoDB Client]
    end

    subgraph UseCase[Business Logic Layer]
        REPOS[usecase.Repos Bundle]
        DEVICE_REPO[devices.Repository]
        DOMAIN_REPO[domains.Repository]
        PROFILE_REPO[profiles.Repository]
        OTHER[Other Repositories...]
    end

    PROVIDER --> BUILD
    SQLITE_CFG --> BUILD
    POSTGRES_CFG --> BUILD
    MONGO_CFG --> BUILD

    BUILD -->|sqlite/postgres| SQLREPO
    BUILD -->|mongo| MONGOREPO

    SQLREPO --> PGPOOL
    SQLREPO --> SQLITEPOOL
    MONGOREPO --> MONGOCLIENT

    SQLREPO --> REPOS
    MONGOREPO --> REPOS

    REPOS --> DEVICE_REPO
    REPOS --> DOMAIN_REPO
    REPOS --> PROFILE_REPO
    REPOS --> OTHER

    classDef configstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef sqlstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef nosqlstyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class PROVIDER,SQLITE_CFG,POSTGRES_CFG,MONGO_CFG configstyle
    class SQL,SQLREPO,PGPOOL,SQLITEPOOL sqlstyle
    class NoSQL,MONGOREPO,MONGOCLIENT nosqlstyle
    class UseCase,REPOS,DEVICE_REPO,DOMAIN_REPO,PROFILE_REPO,OTHER usecasestyle
```

### Repository Interface Pattern

Each feature defines a repository interface in `internal/usecase/<feature>/interfaces.go`:

```go
// Example from internal/usecase/devices/interfaces.go
type Repository interface {
    GetCount(context.Context, string) (int, error)
    Get(ctx context.Context, top, skip int, tenantID string) ([]entity.Device, error)
    GetByID(ctx context.Context, guid, tenantID string) (*entity.Device, error)
    Delete(ctx context.Context, guid, tenantID string) (bool, error)
    Update(ctx context.Context, d *entity.Device) (bool, error)
    Insert(ctx context.Context, d *entity.Device) (string, error)
    // ... more methods
}
```

### Implementation Requirements

When adding a new repository method:

1. **Define** the interface method in `internal/usecase/<feature>/interfaces.go`
2. **Implement** in `internal/usecase/sqldb/<feature>.go` (Postgres + SQLite)
3. **Implement** in `internal/usecase/nosqldb/mongo/<feature>.go` (MongoDB)
4. **Add migration** (SQL only) in `internal/app/migrations/`
5. **Regenerate mocks** via `make mock`

All three implementations must behave identically — use cases cannot know which backend is mounted.

### Database Providers

#### SQLite (Default)
- **Trigger**: `DB_PROVIDER=""` or `"sqlite"` or omitted
- **Storage**: `~/.config/device-management-toolkit/console.db` (Linux/macOS) or `%APPDATA%\device-management-toolkit\console.db` (Windows)
- **Migrations**: Auto-applied on startup
- **Use Case**: Local development, single-instance deployments, embedded scenarios
- **Benefits**: Zero infrastructure, works with `go run`, portable

#### PostgreSQL
- **Trigger**: `DB_PROVIDER="postgres"` + `DB_URL` required
- **Example URL**: `postgres://user:pass@localhost:5432/dbname`
- **Migrations**: Applied via `make migrate-up` or startup
- **Use Case**: Enterprise deployments, multi-instance setups, high-availability scenarios
- **Benefits**: ACID compliance, concurrent access, robust tooling

#### MongoDB
- **Trigger**: `DB_PROVIDER="mongo"` + `DB_URL` required
- **Example URL**: `mongodb://localhost:27017/console`
- **Timeouts**: 30s startup, 5s shutdown (fail-fast for unreachable servers)
- **Use Case**: Cloud deployments, document-oriented workflows, horizontal scaling
- **Benefits**: Flexible schema, native JSON, sharding support

### Error Handling

Repository errors are typed via `internal/repoerrors`:
- `NotFoundError`: Entity not found (maps to HTTP 404)
- `NotUniqueError`: Constraint violation (maps to HTTP 409)
- `DatabaseError`: Generic database errors (maps to HTTP 500)

Controllers use `internal/controller/httpapi/v1/error.go` to map these to HTTP responses.

## Security and Encryption Architecture — ☁️ Console Server & 🖥️ Physical Device Security

Console implements multiple layers of security spanning both the **Console server** (cloud/data center) and communication with **physical AMT devices**:

```mermaid
flowchart TD
    subgraph Sources[Encryption Key Sources]
        VAULT[HashiCorp Vault]
        ENV[APP_ENCRYPTION_KEY env]
        KEYRING[OS Keyring]
        PROMPT[User Prompt/Generate]
    end

    subgraph Selection[Key Selection Logic]
        CHECK1{Vault configured?}
        CHECK2{Key in env?}
        CHECK3{Key in keyring?}
        GENERATE[Generate new key]
    end

    subgraph Crypto[Encryption Operations]
        CRYPTO[security.Crypto AES-GCM]
        ENCRYPT[Encrypt Device Passwords]
        DECRYPT[Decrypt for WSMAN]
    end

    subgraph Storage[Encrypted Fields]
        DEVICE_PWD[Device.Password]
        MPS_PWD[Device.MPSPassword]
        MEBX_PWD[Device.MEBXPassword]
    end

    subgraph Transport[Transport Security]
        HTTPS[HTTPS/TLS for API]
        CIRA_TLS[TLS for CIRA :4433]
        WSMAN_DIGEST[WSMAN Digest Auth]
        JWT[JWT Authentication]
    end

    CHECK1 -->|Yes| VAULT
    CHECK1 -->|No| CHECK2
    CHECK2 -->|Yes| ENV
    CHECK2 -->|No| CHECK3
    CHECK3 -->|Yes| KEYRING
    CHECK3 -->|No| GENERATE

    VAULT --> CRYPTO
    ENV --> CRYPTO
    KEYRING --> CRYPTO
    GENERATE --> KEYRING

    CRYPTO --> ENCRYPT
    ENCRYPT --> DEVICE_PWD
    ENCRYPT --> MPS_PWD
    ENCRYPT --> MEBX_PWD

    DEVICE_PWD --> DECRYPT
    MPS_PWD --> DECRYPT
    MEBX_PWD --> DECRYPT
    DECRYPT --> WSMAN_DIGEST

    classDef sourcestyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef cryptostyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef transportstyle fill:#e6ffe6,stroke:#333,stroke-width:2px

    class VAULT,ENV,KEYRING,PROMPT sourcestyle
    class CRYPTO,ENCRYPT,DECRYPT cryptostyle
    class HTTPS,CIRA_TLS,WSMAN_DIGEST,JWT transportstyle
```

### Encryption Key Management — ☁️ Console Server

The **Console server** requires an encryption key to secure device credentials **stored in the Console database**. This key is stored and managed on the **Console server**, never on physical AMT devices. The key selection follows this priority:

1. **HashiCorp Vault** (Enterprise/Cloud) — **Console server infrastructure**
   - Configured via `SECRETS_ADDR` and `SECRETS_TOKEN` environment variables on **Console**
   - Stores encryption key as `default-security-key` in **Vault instance**
   - Also stores domain certificates on **Console**
   - Ideal for multi-instance **Console** deployments

2. **Environment Variable** — **Console server**
   - `APP_ENCRYPTION_KEY` directly provides the key to **Console**
   - Simple for container/orchestration deployments of **Console**
   - Key must be consistently set across **Console** restarts

3. **OS Keyring** (Local/Desktop) — **Console server OS**
   - Uses `zalando/go-keyring` library on **Console server**
   - Integrates with platform-specific secure storage on **Console server**:
     - **Linux**: Secret Service API (GNOME Keyring, KWallet)
     - **macOS**: Keychain
     - **Windows**: Credential Manager
   - Persists across **Console** application restarts

4. **User Generation** — **Console server**
   - Prompts user on first **Console** run: "Generate new key? Y/N"
   - Stores generated key in OS keyring on **Console server**
   - **Critical**: Losing this key makes existing device passwords in **Console database** unreadable

### Encrypted Data Flow

```go
// Example from internal/usecase/devices
type Device struct {
    GUID        string
    Password    string // Encrypted with AES-GCM before DB write
    MPSPassword string // Encrypted - used for CIRA authentication
    MEBXPassword string // Encrypted - for BIOS/firmware access
    // ...
}

// In dtoToEntity (before DB insert/update)
encryptedPassword, err := safeRequirements.Encrypt(dto.Password)

// In entityToDTO (when reading from DB)
decryptedPassword, err := safeRequirements.Decrypt(entity.Password)
```

### Transport Layer Security

1. **HTTPS/TLS for REST API** — External Clients ↔ **☁️ Console Server**
   - Configurable via `TLS.Enabled`, `TLS.CertFile`, `TLS.KeyFile` on **Console**
   - Protects all `/api/v1/*` and `/api/v2/*` endpoints on **Console**
   - JWT tokens in Authorization headers sent to **Console**

2. **CIRA TLS Listener (Port 4433)** — **🖥️ Physical AMT Device** → **☁️ Console Server**
   - **Console server** listens on port 4433 for connections **FROM physical AMT devices**
   - Custom certificate generation in `internal/certificates` on **Console**
   - Supports weak cipher suites for **AMT device** compatibility
   - Minimum TLS 1.2

3. **WSMAN Digest Authentication** — **☁️ Console** → **🖥️ Physical AMT Device**
   - HTTP Digest over TLS for **Console** sending commands to **physical AMT devices**
   - Credentials decrypted just-in-time on **Console** for each request to **AMT device**
   - No plaintext passwords in **Console** logs

4. **JWT Authentication** — External Clients ↔ **☁️ Console Server**
   - HS256 signing with configurable `JWTKey` on **Console**
   - Default 24-hour expiration managed by **Console**
   - Can be disabled for local single-user **Console** deployments

### Certificate Management

- **Domain Certificates**: Stored in Vault or **Console database**, associated with activation domains, used to provision **physical AMT devices**
- **CIRA Certificates**: Auto-generated root + web-server certificates on **Console server** for CIRA TLS listener accepting connections from **physical AMT devices**
- **Device Certificates**: Retrieved from **physical AMT devices**, stored in **Console database** `SecuritySettings` table

## Dependency Injection

In order to remove the dependence of business logic on external packages, dependency injection is used.

For example, through the New constructor, we inject the dependency into the structure of the business logic.
This makes the business logic independent (and portable).
We can override the implementation of the interface without making changes to the `usecase` package.

```go
package usecase

import (
    // Nothing!
)

type Repository interface {
    Get()
}

type UseCase struct {
    repo Repository
}

func New(r Repository) *UseCase{
    return &UseCase{
        repo: r,
    }
}

func (uc *UseCase) Do()  {
    uc.repo.Get()
}
```

It will also allow us to do auto-generation of mocks (for example with [mockery](https://github.com/vektra/mockery)) and easily write unit tests.

> We are not tied to specific implementations in order to always be able to change one component to another.
> If the new component implements the interface, nothing needs to be changed in the business logic.

## Clean Architecture

### Key idea

Programmers realize the optimal architecture for an application after most of the code has been written.

> A good architecture allows decisions to be delayed to as late as possible.

### The main principle

Dependency Inversion (the same one from SOLID) is the principle of dependency inversion.
The direction of dependencies goes from the outer layer to the inner layer.
Due to this, business logic and entities remain independent from other parts of the system.

So, the application is divided into 2 layers, internal and external:

1. **Business logic** (Go standard library).
2. **Tools** (databases, servers, message brokers, any other packages and frameworks).

![Clean Architecture](docs/img/layers-1.png)

**The inner layer** with business logic should be clean. It should:

- Not have package imports from the outer layer.
- Use only the capabilities of the standard library.
- Make calls to the outer layer through the interface (!).

The business logic doesn't know anything about Postgres or a specific web API.
Business logic has an interface for working with an _abstract_ database or _abstract_ web API.

**The outer layer** has other limitations:

- All components of this layer are unaware of each other's existence. How to call another from one tool? Not directly, only through the inner layer of business logic.
- All calls to the inner layer are made through the interface (!).
- Data is transferred in a format that is convenient for business logic (`internal/entity`).

For example, you need to access the database from HTTP (controller).
Both HTTP and database are in the outer layer, which means they know nothing about each other.
The communication between them is carried out through `usecase` (business logic):

```mermaid
sequenceDiagram
    participant HTTP
    participant UseCase
    participant Repository as Repository (Postgres)

    HTTP->>UseCase: request
    UseCase->>Repository: query
    Repository-->>UseCase: data
    UseCase-->>HTTP: response
```

The symbols > and < show the intersection of layer boundaries through Interfaces.
The same is shown in the picture:

![Example](docs/img/example-http-db.png)

Or more complex business logic:

```mermaid
sequenceDiagram
    participant HTTP
    participant UseCase
    participant Repository
    participant WebAPI
    participant RPC

    HTTP->>UseCase: request
    UseCase->>Repository: query
    Repository-->>UseCase: data
    UseCase->>WebAPI: call
    WebAPI-->>UseCase: response
    UseCase->>RPC: call
    RPC-->>UseCase: response
    UseCase->>Repository: store
    Repository-->>UseCase: confirmation
    UseCase-->>HTTP: final response
```

### Layers

![Example](docs/img/layers-2.png)

### Clean Architecture Terminology

- **Entities** are structures that business logic operates on.
  They are located in the `internal/entity` folder.
  In MVC terms, entities are models.
- **Use Cases** is business logic located in `internal/usecase`.

The layer with which business logic directly interacts is usually called the _infrastructure_ layer.
These can be repositories `internal/usecase/repo`, external webapi `internal/usecase/webapi`, any pkg, and other microservices.
In the template, the _infrastructure_ packages are located inside `internal/usecase`.

You can choose how to call the entry points as you wish. The options are:

- controller (in our case)
- delivery
- transport
- gateways
- entrypoints
- primary
- input

### Additional layers

The classic version of [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) was designed for building large monolithic applications and has 4 layers.

In the original version, the outer layer is divided into two more, which also have an inversion of dependencies
to each other (directed inward) and communicate through interfaces.

The inner layer is also divided into two (with separation of interfaces), in the case of complex logic.

---

Complex tools can be divided into additional layers.
However, you should add layers only if really necessary.

### Alternative approaches

In addition to Clean architecture, _Onion architecture_ and _Hexagonal_ (_Ports and adapters_) are similar to it.
Both are based on the principle of Dependency Inversion.
_Ports and adapters_ are very close to _Clean Architecture_, the differences are mainly in terminology.


---

## Architecture Flow Summary

### Request Flow for REST API Calls

```
External Client (Browser/Script/Tool)
    ↓
[☁️ CONSOLE SERVER STARTS HERE]
HTTP/HTTPS Server (Gin) — Console listens on port 8181
    ↓
JWT Middleware (if auth enabled) — Console validates token
    ↓
Router (httpapi/v1 or v2) — Console routes request
    ↓
Controller Handler — Console processes API call
    ↓
Use Case Feature (devices.Feature, profiles.Feature, etc.) — Console business logic
    ↓
├─→ Repository Interface (for data)
│   └─→ SQL or MongoDB Implementation — Console database access
│       └─→ Database (Postgres/SQLite/MongoDB) — Console data storage
│
└─→ WSMAN Interface (for AMT commands)
    └─→ WSMAN Client (go-wsman-messages) — Console builds command
        └─→ [🖥️ PHYSICAL AMT DEVICE] — Command sent to device firmware via CIRA or direct network
```

### Request Flow for CIRA Device Connections

```
[🖥️ PHYSICAL AMT DEVICE STARTS HERE - Customer Site, Behind Firewall]
AMT Device Firmware — Initiates OUTBOUND connection
    ↓
TLS Connection :4433 — Device connects TO Console (outbound from device perspective)
    ↓
[☁️ CONSOLE SERVER RECEIVES CONNECTION - Cloud/Data Center]
CIRA Server (tcp/cira) — Console listens and accepts connection FROM device
    ↓
APF Protocol Handler — Console processes APF protocol
    ↓
├─→ Authentication — Console validates device credentials
│   └─→ Device Repository (verify credentials) — Console checks database
│
├─→ Connection Tracking — Console tracks which devices are connected
│   └─→ UpdateConnectionStatus, UpdateLastSeen — Console updates database
│
└─→ Channel Management — Console multiplexes channels over single connection
    ├─→ Port 16992: WSMAN Commands — Console sends management commands TO device
    ├─→ Port 16994: KVM Data — Console relays keyboard/video/mouse between browser and device
    └─→ Port 16995: SOL/IDER Data — Console relays serial console/media between browser and device
```

### Key Architectural Principles

1. **Clean Architecture Layers**
   - Inner layers (entities, use cases) are independent of outer layers
   - Outer layers (controllers, database drivers) depend on inner layers via interfaces
   - Business logic never imports Gin, database drivers, or HTTP packages directly

2. **Dependency Injection**
   - All dependencies injected through constructors
   - Enables easy testing with mock implementations
   - Repositories, WSMAN clients, and crypto are interfaces

3. **Multi-Backend Support**
   - Repository interfaces implemented by both SQL and MongoDB packages
   - Use cases are backend-agnostic
   - Provider selection at startup via configuration

4. **API Compatibility**
   - `/api/v1/*` maintains strict backwards compatibility with MPS+RPS
   - `/api/v2/*` for new features and enhanced responses
   - OpenAPI spec documents both versions

5. **Security by Design**
   - Encryption mandatory for device credentials
   - Multiple key storage options (Vault, env, keyring)
   - TLS for all network communication
   - JWT authentication for API access

## Additional Resources

### Related Architecture Documents

- [[Wireless Profile Management Architecture]] - Deep dive into wireless configuration management
- [[Wireless Profile Sync Settings Management Architecture]] - Profile synchronization between Console and AMT
- [[Wired Network Settings Architecture]] - Wired network configuration management
- [[Console Data Storage]] - Detailed database schema and storage design
- [[ADR-Redfish-Integration]] - Redfish protocol integration architecture decision
- [[ADR-discovery]] - Device discovery mechanism architecture decision
- [[ADR-middleware-extensibility]] - Middleware extensibility patterns

### External References

- [Console GitHub Repository](https://github.com/device-management-toolkit/console)
- [go-wsman-messages Library](https://github.com/device-management-toolkit/go-wsman-messages) - WSMAN protocol implementation
- [Sample Web UI](https://github.com/device-management-toolkit/sample-web-ui) - Angular frontend
- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - Original article by Robert C. Martin
- [Twelve-Factor App](https://12factor.net/) - Methodology for building SaaS applications

### Development Tools

- [Gin Web Framework](https://github.com/gin-gonic/gin) - HTTP routing and middleware
- [cleanenv](https://github.com/ilyakaznacheev/cleanenv) - Configuration management
- [gomock](https://github.com/uber-go/mock) - Mock generation for testing
- [golang-migrate](https://github.com/golang-migrate/migrate) - Database migrations
- [Fuego](https://github.com/go-fuego/fuego) - OpenAPI generation adapter