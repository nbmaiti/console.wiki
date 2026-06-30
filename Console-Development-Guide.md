# Console Development Guide

**Last Updated**: June 2026

A comprehensive guide for developers working on the Console application.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Code Organization](#code-organization)
- [Common Development Tasks](#common-development-tasks)
- [Testing Strategy](#testing-strategy)
- [Debugging Guide](#debugging-guide)
- [Best Practices](#best-practices)

---

## Getting Started

### Prerequisites

```mermaid
flowchart LR
    subgraph Required[Required Tools]
        GO[Go 1.24+]
        GIT[Git]
        NODE[Node.js & npm<br/>for Web UI]
    end

    subgraph Optional[Optional Tools]
        DOCKER[Docker & Docker Compose<br/>for PostgreSQL/MongoDB]
        VSCODE[VS Code<br/>with Go extension]
        MAKE[Make<br/>for convenience commands]
    end

    subgraph Runtime[Runtime Dependencies]
        KEYRING[OS Keyring<br/>Linux: GNOME Keyring<br/>macOS: Keychain<br/>Windows: Credential Manager]
    end

    Required --> Optional
    Optional --> Runtime
```

### Initial Setup

1. **Clone Repository**
```bash
git clone https://github.com/device-management-toolkit/console.git
cd console
```

2. **Copy Environment Template**
```bash
cp .env.example .env
```

3. **Install Dependencies**
```bash
go mod tidy && go mod download
```

4. **Generate Mocks** (if developing with tests)
```bash
make mock
```

---

## Development Workflow

### Development Environment Setup

```mermaid
flowchart TD
    START[Start Development]

    subgraph Setup[Environment Setup]
        CHECK_GO{Go 1.24+<br/>Installed?}
        INSTALL_GO[Install Go]
        CLONE[Clone Repository]
        ENV_FILE[Create .env file]
        DEPS[Install Dependencies]
    end

    subgraph Backend[Backend Development]
        RUN_CONSOLE[Run Console Backend]
        DEBUG[Use VS Code Debugger<br/>OR go run]
        SQLITE[SQLite Auto-created]
    end

    subgraph Frontend[Frontend Development]
        CLONE_UI[Clone sample-web-ui]
        INSTALL_NPM[npm install]
        RUN_UI[npm run enterprise]
        UI_PORT[http://localhost:4200]
    end

    subgraph Testing[Testing & Validation]
        UNIT[go test ./...]
        LINT[golangci-lint run]
        FORMAT[gofumpt -l -w ./]
    end

    START --> CHECK_GO
    CHECK_GO -->|No| INSTALL_GO
    CHECK_GO -->|Yes| CLONE
    INSTALL_GO --> CLONE
    CLONE --> ENV_FILE
    ENV_FILE --> DEPS

    DEPS --> RUN_CONSOLE
    RUN_CONSOLE --> DEBUG
    DEBUG --> SQLITE

    DEPS --> CLONE_UI
    CLONE_UI --> INSTALL_NPM
    INSTALL_NPM --> RUN_UI
    RUN_UI --> UI_PORT

    SQLITE --> UNIT
    UI_PORT --> UNIT
    UNIT --> LINT
    LINT --> FORMAT

    classDef setupstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef backendstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef frontendstyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef teststyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class CHECK_GO,INSTALL_GO,CLONE,ENV_FILE,DEPS setupstyle
    class RUN_CONSOLE,DEBUG,SQLITE backendstyle
    class CLONE_UI,INSTALL_NPM,RUN_UI,UI_PORT frontendstyle
    class UNIT,LINT,FORMAT teststyle
```

### Running the Application

#### Option 1: VS Code Debugger (Recommended)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant VSC as VS Code
    participant Launch as launch.json
    participant Console as Console App
    participant SQLite as SQLite DB

    Dev->>VSC: Press F5
    VSC->>Launch: Load configuration
    Launch->>Launch: Read .env file
    Launch->>Console: Start with breakpoints
    Console->>Console: Initialize config
    Console->>SQLite: Auto-create console.db
    Console->>Console: Start HTTP :8181
    Console->>Console: Start CIRA :4433
    Note over Console: Ready for debugging
    Dev->>VSC: Set breakpoints
    VSC->>Console: Pause at breakpoints
```

**.vscode/launch.json** configuration provided:
```json
{
  "name": "Launch Package",
  "type": "go",
  "request": "launch",
  "mode": "debug",
  "program": "${workspaceFolder}/cmd/app",
  "envFile": "${workspaceFolder}/.env"
}
```

#### Option 2: Command Line

```bash
# Development mode
GIN_MODE=debug go run ./cmd/app

# With custom config
go run ./cmd/app --config /path/to/config.yml

# With system tray (requires CGO)
go run -tags=tray ./cmd/app --tray
```

#### Option 3: Using Make

```bash
# Run with hot reload (requires air)
make run

# Run without UI
make run-noui
```

---

## Code Organization

### Directory Structure

```mermaid
flowchart TD
    ROOT[/]

    subgraph CMD[cmd/]
        APP[app/<br/>main.go]
        OPENAPI_GEN[openapi-gen/<br/>spec generator]
    end

    subgraph CONFIG[config/]
        CONFIG_YML[config.yml]
        CONFIG_GO[config.go]
    end

    subgraph INTERNAL[internal/]
        APP_INT[app/<br/>wiring & repos]
        CONTROLLER[controller/<br/>delivery layer]
        USECASE[usecase/<br/>business logic]
        ENTITY[entity/<br/>domain models]
        MOCKS[mocks/<br/>generated]
    end

    subgraph PKG[pkg/]
        DB[db/<br/>database utils]
        LOGGER[logger/<br/>logging]
        HTTPSERVER[httpserver/<br/>server utils]
        SECRETS[secrets/<br/>vault client]
    end

    subgraph TESTS[Testing/]
        INTEGRATION[integration-test/]
        UNIT[*_test.go files]
        FUZZ[*_fuzz_test.go]
    end

    ROOT --> CMD
    ROOT --> CONFIG
    ROOT --> INTERNAL
    ROOT --> PKG
    ROOT --> TESTS

    INTERNAL --> APP_INT
    INTERNAL --> CONTROLLER
    INTERNAL --> USECASE
    INTERNAL --> ENTITY
    INTERNAL --> MOCKS

    PKG --> DB
    PKG --> LOGGER
    PKG --> HTTPSERVER
    PKG --> SECRETS

    classDef cmdstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef configstyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef internalstyle fill:#f0e6ff,stroke:#333,stroke-width:2px
    classDef pkgstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef teststyle fill:#e6ffe6,stroke:#333,stroke-width:2px

    class CMD,APP,OPENAPI_GEN cmdstyle
    class CONFIG,CONFIG_YML,CONFIG_GO configstyle
    class INTERNAL,APP_INT,CONTROLLER,USECASE,ENTITY,MOCKS internalstyle
    class PKG,DB,LOGGER,HTTPSERVER,SECRETS pkgstyle
    class TESTS,INTEGRATION,UNIT,FUZZ teststyle
```

### Module Dependencies

```mermaid
flowchart LR
    CMD[cmd/app] --> APP[internal/app]
    CMD --> CONFIG[config]

    APP --> CONTROLLER[internal/controller]
    APP --> USECASE[internal/usecase]
    APP --> PKG["pkg/ (utilities)"]

    CONTROLLER --> USECASE
    CONTROLLER --> ENTITY[internal/entity]

    USECASE --> ENTITY
    USECASE --> PKG

    PKG -.->|no dependencies| NONE[ ]

    classDef cmdstyle fill:#e6f7ff,stroke:#333,stroke-width:2px
    classDef internalstyle fill:#f0e6ff,stroke:#333,stroke-width:2px
    classDef pkgstyle fill:#fff4e6,stroke:#333,stroke-width:2px

    class CMD cmdstyle
    class APP,CONTROLLER,USECASE,ENTITY internalstyle
    class PKG pkgstyle
```

---

## Common Development Tasks

### Adding a New REST API Endpoint

```mermaid
flowchart TD
    START[New API Requirement]

    STEP1[1. Define Repository Interface<br/>internal/usecase/feature/interfaces.go]
    STEP2[2. Implement in SQL<br/>internal/usecase/sqldb/feature.go]
    STEP3[3. Implement in MongoDB<br/>internal/usecase/nosqldb/mongo/feature.go]
    STEP4[4. Create/Update Migration<br/>internal/app/migrations/]
    STEP5[5. Add DTO<br/>internal/entity/dto/v1 or v2]
    STEP6[6. Implement Use Case<br/>internal/usecase/feature/]
    STEP7[7. Add Controller Handler<br/>internal/controller/httpapi/v1 or v2]
    STEP8[8. Add OpenAPI Spec<br/>internal/controller/openapi/]
    STEP9[9. Update Postman Collection<br/>integration-test/collections/]
    STEP10[10. Regenerate Mocks<br/>make mock]
    STEP11[11. Write Tests<br/>*_test.go]
    STEP12[12. Update OpenAPI JSON<br/>go run ./cmd/openapi-gen]

    DONE[API Complete]

    START --> STEP1
    STEP1 --> STEP2
    STEP2 --> STEP3
    STEP3 --> STEP4
    STEP4 --> STEP5
    STEP5 --> STEP6
    STEP6 --> STEP7
    STEP7 --> STEP8
    STEP8 --> STEP9
    STEP9 --> STEP10
    STEP10 --> STEP11
    STEP11 --> STEP12
    STEP12 --> DONE

    classDef repostyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef usecasestyle fill:#f0e6ff,stroke:#333,stroke-width:2px
    classDef controllerstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef teststyle fill:#e6ffe6,stroke:#333,stroke-width:2px

    class STEP1,STEP2,STEP3,STEP4 repostyle
    class STEP5,STEP6 usecasestyle
    class STEP7,STEP8,STEP9,STEP12 controllerstyle
    class STEP10,STEP11 teststyle
```

### Adding Database Support for New Entity

**SQL Implementation**:
```go
// internal/usecase/sqldb/feature.go
func (r *FeatureRepo) Insert(ctx context.Context, entity *entity.Feature) (string, error) {
    query := `INSERT INTO features (id, name, value) VALUES (?, ?, ?)`
    result, err := r.db.Exec(query, entity.ID, entity.Name, entity.Value)
    // ...
}
```

**MongoDB Implementation**:
```go
// internal/usecase/nosqldb/mongo/feature.go
func (r *FeatureRepo) Insert(ctx context.Context, entity *entity.Feature) (string, error) {
    collection := r.db.Collection("features")
    result, err := collection.InsertOne(ctx, entity)
    // ...
}
```

### Adding WSMAN Operation

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Iface as WSMAN Interface
    participant Impl as WSMAN Implementation
    participant SDK as go-wsman-messages
    participant UC as Use Case

    Dev->>Iface: 1. Add method to interfaces.go
    Dev->>Impl: 2. Implement in message.go
    Impl->>SDK: 3. Call SDK method
    SDK-->>Impl: 4. Parse response
    Dev->>UC: 5. Call from use case
    UC->>Impl: 6. Execute WSMAN call
    Dev->>Dev: 7. make mock
    Dev->>Dev: 8. Write tests
```

---

## Testing Strategy

### Test Pyramid

```mermaid
flowchart TD
    subgraph Pyramid[Test Pyramid]
        direction TB
        E2E[End-to-End Tests<br/>integration-test/<br/>Postman Collections]
        INTEGRATION[Integration Tests<br/>*_test.go with real DB]
        UNIT[Unit Tests<br/>*_test.go with mocks<br/>Majority of tests]
        FUZZ[Fuzz Tests<br/>*_fuzz_test.go]
    end

    E2E -->|Few| INTEGRATION
    INTEGRATION -->|Some| UNIT
    UNIT -->|Many| FUZZ

    classDef e2estyle fill:#ffe6e6,stroke:#333,stroke-width:2px
    classDef integrationstyle fill:#fff4e6,stroke:#333,stroke-width:2px
    classDef unitstyle fill:#e6ffe6,stroke:#333,stroke-width:2px
    classDef fuzzstyle fill:#f0e6ff,stroke:#333,stroke-width:2px

    class E2E e2estyle
    class INTEGRATION integrationstyle
    class UNIT unitstyle
    class FUZZ fuzzstyle
```

### Running Tests

```bash
# All tests with race detection
go test -race -count=1 ./...

# Specific package
go test -race ./internal/usecase/devices/...

# With coverage
go test -race -v -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# Parallel execution (default)
go test -race -parallel 4 ./...

# Verbose output
go test -v ./internal/usecase/devices/

# Run specific test
go test -run '^TestDeviceInsert$' ./internal/usecase/sqldb/
```

### Fuzz Testing

```bash
# List fuzz targets
make fuzz-list

# Run specific fuzz target
make fuzz-one PKG=./internal/usecase/devices TARGET=FuzzParseInterval FUZZTIME=30s

# Run all fuzz targets (smoke test)
make fuzz-smoke

# Run all with time budget
make fuzz-all FUZZTIME=2m
```

### Writing Unit Tests

**Pattern with Mocks**:
```go
func TestFeatureOperation(t *testing.T) {
    t.Parallel() // Always parallelize

    ctrl := gomock.NewController(t)
    defer ctrl.Finish()

    mockRepo := mocks.NewMockRepository(ctrl)
    mockWsman := mocks.NewMockWSMAN(ctrl)

    // Setup expectations
    mockRepo.EXPECT().
        GetByID(gomock.Any(), "test-guid", "").
        Return(&entity.Device{GUID: "test-guid"}, nil)

    // Execute
    uc := devices.New(mockRepo, mockWsman, nil, logger, crypto)
    result, err := uc.GetByID(context.Background(), "test-guid", "", false)

    // Assert
    require.NoError(t, err)
    require.Equal(t, "test-guid", result.GUID)
}
```

---

## Debugging Guide

### Common Debug Scenarios

#### Debugging HTTP Requests

```mermaid
sequenceDiagram
    participant Client as HTTP Client
    participant Gin as Gin Middleware
    participant Handler as Controller
    participant UC as Use Case
    participant Repo as Repository

    Note over Client,Repo: Set breakpoints at each layer

    Client->>Gin: 1. Break: Gin middleware
    Note over Gin: Check headers, JWT token

    Gin->>Handler: 2. Break: Handler entry
    Note over Handler: Check request binding, validation

    Handler->>UC: 3. Break: Use case method
    Note over UC: Check business logic, transformations

    UC->>Repo: 4. Break: Repository call
    Note over Repo: Check SQL/MongoDB query

    Repo-->>UC: 5. Break: Repository return
    Note over UC: Check data transformation

    UC-->>Handler: 6. Break: Use case return
    Note over Handler: Check DTO mapping

    Handler-->>Client: 7. Check HTTP response
```

#### Debugging WSMAN Operations

**Enable WSMAN Logging**:
```go
// In internal/usecase/devices/wsman/message.go
// Set logMessages = true when calling SetupWsmanClient

wsman, err := wsmanClient.SetupWsmanClient(ctx, device, isRedirection, true) // Enable logging
```

**Check Logs**:
```bash
# WSMAN requests and responses are logged
grep "WSMAN" console.log
```

#### Debugging Database Issues

**SQLite**:
```bash
# Connect to database
sqlite3 ~/.config/device-management-toolkit/console.db

# Check schema
.schema devices

# Query data
SELECT * FROM devices LIMIT 10;

# Enable query logging in code
# Set DB_LOG_LEVEL=debug in .env
```

**PostgreSQL**:
```bash
# Connect
psql -h localhost -U postgresadmin -d rpsdb

# Check connections
SELECT * FROM pg_stat_activity;

# Query logs
SHOW log_statement;
```

### Logging Levels

```go
// config.yml
log:
  level: debug  # trace, debug, info, warn, error
```

---

## Best Practices

### Code Style

```mermaid
flowchart TD
    ROOT[Code Style Best Practices]
    
    ROOT --> FORMAT[Formatting]
    ROOT --> IMPORT[Imports]
    ROOT --> NAME[Naming]
    ROOT --> COMMENT[Comments]
    ROOT --> ERROR[Error Handling]
    
    FORMAT --> F1[gofumpt -l -w -extra ./]
    FORMAT --> F2[Line length ≤ 120 chars]
    FORMAT --> F3[No trailing whitespace]
    
    IMPORT --> I1[Group: stdlib, external, internal]
    IMPORT --> I2[Use gci for sorting]
    
    NAME --> N1[camelCase for private]
    NAME --> N2[PascalCase for public]
    NAME --> N3[Descriptive names]
    
    COMMENT --> C1[Only for non-obvious WHY]
    COMMENT --> C2[No 'what the code does']
    COMMENT --> C3[Package doc comments]
    
    ERROR --> E1[Wrap with fmt.Errorf]
    ERROR --> E2[Use %w for wrapping]
    ERROR --> E3[No panics in production]
    
    classDef rootstyle fill:#4a90e2,stroke:#333,stroke-width:3px,color:#fff
    classDef categorystyle fill:#50c878,stroke:#333,stroke-width:2px,color:#fff
    classDef detailstyle fill:#e6f2ff,stroke:#333,stroke-width:1px
    
    class ROOT rootstyle
    class FORMAT,IMPORT,NAME,COMMENT,ERROR categorystyle
    class F1,F2,F3,I1,I2,N1,N2,N3,C1,C2,C3,E1,E2,E3 detailstyle
```

### Git Workflow

**Commit Message Format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Example**:
```
feat(api): add wireless profile synchronization endpoint

Implement GET/POST endpoints for wireless profile sync settings.
Includes local profile sync and UEFI profile sync control.

Resolves: #1234
```

### Performance Considerations

```mermaid
flowchart TD
    PERF[Performance Optimization]

    subgraph Database[Database Optimization]
        INDEX[Use Indexes]
        BATCH[Batch Operations]
        POOL[Connection Pooling]
    end

    subgraph API[API Optimization]
        CACHE[Cache WSMAN Clients]
        PARALLEL[Parallel Requests]
        PAGINATION[Implement Pagination]
    end

    subgraph Code[Code Optimization]
        PROFILE[Use pprof for Profiling]
        ALLOC[Reduce Allocations]
        DEFER[Careful with defer in loops]
    end

    PERF --> Database
    PERF --> API
    PERF --> Code

    classDef perfstyle fill:#e6f7ff,stroke:#333,stroke-width:2px

    class PERF,INDEX,BATCH,POOL,CACHE,PARALLEL,PAGINATION,PROFILE,ALLOC,DEFER perfstyle
```

---

## Additional Resources

### Documentation
- [[Architecture Overview]] - System architecture
- [[Console Component Guide]] - Component details
- [[Console Data Storage]] - Database design
- [CLAUDE.md](https://github.com/device-management-toolkit/console/blob/main/CLAUDE.md) - AI coding assistant guide
- [CONTRIBUTING.md](https://github.com/device-management-toolkit/console/blob/main/CONTRIBUTING.md) - Contribution guidelines

### External Links
- [Go Documentation](https://go.dev/doc/)
- [Gin Framework](https://gin-gonic.com/docs/)
- [go-wsman-messages](https://github.com/device-management-toolkit/go-wsman-messages)
- [Console GitHub](https://github.com/device-management-toolkit/console)

---

**Last Updated**: June 2026
