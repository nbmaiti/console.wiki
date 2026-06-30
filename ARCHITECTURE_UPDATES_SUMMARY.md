# Console Wiki Architecture Documentation Updates

**Date**: June 19, 2026
**Updated By**: Architecture Review and Enhancement

## Overview

This document summarizes the comprehensive updates made to the Console wiki architecture documentation based on the current codebase implementation (as of June 2026).

## Documents Updated

### 1. Architecture-Overview.md

**Status**: Significantly Enhanced

#### New Sections Added

1. **Introduction Section**
   - Overview of Console as v3 successor to MPS+RPS
   - Key features: unified service, multiple deployment shapes, API compatibility
   - CIRA support and multi-database capabilities

2. **Enhanced Module Organization Diagram**
   - Updated Mermaid diagram with correct directory structure
   - Added all controller types: httpapi, openapi, ws, tcp/cira
   - Expanded usecase layer showing all features
   - Added nosqldb/mongo alongside sqldb

3. **Detailed Component Descriptions**
   - **Entry Point & Application Layer**: cmd/app, config, internal/app with repos.go details
   - **Controller Layer**: Separated v1/v2 API, WebSocket, CIRA server
   - **Use Case Layer**: All business logic features documented
   - **Entity Layer**: DTOs for v1 and v2
   - **Supporting Packages**: db, secrets/vault, tray, httpserver
   - **Testing & Infrastructure**: mocks, repoerrors, certificates, integration-test

4. **CIRA and Device Management Flow**
   - New sequence diagram showing AMT device → CIRA → APF → UseCase → WSMAN flow
   - Detailed architecture breakdown:
     - TLS Layer (port 4433)
     - APF Protocol (SSH-variant multiplexer)
     - Channel Routing (ports 16992, 16994, 16995)
     - Connection Tracking (UpdateConnectionStatus, UpdateLastSeen)
   - Multi-instance deployment considerations (MPSInstance field)

5. **REST API Architecture**
   - API versioning strategy diagram
   - External clients → v1/v2 endpoints mapping
   - API Contract Principles:
     - v1 backwards compatibility (1:1 MPS+RPS parity)
     - v2 enhanced features
     - Authentication & Authorization details
   - OpenAPI documentation dual-path explanation
   - Key endpoint groups documented

6. **Database Architecture and Multi-Backend Support**
   - Comprehensive diagram showing provider selection flow
   - Repository interface pattern explanation
   - Implementation requirements for new methods
   - Detailed provider comparison:
     - SQLite (default, local)
     - PostgreSQL (enterprise)
     - MongoDB (cloud/scale)
   - Error handling with typed repository errors

7. **Security and Encryption Architecture**
   - Encryption key management flow diagram
   - Key selection priority:
     - HashiCorp Vault
     - Environment Variable
     - OS Keyring
     - User Generation
   - Encrypted data flow with code examples
   - Transport layer security:
     - HTTPS/TLS for REST API
     - CIRA TLS Listener
     - WSMAN Digest Authentication
     - JWT Authentication
   - Certificate management details

8. **Architecture Flow Summary**
   - Request flow for REST API calls
   - Request flow for CIRA device connections
   - Key architectural principles:
     - Clean Architecture layers
     - Dependency injection
     - Multi-backend support
     - API compatibility
     - Security by design

9. **Additional Resources**
   - Links to related architecture documents
   - External references (GitHub repos, Clean Architecture article)
   - Development tools with links

### 2. Console-Data-Storage.md

**Status**: Updated from "Proposed" to "Implemented"

#### Sections Added

1. **Status Update**
   - Changed from "Proposed" (2/14/2024) to "Implemented" (June 2026)

2. **Implementation Details Section**
   - **Database Providers**: Complete implementation details for SQLite, PostgreSQL, MongoDB
   - **Encryption Architecture**: Key selection priority and mechanisms
   - **Encrypted Fields**: List of protected device credentials
   - **Repository Interface Pattern**: Abstraction layer explanation
   - **Architecture Components**: Flow diagram from config to use case
   - **Security Features Implemented**: 5-point security checklist
   - **Cross-Platform Support**: Binary sizes, supported platforms
   - **Future Extensibility**: Potential enhancements
   - **Related Documentation**: Links to other resources

