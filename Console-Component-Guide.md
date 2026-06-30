# Console Component Guide

**Last Updated**: June 2026

This document provides a comprehensive guide to all major components in the Console application, their responsibilities, and how they interact.

## Table of Contents

- [Entry Point & Application Layer](#entry-point--application-layer)
- [Controller Layer](#controller-layer)
- [Use Case Layer](#use-case-layer)
- [Entity Layer](#entity-layer)
- [Infrastructure Layer](#infrastructure-layer)
- [Component Interaction Patterns](#component-interaction-patterns)

---

## Component Architecture Overview

```mermaid
flowchart TD
    subgraph External[External Layer]
        CLIENT[Clients<br/>Web UI, curl, Scripts]
        AMT_DEV[AMT Devices<br/>via CIRA]
    end

    subgraph Entry[Entry Point]
        MAIN[cmd/app/main.go<br/>Composition Root]
        CONFIG[config Package<br/>Configuration Management]
    end

    subgraph App[Application Layer]
        APP_RUN[internal/app/app.go<br/>Server Setup]
        REPOS[internal/app/repos.go<br/>Repository Construction]
        MIGRATE[internal/app/migrations<br/>DB Migrations]
    end

    subgraph Controllers[Controller Layer - Delivery]
        HTTP_V1[httpapi/v1<br/>REST API v1]
        HTTP_V2[httpapi/v2<br/>REST API v2]
        WS[ws/v1<br/>WebSocket Relay]
        CIRA[tcp/cira<br/>CIRA Server]
        OPENAPI[openapi<br/>Spec Generation]
    end

    subgraph UseCases[Use Case Layer - Business Logic]
        DEVICES[devices<br/>Device Management]
        PROFILES[profiles<br/>Activation Profiles]
        DOMAINS[domains<br/>Domain & Certs]
        WIRELESS[wificonfigs<br/>Wireless Configs]
        CIRA_CFG[ciraconfigs<br/>CIRA Configs]
        IEEE[ieee8021xconfigs<br/>802.1x Configs]
        EXPLORER[amtexplorer<br/>AMT Discovery]
    end

    subgraph Entities[Entity Layer - Domain Models]
        DEVICE_ENT[entity.Device]
        PROFILE_ENT[entity.Profile]
        DTO_V1[dto/v1<br/>API v1 DTOs]
        DTO_V2[dto/v2<br/>API v2 DTOs]
    end

    subgraph Infra[Infrastructure Layer]
        SQL[sqldb<br/>SQL Repos]
        MONGO[nosqldb/mongo<br/>MongoDB Repos]
        WSMAN_CLI[devices/wsman<br/>WSMAN Client]
        VAULT[pkg/secrets/vault<br/>Secrets]
        DB_PKG[pkg/db<br/>Database Pool]
    end

    CLIENT --> HTTP_V1
    CLIENT --> HTTP_V2
    CLIENT --> WS
    AMT_DEV --> CIRA

    MAIN --> CONFIG
    MAIN --> APP_RUN
    APP_RUN --> REPOS
    APP_RUN --> MIGRATE

    REPOS --> SQL
    REPOS --> MONGO

    HTTP_V1 --> DEVICES
    HTTP_V2 --> DEVICES
    HTTP_V1 --> PROFILES
    HTTP_V1 --> DOMAINS
    WS --> DEVICES
    CIRA --> DEVICES

    DEVICES --> DEVICE_ENT
    DEVICES --> WSMAN_CLI
    DEVICES --> SQL
    DEVICES --> MONGO

    PROFILES --> PROFILE_ENT
    PROFILES --> SQL
    PROFILES --> MONGO

    SQL --> DB_PKG
    MONGO --> DB_PKG

    DEVICES --> DTO_V1
    DEVICES --> DTO_V2
    PROFILES --> DTO_V1

    DOMAINS --> VAULT

    classDef externalstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef entrystyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef controllerstyle fill:#f0e6ff,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef entitystyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef infrastyle fill:#ffe6f7,stroke:#333,stroke-width:2px

    class CLIENT,AMT_DEV externalstyle
    class MAIN,CONFIG entrystyle
    class HTTP_V1,HTTP_V2,WS,CIRA,OPENAPI controllerstyle
    class DEVICES,PROFILES,DOMAINS,WIRELESS,CIRA_CFG,IEEE,EXPLORER usecasestyle
    class DEVICE_ENT,PROFILE_ENT,DTO_V1,DTO_V2 entitystyle
    class SQL,MONGO,WSMAN_CLI,VAULT,DB_PKG infrastyle
```

---

## Entry Point & Application Layer

### cmd/app/main.go

**Responsibility**: Application composition root - initializes all dependencies and starts the application.

**Key Functions**:
- `main()`: Entry point that orchestrates startup sequence

**Startup Sequence**:
```mermaid
sequenceDiagram
    participant Main as main()
    participant Config as config.NewConfig()
    participant Secrets as handleSecretsConfig
    participant Keys as handleEncryptionKey
    participant Certs as setupCIRACertificates
    participant App as app.Run()

    Main->>Config: Load configuration
    Config-->>Main: *config.Config
    Main->>Secrets: Setup Vault connection
    Secrets-->>Main: Vault client (if configured)
    Main->>Keys: Get/generate encryption key
    Keys-->>Main: Encryption key
    Main->>Certs: Generate CIRA certificates
    Certs-->>Main: TLS certificates
    Main->>App: Start application
    App->>App: Build repos, setup servers
    Note over App: HTTP + CIRA servers running
```

**File Location**: `cmd/app/main.go`

---

### config Package

**Responsibility**: Configuration management using cleanenv library.

**Configuration Layers**:
```mermaid
flowchart LR
    DEFAULT[defaultConfig<br/>Hardcoded Defaults] --> YAML[config.yml<br/>File Configuration]
    YAML --> ENV[Environment Variables<br/>Override Layer]
    ENV --> FINAL[Final Configuration<br/>config.Config]

    classDef defaultstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef filestyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef envstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef finalstyle fill:#e6ffe6,stroke:#333,stroke-width:2px

    class DEFAULT defaultstyle
    class YAML filestyle
    class ENV envstyle
    class FINAL finalstyle
```

**Key Structures**:
- `Config`: Main configuration structure
- `TLS`: TLS/HTTPS configuration
- `Auth`: JWT authentication settings
- `DB`: Database configuration

**File Location**: `config/config.go`

---

### internal/app

**Responsibility**: Application wiring and server setup.

#### app.go

**Key Functions**:
- `Run(*config.Config, logger.Interface)`: Main application orchestration
- `setupHTTPHandler()`: Configures Gin router with middleware
- `setupCIRAServer()`: Initializes CIRA listener
- `waitForShutdown()`: Graceful shutdown handling

#### repos.go

**Responsibility**: Database provider selection and repository construction.

**Provider Selection Flow**:
```mermaid
flowchart TD
    START[buildRepos]
    CHECK{DB_PROVIDER<br/>Value?}

    SQLITE[buildSQLiteRepos]
    POSTGRES[buildPostgresRepos]
    MONGODB[buildMongoRepos]

    SQLITE_IMPL[sqldb Implementations]
    POSTGRES_IMPL[sqldb Implementations]
    MONGO_IMPL[nosqldb/mongo Implementations]

    REPO_BUNDLE[usecase.Repos Bundle]

    START --> CHECK
    CHECK -->|"sqlite" or empty| SQLITE
    CHECK -->|"postgres"| POSTGRES
    CHECK -->|"mongo"| MONGODB

    SQLITE --> SQLITE_IMPL
    POSTGRES --> POSTGRES_IMPL
    MONGODB --> MONGO_IMPL

    SQLITE_IMPL --> REPO_BUNDLE
    POSTGRES_IMPL --> REPO_BUNDLE
    MONGO_IMPL --> REPO_BUNDLE

    classDef decisionstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef sqlstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef mongostyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef bundlestyle fill:#f0e6ff,stroke:#333,stroke-width:2px

    class CHECK decisionstyle
    class SQLITE,POSTGRES,SQLITE_IMPL,POSTGRES_IMPL sqlstyle
    class MONGODB,MONGO_IMPL mongostyle
    class REPO_BUNDLE bundlestyle
```

**File Locations**:
- `internal/app/app.go`
- `internal/app/repos.go`
- `internal/app/migrations/` - SQL migration scripts

---

## Controller Layer

### httpapi/v1 & v2

**Responsibility**: REST API endpoints and request handling.

**Router Structure** — ☁️ Console Server REST API Endpoints:
```mermaid
flowchart TD
    GIN[Gin Engine<br/>☁️ Console Server]

    subgraph Public[Public Endpoints]
        AUTH["POST /api/v1/authorize<br/>JWT Issuance"]
        HEALTH["GET /healthz"]
        VERSION["GET /version"]
        METRICS["GET /metrics"]
    end

    subgraph Protected_V1["Protected /api/v1/ - Legacy Compatible"]
        DEVICES["/devices<br/>Device CRUD"]
        AMT["/amt/...<br/>Power, KVM, Certs, Network"]
        ADMIN["/admin/...<br/>Domains, Profiles, Configs"]
        CIRA_CERT["/ciracert"]
    end

    subgraph Protected_V2["Protected /api/v2/ - Enhanced"]
        AMT_V2["/amt/version<br/>/amt/features"]
    end

    subgraph WebSocket["WebSocket Endpoints"]
        RELAY["/relay/webrelay.ashx<br/>KVM/SOL/IDER to 🖥️ Device"]
    end

    GIN --> AUTH
    GIN --> HEALTH
    GIN --> VERSION
    GIN --> METRICS

    GIN -->|JWT Middleware| DEVICES
    GIN -->|JWT Middleware| AMT
    GIN -->|JWT Middleware| ADMIN
    GIN -->|JWT Middleware| CIRA_CERT
    GIN -->|JWT Middleware| AMT_V2

    GIN -->|WebSocket Upgrade| RELAY

    classDef publicstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef v1style fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef v2style fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef wsstyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class AUTH,HEALTH,VERSION,METRICS publicstyle
    class DEVICES,AMT,ADMIN,CIRA_CERT v1style
    class AMT_V2 v2style
    class RELAY wsstyle
```

**Key Components**:
- `router.go`: Main router setup and middleware registration
- `devicemanagement.go`: Device CRUD operations
- `amt.go`: AMT management commands (power, boot, etc.)
- `network.go`: Network configuration endpoints
- `wifiprofile.go`: Wireless profile management
- `error.go`: Error mapping to HTTP status codes

**File Locations**:
- `internal/controller/httpapi/v1/*.go`
- `internal/controller/httpapi/v2/*.go`

---

### tcp/cira

**Responsibility**: CIRA (Client Initiated Remote Access) server for persistent AMT device connections.

**CIRA Protocol Stack**:
```mermaid
flowchart TD
    AMT[AMT Device]

    subgraph CIRA_Server[CIRA Server :4433]
        TLS[TLS Layer<br/>Certificate Auth]
        APF[APF Protocol<br/>SSH-variant Multiplexer]
        AUTH[Device Authentication<br/>GUID + MPSPassword]
        CHANNEL[Channel Manager]
    end

    subgraph Channels[APF Channels]
        WSMAN_CH[Port 16992<br/>WSMAN Commands]
        KVM_CH[Port 16994<br/>KVM Data]
        SOL_CH[Port 16995<br/>SOL/IDER Data]
    end

    subgraph UseCase[Devices Use Case]
        CONN_STATUS[UpdateConnectionStatus]
        LAST_SEEN[UpdateLastSeen]
        REDIRECT[Redirect Operations]
    end

    AMT -->|TLS Connection| TLS
    TLS --> APF
    APF --> AUTH
    AUTH --> CHANNEL

    CHANNEL --> WSMAN_CH
    CHANNEL --> KVM_CH
    CHANNEL --> SOL_CH

    CHANNEL --> CONN_STATUS
    CHANNEL --> LAST_SEEN
    WSMAN_CH --> REDIRECT
    KVM_CH --> REDIRECT
    SOL_CH --> REDIRECT

    classDef devicestyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef serverstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef channelstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#e6ffe6,stroke:#333,stroke-width:2px

    class AMT devicestyle
    class TLS,APF,AUTH,CHANNEL serverstyle
    class WSMAN_CH,KVM_CH,SOL_CH channelstyle
    class CONN_STATUS,LAST_SEEN,REDIRECT usecasestyle
```

**Key Components**:
- `tunnel.go`: TLS listener and connection handling
- `apf.go`: APF protocol implementation
- `auth.go`: Device authentication logic

**File Location**: `internal/controller/tcp/cira/`

---

### ws/v1

**Responsibility**: WebSocket relay for KVM, SOL, and IDER.

**WebSocket Flow**:
```mermaid
sequenceDiagram
    participant Browser as Web Browser
    participant WS as WebSocket Handler
    participant Device_UC as devices.Feature
    participant CIRA as CIRA Channel
    participant AMT as AMT Device

    Browser->>WS: Upgrade to WebSocket<br/>JWT in Sec-Websocket-Protocol
    WS->>WS: Validate JWT
    WS->>Device_UC: Redirect(conn, guid, mode)
    Device_UC->>CIRA: Open APF Channel
    CIRA->>AMT: Establish Connection

    loop Binary Data Stream
        Browser->>WS: Binary frame (keyboard/mouse)
        WS->>Device_UC: Forward data
        Device_UC->>CIRA: Send to channel
        CIRA->>AMT: Forward to device
        AMT->>CIRA: Screen/Serial data
        CIRA->>Device_UC: Receive from channel
        Device_UC->>WS: Forward data
        WS->>Browser: Binary frame (video/text)
    end

    Browser->>WS: Close WebSocket
    WS->>Device_UC: Close redirect
    Device_UC->>CIRA: Close APF Channel
```

**File Location**: `internal/controller/ws/v1/`

---

## Use Case Layer

### devices Feature

**Responsibility**: Core device management business logic.

**Device Feature Capabilities** — ☁️ Console Server to 🖥️ Physical AMT Device Operations:
```mermaid
flowchart TD
    ROOT[devices.Feature<br/>☁️ Console Server Component]
    
    ROOT --> REPO[Repository Operations<br/>Console Database]
    ROOT --> AMT[AMT Management<br/>Commands to Physical Device]
    ROOT --> NET[Network Settings<br/>Configure Physical Device]
    ROOT --> SEC[Security<br/>Manage Device Security]
    ROOT --> MON[Monitoring<br/>Query Physical Device]
    ROOT --> REDIR[Redirection<br/>Relay to Physical Device]
    
    REPO --> R1[Get/GetByID]
    REPO --> R2[Insert/Update/Delete]
    REPO --> R3[GetByTags]
    REPO --> R4[Connection Status]
    
    AMT --> A1[Power Control 🖥️]
    AMT --> A2[Boot Configuration 🖥️]
    AMT --> A3[Hardware Info 🖥️]
    AMT --> A4[Alarms 🖥️]
    
    NET --> N1[Wired Config 🖥️]
    NET --> N2[Wireless Profiles 🖥️]
    NET --> N3[Profile Sync 🖥️]
    
    SEC --> S1[Certificates 🖥️]
    SEC --> S2[User Consent 🖥️]
    SEC --> S3[TLS Settings 🖥️]
    
    MON --> M1[Audit Logs 🖥️]
    MON --> M2[Event Logs 🖥️]
    MON --> M3[Version Info 🖥️]
    
    REDIR --> RD1[KVM 🖥️]
    REDIR --> RD2[SOL 🖥️]
    REDIR --> RD3[IDER 🖥️]
    
    classDef rootstyle fill:#4a90e2,stroke:#333,stroke-width:3px,color:#fff
    classDef categorystyle fill:#50c878,stroke:#333,stroke-width:2px,color:#fff
    classDef consolestyle fill:#cce6ff,stroke:#0066cc,stroke-width:1px
    classDef devicestyle fill:#ffcccc,stroke:#cc0000,stroke-width:1px
    
    class ROOT rootstyle
    class REPO,AMT,NET,SEC,MON,REDIR categorystyle
    class R1,R2,R3,R4 consolestyle
    class A1,A2,A3,A4,N1,N2,N3,S1,S2,S3,M1,M2,M3,RD1,RD2,RD3 devicestyle
```

**Key Files**:
- `devices.go`: Core device operations
- `power.go`: Power management
- `network.go`: Network configuration
- `wifiprofile.go`: Wireless profile management
- `wifiprofilesync.go`: Profile synchronization
- `certificates.go`: Certificate management
- `redirection.go`: KVM/SOL/IDER redirection
- `interfaces.go`: Repository and WSMAN interfaces

**File Location**: `internal/usecase/devices/`

---

### devices/wsman

**Responsibility**: WSMAN client management and lifecycle.

**WSMAN Client Lifecycle**:
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Creating: SetupWsmanClient()
    Creating --> Active: Client Created
    Active --> InUse: WSMAN Operations
    InUse --> Active: Operation Complete
    Active --> Idle: Client Timeout
    Active --> Destroyed: DestroyWsmanClient()
    Destroyed --> [*]

    note right of Active
        Cached for reuse
        Timeout: 5 minutes
    end note

    note right of InUse
        Power, Network, Certs
        Audit Logs, etc.
    end note
```

**Key Components**:
- `message.go`: WSMAN operations implementation
- `client.go`: Client pooling and lifecycle management
- `interfaces.go`: WSMAN interface definitions

**File Location**: `internal/usecase/devices/wsman/`

---

### profiles Feature

**Responsibility**: Activation profile management (combines wireless, 802.1x, CIRA configs).

**Profile Composition**:
```mermaid
flowchart TD
    PROFILE[Activation Profile]

    subgraph Components[Profile Components]
        BASIC[Basic Settings<br/>Name, Activation, Auth]
        WIRELESS[Wireless Configs<br/>Multiple SSIDs]
        IEEE[IEEE 802.1x Configs<br/>EAP Settings]
        CIRA[CIRA Configs<br/>Remote Access]
        DOMAIN[Domain<br/>Certificates]
    end

    PROFILE --> BASIC
    PROFILE --> WIRELESS
    PROFILE --> IEEE
    PROFILE --> CIRA
    PROFILE --> DOMAIN

    WIRELESS --> IEEE

    classDef profilestyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef componentstyle fill:#ffe6e6,stroke:#333,stroke-width:2px

    class PROFILE profilestyle
    class BASIC,WIRELESS,IEEE,CIRA,DOMAIN componentstyle
```

**File Location**: `internal/usecase/profiles/`

---

## Entity Layer

### entity Package

**Responsibility**: Core domain models and business objects.

**Key Entities**:
```mermaid
classDiagram
    class Device {
        +string GUID
        +string Hostname
        +string Password (encrypted)
        +string MPSPassword (encrypted)
        +string MEBXPassword (encrypted)
        +bool ConnectionStatus
        +time LastSeen
        +string DeviceInfo (JSON)
        +string Tags
    }

    class Profile {
        +string Name
        +string ActivationMode
        +string AMTPassword
        +[]WirelessConfig
        +*IEEE8021xConfig
        +*CIRAConfig
        +*Domain
    }

    class Domain {
        +string Name
        +string Suffix
        +string ProvisioningCert
        +string ProvisioningCertPassword
    }

    class WirelessConfig {
        +string Name
        +string SSID
        +int Priority
        +string AuthMethod
        +string EncryptionMethod
    }

    class IEEE8021xConfig {
        +string Username
        +string Password
        +string AuthProtocol
        +string ClientCert
        +string CACert
    }

    class CIRAConfig {
        +string Name
        +string MPSAddress
        +int MPSPort
        +string Username
        +string Password
    }

    Profile --> WirelessConfig
    Profile --> IEEE8021xConfig
    Profile --> CIRAConfig
    Profile --> Domain
```

**File Location**: `internal/entity/`

---

### dto Package

**Responsibility**: Data Transfer Objects for API communication.

**DTO Version Strategy**:
```mermaid
flowchart LR
    subgraph V1[dto/v1 - Legacy Compatible]
        V1_DEVICE[Device DTO<br/>1:1 MPS+RPS]
        V1_PROFILE[Profile DTO]
        V1_NETWORK[Network Settings]
    end

    subgraph V2[dto/v2 - Enhanced]
        V2_VERSION[Version DTO<br/>Richer Fields]
        V2_FEATURES[Features DTO<br/>Enhanced Response]
    end

    subgraph Entity_Layer[Entity Layer]
        ENTITY[entity.Device<br/>entity.Profile]
    end

    V1_DEVICE <--> ENTITY
    V1_PROFILE <--> ENTITY
    V1_NETWORK <--> ENTITY
    V2_VERSION <--> ENTITY
    V2_FEATURES <--> ENTITY

    classDef v1style fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef v2style fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef entitystyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class V1_DEVICE,V1_PROFILE,V1_NETWORK v1style
    class V2_VERSION,V2_FEATURES v2style
    class ENTITY entitystyle
```

**File Locations**:
- `internal/entity/dto/v1/` - API v1 DTOs
- `internal/entity/dto/v2/` - API v2 DTOs

---

## Infrastructure Layer

### sqldb & nosqldb/mongo

**Responsibility**: Repository implementations for different database backends.

**Repository Pattern**:
```mermaid
flowchart TD
    subgraph Interface[Repository Interfaces]
        IFACE[devices.Repository]
    end

    subgraph SQL_Implementation[SQL Implementation - Shared]
        SQL_IMPL[sqldb.DeviceRepo]
        SQLITE_DB[(SQLite)]
        POSTGRES_DB[(PostgreSQL)]
    end

    subgraph Mongo_Implementation[MongoDB Implementation]
        MONGO_IMPL[mongo.DeviceRepo]
        MONGO_DB[(MongoDB)]
    end

    subgraph UseCase[Use Case Layer]
        DEVICE_UC[devices.Feature]
    end

    DEVICE_UC -->|depends on| IFACE
    IFACE -.->|implements| SQL_IMPL
    IFACE -.->|implements| MONGO_IMPL

    SQL_IMPL --> SQLITE_DB
    SQL_IMPL --> POSTGRES_DB
    MONGO_IMPL --> MONGO_DB

    classDef interfacestyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef sqlstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef mongostyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class IFACE interfacestyle
    class SQL_IMPL,SQLITE_DB,POSTGRES_DB sqlstyle
    class MONGO_IMPL,MONGO_DB mongostyle
    class DEVICE_UC usecasestyle
```

**File Locations**:
- `internal/usecase/sqldb/` - SQL implementations
- `internal/usecase/nosqldb/mongo/` - MongoDB implementations

---

### pkg Packages

**Responsibility**: Reusable utilities with no internal dependencies.

**Package Overview** — ☁️ Console Server Utilities:
```mermaid
flowchart TD
    ROOT[pkg/<br/>Reusable Utilities<br/>☁️ Console Server]
    
    ROOT --> DB[db<br/>Database Management]
    ROOT --> LOG[logger<br/>Logging Infrastructure]
    ROOT --> HTTP[httpserver<br/>HTTP Server Setup]
    ROOT --> VAULT[secrets/vault<br/>Secret Management]
    ROOT --> ERR[consoleerrors<br/>Error Handling]
    ROOT --> TRAY[tray<br/>System Tray UI]
    
    DB --> DB1[Connection Pool]
    DB --> DB2[Migrations]
    DB --> DB3[SQL Utilities]
    
    LOG --> LOG1[Structured Logging]
    LOG --> LOG2[zerolog Integration]
    LOG --> LOG3[Gin Logger]
    
    HTTP --> HTTP1[Server Setup]
    HTTP --> HTTP2[TLS Configuration]
    HTTP --> HTTP3[Graceful Shutdown]
    
    VAULT --> V1[Vault Client]
    VAULT --> V2[Secret Storage]
    VAULT --> V3[Certificate Storage]
    
    ERR --> ERR1[Error Types]
    ERR --> ERR2[Error Wrapping]
    
    TRAY --> TRAY1[System Tray UI]
    TRAY --> TRAY2[Platform Specific]
    
    classDef rootstyle fill:#4a90e2,stroke:#333,stroke-width:3px,color:#fff
    classDef categorystyle fill:#50c878,stroke:#333,stroke-width:2px,color:#fff
    classDef detailstyle fill:#e6f2ff,stroke:#333,stroke-width:1px
    
    class ROOT rootstyle
    class DB,LOG,HTTP,VAULT,ERR,TRAY categorystyle
    class DB1,DB2,DB3,LOG1,LOG2,LOG3,HTTP1,HTTP2,HTTP3,V1,V2,V3,ERR1,ERR2,TRAY1,TRAY2 detailstyle
```

**Key Packages**:
- `pkg/db`: Database connection management
- `pkg/logger`: Structured logging using zerolog
- `pkg/httpserver`: HTTP server utilities
- `pkg/secrets/vault`: HashiCorp Vault integration
- `pkg/consoleerrors`: Custom error types
- `pkg/tray`: System tray integration (requires CGO)

---

## Component Interaction Patterns

### REST API Request Flow

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Router as Gin Router
    participant MW as Middleware
    participant Handler as Controller
    participant UC as Use Case
    participant Repo as Repository
    participant DB as Database

    Client->>Router: HTTP Request
    Router->>MW: JWT Middleware
    MW->>MW: Validate Token
    alt Invalid Token
        MW-->>Client: 401 Unauthorized
    else Valid Token
        MW->>Handler: Next()
        Handler->>Handler: Bind & Validate
        alt Validation Error
            Handler-->>Client: 400 Bad Request
        else Valid Request
            Handler->>UC: Call Business Logic
            UC->>UC: Apply Business Rules
            UC->>Repo: Data Access
            Repo->>DB: Query/Update
            DB-->>Repo: Result
            Repo-->>UC: Domain Entity
            UC-->>Handler: DTO
            Handler-->>Client: 200 OK + JSON
        end
    end
```

---

### WSMAN Command Flow

```mermaid
sequenceDiagram
    participant API as REST API
    participant UC as devices.Feature
    participant WSMAN as WSMAN Client
    participant CIRA as CIRA Channel
    participant AMT as AMT Device

    API->>UC: Power Action Request
    UC->>UC: Load Device
    UC->>WSMAN: SetupWsmanClient(device)

    alt Device has CIRA Connection
        WSMAN->>CIRA: Get APF Channel
        CIRA->>AMT: WSMAN over APF
    else Direct Connection
        WSMAN->>AMT: WSMAN over HTTPS
    end

    AMT-->>WSMAN: Power State Response
    WSMAN-->>UC: Parsed Result
    UC->>UC: Decrypt Credentials
    UC-->>API: DTO Response
```

---

## Testing Components

### Mocks

**Responsibility**: Auto-generated mock implementations for testing.

**Mock Generation**:
```bash
make mock
```

**Key Mocks**:
- `devices_mocks.go`: devices.Repository mock
- `wsman_mocks.go`: WSMAN interface mock
- `domains_mocks.go`: domains.Repository mock
- `profiles_mocks.go`: profiles.Repository mock

**File Location**: `internal/mocks/`

---

## Related Documentation

- [[Architecture Overview]] - System architecture
- [[Console Data Storage]] - Database architecture
- [[Wireless Profile Management Architecture]] - WiFi profiles
- [[Wired Network Settings Architecture]] - Wired network configuration
- [CLAUDE.md](https://github.com/device-management-toolkit/console/blob/main/CLAUDE.md) - Developer guide

---

**Note**: This guide represents the implementation as of June 2026. Component responsibilities and locations may evolve over time.
