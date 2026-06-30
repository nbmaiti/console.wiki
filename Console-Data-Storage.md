Date: 2/14/2024
Last Updated: June 2026

## Status: Implemented

## Business Implications

High. The decision addresses security requirements mandated by the business and expected by the customer for securely storing sensitive device information.

## Context

One of the requirements that customers have when using Console is that they don't need to enter the AMT credentials every time they want to connect to and manage a device. To serve this requirement, Console will need to store sensitive device information. The storage of this information could have a variety of implementations (local DB, file, network DB service, etc). In understanding how customers will use Console, there are a few use cases that are of high priority.

1. Console will be used as a stand-alone application. IT administrators will run the application locally on their PC and manage AMT devices over the local network.

2. Console will be used as a plug-in to a larger device management application. Console would be launched via the device management application UI with device-specific information being passed to Console.

3. Console will be used as a stand-alone application but can connect to a cloud service to manage AMT devices via a cloud-based MPS.

For this ADR, we'll focus on use case #1 as this is the highest priority use case and is required for our initial release.  Future ADRs will address how we handle data storage protection in use cases #2 and #3 if required.

## Decision

For the initial release, we have decided to go with a local database that can be integrated into the Console application and supports encryption. We have come to this decision based on the following considerations:
- **Cross-Platform Single Executable Requirement**: Go's ability to compile to a single binary that is cross-platform meets our core requirement for Console. By including a local database that can be integrated into Console maintains our goal to deliver a cross-platform single executable.

- **Store Sensitive Information Encrypted**: There are a few Go-based database solutions that support encryption (i.e., Badger) that could be used to meet this requirement. Beyond the requirement from the business that we must store sensitive information such as device credentials encrypted, customers also have an expectation that if a malicious user gets a hold of their data file, the information contained in the data file is encrypted.

Subsequent releases of Console may need to include options for not using the local database and instead connecting to a remote database solution such as a networked DB or cloud provider service.

## Consequences

- We satisfy both the business and customer requirements to keep their sensitive data, such as device credentials secure while the data is at rest.
- We keep the Console application as a single file executable, meeting the requirements of delivering a stand-alone application.
- We do not prevent an option to later implement a different data storage solution; however, a future different solution will still need to protect the sensitive data while not in use.

## Questions Answered
- Do we need to ship Console with an installer for our initial release?
- How are we protecting sensitive information such as device credentials?

---

## Implementation Details (As of June 2026)

The Console application has been successfully implemented with a multi-backend storage architecture that supports three database providers while maintaining the security and portability requirements outlined in this ADR.

### Implementation Architecture Diagram