## Key Improvements

### Accuracy
- All diagrams and descriptions reflect the actual codebase structure
- Directory paths match the current implementation
- Technology stack correctly identified (Gin, cleanenv, gomock, etc.)

### Completeness
- Covered all major architectural components
- Documented both REST API and CIRA device flows
- Explained security and encryption thoroughly
- Included database multi-backend architecture

### Clarity
- Used Mermaid diagrams for visual representation
- Provided sequence diagrams for complex flows
- Added code examples where appropriate
- Organized content with clear hierarchies

### Developer-Friendly
- Linked to related documentation
- Included file paths and package names
- Referenced external tools and libraries
- Provided implementation guidelines

## Architecture Patterns Documented

1. **Clean Architecture**
   - Layers: Entity → Use Case → Controller
   - Dependency inversion throughout
   - Interface-based abstractions

2. **Repository Pattern**
   - Backend-agnostic business logic
   - Multiple implementations (SQL, NoSQL)
   - Typed error handling

3. **Dependency Injection**
   - Constructor-based injection
   - Interface contracts
   - Testability via mocks

4. **API Versioning**
   - Backwards compatibility (v1)
   - Forward-looking enhancements (v2)
   - OpenAPI documentation

5. **Security by Design**
   - Encryption at rest
   - Multiple key sources
   - TLS everywhere
   - JWT authentication

## Technology Stack Documented

- **Language**: Go 1.24+
- **Web Framework**: Gin
- **Config Management**: cleanenv
- **Databases**: SQLite, PostgreSQL, MongoDB
- **Secrets**: HashiCorp Vault, OS Keyring
- **Testing**: gomock, testify
- **Migrations**: golang-migrate
- **WSMAN**: go-wsman-messages v2
- **OpenAPI**: Fuego adapter

## Files Modified

1. `/home/user/nbm/AMT/MAIN_REF/console.wiki/Architecture-Overview.md`
   - Major enhancements: ~800 new lines
   - New diagrams: 7 Mermaid diagrams added/updated

2. `/home/user/nbm/AMT/MAIN_REF/console.wiki/Console-Data-Storage.md`
   - Implementation section: ~150 new lines
   - Status updated to "Implemented"

## Next Steps (Recommendations)

### Potential Future Updates

1. **Wireless Profile Management Architecture**
   - Already well-documented, no immediate updates needed
   - Consider adding more sequence diagrams for other profile types

2. **ADR Documents**
   - ADR-discovery.md - Review for implementation status
   - ADR-Redfish-Integration.md - Verify current state
   - ADR-middleware-extensibility.md - Check if fully implemented

3. **Developer Guides**
   - API-Documentation-to-Console.md - Verify alignment with new OpenAPI section
   - Fuzz-Testing.md - Appears comprehensive, no updates needed

4. **Feature-Specific Architecture**
   - Wired-Network-Settings-Architecture.md - Review for updates
   - Wireless-Profile-Sync-Settings-Management-Architecture.md - Review for updates

### Documentation Maintenance

- Keep diagrams in sync with code changes
- Update when new features are added
- Maintain links to external resources
- Version control major architectural changes

## Validation

The updates were based on:
- Direct code analysis of the Console repository
- Inspection of key implementation files:
  - `internal/app/app.go` - Application wiring
  - `internal/app/repos.go` - Repository construction
  - `internal/usecase/usecase.go` - Use case assembly
  - `internal/controller/*/` - All controller types
  - `internal/usecase/*/` - All business logic features
  - `config/config.go` - Configuration structure
  - `pkg/*/` - Supporting packages

## Conclusion

The Console wiki architecture documentation has been significantly enhanced to accurately reflect the current implementation as of June 2026. The documentation now provides:

- Clear architectural overview with visual diagrams
- Detailed component descriptions
- Comprehensive security and database architecture
- API versioning strategy and patterns
- Implementation guidance for developers

All major architectural components are now documented with sufficient detail for both new developers and external integrators to understand the system.
