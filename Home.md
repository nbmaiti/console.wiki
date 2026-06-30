Welcome to the Console Wiki!

Console is the v3 successor to MPS (Management Presence Server) and RPS (Remote Provisioning Server) for the Intel® Device Management Toolkit. It consolidates both services into a single Go binary for device activation and post-activation management.

## 📚 Architecture Documentation

### Core Architecture
- **[[Architecture Overview]]** ⭐ - Complete system architecture with diagrams
  - Clean Architecture patterns and dependency injection
  - CIRA and device management flows
  - REST API versioning strategy (v1/v2)
  - Database architecture (SQLite/PostgreSQL/MongoDB)
  - Security and encryption architecture
  - Request flows and key principles
- **[[Console Component Guide]]** 📦 - Comprehensive component reference
  - Entry point and application layer
  - Controller, use case, and entity layers
  - Infrastructure and package details
  - Component interaction patterns

### Feature-Specific Architecture
- [[Wired Network Settings Architecture]] - IPv4 configuration management (with diagrams)
- [[Wireless Profile Management Architecture]] - WiFi profile CRUD operations (with diagrams)
- [[Wireless Profile Sync Settings Management Architecture]] - Profile synchronization

## 📋 Architecture Decision Records (ADRs)

| ADR | Status | Description |
| --- | --- | --- |
| [[Console Data Storage]] | **Implemented** ✅ | Multi-backend storage (SQLite/PostgreSQL/MongoDB) with encryption |
| [[ADR-discovery]] | Accepted | Device discovery mechanism |
| [[ADR-middleware-extensibility]] | Accepted | Middleware extensibility patterns |
| [[ADR-Redfish-Integration]] | Accepted | Redfish protocol integration |
| [[AMT Console Technology Stack]] | Declined | Original technology stack proposal |

## 🛠️ Developer Guides

### Getting Started
- **[[Console Development Guide]]** 💻 - Complete development guide
  - Development workflow and environment setup
  - Common development tasks
  - Testing strategy and debugging
  - Best practices and code style
- [Console GitHub Repository](https://github.com/device-management-toolkit/console)
- [CLAUDE.md](https://github.com/device-management-toolkit/console/blob/main/CLAUDE.md) - AI coding assistant guide
- [README.md](https://github.com/device-management-toolkit/console/blob/main/README.md) - Quick start and setup

### API & Integration
- [[API Documentation to Console]] - Adding API documentation
- [[Fuzz Testing]] - Fuzz testing strategy and implementation

### Security & Signing
- [[OCR PBA EFI Setup and Signing Guide]] - Out-of-band configuration and signing

### Redfish Support
- [[Redfish Support in DMT Console|redfish]]
- [[DMT Console Redfish User Guide|redfish-user-guide]]
- [[DMTF Standards Compliance Tools]]

## 🔑 Key Features

- **Unified Service**: Device activation (RPS) + management (MPS) in one binary
- **Multiple Deployment Shapes**: Local/enterprise with SQLite, cloud/multi-tenant with Postgres/MongoDB
- **CIRA Support**: Client Initiated Remote Access server on port 4433
- **API Compatibility**: `/api/v1/*` maintains 1:1 parity with legacy MPS+RPS contracts
- **Security by Design**: AES-GCM encryption, multiple key sources (Vault/keyring/env), TLS everywhere
- **Cross-Platform**: Linux, macOS, Windows (x64, ARM64)

## 📦 Technology Stack

- **Language**: Go 1.24+
- **Web Framework**: Gin
- **Databases**: SQLite (default), PostgreSQL, MongoDB
- **Config**: cleanenv (YAML + environment variables)
- **Secrets**: HashiCorp Vault, OS Keyring
- **Testing**: gomock, testify, fuzz testing
- **WSMAN**: [go-wsman-messages v2](https://github.com/device-management-toolkit/go-wsman-messages)
- **OpenAPI**: Fuego adapter

## 🚀 Quick Links

- [Sample Web UI](https://github.com/device-management-toolkit/sample-web-ui) - Angular frontend
- [Device Management Toolkit Docs](https://device-management-toolkit.github.io/docs)
- [Discord Community](https://discord.gg/DKHeUNEWVH)

---

**Last Updated**: June 2026 | [View Update Summary](ARCHITECTURE_UPDATES_SUMMARY.md)