```mermaid
flowchart TD
    subgraph Startup[Application Startup]
        CONFIG[config.yml + ENV]
        PROVIDER{DB_PROVIDER<br/>Selection}
    end

    subgraph SQLite_Path[SQLite Path - Default]
        SQLITE_FILE[~/.config/.../console.db]
        SQLITE_REPO[sqldb Repository]
        SQLITE_MIGRATE[Auto-migrate on startup]
    end

    subgraph Postgres_Path[PostgreSQL Path]
        POSTGRES_URL[DB_URL Connection String]
        POSTGRES_POOL[Connection Pool]
        POSTGRES_REPO[sqldb Repository]
        POSTGRES_MIGRATE[Manual migrate-up]
    end

    subgraph Mongo_Path[MongoDB Path]
        MONGO_URL[DB_URL Connection String]
        MONGO_CLIENT[MongoDB Client]
        MONGO_REPO[nosqldb/mongo Repository]
        MONGO_TIMEOUT[30s startup timeout]
    end

    subgraph Encryption[Encryption Layer]
        KEY_SOURCE{Encryption Key<br/>Source}
        VAULT[HashiCorp Vault]
        ENV_KEY[Environment Variable]
        KEYRING[OS Keyring]
        USER_GEN[User Generate]
    end

    subgraph UseCase[Business Logic]
        DEVICE_UC[devices.Feature]
        DOMAIN_UC[domains.Feature]
        PROFILE_UC[profiles.Feature]
    end

    subgraph Data[Encrypted Data at Rest]
        DEVICE_PWD[Device.Password]
        MPS_PWD[Device.MPSPassword]
        MEBX_PWD[Device.MEBXPassword]
    end

    CONFIG --> PROVIDER
    PROVIDER -->|"sqlite" or empty| SQLITE_FILE
    PROVIDER -->|"postgres"| POSTGRES_URL
    PROVIDER -->|"mongo"| MONGO_URL

    SQLITE_FILE --> SQLITE_MIGRATE
    SQLITE_MIGRATE --> SQLITE_REPO

    POSTGRES_URL --> POSTGRES_POOL
    POSTGRES_POOL --> POSTGRES_MIGRATE
    POSTGRES_MIGRATE --> POSTGRES_REPO

    MONGO_URL --> MONGO_TIMEOUT
    MONGO_TIMEOUT --> MONGO_CLIENT
    MONGO_CLIENT --> MONGO_REPO

    SQLITE_REPO --> DEVICE_UC
    POSTGRES_REPO --> DEVICE_UC
    MONGO_REPO --> DEVICE_UC

    KEY_SOURCE -->|Priority 1| VAULT
    KEY_SOURCE -->|Priority 2| ENV_KEY
    KEY_SOURCE -->|Priority 3| KEYRING
    KEY_SOURCE -->|Priority 4| USER_GEN

    VAULT --> DEVICE_UC
    ENV_KEY --> DEVICE_UC
    KEYRING --> DEVICE_UC
    USER_GEN --> KEYRING

    DEVICE_UC --> DEVICE_PWD
    DOMAIN_UC --> DEVICE_PWD
    PROFILE_UC --> DEVICE_PWD

    DEVICE_UC --> MPS_PWD
    DEVICE_UC --> MEBX_PWD

    classDef configstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef sqlitestyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef postgresstyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef mongostyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef encryptstyle fill:#ffe6f7,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#f0e6ff,stroke:#333,stroke-width:2px

    class CONFIG,PROVIDER configstyle
    class SQLITE_FILE,SQLITE_REPO,SQLITE_MIGRATE sqlitestyle
    class POSTGRES_URL,POSTGRES_POOL,POSTGRES_REPO,POSTGRES_MIGRATE postgresstyle
    class MONGO_URL,MONGO_CLIENT,MONGO_REPO,MONGO_TIMEOUT mongostyle
    class KEY_SOURCE,VAULT,ENV_KEY,KEYRING,USER_GEN encryptstyle
    class DEVICE_UC,DOMAIN_UC,PROFILE_UC usecasestyle
```

### Current Implementation

#### Database Providers

Console now supports three database backends through a pluggable repository architecture:

1. **SQLite (Default)**
   - **Location**:
     - Linux/macOS: `~/.config/device-management-toolkit/console.db`
     - Windows: `%APPDATA%\device-management-toolkit\console.db`
   - **Use Case**: Stand-alone application, local PC management (ADR Use Case #1)
   - **Benefits**: Zero configuration, single-file database, ships with the executable
   - **Implementation**: `internal/usecase/sqldb` package

2. **PostgreSQL**
   - **Configuration**: `DB_PROVIDER=postgres` + `DB_URL` environment variable
   - **Use Case**: Enterprise deployments, multi-instance setups, cloud services (ADR Use Case #3)
   - **Benefits**: ACID compliance, concurrent access, high availability
   - **Implementation**: `internal/usecase/sqldb` package (shared with SQLite)

3. **MongoDB**
   - **Configuration**: `DB_PROVIDER=mongo` + `DB_URL` environment variable
   - **Use Case**: Cloud deployments, document-oriented workflows, horizontal scaling
   - **Benefits**: Flexible schema, native JSON, sharding support
   - **Implementation**: `internal/usecase/nosqldb/mongo` package

#### Encryption Architecture

```mermaid
flowchart LR
    subgraph Input[Plain Text Credentials]
        PWD_IN[Device Password]
        MPS_IN[MPS Password]
        MEBX_IN[MEBX Password]
    end

    subgraph Crypto_Layer[security.Crypto - AES-GCM]
        KEY[Master Encryption Key]
        ENCRYPT[Encrypt Operation]
        DECRYPT[Decrypt Operation]
    end

    subgraph Storage[Database Storage]
        ENCRYPTED[Encrypted Blob]
    end

    subgraph Output[Use Case Layer]
        PWD_OUT[Plain Text for WSMAN]
        MPS_OUT[Plain Text for CIRA Auth]
        MEBX_OUT[Plain Text for BIOS Access]
    end

    PWD_IN --> ENCRYPT
    MPS_IN --> ENCRYPT
    MEBX_IN --> ENCRYPT

    KEY --> ENCRYPT
    KEY --> DECRYPT

    ENCRYPT --> ENCRYPTED
    ENCRYPTED --> DECRYPT

    DECRYPT --> PWD_OUT
    DECRYPT --> MPS_OUT
    DECRYPT --> MEBX_OUT

    classDef inputstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef cryptostyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef storagestyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef outputstyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class PWD_IN,MPS_IN,MEBX_IN inputstyle
    class KEY,ENCRYPT,DECRYPT cryptostyle
    class ENCRYPTED storagestyle
    class PWD_OUT,MPS_OUT,MEBX_OUT outputstyle
```

Device credentials are encrypted at rest using **AES-GCM** encryption with a master encryption key. The key selection priority:

1. **HashiCorp Vault** (for cloud/multi-tenant deployments)
   - Configured via `SECRETS_ADDR` and `SECRETS_TOKEN`
   - Stores encryption key as `default-security-key`
   - Also stores domain certificates

2. **Environment Variable** (`APP_ENCRYPTION_KEY`)
   - Direct key provision for container/orchestration deployments
   - Simple configuration for automated deployments

3. **OS Keyring** (for local/desktop deployments)
   - Platform-specific secure storage:
     - Linux: Secret Service API (GNOME Keyring, KWallet)
     - macOS: Keychain
     - Windows: Credential Manager
   - Persists across application restarts

4. **User Generation**
   - Prompts on first run: "Generate new key? Y/N"
   - Stored in OS keyring automatically

#### Encrypted Fields

The following device fields are encrypted before database storage:
- `Device.Password` - AMT device password
- `Device.MPSPassword` - Password for CIRA authentication
- `Device.MEBXPassword` - BIOS/firmware access password

Encryption/decryption happens in the use case layer (`internal/usecase/devices`) using the `security.Crypto` interface from the `go-wsman-messages` library.

#### Repository Interface Pattern

```mermaid
flowchart TD
    subgraph Interface[Repository Interfaces]
        DEV_IFACE[devices.Repository<br/>interface]
        DOM_IFACE[domains.Repository<br/>interface]
        PROF_IFACE[profiles.Repository<br/>interface]
    end

    subgraph SQL_Impl[SQL Implementation]
        SQL_DEV[sqldb.DeviceRepo]
        SQL_DOM[sqldb.DomainRepo]
        SQL_PROF[sqldb.ProfileRepo]
    end

    subgraph Mongo_Impl[MongoDB Implementation]
        MONGO_DEV[mongo.DeviceRepo]
        MONGO_DOM[mongo.DomainRepo]
        MONGO_PROF[mongo.ProfileRepo]
    end

    subgraph UseCase_Layer[Use Case Layer]
        DEVICE_UC[devices.Feature]
        DOMAIN_UC[domains.Feature]
        PROFILE_UC[profiles.Feature]
    end

    subgraph Backend[Actual Databases]
        SQLITE[(SQLite)]
        POSTGRES[(PostgreSQL)]
        MONGODB[(MongoDB)]
    end

    DEVICE_UC -->|depends on| DEV_IFACE
    DOMAIN_UC -->|depends on| DOM_IFACE
    PROFILE_UC -->|depends on| PROF_IFACE

    DEV_IFACE -.->|implements| SQL_DEV
    DEV_IFACE -.->|implements| MONGO_DEV
    DOM_IFACE -.->|implements| SQL_DOM
    DOM_IFACE -.->|implements| MONGO_DOM
    PROF_IFACE -.->|implements| SQL_PROF
    PROF_IFACE -.->|implements| MONGO_PROF

    SQL_DEV --> SQLITE
    SQL_DEV --> POSTGRES
    SQL_DOM --> SQLITE
    SQL_DOM --> POSTGRES
    SQL_PROF --> SQLITE
    SQL_PROF --> POSTGRES

    MONGO_DEV --> MONGODB
    MONGO_DOM --> MONGODB
    MONGO_PROF --> MONGODB

    classDef interfacestyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef sqlstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef mongostyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#f0e6ff,stroke:#333,stroke-width:2px
    classDef backendstyle fill:#e6ffe6,stroke:#333,stroke-width:2px

    class DEV_IFACE,DOM_IFACE,PROF_IFACE interfacestyle
    class SQL_DEV,SQL_DOM,SQL_PROF sqlstyle
    class MONGO_DEV,MONGO_DOM,MONGO_PROF mongostyle
    class DEVICE_UC,DOMAIN_UC,PROFILE_UC usecasestyle
    class SQLITE,POSTGRES,MONGODB backendstyle
```

All database access is abstracted through repository interfaces defined in `internal/usecase/<feature>/interfaces.go`. This enables:
- Backend independence for business logic
- Easy mock generation for testing (`make mock`)
- Consistent behavior across all providers
- Future extensibility for additional backends

#### Architecture Components

```
Configuration Layer (config/)
    ↓
Application Layer (internal/app/repos.go)
    ↓
    ├─→ SQLite/PostgreSQL → internal/usecase/sqldb
    ├─→ MongoDB → internal/usecase/nosqldb/mongo
    └─→ Provider Selection Logic
         ↓
Repository Interfaces
    ↓
Use Case Layer (business logic)
    ↓
    ├─→ Data Access (via Repository)
    └─→ Encryption/Decryption (security.Crypto)
```

### Security Features Implemented

1. **Data at Rest**: All sensitive credentials encrypted with AES-GCM
2. **Key Management**: Multiple secure key storage options (Vault, keyring, env)
3. **Transport Security**: TLS for all network communications
4. **Access Control**: JWT authentication for API endpoints
5. **Audit Trail**: Device connection tracking and last-seen timestamps

### Cross-Platform Support

The implementation maintains the original ADR requirement for cross-platform single executable:
- **SQLite**: Embedded, no external dependencies
- **PostgreSQL/MongoDB**: Optional, configured via environment
- **Binary Size**: Standard build ~50MB, headless (`-tags=noui`) ~20MB
- **Supported Platforms**: Linux, macOS, Windows (x64, ARM64)

### Future Extensibility

The pluggable repository architecture supports future enhancements:
- Additional database backends (Redis, etcd, etc.)
- Cloud-native storage services (AWS RDS, Azure Cosmos DB)
- Distributed caching layers
- Read replicas and write primaries

All extensions must implement the same repository interfaces to maintain backend independence.

### Related Documentation

- [[Architecture Overview]] - Complete system architecture
- [internal/app/repos.go](https://github.com/device-management-toolkit/console/blob/main/internal/app/repos.go) - Repository construction logic
- [pkg/secrets/vault](https://github.com/device-management-toolkit/console/tree/main/pkg/secrets/vault) - Vault integration
- [CLAUDE.md](https://github.com/device-management-toolkit/console/blob/main/CLAUDE.md) - Developer guide